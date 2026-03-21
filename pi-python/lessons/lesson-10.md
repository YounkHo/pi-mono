# Lesson 10: Agent 类

## 课程概述

在 Lesson 08 中我们定义了类型，Lesson 09 中实现了无状态的 agent loop 函数。本课我们将构建 **Agent 类** -- 一个有状态的封装层，它管理对话历史、工具集合、事件订阅，并连接 agent loop 和状态更新。

Agent 类的设计遵循两个核心模式：
1. **观察者模式**（Observer Pattern）-- 通过 `subscribe()` 注册事件监听器，Agent 内部状态变化时通知所有监听者
2. **消息队列** -- `steer()` 和 `followUp()` 方法让外部代码可以在 agent 运行期间排队消息

学完本课，你将掌握：
- Agent 的完整生命周期：构造 -> 配置 -> prompt -> 事件流 -> 状态更新
- `_runLoop` 如何连接 agentLoop 函数和 Agent 状态管理
- 观察者模式在异步环境中的应用
- steering 和 follow-up 队列的出队策略（all vs one-at-a-time）

**前置知识**：Lesson 08（AgentState, AgentEvent 等），Lesson 09（agent_loop, agent_loop_continue）。

---

## TS 源码导读

源文件位于 `packages/agent/src/agent.ts`，约 569 行。我们按生命周期顺序分析。

### 1. Agent 的内部状态

```typescript
export class Agent {
    private _state: AgentState = {
        systemPrompt: "",
        model: getModel("google", "gemini-2.5-flash-lite-preview-06-17"),
        thinkingLevel: "off",
        tools: [],
        messages: [],
        isStreaming: false,
        streamMessage: null,
        pendingToolCalls: new Set<string>(),
        error: undefined,
    };

    private listeners = new Set<(e: AgentEvent) => void>();
    private abortController?: AbortController;
    private convertToLlm: (messages: AgentMessage[]) => Message[] | Promise<Message[]>;
    private transformContext?: (messages: AgentMessage[], signal?: AbortSignal) => Promise<AgentMessage[]>;
    private steeringQueue: AgentMessage[] = [];
    private followUpQueue: AgentMessage[] = [];
    private steeringMode: "all" | "one-at-a-time";
    private followUpMode: "all" | "one-at-a-time";
    public streamFn: StreamFn;
    // ... more private fields
}
```

`Agent` 持有：
- **`_state`** -- 完整的 AgentState 快照，通过 `state` getter 对外只读
- **`listeners`** -- 事件监听器集合（观察者模式）
- **`abortController`** -- 用于取消正在运行的循环
- **`steeringQueue` / `followUpQueue`** -- 消息队列，存放外部排队的消息
- **`convertToLlm` / `transformContext`** -- 消息转换管道（从构造器注入）

### 2. 构造函数和配置

```typescript
constructor(opts: AgentOptions = {}) {
    this._state = { ...this._state, ...opts.initialState };
    this.convertToLlm = opts.convertToLlm || defaultConvertToLlm;
    this.transformContext = opts.transformContext;
    this.steeringMode = opts.steeringMode || "one-at-a-time";
    this.followUpMode = opts.followUpMode || "one-at-a-time";
    this.streamFn = opts.streamFn || streamSimple;
    // ... more option handling
}
```

默认的 `convertToLlm` 简单地过滤出 LLM 能理解的消息类型：

```typescript
function defaultConvertToLlm(messages: AgentMessage[]): Message[] {
    return messages.filter(
        (m) => m.role === "user" || m.role === "assistant" || m.role === "toolResult"
    );
}
```

### 3. 订阅和状态变更

```typescript
subscribe(fn: (e: AgentEvent) => void): () => void {
    this.listeners.add(fn);
    return () => this.listeners.delete(fn);
}

private emit(e: AgentEvent) {
    for (const listener of this.listeners) {
        listener(e);
    }
}

// State mutators
setSystemPrompt(v: string) { this._state.systemPrompt = v; }
setModel(m: Model<any>) { this._state.model = m; }
setTools(t: AgentTool<any>[]) { this._state.tools = t; }
```

