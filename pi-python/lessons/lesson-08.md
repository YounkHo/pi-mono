# Lesson 08: Agent 类型与 AgentTool 接口

## 课程概述

从本课开始，我们进入 **Agent 层** -- 在 AI 层（`pi_ai`）之上构建有状态的智能体运行时。

AI 层解决了 "如何与 LLM 对话" 的问题：统一的消息格式、流式传输、多供应商支持。但 AI 层的 `Tool` 只是一个 schema 描述（名称 + 参数），它告诉 LLM "这个工具存在，参数长这样"，但并不包含如何执行工具的逻辑。

Agent 层的核心贡献是 **AgentTool** -- 它在 AI 层的 `Tool` schema 之上加入了 `execute` 函数，让工具从"声明"变成"可执行"。围绕这个关键扩展，Agent 层还定义了完整的状态快照（`AgentState`）、生命周期事件（`AgentEvent`）和循环配置（`AgentLoopConfig`）。

学完本课，你将掌握：
- Tool（schema only）和 AgentTool（schema + execute）的分层设计
- AgentMessage 可扩展联合类型的设计动机
- AgentState 作为完整状态快照的结构
- AgentEvent 生命周期事件系统
- TypeScript declaration merging 在 Python 中的替代方案

**前置知识**：Lesson 01-07 的全部内容，特别是 Lesson 01 的 Tool、Message 类型和 Lesson 02 的 EventStream。

---

## TS 源码导读

源文件位于 `packages/agent/src/types.ts`，约 195 行。我们逐一分析每个关键类型。

### 1. AgentTool -- 从声明到可执行

回顾 AI 层的 Tool 定义：

```typescript
// packages/ai/src/types.ts
export interface Tool<TParameters extends TSchema = TSchema> {
    name: string;
    description: string;
    parameters: TParameters;
}
```

AI 层的 `Tool` 是纯粹的 schema：名称、描述、参数的 JSON Schema。它传给 LLM，让模型知道"我可以调用哪些工具"。

Agent 层通过 `extends` 扩展出 `AgentTool`：

```typescript
// AgentTool extends Tool but adds the execute function
export interface AgentTool<TParameters extends TSchema = TSchema, TDetails = any>
    extends Tool<TParameters> {
    // A human-readable label for the tool to be displayed in UI
    label: string;
    execute: (
        toolCallId: string,
        params: Static<TParameters>,
        signal?: AbortSignal,
        onUpdate?: AgentToolUpdateCallback<TDetails>,
    ) => Promise<AgentToolResult<TDetails>>;
}
```

关键扩展点：

- **`label`** -- UI 展示用的标签（`name` 是给 LLM 用的机器名称，`label` 是给人看的）
- **`execute`** -- 核心方法。接收 LLM 产出的工具调用参数，真正执行操作，返回结果
  - `toolCallId` -- 每次工具调用的唯一 ID，用于将结果和调用关联
  - `params` -- 经过验证的参数（`Static<TParameters>` 是 TypeBox 的类型推导，把 JSON Schema 转为 TS 类型）
  - `signal` -- AbortSignal，用于取消正在执行的工具（例如用户按 Ctrl+C）
  - `onUpdate` -- 流式更新回调，让工具在执行过程中报告进度（如 bash 命令的逐行输出）

### 2. AgentToolResult -- 工具执行结果

```typescript
export interface AgentToolResult<T> {
    // Content blocks supporting text and images
    content: (TextContent | ImageContent)[];
    // Details to be displayed in a UI or logged
    details: T;
}
```

结果分两部分：
- **`content`** -- 返回给 LLM 的内容（文本或图片）。这是 LLM 能"看到"的部分
- **`details`** -- 元数据，供 UI 展示或日志记录。例如 bash 工具的 `details` 包含截断信息和完整输出文件路径。LLM 看不到 details，但前端可以用它来渲染更丰富的 UI

这个分离设计很精妙 -- 返回给 LLM 的内容需要精简（避免浪费 token），但 UI 可能需要更多信息。

