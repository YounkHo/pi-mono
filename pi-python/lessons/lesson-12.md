# Lesson 12: Agent 集成测试

## 课程概述

本课是 Agent 层（第二阶段）的收尾。我们将编写端到端集成测试，验证从用户输入到最终回复的完整链路：**用户 prompt -> LLM 调用 -> 工具调用 -> 工具执行 -> 结果返回 -> LLM 再次回复 -> 最终输出**。

同时，我们将组装 `pi_agent` 包的公开 API（`__init__.py`），确保模块之间的导入关系清晰正确。

学完本课，你将掌握：
- 如何设计 Agent 层的集成测试场景
- 如何使用 mock LLM 进行确定性测试
- Python 包的 `__init__.py` 组装技巧
- 第二阶段（Agent 层）的完整性验证

**前置知识**：Lesson 08-11 的全部内容。

---

## 测试设计

### 三个核心测试场景

我们设计三个层次递进的测试场景：

#### 场景 1: 纯文本对话（无工具）

最简单的端到端流程：用户发送文本 -> LLM 回复文本 -> 对话结束。

验证点：
- `agent_start` 和 `agent_end` 事件正确发出
- 用户消息和助手消息正确添加到 `state.messages`
- `is_streaming` 状态在运行前后正确切换
- 事件监听器收到所有预期事件

#### 场景 2: 带工具的对话

用户发送需要工具的请求 -> LLM 返回工具调用 -> Agent 执行工具 -> 工具结果返回 LLM -> LLM 生成最终回复。

验证点：
- 工具调用事件（`tool_execution_start/end`）正确发出
- 工具执行结果正确作为 `ToolResultMessage` 添加到上下文
- LLM 第二次调用时能看到工具结果
- `pending_tool_calls` 在执行期间和执行后的正确性

#### 场景 3: Steering 中断

用户发送请求 -> LLM 返回多个工具调用 -> 执行第一个工具后检测到 steering 消息 -> 剩余工具被跳过 -> steering 消息注入上下文 -> LLM 根据新指令回复。

验证点：
- 被跳过的工具调用生成 "Skipped" 结果
- Steering 消息正确注入到 LLM 上下文
- 新一轮 turn 正确开始
- 所有工具调用（包括被跳过的）都生成 `ToolResultMessage`

### Mock LLM 的设计

为了实现确定性测试，我们需要一个 mock 的流式函数来替代真实的 LLM 调用：

```python
def create_mock_stream_fn(responses: list) -> Callable:
    """Create a mock stream function that returns predetermined responses.

    Args:
        responses: List of response specs. Each spec can be:
            - {"text": "Hello"} -- simple text response
            - {"tool_calls": [{"name": "bash", "arguments": {"command": "ls"}}]}
            - {"text": "Done", "tool_calls": [...]} -- text + tool calls

    Returns:
        A function matching the stream_simple signature.
    """
    call_count = 0

    async def mock_stream(model, context, options=None):
        nonlocal call_count
        response = responses[min(call_count, len(responses) - 1)]
        call_count += 1

        # Build an EventStream that emits the predetermined response
        stream = EventStream(...)

        async def emit():
            # Emit start event
            # Emit text_delta / toolcall events
            # Emit done event
            pass

        asyncio.ensure_future(emit())
        return stream

    return mock_stream
```

---

## Python 骨架代码

### pi_agent/tests/test_agent_integration.py