`subscribe` 返回一个取消订阅函数（闭包模式）。状态变更方法是简单的 setter -- 不触发事件，因为这些是"静态"配置，不是运行时变化。

### 4. 消息队列 -- steer 和 followUp

```typescript
steer(m: AgentMessage) { this.steeringQueue.push(m); }
followUp(m: AgentMessage) { this.followUpQueue.push(m); }

private dequeueSteeringMessages(): AgentMessage[] {
    if (this.steeringMode === "one-at-a-time") {
        if (this.steeringQueue.length > 0) {
            const first = this.steeringQueue[0];
            this.steeringQueue = this.steeringQueue.slice(1);
            return [first];
        }
        return [];
    }
    // "all" mode: drain entire queue
    const steering = this.steeringQueue.slice();
    this.steeringQueue = [];
    return steering;
}
```

出队策略有两种模式：
- **"one-at-a-time"** -- 每次只取一条消息，让 agent 逐条处理
- **"all"** -- 一次性取出所有排队消息

默认是 "one-at-a-time"，这更安全 -- 用户连续发了 3 条修改指令，agent 会逐条处理，确保每条都被 LLM 充分响应。

### 5. prompt -- 主入口

```typescript
async prompt(input: string | AgentMessage | AgentMessage[], images?: ImageContent[]) {
    if (this._state.isStreaming) {
        throw new Error("Agent is already processing a prompt...");
    }

    const model = this._state.model;
    if (!model) throw new Error("No model configured");

    let msgs: AgentMessage[];

    if (Array.isArray(input)) {
        msgs = input;
    } else if (typeof input === "string") {
        const content: Array<TextContent | ImageContent> = [{ type: "text", text: input }];
        if (images && images.length > 0) {
            content.push(...images);
        }
        msgs = [{ role: "user", content, timestamp: Date.now() }];
    } else {
        msgs = [input];
    }

    await this._runLoop(msgs);
}
```

`prompt` 做的事情很简单：
1. 防止重入（同一时间只能有一个活跃的循环）
2. 将输入标准化为 `AgentMessage[]`（支持字符串、单条消息、消息数组）
3. 调用 `_runLoop` 启动循环

### 6. _runLoop -- 核心连接点

这是最关键的方法 -- 它连接 `agentLoop` 函数和 `Agent` 的状态管理：

```typescript
private async _runLoop(messages?: AgentMessage[], options?) {
    const model = this._state.model;
    this.abortController = new AbortController();
    this._state.isStreaming = true;
    this._state.error = undefined;

    const context: AgentContext = {
        systemPrompt: this._state.systemPrompt,
        messages: this._state.messages.slice(),
        tools: this._state.tools,
    };

    const config: AgentLoopConfig = {
        model,
        convertToLlm: this.convertToLlm,
        transformContext: this.transformContext,
        getApiKey: this.getApiKey,
        getSteeringMessages: async () => this.dequeueSteeringMessages(),
        getFollowUpMessages: async () => this.dequeueFollowUpMessages(),
        // ... more config
    };

    try {
        const stream = messages
            ? agentLoop(messages, context, config, this.abortController.signal, this.streamFn)
            : agentLoopContinue(context, config, this.abortController.signal, this.streamFn);

        for await (const event of stream) {
            // Update internal state based on events
            switch (event.type) {
                case "message_start":
                    this._state.streamMessage = event.message;
                    break;
                case "message_end":
                    this._state.streamMessage = null;
                    this.appendMessage(event.message);
                    break;
                case "tool_execution_start":
                    this._state.pendingToolCalls.add(event.toolCallId);
                    break;
                case "tool_execution_end":
                    this._state.pendingToolCalls.delete(event.toolCallId);
                    break;
                case "agent_end":
                    this._state.isStreaming = false;
                    break;
            }
            // Emit to listeners
            this.emit(event);
        }
    } catch (err: any) {
        // Create error message and update state
        this._state.error = err?.message || String(err);
        this.emit({ type: "agent_end", messages: [errorMsg] });
    } finally {
        this._state.isStreaming = false;
        this._state.pendingToolCalls = new Set();
        this.abortController = undefined;
    }
}
```