### 3. AgentMessage -- 可扩展联合类型

```typescript
// 可扩展的自定义消息接口（通过 declaration merging 扩展）
export interface CustomAgentMessages {
    // Empty by default - apps extend via declaration merging
}

// AgentMessage: Union of LLM messages + custom messages
export type AgentMessage = Message | CustomAgentMessages[keyof CustomAgentMessages];
```

AI 层的 `Message` 只有三种角色：`user`、`assistant`、`toolResult`。但应用层经常需要自定义消息类型 -- 比如 Pi 编程助手添加了 `artifact`（代码文件变更）和 `notification`（状态通知）消息。

TypeScript 使用 **declaration merging** 来扩展 `CustomAgentMessages` 接口：

```typescript
// 在应用代码中
declare module "@mariozechner/agent" {
    interface CustomAgentMessages {
        artifact: ArtifactMessage;
        notification: NotificationMessage;
    }
}
```

这样 `AgentMessage` 自动变为 `Message | ArtifactMessage | NotificationMessage`，无需修改库代码。

### 4. AgentState -- 完整的状态快照

```typescript
export interface AgentState {
    systemPrompt: string;
    model: Model<any>;
    thinkingLevel: ThinkingLevel;
    tools: AgentTool<any>[];
    messages: AgentMessage[];    // 完整对话历史
    isStreaming: boolean;        // 是否正在流式传输
    streamMessage: AgentMessage | null;  // 当前正在构建的消息
    pendingToolCalls: Set<string>;       // 正在执行的工具调用 ID
    error?: string;
}
```

这是一个完整的 Agent 状态快照 -- 任何时刻你都可以通过 `agent.state` 获取全部运行时信息。设计灵感来自 Redux 的单一状态树：所有状态集中管理，UI 只需订阅状态变化。

`pendingToolCalls` 用 `Set<string>` 跟踪正在执行的工具调用。当工具开始执行时加入 ID，结束时移除。UI 可以用它来显示"正在执行 bash..."这样的状态指示。

### 5. AgentEvent -- 生命周期事件

```typescript
export type AgentEvent =
    // Agent 生命周期
    | { type: "agent_start" }
    | { type: "agent_end"; messages: AgentMessage[] }
    // Turn 生命周期 -- 一个 turn 是一次 assistant 响应 + 可能的工具调用/结果
    | { type: "turn_start" }
    | { type: "turn_end"; message: AgentMessage; toolResults: ToolResultMessage[] }
    // Message 生命周期
    | { type: "message_start"; message: AgentMessage }
    | { type: "message_update"; message: AgentMessage; assistantMessageEvent: AssistantMessageEvent }
    | { type: "message_end"; message: AgentMessage }
    // 工具执行生命周期
    | { type: "tool_execution_start"; toolCallId: string; toolName: string; args: any }
    | { type: "tool_execution_update"; toolCallId: string; toolName: string; args: any; partialResult: any }
    | { type: "tool_execution_end"; toolCallId: string; toolName: string; result: any; isError: boolean };
```

事件系统分四个层次：**Agent -> Turn -> Message -> ToolExecution**。这种层次结构让 UI 可以在不同粒度上响应：

- 最粗粒度：只关心 `agent_start` / `agent_end`（整体开始/结束）
- 中粒度：关心 `turn_start` / `turn_end`（每轮对话）
- 细粒度：关心 `message_update`（逐 token 渲染）
- 工具级：关心 `tool_execution_*`（展示工具执行进度）

### 6. AgentLoopConfig -- 循环配置

```typescript
export interface AgentLoopConfig extends SimpleStreamOptions {
    model: Model<any>;
    convertToLlm: (messages: AgentMessage[]) => Message[] | Promise<Message[]>;
    transformContext?: (messages: AgentMessage[], signal?: AbortSignal) => Promise<AgentMessage[]>;
    getApiKey?: (provider: string) => Promise<string | undefined> | string | undefined;
    getSteeringMessages?: () => Promise<AgentMessage[]>;
    getFollowUpMessages?: () => Promise<AgentMessage[]>;
}
```