```python
"""
Integration tests for the Agent layer.

Tests the complete pipeline:
    user prompt -> LLM -> tool calls -> execute -> LLM -> final reply

Uses mock LLM responses for deterministic testing.
"""

from __future__ import annotations

import asyncio
import time
from typing import Any
from unittest.mock import AsyncMock, MagicMock

import pytest

from pi_ai.event_stream import EventStream
from pi_ai.types import (
    AssistantMessage,
    TextContent,
    ToolCall,
    ToolResultMessage,
    UserMessage,
)

from pi_agent.agent import Agent
from pi_agent.agent_loop import agent_loop
from pi_agent.types import (
    AgentEndEvent,
    AgentEvent,
    AgentStartEvent,
    AgentTool,
    AgentToolResult,
    MessageEndEvent,
    MessageStartEvent,
    ToolExecutionEndEvent,
    ToolExecutionStartEvent,
    TurnEndEvent,
    TurnStartEvent,
)


# ---------------------------------------------------------------------------
# Fixtures and Helpers
# ---------------------------------------------------------------------------

class EchoTool(AgentTool):
    """A simple tool that echoes its input -- for testing."""

    def __init__(self):
        super().__init__(
            name="echo",
            description="Echo the input text back",
            parameters={
                "type": "object",
                "properties": {
                    "text": {"type": "string", "description": "Text to echo"},
                },
                "required": ["text"],
            },
            label="echo",
        )

    async def execute(self, tool_call_id, params, signal=None, on_update=None):
        return AgentToolResult(
            content=[{"type": "text", "text": params["text"]}],
            details={"echoed": params["text"]},
        )


class FailingTool(AgentTool):
    """A tool that always fails -- for testing error handling."""

    def __init__(self):
        super().__init__(
            name="fail",
            description="Always fails",
            parameters={"type": "object", "properties": {}},
            label="fail",
        )

    async def execute(self, tool_call_id, params, signal=None, on_update=None):
        raise RuntimeError("Intentional failure for testing")


class SlowTool(AgentTool):
    """A tool that takes a configurable amount of time -- for testing timeouts."""

    def __init__(self, delay: float = 1.0):
        super().__init__(
            name="slow",
            description="Takes a while to complete",
            parameters={"type": "object", "properties": {}},
            label="slow",
        )
        self.delay = delay

    async def execute(self, tool_call_id, params, signal=None, on_update=None):
        await asyncio.sleep(self.delay)
        return AgentToolResult(
            content=[{"type": "text", "text": "Done after waiting"}],
            details=None,
        )


def create_mock_model():
    """Create a mock model object for testing."""
    # TODO: Create a mock Model that satisfies the Model interface.
    # At minimum it needs: id, provider, api fields.
    return MagicMock(
        id="test-model",
        provider="test",
        api="test",
    )


def collect_events(agent: Agent) -> list[AgentEvent]:
    """Subscribe to agent and collect all events."""
    events: list[AgentEvent] = []
    agent.subscribe(events.append)
    return events


# ---------------------------------------------------------------------------
# Scenario 1: Pure text conversation (no tools)
# ---------------------------------------------------------------------------

class TestPureTextConversation:
    """Test agent with simple text-only LLM responses."""

    @pytest.mark.asyncio
    async def test_basic_text_response(self):
        """User sends text, LLM replies with text. No tools involved."""
        agent = Agent()
        agent.set_model(create_mock_model())
        agent.set_system_prompt("You are helpful.")

        events = collect_events(agent)

        # TODO: Set up mock stream function that returns a text response.
        # agent._stream_fn = create_mock_stream_fn([{"text": "Hello!"}])
        # await agent.prompt("Hi")

        # Verify events
        # event_types = [type(e).__name__ for e in events]
        # assert "AgentStartEvent" in event_types
        # assert "AgentEndEvent" in event_types
        # assert "MessageStartEvent" in event_types
        # assert "MessageEndEvent" in event_types

        # Verify state
        # assert agent.state.is_streaming is False
        # assert len(agent.state.messages) >= 2  # user + assistant
        # assert agent.state.messages[0].role == "user"
        # assert agent.state.messages[-1].role == "assistant"
        pass

    @pytest.mark.asyncio
    async def test_streaming_state(self):
        """Verify is_streaming is True during processing, False after."""
        agent = Agent()
        agent.set_model(create_mock_model())

        streaming_states = []
        agent.subscribe(lambda e: streaming_states.append(agent.state.is_streaming))

        # TODO: Run a prompt and verify streaming states.
        # During processing: is_streaming should be True
        # After completion: is_streaming should be False
        pass

    @pytest.mark.asyncio
    async def test_error_handling(self):
        """Verify agent handles LLM errors gracefully."""
        agent = Agent()
        agent.set_model(create_mock_model())

        # TODO: Set up mock that raises an error.
        # Verify:
        #   - agent.state.error is set
        #   - is_streaming returns to False
        #   - agent_end event is emitted
        pass


# ---------------------------------------------------------------------------
# Scenario 2: Conversation with tool calls
# ---------------------------------------------------------------------------

class TestToolConversation:
    """Test agent with LLM responses that include tool calls."""

    @pytest.mark.asyncio
    async def test_single_tool_call(self):
        """LLM calls one tool, gets result, then replies."""
        agent = Agent()
        agent.set_model(create_mock_model())
        agent.set_tools([EchoTool()])

        events = collect_events(agent)

        # TODO: Set up mock that:
        #   1st call: returns tool call to echo("hello world")
        #   2nd call: returns text "The echo result was: hello world"
        #
        # await agent.prompt("Echo hello world")

        # Verify tool execution events
        # tool_starts = [e for e in events if isinstance(e, ToolExecutionStartEvent)]
        # tool_ends = [e for e in events if isinstance(e, ToolExecutionEndEvent)]
        # assert len(tool_starts) == 1
        # assert len(tool_ends) == 1
        # assert tool_starts[0].tool_name == "echo"
        # assert tool_ends[0].is_error is False

        # Verify messages include tool result
        # tool_results = [m for m in agent.state.messages if m.role == "toolResult"]
        # assert len(tool_results) == 1
        pass

    @pytest.mark.asyncio
    async def test_tool_error_handling(self):
        """Tool execution fails, error is reported to LLM."""
        agent = Agent()
        agent.set_model(create_mock_model())
        agent.set_tools([FailingTool()])

        events = collect_events(agent)

        # TODO: Set up mock that calls the fail tool.
        # Verify:
        #   - ToolExecutionEndEvent has is_error=True
        #   - ToolResultMessage has is_error=True
        #   - Error message contains "Intentional failure"
        #   - LLM receives the error in next call
        pass

    @pytest.mark.asyncio
    async def test_unknown_tool(self):
        """LLM calls a tool that doesn't exist."""
        agent = Agent()
        agent.set_model(create_mock_model())
        agent.set_tools([])  # No tools registered

        # TODO: Mock LLM returns a call to "nonexistent_tool".
        # Verify error is handled: "Tool nonexistent_tool not found"
        pass

    @pytest.mark.asyncio
    async def test_multiple_tool_calls(self):
        """LLM calls multiple tools in sequence."""
        agent = Agent()
        agent.set_model(create_mock_model())
        agent.set_tools([EchoTool()])

        # TODO: Mock LLM returns 3 echo tool calls in one response.
        # Verify all 3 are executed sequentially.
        # Verify 3 ToolResultMessages in state.
        pass


# ---------------------------------------------------------------------------
# Scenario 3: Steering interruption
# ---------------------------------------------------------------------------

class TestSteering:
    """Test steering (user interruption) during tool execution."""

    @pytest.mark.asyncio
    async def test_steering_skips_remaining_tools(self):
        """User steers after first tool, remaining tools are skipped."""
        agent = Agent()
        agent.set_model(create_mock_model())
        agent.set_tools([SlowTool(delay=0.1)])

        events = collect_events(agent)

        # TODO: Set up scenario:
        #   1. Mock LLM returns 3 tool calls
        #   2. After first tool executes, queue a steering message
        #   3. Verify remaining 2 tools are skipped
        #
        # agent.steer(UserMessage(role="user", content="Stop!", timestamp=time.time()))

        # Verify:
        # - First tool executed normally
        # - Remaining tools have "Skipped" in their result
        # - Steering message appears in context
        # - A new turn starts with the steering message
        pass

    @pytest.mark.asyncio
    async def test_follow_up_after_completion(self):
        """Follow-up message is processed after agent finishes."""
        agent = Agent()
        agent.set_model(create_mock_model())

        # TODO: Set up scenario:
        #   1. Queue a follow-up message before prompting
        #   2. Prompt the agent
        #   3. After agent finishes first prompt, follow-up should be processed
        #
        # agent.follow_up(UserMessage(role="user", content="Also do this", timestamp=...))
        # await agent.prompt("Do something")

        # Verify:
        # - Both the original prompt and follow-up were processed
        # - state.messages contains responses to both
        pass

    @pytest.mark.asyncio
    async def test_abort_cancels_execution(self):
        """Calling abort() cancels the running agent loop."""
        agent = Agent()
        agent.set_model(create_mock_model())
        agent.set_tools([SlowTool(delay=5.0)])  # Very slow tool

        # TODO: Start prompt, abort after a short delay, verify cancellation.
        #
        # task = asyncio.create_task(agent.prompt("Use the slow tool"))
        # await asyncio.sleep(0.2)
        # agent.abort()
        # await task
        #
        # assert agent.state.is_streaming is False
        # assert agent.state.error is not None  # or stopReason == "aborted"
        pass


# ---------------------------------------------------------------------------
# Scenario 4: Agent state consistency
# ---------------------------------------------------------------------------

class TestAgentState:
    """Test that agent state remains consistent through various operations."""

    @pytest.mark.asyncio
    async def test_reset_clears_state(self):
        """reset() clears all state."""
        agent = Agent()
        agent.set_model(create_mock_model())

        # Run a prompt, then reset
        # TODO: await agent.prompt("Hello")
        agent.reset()

        assert agent.state.messages == []
        assert agent.state.is_streaming is False
        assert agent.state.error is None
        assert agent.state.pending_tool_calls == set()

    @pytest.mark.asyncio
    async def test_concurrent_prompt_rejected(self):
        """Cannot run two prompts simultaneously."""
        agent = Agent()
        agent.set_model(create_mock_model())
        agent.set_tools([SlowTool(delay=1.0)])

        # TODO: Start first prompt, try second immediately.
        # Second should raise an error.
        pass

    @pytest.mark.asyncio
    async def test_dequeue_modes(self):
        """Test steering queue modes: one-at-a-time vs all."""
        # One-at-a-time mode
        agent = Agent(steering_mode="one-at-a-time")
        agent.steer(MagicMock(role="user"))
        agent.steer(MagicMock(role="user"))
        agent.steer(MagicMock(role="user"))

        msgs = agent._dequeue_steering_messages()
        assert len(msgs) == 1  # Only first message
        assert len(agent._steering_queue) == 2  # Two remaining

        # All mode
        agent2 = Agent(steering_mode="all")
        agent2.steer(MagicMock(role="user"))
        agent2.steer(MagicMock(role="user"))
        agent2.steer(MagicMock(role="user"))

        msgs = agent2._dequeue_steering_messages()
        assert len(msgs) == 3  # All messages
        assert len(agent2._steering_queue) == 0  # Queue empty
```