`_runLoop` 的职责：
1. **准备配置** -- 构建 `AgentLoopConfig`，将 Agent 的队列方法绑定为回调
2. **启动循环** -- 调用 `agentLoop` 或 `agentLoopContinue`
3. **状态同步** -- 监听 agent loop 产出的事件，同步更新 `AgentState`
4. **事件转发** -- 将每个事件转发给所有 listeners
5. **错误处理** -- 捕获异常，创建错误消息，清理状态

---

## 设计解析

### 为什么用观察者模式而不是回调？

回调模式的问题：

```python
# 回调模式 -- 耦合且不灵活
agent.prompt("hello", on_message=render_message, on_tool=render_tool)
```

观察者模式的优势：
1. **多监听者** -- UI 组件、日志系统、测试断言可以同时监听
2. **解耦** -- Agent 不需要知道谁在监听
3. **动态订阅** -- 可以随时添加/移除监听器
4. **统一事件流** -- 所有事件通过同一个通道，消费者自行过滤

```python
# 观察者模式 -- 灵活且解耦
unsub1 = agent.subscribe(render_ui)
unsub2 = agent.subscribe(log_events)
agent.prompt("hello")
unsub1()  # Stop rendering but keep logging
```

### steering 和 follow-up 的设计动机

想象一个场景：用户让 agent "重构这个文件"，agent 开始执行 read -> modify -> write 的工具调用链。

- **Steering**：用户在 agent 执行第一个 read 后发现方向不对，输入"等等，先别改那个函数"。Steering 机制让这条消息在下一个工具执行后被检测到，跳过剩余工具调用，把用户的修正指令注入上下文
- **Follow-up**：agent 完成重构后，用户已经排队了"现在运行测试"。Follow-up 机制让这条消息在 agent 完成后自动被处理，无需用户再次输入

---

## Python 骨架代码

### pi_agent/agent.py