这是 agent loop 的配置对象，定义了循环的行为：

- **`convertToLlm`** -- 将 AgentMessage（可能包含自定义消息类型）转换为 LLM 能理解的标准 Message。这是 Agent 层和 AI 层的桥梁
- **`transformContext`** -- 在转换前对消息列表做预处理（如裁剪上下文窗口、注入外部上下文）
- **`getSteeringMessages`** -- 获取"转向消息"：用户在 agent 执行工具时输入的新指令，可以中断当前执行
- **`getFollowUpMessages`** -- 获取"后续消息"：agent 完成后要自动处理的排队消息

---

## 设计解析

### 为什么要分 Tool 和 AgentTool？

这是经典的 **关注点分离**。AI 层只关心"如何把工具描述传给 LLM"，不需要知道工具如何执行。Agent 层关心"当 LLM 要求调用工具时，如何真正执行它"。

这种分层的好处：
1. AI 层可以独立使用（不需要 Agent 层就能与 LLM 对话）
2. 同一个 Tool schema 可以有不同的 execute 实现（本地 vs 远程执行）
3. 测试更容易 -- 可以用 mock execute 测试 agent loop 逻辑

### Declaration Merging 的 Python 替代方案

TypeScript 的 declaration merging 是编译期特性，Python 没有直接对应物。我们有几种替代方案：

1. **Protocol + Union**（推荐）：定义 `AgentMessageProtocol`，自定义消息类型实现该协议
2. **基类继承**：所有消息类型继承自 `BaseAgentMessage`
3. **类型注册表**：运行时维护一个消息类型注册表

我们选择方案 1 -- 用 `Union[Message, ...]` 加上 `@runtime_checkable` 的 Protocol 来实现开放的联合类型。

---

## Python 骨架代码

### pi_agent/types.py

