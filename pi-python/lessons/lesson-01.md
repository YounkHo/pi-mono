# Lesson 01: 核心类型系统

## 课程概述

在这节课中，我们将深入阅读 `packages/ai/src/types.ts`，理解 pi-mono 的 AI 层核心类型系统的设计。这个文件定义了整个系统中消息传递、模型描述、工具调用和流式事件的所有数据结构。我们会逐一分析每个关键类型，理解其设计动机，然后将它们映射为 Python 的 dataclass 和 Union 类型，最后完成 `pi_ai/types.py` 的骨架代码。

学完本课，你将掌握：
- LLM API 消息协议的统一抽象设计
- TypeScript 判别联合（discriminated union）在 Python 中的表达方式
- 如何用 dataclass 构建类型安全的消息系统

---

## TS 源码导读

源文件位于 `packages/ai/src/types.ts`，约 320 行。我们只聚焦最核心的类型定义。

### 1. 内容块类型 (Content Types)

系统将 LLM 回复的内容拆分为四种原子块，每种块用 `type` 字段做判别：

```typescript
export interface TextContent {
	type: "text";
	text: string;
	textSignature?: string;
}

export interface ThinkingContent {
	type: "thinking";
	thinking: string;
	thinkingSignature?: string;
	redacted?: boolean;
}

export interface ImageContent {
	type: "image";
	data: string; // base64 encoded image data
	mimeType: string; // e.g., "image/jpeg", "image/png"
}

export interface ToolCall {
	type: "toolCall";
	id: string;
	name: string;
	arguments: Record<string, any>;
	thoughtSignature?: string;
}
```

**设计动机**：为什么不用一个大结构体？因为 LLM 的一条回复可以同时包含文本、思维链和多个工具调用。用内容块数组 `(TextContent | ThinkingContent | ToolCall)[]` 可以灵活地表达任意组合。`type` 字段是判别联合的关键 -- 运行时可以用 `if content.type == "text"` 来分发处理逻辑。

`TextContent` 的 `textSignature` 和 `ThinkingContent` 的 `thinkingSignature` 是供应商特有的元数据（如 OpenAI 的 response ID），用于多轮对话的连续性。`redacted` 标记表示思维内容被安全过滤器隐藏，但签名仍然保留以支持后续轮次。

### 2. 消息类型 (Message Types)

三种角色的消息构成了对话协议的核心：

```typescript
export interface UserMessage {
	role: "user";
	content: string | (TextContent | ImageContent)[];
	timestamp: number;
}

export interface AssistantMessage {
	role: "assistant";
	content: (TextContent | ThinkingContent | ToolCall)[];
	api: Api;
	provider: Provider;
	model: string;
	usage: Usage;
	stopReason: StopReason;
	errorMessage?: string;
	timestamp: number;
}

export interface ToolResultMessage<TDetails = any> {
	role: "toolResult";
	toolCallId: string;
	toolName: string;
	content: (TextContent | ImageContent)[];
	details?: TDetails;
	isError: boolean;
	timestamp: number;
}

export type Message = UserMessage | AssistantMessage | ToolResultMessage;
```

**设计动机**：

- `UserMessage.content` 允许 `string` 或数组两种形式 -- 纯文本场景用字符串更简洁，需要附带图片时用数组。
- `AssistantMessage` 除了内容外还携带 `api`、`provider`、`model` 元数据。这是因为系统支持跨供应商切换（handoff），同一个对话中不同轮次可能来自不同供应商，所以每条助手消息必须记录它来自哪里。
- `ToolResultMessage` 通过 `toolCallId` 关联到之前的 `ToolCall`，形成请求-响应配对。`isError` 标记让 agent 知道工具执行是否成功。
- `StopReason` 是一个五值联合：`"stop" | "length" | "toolUse" | "error" | "aborted"`，精确描述 LLM 停止生成的原因。

### 3. Usage 和 Cost

```typescript
export interface Usage {
	input: number;
	output: number;
	cacheRead: number;
	cacheWrite: number;
	totalTokens: number;
	cost: {
		input: number;
		output: number;
		cacheRead: number;
		cacheWrite: number;
		total: number;
	};
}
```

**设计动机**：`Usage` 把 token 计数和美元费用分开。token 计数（`input`、`output` 等）是供应商返回的原始值；`cost` 子结构是根据模型定价计算出来的。为什么要嵌套一个 `cost` 对象而不是打平？因为 token 计数和费用是不同维度的数据：token 是整数、费用是浮点数，分开后语义更清晰，也方便分别累加统计。