```python
"""
Agent class -- stateful wrapper around the agent loop.

Corresponds to: packages/agent/src/agent.ts
"""

from __future__ import annotations

import asyncio
import time
from typing import Any, Callable, Optional, Union

from pi_ai.types import (
    AssistantMessage,
    ImageContent,
    Message,
    Model,
    TextContent,
)

from .agent_loop import agent_loop, agent_loop_continue
from .types import (
    AgentContext,
    AgentEndEvent,
    AgentEvent,
    AgentLoopConfig,
    AgentMessage,
    AgentStartEvent,
    AgentState,
    AgentTool,
    MessageEndEvent,
    MessageStartEvent,
    MessageUpdateEvent,
    ThinkingLevel,
    ToolExecutionEndEvent,
    ToolExecutionStartEvent,
    TurnEndEvent,
)


def _default_convert_to_llm(messages: list[AgentMessage]) -> list[Message]:
    """Default conversion: keep only LLM-compatible message roles."""
    return [m for m in messages if m.role in ("user", "assistant", "toolResult")]


class Agent:
    """Stateful agent with tool execution, event subscription, and message queuing.

    Usage:
        agent = Agent()
        agent.set_system_prompt("You are a helpful assistant.")
        agent.set_model(my_model)
        agent.set_tools([my_tool])

        unsub = agent.subscribe(lambda e: print(e.type))
        await agent.prompt("Hello!")
        unsub()
    """

    def __init__(
        self,
        initial_state: Optional[dict] = None,
        convert_to_llm: Optional[Callable] = None,
        transform_context: Optional[Callable] = None,
        steering_mode: str = "one-at-a-time",
        follow_up_mode: str = "one-at-a-time",
        stream_fn: Optional[Callable] = None,
        get_api_key: Optional[Callable] = None,
    ):
        self._state = AgentState()

        # Apply initial state overrides
        if initial_state:
            for key, value in initial_state.items():
                if hasattr(self._state, key):
                    setattr(self._state, key, value)

        self._convert_to_llm = convert_to_llm or _default_convert_to_llm
        self._transform_context = transform_context
        self._steering_mode = steering_mode
        self._follow_up_mode = follow_up_mode
        self._stream_fn = stream_fn
        self._get_api_key = get_api_key

        # Observer pattern: event listeners
        self._listeners: set[Callable[[AgentEvent], None]] = set()

        # Cancellation
        self._cancel_event: Optional[asyncio.Event] = None

        # Message queues
        self._steering_queue: list[AgentMessage] = []
        self._follow_up_queue: list[AgentMessage] = []

        # Running state tracking
        self._running_future: Optional[asyncio.Future] = None

    # --- Properties ---

    @property
    def state(self) -> AgentState:
        """Read-only access to agent state."""
        return self._state

    # --- Subscribe / Emit (Observer pattern) ---

    def subscribe(self, fn: Callable[[AgentEvent], None]) -> Callable[[], None]:
        """Subscribe to agent events. Returns an unsubscribe function."""
        self._listeners.add(fn)

        def unsubscribe():
            self._listeners.discard(fn)

        return unsubscribe

    def _emit(self, event: AgentEvent) -> None:
        """Emit an event to all listeners."""
        for listener in self._listeners:
            listener(event)

    # --- State mutators ---

    def set_system_prompt(self, prompt: str) -> None:
        self._state.system_prompt = prompt

    def set_model(self, model: Model) -> None:
        self._state.model = model

    def set_thinking_level(self, level: ThinkingLevel) -> None:
        self._state.thinking_level = level

    def set_tools(self, tools: list[AgentTool]) -> None:
        self._state.tools = tools

    def replace_messages(self, messages: list[AgentMessage]) -> None:
        self._state.messages = list(messages)

    def append_message(self, message: AgentMessage) -> None:
        self._state.messages = [*self._state.messages, message]

    def clear_messages(self) -> None:
        self._state.messages = []

    # --- Message queuing ---

    def steer(self, message: AgentMessage) -> None:
        """Queue a steering message to interrupt the agent mid-run."""
        self._steering_queue.append(message)

    def follow_up(self, message: AgentMessage) -> None:
        """Queue a follow-up message to process after agent finishes."""
        self._follow_up_queue.append(message)

    def clear_all_queues(self) -> None:
        self._steering_queue.clear()
        self._follow_up_queue.clear()

    def has_queued_messages(self) -> bool:
        return len(self._steering_queue) > 0 or len(self._follow_up_queue) > 0

    def _dequeue_steering_messages(self) -> list[AgentMessage]:
        """Dequeue steering messages based on mode."""
        # TODO: Implement dequeue logic.
        # If mode is "one-at-a-time": return only the first message (if any).
        # If mode is "all": return all messages and clear the queue.
        if self._steering_mode == "one-at-a-time":
            if self._steering_queue:
                first = self._steering_queue[0]
                self._steering_queue = self._steering_queue[1:]
                return [first]
            return []
        else:
            msgs = list(self._steering_queue)
            self._steering_queue.clear()
            return msgs

    def _dequeue_follow_up_messages(self) -> list[AgentMessage]:
        """Dequeue follow-up messages based on mode."""
        # TODO: Implement dequeue logic (same pattern as steering).
        if self._follow_up_mode == "one-at-a-time":
            if self._follow_up_queue:
                first = self._follow_up_queue[0]
                self._follow_up_queue = self._follow_up_queue[1:]
                return [first]
            return []
        else:
            msgs = list(self._follow_up_queue)
            self._follow_up_queue.clear()
            return msgs

    # --- Abort ---

    def abort(self) -> None:
        """Cancel the currently running agent loop."""
        if self._cancel_event:
            self._cancel_event.set()

    async def wait_for_idle(self) -> None:
        """Wait for the current prompt to finish processing."""
        if self._running_future:
            await self._running_future

    def reset(self) -> None:
        """Reset agent state (clear messages, queues, errors)."""
        self._state.messages = []
        self._state.is_streaming = False
        self._state.stream_message = None
        self._state.pending_tool_calls = set()
        self._state.error = None
        self._steering_queue.clear()
        self._follow_up_queue.clear()

    # --- Main entry points ---

    async def prompt(
        self,
        input: Union[str, AgentMessage, list[AgentMessage]],
        images: Optional[list[ImageContent]] = None,
    ) -> None:
        """Send a prompt to the agent.

        Args:
            input: A string, single AgentMessage, or list of AgentMessages
            images: Optional images to attach (only when input is a string)
        """
        # TODO: Implement prompt method.
        #
        # 1. Check that agent is not already streaming (raise error if so)
        # 2. Check that model is configured (raise error if not)
        # 3. Normalize input into list[AgentMessage]:
        #    - If str: create UserMessage with TextContent (+ optional images)
        #    - If list: use as-is
        #    - If single message: wrap in list
        # 4. Call self._run_loop(msgs)
        raise NotImplementedError("Implement prompt()")

    async def continue_(self) -> None:
        """Continue from current context (for retries or queued messages).

        Raises:
            ValueError: If no messages exist or last message is from assistant
                       (unless steering/follow-up messages are queued)
        """
        # TODO: Implement continue_ method.
        #
        # 1. Check not already streaming
        # 2. If last message is assistant:
        #    a. Try dequeue steering messages -> _run_loop with those
        #    b. Try dequeue follow-up messages -> _run_loop with those
        #    c. If neither, raise error
        # 3. Otherwise, call _run_loop(None) to continue from context
        raise NotImplementedError("Implement continue_()")

    # --- Internal loop runner ---

    async def _run_loop(
        self,
        messages: Optional[list[AgentMessage]] = None,
        skip_initial_steering_poll: bool = False,
    ) -> None:
        """Run the agent loop with state management.

        This is the core method that connects agentLoop() to Agent's state.
        It:
        1. Prepares AgentLoopConfig with queue callbacks
        2. Starts the loop (agentLoop or agentLoopContinue)
        3. Iterates events, updating AgentState for each
        4. Emits events to subscribers
        5. Handles errors and cleanup
        """
        model = self._state.model
        if not model:
            raise ValueError("No model configured")

        # TODO: Implement _run_loop.
        #
        # Step 1: Set up cancellation and streaming state
        # self._cancel_event = asyncio.Event()
        # self._state.is_streaming = True
        # self._state.error = None
        #
        # Step 2: Build AgentContext from current state
        # context = AgentContext(
        #     system_prompt=self._state.system_prompt,
        #     messages=list(self._state.messages),
        #     tools=self._state.tools,
        # )
        #
        # Step 3: Build AgentLoopConfig
        # Wire up get_steering_messages and get_follow_up_messages
        # to self._dequeue_steering_messages / _dequeue_follow_up_messages
        #
        # Step 4: Start the loop
        # if messages: stream = agent_loop(messages, context, config, ...)
        # else: stream = agent_loop_continue(context, config, ...)
        #
        # Step 5: Iterate events and update state
        # async for event in stream:
        #     match event:
        #         case MessageStartEvent():
        #             self._state.stream_message = event.message
        #         case MessageEndEvent():
        #             self._state.stream_message = None
        #             self.append_message(event.message)
        #         case ToolExecutionStartEvent():
        #             self._state.pending_tool_calls.add(event.tool_call_id)
        #         case ToolExecutionEndEvent():
        #             self._state.pending_tool_calls.discard(event.tool_call_id)
        #         case AgentEndEvent():
        #             self._state.is_streaming = False
        #     self._emit(event)
        #
        # Step 6: Error handling (try/except/finally)
        # In finally: reset is_streaming, pending_tool_calls, cancel_event

        raise NotImplementedError("Implement _run_loop()")
```