```python
"""
Agent layer types -- extends AI layer with executable tools, state, and events.

Corresponds to: packages/agent/src/types.ts
"""

from __future__ import annotations

import asyncio
from dataclasses import dataclass, field
from typing import (
    Any,
    Callable,
    Literal,
    Optional,
    Protocol,
    Sequence,
    Union,
    runtime_checkable,
)

from pi_ai.types import (
    AssistantMessage,
    AssistantMessageEvent,
    ImageContent,
    Message,
    Model,
    SimpleStreamOptions,
    TextContent,
    Tool,
    ToolCall,
    ToolResultMessage,
)


# ---------------------------------------------------------------------------
# Thinking Level
# ---------------------------------------------------------------------------

ThinkingLevel = Literal["off", "minimal", "low", "medium", "high", "xhigh"]


# ---------------------------------------------------------------------------
# AgentToolResult
# ---------------------------------------------------------------------------

@dataclass
class AgentToolResult:
    """Result returned by an AgentTool's execute method.

    content -- blocks sent back to the LLM (text and/or images)
    details -- metadata for UI display / logging (not seen by LLM)
    """
    content: list[TextContent | ImageContent]
    details: Any = None


# ---------------------------------------------------------------------------
# AgentToolUpdateCallback
# ---------------------------------------------------------------------------

AgentToolUpdateCallback = Callable[[AgentToolResult], None]


# ---------------------------------------------------------------------------
# AgentTool -- extends Tool with execute()
# ---------------------------------------------------------------------------

@dataclass
class AgentTool(Tool):
    """A tool that the agent can actually execute.

    Extends the AI layer's Tool (which is schema-only) by adding:
    - label: human-readable name for UI display
    - execute: async function that performs the tool's action
    """

    label: str = ""

    async def execute(
        self,
        tool_call_id: str,
        params: dict[str, Any],
        signal: Optional[asyncio.Event] = None,
        on_update: Optional[AgentToolUpdateCallback] = None,
    ) -> AgentToolResult:
        """Execute the tool with validated parameters.

        Args:
            tool_call_id: Unique ID for this tool call (correlates with result)
            params: Validated parameters from LLM
            signal: Cancellation event (set when user aborts)
            on_update: Callback for streaming partial results during execution
        """
        # TODO: Subclasses must override this method.
        # Raise NotImplementedError as the default.
        raise NotImplementedError("AgentTool subclasses must implement execute()")


# ---------------------------------------------------------------------------
# AgentMessage -- extensible message union
# ---------------------------------------------------------------------------
# In TypeScript this uses declaration merging to allow apps to add custom
# message types. In Python we use a Union that can be extended by redefining
# the type alias, or by using a Protocol for duck-typing checks.

@runtime_checkable
class AgentMessageProtocol(Protocol):
    """Protocol that all agent messages must satisfy."""
    role: str


# Base AgentMessage -- extend this union in your application:
#   AgentMessage = Union[Message, MyCustomMessage, ...]
AgentMessage = Message  # Default: just LLM messages


# ---------------------------------------------------------------------------
# AgentState
# ---------------------------------------------------------------------------

@dataclass
class AgentState:
    """Complete snapshot of agent state at any point in time.

    Inspired by Redux's single state tree pattern -- all runtime info
    is accessible through one object.
    """

    system_prompt: str = ""
    model: Optional[Model] = None
    thinking_level: ThinkingLevel = "off"
    tools: list[AgentTool] = field(default_factory=list)
    messages: list[AgentMessage] = field(default_factory=list)
    is_streaming: bool = False
    stream_message: Optional[AgentMessage] = None
    pending_tool_calls: set[str] = field(default_factory=set)
    error: Optional[str] = None


# ---------------------------------------------------------------------------
# AgentEvent -- lifecycle events
# ---------------------------------------------------------------------------
# In TS these are a discriminated union with { type: "..." }.
# In Python we use dataclasses with a `type` field for pattern matching.

@dataclass
class AgentStartEvent:
    type: Literal["agent_start"] = "agent_start"


@dataclass
class AgentEndEvent:
    messages: list[AgentMessage]
    type: Literal["agent_end"] = "agent_end"


@dataclass
class TurnStartEvent:
    type: Literal["turn_start"] = "turn_start"


@dataclass
class TurnEndEvent:
    message: AgentMessage
    tool_results: list[ToolResultMessage]
    type: Literal["turn_end"] = "turn_end"


@dataclass
class MessageStartEvent:
    message: AgentMessage
    type: Literal["message_start"] = "message_start"


@dataclass
class MessageUpdateEvent:
    message: AgentMessage
    assistant_message_event: AssistantMessageEvent
    type: Literal["message_update"] = "message_update"


@dataclass
class MessageEndEvent:
    message: AgentMessage
    type: Literal["message_end"] = "message_end"


@dataclass
class ToolExecutionStartEvent:
    tool_call_id: str
    tool_name: str
    args: Any
    type: Literal["tool_execution_start"] = "tool_execution_start"


@dataclass
class ToolExecutionUpdateEvent:
    tool_call_id: str
    tool_name: str
    args: Any
    partial_result: Any
    type: Literal["tool_execution_update"] = "tool_execution_update"


@dataclass
class ToolExecutionEndEvent:
    tool_call_id: str
    tool_name: str
    result: Any
    is_error: bool
    type: Literal["tool_execution_end"] = "tool_execution_end"


# Union of all event types -- use match/case on event.type
AgentEvent = Union[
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
]


# ---------------------------------------------------------------------------
# AgentContext
# ---------------------------------------------------------------------------

@dataclass
class AgentContext:
    """Context passed to the agent loop -- like AI layer's Context but
    uses AgentTool and AgentMessage."""
    system_prompt: str = ""
    messages: list[AgentMessage] = field(default_factory=list)
    tools: list[AgentTool] = field(default_factory=list)


# ---------------------------------------------------------------------------
# AgentLoopConfig
# ---------------------------------------------------------------------------

@dataclass
class AgentLoopConfig:
    """Configuration for the agent loop.

    Extends SimpleStreamOptions with agent-specific callbacks.
    """

    model: Model = None  # type: ignore[assignment]

    # TODO: Add fields from SimpleStreamOptions (api_key, reasoning, etc.)

    # Bridge between Agent layer and AI layer.
    # Converts AgentMessage[] to LLM-compatible Message[].
    convert_to_llm: Callable[
        [list[AgentMessage]], list[Message]
    ] = lambda msgs: [m for m in msgs if m.role in ("user", "assistant", "toolResult")]

    # Optional pre-processing of context before convert_to_llm.
    # Use for context window pruning, injecting external context, etc.
    transform_context: Optional[
        Callable[[list[AgentMessage], Optional[asyncio.Event]], Any]
    ] = None

    # Dynamic API key resolution (for expiring tokens).
    get_api_key: Optional[
        Callable[[str], Optional[str]]
    ] = None

    # TODO: Implement get_steering_messages callback.
    # This is called after each tool execution to check for user interrupts.
    # If messages are returned, remaining tool calls are skipped.
    get_steering_messages: Optional[
        Callable[[], Any]
    ] = None

    # TODO: Implement get_follow_up_messages callback.
    # Called when agent would otherwise stop. If messages are returned,
    # they are added to context and the agent continues.
    get_follow_up_messages: Optional[
        Callable[[], Any]
    ] = None
```