---

## 阶段验证清单

完成 Lesson 08-12 后，检查以下项目：

### 文件完整性

```
pi_agent/
  __init__.py           # 包导出
  types.py              # AgentTool, AgentState, AgentEvent, AgentLoopConfig
  agent_loop.py         # agent_loop, agent_loop_continue, _run_loop
  agent.py              # Agent class
  tools/
    __init__.py          # 工具导出
    read.py              # create_read_tool
    bash.py              # create_bash_tool
    write.py             # create_write_tool
  tests/
    test_agent_integration.py  # 集成测试
```

### 功能验证

- [ ] `AgentTool` 子类可以正确继承并实现 `execute`
- [ ] `AgentState` 正确维护消息历史和运行时状态
- [ ] `agent_loop` 正确执行双层循环（工具调用 + follow-up）
- [ ] `Agent.prompt()` 接受字符串、消息、消息列表
- [ ] `Agent.subscribe()` 正确通知所有监听器
- [ ] `Agent.steer()` 和 `Agent.follow_up()` 正确排队和出队
- [ ] `create_bash_tool` 正确执行命令和处理超时
- [ ] `create_read_tool` 正确处理偏移、限制和图片
- [ ] `create_write_tool` 正确创建目录和写入文件
- [ ] 所有工具正确处理取消信号