---

## 练习题

### 练习 1: 实现 `prompt` 方法

完成 `Agent.prompt()` 的实现。关键点：
- 字符串输入需要转换为 `UserMessage` 格式
- 支持附加图片
- 防止重入（同一时间只能有一个活跃循环）

```python
async def test_prompt_string():
    agent = Agent()
    agent.set_model(my_model)
    # Should create a UserMessage with TextContent
    await agent.prompt("What is 2+2?")
    assert len(agent.state.messages) >= 2  # user + assistant

async def test_prompt_reentry():
    agent = Agent()
    agent.set_model(my_model)
    # Start a long-running prompt
    task = asyncio.create_task(agent.prompt("Think deeply about life"))
    await asyncio.sleep(0.01)
    # This should raise an error
    try:
        await agent.prompt("Another question")
        assert False, "Should have raised"
    except RuntimeError:
        pass
    await task
```

### 练习 2: 实现 subscribe/emit

验证观察者模式的正确性：

```python
async def test_subscribe():
    agent = Agent()
    agent.set_model(my_model)

    events = []
    unsub = agent.subscribe(lambda e: events.append(e.type))

    await agent.prompt("Hello")

    # Should have received lifecycle events
    assert "agent_start" in [e for e in events]
    assert "agent_end" in [e for e in events]

    events.clear()
    unsub()

    await agent.prompt("Hello again")
    # Should NOT receive events after unsubscribing
    assert len(events) == 0
```