`cacheRead` 和 `cacheWrite` 是提示缓存（prompt caching）场景的计量：某些供应商（如 Anthropic）支持缓存之前见过的 system prompt，读缓存比全量输入便宜很多。

### 4. Model 接口

```typescript
export interface Model<TApi extends Api> {
	id: string;
	name: string;
	api: TApi;
	provider: Provider;
	baseUrl: string;
	reasoning: boolean;
	input: ("text" | "image")[];
	cost: {
		input: number;   // $/million tokens
		output: number;  // $/million tokens
		cacheRead: number;
		cacheWrite: number;
	};
	contextWindow: number;
	maxTokens: number;
	headers?: Record<string, string>;
	compat?: ...;
}
```

**设计动机**：`Model` 是注册表的核心实体。泛型参数 `TApi` 将模型和它使用的 API 协议绑定在一起，实现编译时类型安全 -- 你不能把一个 Anthropic 模型传给 OpenAI 的流处理函数。`cost` 的单位是"每百万 token 的美元数"，这是行业惯例。`reasoning` 标记该模型是否支持思维链。`input` 数组描述模型接受的输入模态。

### 5. Tool 和 Context

```typescript
export interface Tool<TParameters extends TSchema = TSchema> {
	name: string;
	description: string;
	parameters: TParameters;
}

export interface Context {
	systemPrompt?: string;
	messages: Message[];
	tools?: Tool[];
}
```

**设计动机**：`Context` 是发给 LLM 的完整上下文，包含系统提示词、消息历史和可用工具。`Tool.parameters` 使用 TypeBox 的 JSON Schema 类型，在 Python 中我们简化为普通 dict（JSON Schema 字典）。

### 6. StreamOptions

```typescript
export interface StreamOptions {
	temperature?: number;
	maxTokens?: number;
	signal?: AbortSignal;
	apiKey?: string;
	transport?: Transport;
	cacheRetention?: CacheRetention;
	sessionId?: string;
	onPayload?: (payload: unknown, model: Model<Api>) => unknown | undefined | Promise<unknown | undefined>;
	headers?: Record<string, string>;
	maxRetryDelayMs?: number;
	metadata?: Record<string, unknown>;
}
```

**设计动机**：`StreamOptions` 是所有供应商共享的请求参数基类。注意 `signal` 用于取消请求（Python 中对应 `asyncio` 的取消机制），`cacheRetention` 控制提示缓存策略，`onPayload` 是一个拦截钩子，允许调用方在请求发送前修改或检查 payload。

### 7. AssistantMessageEvent

```typescript
export type AssistantMessageEvent =
	| { type: "start"; partial: AssistantMessage }
	| { type: "text_start"; contentIndex: number; partial: AssistantMessage }
	| { type: "text_delta"; contentIndex: number; delta: string; partial: AssistantMessage }
	| { type: "text_end"; contentIndex: number; content: string; partial: AssistantMessage }
	| { type: "thinking_start"; contentIndex: number; partial: AssistantMessage }
	| { type: "thinking_delta"; contentIndex: number; delta: string; partial: AssistantMessage }
	| { type: "thinking_end"; contentIndex: number; content: string; partial: AssistantMessage }
	| { type: "toolcall_start"; contentIndex: number; partial: AssistantMessage }
	| { type: "toolcall_delta"; contentIndex: number; delta: string; partial: AssistantMessage }
	| { type: "toolcall_end"; contentIndex: number; toolCall: ToolCall; partial: AssistantMessage }
	| { type: "done"; reason: ...; message: AssistantMessage }
	| { type: "error"; reason: ...; error: AssistantMessage };
```

**设计动机**：这是流式传输的事件协议。每种内容块（text、thinking、toolcall）都有 start/delta/end 三阶段事件。`delta` 事件携带增量文本片段，UI 可以逐字渲染。`partial` 字段是当前累积的不完整 `AssistantMessage`，方便消费者无需自行维护状态。最后以 `done` 或 `error` 结束。

这种设计让 UI 层可以：
- 收到 `text_start` 时创建一个新的文本区域
- 收到 `text_delta` 时追加文字（实现打字机效果）
- 收到 `toolcall_end` 时显示工具调用卡片
- 收到 `done` 时完成渲染

---

## TS -> Python 映射表