---

## 练习题

### 练习 1: 实现一个计算器 AgentTool

创建一个 `CalculatorTool`，继承 `AgentTool`，支持加减乘除：

```python
class CalculatorTool(AgentTool):
    def __init__(self):
        super().__init__(
            name="calculator",
            description="Perform basic arithmetic operations",
            parameters={
                "type": "object",
                "properties": {
                    "operation": {
                        "type": "string",
                        "enum": ["add", "subtract", "multiply", "divide"],
                    },
                    "a": {"type": "number"},
                    "b": {"type": "number"},
                },
                "required": ["operation", "a", "b"],
            },
            label="Calculator",
        )

    async def execute(self, tool_call_id, params, signal=None, on_update=None):
        # TODO: Implement the four operations.
        # Handle division by zero gracefully.
        # Return AgentToolResult with a TextContent block containing the answer.
        # For details, include the original expression (e.g., "3 + 4 = 7").
        pass
```

验证你的实现：

```python
import asyncio

async def test_calculator():
    calc = CalculatorTool()
    result = await calc.execute("call-1", {"operation": "add", "a": 3, "b": 4})
    assert result.content[0].text == "7"
    assert result.details == "3 + 4 = 7"

    # Test division by zero
    result = await calc.execute("call-2", {"operation": "divide", "a": 10, "b": 0})
    assert "error" in result.content[0].text.lower() or "zero" in result.content[0].text.lower()

asyncio.run(test_calculator())
```

### 练习 2: 为什么 AgentEvent 用 dataclass 而不是 dict？

思考以下问题并写出你的答案：

1. TS 源码中 `AgentEvent` 是一个判别联合类型。如果在 Python 中用 `dict` 代替 `dataclass`（例如 `{"type": "agent_start"}`），会丢失什么？
2. 使用 `dataclass` 配合 `Literal` 类型标注后，Python 3.10+ 的 `match/case` 语法可以如何利用？写一个处理 `AgentEvent` 的 match 示例。
3. 如果要添加一个新的自定义事件类型（如 `CostUpdateEvent`），需要修改哪些地方？

### 练习 3: 扩展 AgentMessage

模拟 TypeScript 的 declaration merging，在 Python 中添加一个自定义消息类型：

```python
@dataclass
class NotificationMessage:
    role: Literal["notification"] = "notification"
    text: str = ""
    level: Literal["info", "warning", "error"] = "info"
    timestamp: float = 0.0

# TODO: Redefine AgentMessage to include NotificationMessage.
# Then write a function that processes a list of AgentMessage,
# filtering out notification messages before sending to LLM.
```

---

## 产出文件

完成本课后，你应该拥有以下文件：

- `pi_agent/types.py` -- Agent 层核心类型定义

下一课我们将使用这些类型构建 agent loop 的��心算法。