### 练习 3: 用 Agent + 计算器工具测试多轮对话

结合 Lesson 08 的 CalculatorTool，写一个完整的多轮对话测试：

```python
async def test_multi_turn_with_tools():
    """Test that Agent correctly handles multi-turn conversations with tools."""
    agent = Agent()
    agent.set_model(my_model)
    agent.set_system_prompt("You are a calculator assistant. Use the calculator tool.")
    agent.set_tools([CalculatorTool()])

    # Track events
    tool_calls = []
    agent.subscribe(lambda e: (
        tool_calls.append(e.tool_name)
        if isinstance(e, ToolExecutionStartEvent) else None
    ))

    # First turn: should trigger calculator tool
    await agent.prompt("What is 15 * 7?")
    assert "calculator" in tool_calls

    # Second turn: should use previous context
    await agent.prompt("Now add 5 to that result")
    assert len(agent.state.messages) >= 4  # Multiple turns of conversation

    # TODO: Verify the conversation history contains correct tool results
    # TODO: Verify the final answer is correct
```

---

## 验证

完整的多轮对话验证代码（使用 mock LLM）：

```python
import asyncio
from unittest.mock import AsyncMock

async def test_agent_full_lifecycle():
    """Verify Agent lifecycle: construct -> configure -> prompt -> events -> state."""

    # 1. Construct
    agent = Agent()
    assert agent.state.is_streaming is False
    assert agent.state.messages == []

    # 2. Configure
    agent.set_system_prompt("Test system prompt")
    agent.set_model(mock_model)
    agent.set_tools([CalculatorTool()])

    # 3. Subscribe
    events = []
    unsub = agent.subscribe(events.append)

    # 4. Prompt
    await agent.prompt("What is 2+2?")

    # 5. Verify events
    event_types = [e.type for e in events]
    assert event_types[0] == "agent_start"
    assert event_types[-1] == "agent_end"
    assert "message_start" in event_types
    assert "message_end" in event_types

    # 6. Verify state
    assert agent.state.is_streaming is False
    assert len(agent.state.messages) > 0
    assert agent.state.error is None

    # 7. Cleanup
    unsub()
    agent.reset()
    assert agent.state.messages == []
```

---

## 产出文件

完成本课后，你应该拥有以下文件：

- `pi_agent/agent.py` -- 有状态的 Agent 类

下一课我们将实现编程工具三件套：Read、Bash、Write。