| TypeScript 概念 | Python 对应 | 说明 |
|---|---|---|
| `interface Foo { type: "x"; ... }` | `@dataclass` + `type: Literal["x"]` | 判别联合的每个分支用 `Literal` 标注 |
| `type Union = A \| B \| C` | `Union[A, B, C]` | Python 的 `typing.Union` |
| `Record<string, any>` | `dict[str, Any]` | Python 内置 dict |
| `number` | `int` 或 `float` | 根据语义选择；token 数用 `int`，费用用 `float` |
| `string` | `str` | 直接对应 |
| `boolean` | `bool` | 直接对应 |
| `string \| (TextContent \| ImageContent)[]` | `Union[str, list[...]]` | Python 用 `Union` 表达 |
| `T[]` | `list[T]` | Python 内置 list |
| `field?: T` | `field: Optional[T] = None` | 可选字段用 `Optional` + 默认值 |
| `TSchema` (TypeBox JSON Schema) | `dict` | 简化为 JSON Schema 字典 |
| `type Literal = "a" \| "b" \| "c"` | `Literal["a", "b", "c"]` | `typing.Literal` |
| `interface Model<TApi>` | `@dataclass` (去掉泛型) | Python dataclass 不需要泛型，`api` 字段用 `str` |

---

## Python 骨架代码

将以下代码保存为 `pi_ai/types.py`：

```python
"""
pi_ai/types.py - 核心类型系统

对应 TS 源文件: packages/ai/src/types.ts
"""

from __future__ import annotations

from dataclasses import dataclass, field
from typing import Any, Literal, Optional, Union


# ============================================================
# API 和 Provider 类型
# ============================================================

# 已知的 API wire format 标识符
Api = str  # 运行时为字符串，如 "openai-completions", "anthropic-messages"

# 已知的供应商标识符
Provider = str  # 运行时为字符串，如 "openai", "anthropic", "google"

# 思维链等级
ThinkingLevel = Literal["minimal", "low", "medium", "high", "xhigh"]

# 停止原因
StopReason = Literal["stop", "length", "toolUse", "error", "aborted"]

# 缓存策略
CacheRetention = Literal["none", "short", "long"]


# ============================================================
# 内容块类型 (Content Types)
# ============================================================

@dataclass
class TextContent:
    """文本内容块"""
    type: Literal["text"] = "text"
    text: str = ""
    text_signature: Optional[str] = None


@dataclass
class ThinkingContent:
    """思维链内容块"""
    # TODO: 补充字段定义
    # 提示: 需要 type, thinking, thinking_signature, redacted 四个字段
    type: Literal["thinking"] = "thinking"


@dataclass
class ImageContent:
    """图片内容块"""
    # TODO: 补充字段定义
    # 提示: 需要 type, data (base64字符串), mime_type 三个字段
    type: Literal["image"] = "image"


@dataclass
class ToolCall:
    """工具调用块"""
    type: Literal["toolCall"] = "toolCall"
    id: str = ""
    name: str = ""
    arguments: dict[str, Any] = field(default_factory=dict)
    thought_signature: Optional[str] = None


# 助手消息的内容类型联合
AssistantContent = Union[TextContent, ThinkingContent, ToolCall]

# 用户消息的内容类型联合
UserContent = Union[TextContent, ImageContent]

# 工具结果的内容类型联合
ToolResultContent = Union[TextContent, ImageContent]


# ============================================================
# Cost 和 Usage
# ============================================================

@dataclass
class Cost:
    """费用明细（单位: 美元）"""
    input: float = 0.0
    output: float = 0.0
    cache_read: float = 0.0
    cache_write: float = 0.0
    total: float = 0.0


@dataclass
class Usage:
    """Token 用量和费用统计"""
    # TODO: 补充 token 计数字段
    # 提示: 需要 input, output, cache_read, cache_write, total_tokens 五个整数字段
    cost: Cost = field(default_factory=Cost)


# ============================================================
# 消息类型 (Message Types)
# ============================================================

@dataclass
class UserMessage:
    """用户消息"""
    role: Literal["user"] = "user"
    content: Union[str, list[UserContent]] = ""
    timestamp: int = 0  # Unix 毫秒时间戳


@dataclass
class AssistantMessage:
    """助手消息 - LLM 的回复"""
    role: Literal["assistant"] = "assistant"
    content: list[AssistantContent] = field(default_factory=list)
    api: str = ""
    provider: str = ""
    model: str = ""
    usage: Usage = field(default_factory=Usage)
    stop_reason: StopReason = "stop"
    error_message: Optional[str] = None
    timestamp: int = 0


@dataclass
class ToolResultMessage:
    """工具执行结果消息"""
    # TODO: 补充字段定义
    # 提示: 需要 role, tool_call_id, tool_name, content, details, is_error, timestamp
    # role 固定为 "toolResult"
    role: Literal["toolResult"] = "toolResult"


# 消息联合类型
Message = Union[UserMessage, AssistantMessage, ToolResultMessage]


# ============================================================
# Tool 和 Context
# ============================================================

@dataclass
class Tool:
    """工具定义"""
    name: str = ""
    description: str = ""
    parameters: dict = field(default_factory=dict)  # JSON Schema


@dataclass
class Context:
    """发送给 LLM 的完整上下文"""
    # TODO: 补充字段定义
    # 提示: 需要 system_prompt (可选), messages (消息列表), tools (可选工具列表)
    messages: list[Message] = field(default_factory=list)


# ============================================================
# StreamOptions
# ============================================================

@dataclass
class StreamOptions:
    """流式请求的公共选项"""
    temperature: Optional[float] = None
    max_tokens: Optional[int] = None
    api_key: Optional[str] = None
    cache_retention: CacheRetention = "short"
    session_id: Optional[str] = None
    headers: Optional[dict[str, str]] = None
    max_retry_delay_ms: int = 60000
    metadata: Optional[dict[str, Any]] = None


# ============================================================
# Model Cost 和 Model
# ============================================================

@dataclass
class ModelCost:
    """模型定价（单位: 美元/百万 token）"""
    input: float = 0.0
    output: float = 0.0
    cache_read: float = 0.0
    cache_write: float = 0.0


@dataclass
class Model:
    """模型描述"""
    id: str = ""
    name: str = ""
    api: str = ""
    provider: str = ""
    base_url: str = ""
    reasoning: bool = False
    input: list[str] = field(default_factory=lambda: ["text"])
    cost: ModelCost = field(default_factory=ModelCost)
    context_window: int = 0
    max_tokens: int = 0
    headers: Optional[dict[str, str]] = None


# ============================================================
# AssistantMessageEvent - 流式事件类型
# ============================================================

# TODO: 实现所有事件类型
# 提示: 每种事件都是一个 dataclass，用 Literal 标注 type 字段
# 需要实现以下 12 种事件:
#   StartEvent, TextStartEvent, TextDeltaEvent, TextEndEvent,
#   ThinkingStartEvent, ThinkingDeltaEvent, ThinkingEndEvent,
#   ToolCallStartEvent, ToolCallDeltaEvent, ToolCallEndEvent,
#   DoneEvent, ErrorEvent

@dataclass
class StartEvent:
    """流开始事件"""
    type: Literal["start"] = "start"
    partial: AssistantMessage = field(default_factory=AssistantMessage)


@dataclass
class TextDeltaEvent:
    """文本增量事件"""
    type: Literal["text_delta"] = "text_delta"
    content_index: int = 0
    delta: str = ""
    partial: AssistantMessage = field(default_factory=AssistantMessage)


@dataclass
class DoneEvent:
    """流完成事件"""
    type: Literal["done"] = "done"
    reason: Literal["stop", "length", "toolUse"] = "stop"
    message: AssistantMessage = field(default_factory=AssistantMessage)


@dataclass
class ErrorEvent:
    """流错误事件"""
    # TODO: 补充字段定义
    # 提示: 需要 type (固定 "error"), reason, error (AssistantMessage)
    type: Literal["error"] = "error"


# TODO: 实现剩余 8 种事件类型:
#   TextStartEvent, TextEndEvent,
#   ThinkingStartEvent, ThinkingDeltaEvent, ThinkingEndEvent,
#   ToolCallStartEvent, ToolCallDeltaEvent, ToolCallEndEvent


# 事件联合类型 -- 实现完所有事件后取消注释
# AssistantMessageEvent = Union[
#     StartEvent, TextStartEvent, TextDeltaEvent, TextEndEvent,
#     ThinkingStartEvent, ThinkingDeltaEvent, ThinkingEndEvent,
#     ToolCallStartEvent, ToolCallDeltaEvent, ToolCallEndEvent,
#     DoneEvent, ErrorEvent,
# ]
```