### 类型检查

```bash
# 从 pi_agent 包根目录运行
mypy pi_agent/ --strict
```

---

## __init__.py 包导出设计

### pi_agent/__init__.py

```python
"""
pi_agent -- Stateful agent runtime with tool execution and event streaming.

Second layer of the pi stack, built on top of pi_ai.

Key exports:
    Agent          -- Main stateful agent class
    AgentTool      -- Base class for executable tools
    AgentState     -- Agent state snapshot
    AgentEvent     -- Union of all agent lifecycle events
    agent_loop     -- Stateless agent loop function
"""

from .types import (
    # Core types
    AgentTool,
    AgentToolResult,
    AgentToolUpdateCallback,
    AgentMessage,
    AgentState,
    AgentContext,
    AgentLoopConfig,
    ThinkingLevel,
    # Events
    AgentEvent,
    AgentStartEvent,
    AgentEndEvent,
    TurnStartEvent,
    TurnEndEvent,
    MessageStartEvent,
    MessageUpdateEvent,
    MessageEndEvent,
    ToolExecutionStartEvent,
    ToolExecutionUpdateEvent,
    ToolExecutionEndEvent,
)

from .agent_loop import (
    agent_loop,
    agent_loop_continue,
)

from .agent import (
    Agent,
)

__all__ = [
    # Types
    "AgentTool",
    "AgentToolResult",
    "AgentToolUpdateCallback",
    "AgentMessage",
    "AgentState",
    "AgentContext",
    "AgentLoopConfig",
    "ThinkingLevel",
    # Events
    "AgentEvent",
    "AgentStartEvent",
    "AgentEndEvent",
    "TurnStartEvent",
    "TurnEndEvent",
    "MessageStartEvent",
    "MessageUpdateEvent",
    "MessageEndEvent",
    "ToolExecutionStartEvent",
    "ToolExecutionUpdateEvent",
    "ToolExecutionEndEvent",
    # Functions
    "agent_loop",
    "agent_loop_continue",
    # Classes
    "Agent",
]
```

### pi_agent/tools/__init__.py

```python
"""
pi_agent.tools -- Built-in coding tools for the agent.

Provides factory functions that create AgentTool instances
bound to a specific working directory.
"""

from .bash import create_bash_tool
from .read import create_read_tool
from .write import create_write_tool

__all__ = [
    "create_bash_tool",
    "create_read_tool",
    "create_write_tool",
]
```

---

## 产出文件

完成本课后，你应该拥有以下文件：

- `pi_agent/__init__.py` -- 包级导出
- `pi_agent/tools/__init__.py` -- 工具子包导出
- `pi_agent/tests/test_agent_integration.py` -- 集成测试（部分 TODO）

恭喜你完成了第二阶段 -- Agent 层！你现在拥有了一个可工作的智能体运行时：它可以调用 LLM、执行工具、处理中断，并通过事件流通知外部观察者。

下一阶段我们将构建终端 UI 层（TUI），让这个 agent 拥有可交互的用户界面。