---

## 练习题

### 练习 1: 补全内容块类型

补全 `ThinkingContent` 和 `ImageContent` 的字段定义。参考 TS 源码中的字段名和类型，注意将 camelCase 转换为 snake_case。

### 练习 2: 补全 Usage 和 ToolResultMessage

1. 为 `Usage` 添加五个 token 计数字段：`input`、`output`、`cache_read`、`cache_write`、`total_tokens`，类型均为 `int`，默认值为 `0`。
2. 为 `ToolResultMessage` 添加完整字段：`tool_call_id`、`tool_name`、`content`、`details`、`is_error`、`timestamp`。

### 练习 3: 实现全部 AssistantMessageEvent 事件类型

参照已给出的 `StartEvent`、`TextDeltaEvent`、`DoneEvent`、`ErrorEvent`，实现剩余 8 种事件类型。注意每种内容块（text、thinking、toolcall）都有 start/delta/end 三阶段。`ToolCallEndEvent` 比较特殊 -- 它的结束数据是 `tool_call: ToolCall` 而不是 `content: str`。

### 练习 4: 思考题

1. 为什么 `Usage` 需要单独的嵌套 `Cost` 类，而不是将费用字段直接打平到 `Usage` 中？
2. `AssistantMessage` 为什么要携带 `api` 和 `provider` 字段？如果只有一个供应商，这些字段是否多余？
3. `UserMessage.content` 允许 `str | list[...]` 两种类型，这在 Python 中会带来什么使用上的不便？你会如何设计一个 helper 函数来统一处理？

---

## 验证方法

完成所有 TODO 后，创建 `test_types.py` 并运行以下断言：

```python
"""test_types.py - 验证类型系统"""
from pi_ai.types import (
    TextContent, ThinkingContent, ImageContent, ToolCall,
    UserMessage, AssistantMessage, ToolResultMessage,
    Usage, Cost, Model, ModelCost, Tool, Context, StreamOptions,
    StartEvent, TextDeltaEvent, DoneEvent, ErrorEvent,
)


def test_text_content():
    tc = TextContent(text="Hello, world!")
    assert tc.type == "text"
    assert tc.text == "Hello, world!"
    assert tc.text_signature is None


def test_thinking_content():
    tk = ThinkingContent(thinking="Let me think...")
    assert tk.type == "thinking"
    assert tk.thinking == "Let me think..."
    assert tk.redacted is None  # 如果你正确实现了 redacted 字段


def test_image_content():
    img = ImageContent(data="aGVsbG8=", mime_type="image/png")
    assert img.type == "image"
    assert img.data == "aGVsbG8="


def test_usage():
    u = Usage(input=100, output=50, cache_read=10, cache_write=5, total_tokens=165)
    assert u.input == 100
    assert u.cost.total == 0.0  # cost 需要单独计算


def test_assistant_message():
    msg = AssistantMessage(
        content=[TextContent(text="Hi"), ToolCall(id="1", name="read_file", arguments={"path": "/tmp"})],
        api="anthropic-messages",
        provider="anthropic",
        model="claude-sonnet-4-20250514",
    )
    assert msg.role == "assistant"
    assert len(msg.content) == 2
    assert msg.content[0].type == "text"
    assert msg.content[1].type == "toolCall"


def test_tool_result_message():
    tr = ToolResultMessage(
        tool_call_id="1",
        tool_name="read_file",
        content=[TextContent(text="file contents here")],
        is_error=False,
    )
    assert tr.role == "toolResult"
    assert tr.tool_call_id == "1"


def test_context():
    ctx = Context(
        system_prompt="You are helpful.",
        messages=[UserMessage(content="Hello")],
        tools=[Tool(name="test", description="A test tool", parameters={"type": "object"})],
    )
    assert ctx.system_prompt == "You are helpful."
    assert len(ctx.messages) == 1


def test_model():
    m = Model(
        id="claude-sonnet-4-20250514",
        name="Claude Sonnet 4",
        api="anthropic-messages",
        provider="anthropic",
        base_url="https://api.anthropic.com",
        reasoning=True,
        input=["text", "image"],
        cost=ModelCost(input=3.0, output=15.0, cache_read=0.3, cache_write=3.75),
        context_window=200000,
        max_tokens=8192,
    )
    assert m.reasoning is True
    assert m.cost.input == 3.0


def test_events():
    start = StartEvent(partial=AssistantMessage())
    assert start.type == "start"

    delta = TextDeltaEvent(content_index=0, delta="He", partial=AssistantMessage())
    assert delta.delta == "He"

    done = DoneEvent(reason="stop", message=AssistantMessage())
    assert done.type == "done"


if __name__ == "__main__":
    test_text_content()
    test_thinking_content()
    test_image_content()
    test_usage()
    test_assistant_message()
    test_tool_result_message()
    test_context()
    test_model()
    test_events()
    print("All tests passed!")
```

运行方式：
```bash
cd pi-python
python -m pytest test_types.py -v
# 或者直接运行
python test_types.py
```

---

## 产出文件

完成后你应该得到一个完整的 `pi_ai/types.py`，包含：
- 6 个内容/调用类型：`TextContent`, `ThinkingContent`, `ImageContent`, `ToolCall`, `Cost`, `ModelCost`
- 3 个消息类型：`UserMessage`, `AssistantMessage`, `ToolResultMessage`
- 3 个上下文类型：`Tool`, `Context`, `StreamOptions`
- 2 个描述类型：`Usage`, `Model`
- 12 个事件类型组成的 `AssistantMessageEvent` 联合类型
