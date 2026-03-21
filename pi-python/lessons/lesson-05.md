# Lesson 05: Anthropic 供应商实现

## 课程概述

上一课建立了供应商注册表的骨架。本课将实现**第一个真实供应商** -- Anthropic。这是整个 AI 层从抽象到实际调用的关键一步。

你将深入学习：
- Anthropic 的 SSE（Server-Sent Events）流式协议
- 从 Anthropic 原始事件到统一 `AssistantMessageEvent` 的映射
- `convertMessages()` -- 将统一消息格式转为 Anthropic API 格式
- `convertTools()` -- 工具定义格式转换
- `mapStopReason()` -- 停止原因的供应商特定映射

**前置知识**：Lesson 01（统一类型）、Lesson 02（EventStream）、Lesson 04（注册表模式）。

---

## TS 源码导读

源文件：`packages/ai/src/providers/anthropic.ts`（约 880 行）

### 1. streamAnthropic -- 核心流式函数

函数签名和整体结构：

```typescript
export const streamAnthropic: StreamFunction<"anthropic-messages", AnthropicOptions> = (
    model: Model<"anthropic-messages">,
    context: Context,
    options?: AnthropicOptions,
): AssistantMessageEventStream => {
    const stream = new AssistantMessageEventStream();

    (async () => {
        // 1. 创建空的 AssistantMessage 作为输出容器
        const output: AssistantMessage = {
            role: "assistant",
            content: [],
            api: model.api as Api,
            provider: model.provider,
            model: model.id,
            usage: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0, totalTokens: 0,
                     cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0, total: 0 } },
            stopReason: "stop",
            timestamp: Date.now(),
        };

        try {
            // 2. 创建 Anthropic SDK 客户端
            // 3. 构建请求参数
            // 4. 发起流式请求
            // 5. 遍历 SSE 事件
            // 6. 推送 done 事件
        } catch (error) {
            // 7. 错误处理
        }
    })();

    return stream;  // 立即返回，异步任务在后台运行
};
```

这个结构与 Lesson 02 的 `EventStream` 模式一致：创建流对象 -> 启动异步任务 -> 立即返回流 -> 异步任务逐步推送事件。

### 2. SSE 事件处理循环 (核心，第 249-401 行)

这是整个文件最重要的部分。Anthropic 的流式 API 发送以下事件类型：

```typescript
for await (const event of anthropicStream) {
    if (event.type === "message_start") {
        // 初始 token 用量
        output.usage.input = event.message.usage.input_tokens || 0;
        output.usage.output = event.message.usage.output_tokens || 0;
        output.usage.cacheRead = event.message.usage.cache_read_input_tokens || 0;
        output.usage.cacheWrite = event.message.usage.cache_creation_input_tokens || 0;
        output.usage.totalTokens = output.usage.input + output.usage.output
            + output.usage.cacheRead + output.usage.cacheWrite;
        calculateCost(model, output.usage);

    } else if (event.type === "content_block_start") {
        // 新内容块开始：text / thinking / tool_use
        if (event.content_block.type === "text") {
            // 创建空文本块，推送 text_start
        } else if (event.content_block.type === "thinking") {
            // 创建空思考块，推送 thinking_start
        } else if (event.content_block.type === "tool_use") {
            // 创建工具调用块，推送 toolcall_start
        }

    } else if (event.type === "content_block_delta") {
        // 增量内容
        if (event.delta.type === "text_delta") {
            // 追加文本，推送 text_delta
        } else if (event.delta.type === "thinking_delta") {
            // 追加思考内容，推送 thinking_delta
        } else if (event.delta.type === "input_json_delta") {
            // 追加 tool call JSON 片段，解析并推送 toolcall_delta
        }

    } else if (event.type === "content_block_stop") {
        // 块完成，推送对应的 _end 事件

    } else if (event.type === "message_delta") {
        // 最终 stop_reason 和 usage 更新
        output.stopReason = mapStopReason(event.delta.stop_reason);
        // 更新最终 usage
    }
}
```

#### SSE 事件 -> 统一事件映射表

| Anthropic SSE 事件 | 时机 | 统一事件 |
|---|---|---|
| `message_start` | 首个事件 | `start` |
| `content_block_start` (type=text) | 文本块开始 | `text_start` |
| `content_block_start` (type=thinking) | 思考块开始 | `thinking_start` |
| `content_block_start` (type=tool_use) | 工具调用开始 | `toolcall_start` |
| `content_block_delta` (type=text_delta) | 文本增量 | `text_delta` |
| `content_block_delta` (type=thinking_delta) | 思考增量 | `thinking_delta` |
| `content_block_delta` (type=input_json_delta) | 工具参数 JSON 增量 | `toolcall_delta` |
| `content_block_stop` | 块结束 | `text_end` / `thinking_end` / `toolcall_end` |
| `message_delta` | 结束原因 + 最终用量 | (更新 output) |
| (循环结束后) | 全部完成 | `done` |

#### 块索引追踪

Anthropic 使用 `event.index` 来标识哪个 content block 正在被更新。TS 实现在每个块上附加了 `index` 属性，通过 `blocks.findIndex(b => b.index === event.index)` 查找对应的块。块完成时删除临时的 `index` 属性。

### 3. convertMessages -- 消息格式转换

```typescript
function convertMessages(
    messages: Message[],
    model: Model<"anthropic-messages">,
    isOAuthToken: boolean,
    cacheControl?: { type: "ephemeral"; ttl?: "1h" },
): MessageParam[] {
    // 先通过 transformMessages 做跨供应商兼容
    const transformedMessages = transformMessages(messages, model, normalizeToolCallId);

    for (let i = 0; i < transformedMessages.length; i++) {
        const msg = transformedMessages[i];

        if (msg.role === "user") {
            // 文本 -> { role: "user", content: string }
            // 图文混合 -> { role: "user", content: [text/image blocks] }
        } else if (msg.role === "assistant") {
            // 文本 -> { type: "text", text: ... }
            // 思考 -> { type: "thinking", thinking: ..., signature: ... }
            // 工具调用 -> { type: "tool_use", id: ..., name: ..., input: ... }
        } else if (msg.role === "toolResult") {
            // -> { role: "user", content: [{ type: "tool_result", ... }] }
            // 合并连续的 toolResult 到同一个 user message
        }
    }
}
```

关键细节：
- `toolResult` 消息在 Anthropic API 中被放在 `role: "user"` 下作为 `tool_result` 内容块
- 连续的多个 `toolResult` 合并到一个 `user` message 中（Anthropic API 要求不能有连续的同 role 消息）
- 空文本块被跳过，避免 API 报错
- thinking 块需要 signature（签名），缺失签名的转为普通文本

### 4. convertTools -- 工具定义转换

```typescript
function convertTools(tools: Tool[], isOAuthToken: boolean): Anthropic.Messages.Tool[] {
    return tools.map((tool) => ({
        name: isOAuthToken ? toClaudeCodeName(tool.name) : tool.name,
        description: tool.description,
        input_schema: {
            type: "object",
            properties: jsonSchema.properties || {},
            required: jsonSchema.required || [],
        },
    }));
}
```

将统一的 `Tool` 定义转换为 Anthropic API 的工具格式。JSON Schema 的 `parameters` 字段直接映射为 `input_schema`。

### 5. mapStopReason -- 停止原因映射

```typescript
function mapStopReason(reason: string): StopReason {
    switch (reason) {
        case "end_turn":    return "stop";
        case "max_tokens":  return "length";
        case "tool_use":    return "toolUse";
        case "refusal":     return "error";
        case "pause_turn":  return "stop";
        default:            throw new Error(`Unhandled stop reason: ${reason}`);
    }
}
```

每个供应商有自己的停止原因命名。统一类型系统将它们标准化为 `"stop" | "length" | "toolUse" | "error" | "aborted"`。

---

## Python 骨架代码

### `pi_ai/providers/anthropic.py`

```python
"""
Anthropic 供应商实现。

使用 anthropic Python SDK 实现流式调用，将 Anthropic SSE 事件
转换为统一的 AssistantMessageEvent 序列。

对应 TS 源码: packages/ai/src/providers/anthropic.ts
"""

from __future__ import annotations

import asyncio
import json
import time
from typing import Any

import anthropic

from pi_ai.types import (
    Api,
    AssistantMessage,
    AssistantMessageEvent,
    Context,
    Message,
    Model,
    SimpleStreamOptions,
    StopReason,
    StreamOptions,
    TextContent,
    ThinkingContent,
    Tool,
    ToolCall,
    ToolResultMessage,
    Usage,
    UsageCost,
)
from pi_ai.event_stream import AssistantMessageEventStream
from pi_ai.models import calculate_cost


# ---------------------------------------------------------------------------
# 停止原因映射
# ---------------------------------------------------------------------------

def map_stop_reason(reason: str) -> StopReason:
    """将 Anthropic 的 stop_reason 映射为统一 StopReason。

    对应 TS 的 mapStopReason()。
    """
    mapping: dict[str, StopReason] = {
        "end_turn": "stop",
        "max_tokens": "length",
        "tool_use": "toolUse",
        "refusal": "error",
        "pause_turn": "stop",
        "stop_sequence": "stop",
    }
    result = mapping.get(reason)
    if result is None:
        raise ValueError(f"Unhandled stop reason: {reason}")
    return result


# ---------------------------------------------------------------------------
# 消息转换
# ---------------------------------------------------------------------------

def convert_messages(
    messages: list[Message],
    model: Model,
) -> list[dict[str, Any]]:
    """将统一消息列表转换为 Anthropic API 的 MessageParam 格式。

    对应 TS 的 convertMessages()。

    转换规则：
    - UserMessage -> { role: "user", content: str | list[blocks] }
    - AssistantMessage -> { role: "assistant", content: list[text/thinking/tool_use blocks] }
    - ToolResultMessage -> { role: "user", content: list[tool_result blocks] }
      连续 toolResult 合并到同一个 user message

    TODO: 学生补充 assistant 和 toolResult 分支（约 40% 代码量）
    """
    params: list[dict[str, Any]] = []

    i = 0
    while i < len(messages):
        msg = messages[i]

        if msg.role == "user":
            # UserMessage: 直接转为 user 角色
            if isinstance(msg.content, str):
                if msg.content.strip():
                    params.append({"role": "user", "content": msg.content})
            else:
                # 图文混合内容
                blocks = []
                for item in msg.content:
                    if item.type == "text":
                        blocks.append({"type": "text", "text": item.text})
                    elif item.type == "image":
                        blocks.append({
                            "type": "image",
                            "source": {
                                "type": "base64",
                                "media_type": item.mime_type,
                                "data": item.data,
                            },
                        })
                if blocks:
                    params.append({"role": "user", "content": blocks})

        elif msg.role == "assistant":
            # TODO: 学生实现
            # AssistantMessage 包含 content 列表，每个元素可能是：
            # - TextContent -> {"type": "text", "text": ...}
            # - ThinkingContent -> {"type": "thinking", "thinking": ..., "signature": ...}
            # - ToolCall -> {"type": "tool_use", "id": ..., "name": ..., "input": ...}
            #
            # 注意：
            # - 跳过空文本块 (text.strip() == "")
            # - 跳过空思考块
            # - 没有 signature 的思考块转为普通文本
            # - 最终 blocks 为空时跳过整个消息
            raise NotImplementedError("请实现 assistant 消息转换")

        elif msg.role == "toolResult":
            # TODO: 学生实现
            # 1. 收集当前 toolResult 的 tool_result 块：
            #    {"type": "tool_result", "tool_use_id": msg.tool_call_id,
            #     "content": <text>, "is_error": msg.is_error}
            # 2. 向前看（look ahead），合并连续的 toolResult 消息
            # 3. 推入一个 { role: "user", content: [tool_result blocks] }
            # 4. 更新 i 跳过已处理的消息
            raise NotImplementedError("请实现 toolResult 消��转换")

        i += 1

    return params


def convert_tools(tools: list[Tool]) -> list[dict[str, Any]]:
    """将统一 Tool 定义转换为 Anthropic API 格式。

    TODO: 学生实现
    每个 Tool 转换为:
    {
        "name": tool.name,
        "description": tool.description,
        "input_schema": {
            "type": "object",
            "properties": tool.parameters.get("properties", {}),
            "required": tool.parameters.get("required", []),
        }
    }
    """
    # TODO: 实现工具转换
    raise NotImplementedError("请实现 convert_tools")


# ---------------------------------------------------------------------------
# 流式调用
# ---------------------------------------------------------------------------

def stream_anthropic(
    model: Model,
    context: Context,
    options: StreamOptions | None = None,
) -> AssistantMessageEventStream:
    """Anthropic 流式调用的主函数。

    对应 TS 的 streamAnthropic()。

    整体流程：
    1. 创建 AssistantMessageEventStream
    2. 在异步任务中：
       a. 初始化空 AssistantMessage 作为 output 容器
       b. 创建 Anthropic 客户端
       c. 构建请求参数
       d. 发起流式请求
       e. 遍历 SSE 事件，更新 output 并推送统一事件
       f. 推送 done 或 error 事件
    3. 立即返回流对象
    """
    event_stream = AssistantMessageEventStream()

    async def _run() -> None:
        # 初始化输出容器
        output = AssistantMessage(
            role="assistant",
            content=[],
            api=model.api,
            provider=model.provider,
            model=model.id,
            usage=Usage(
                input=0, output=0, cache_read=0, cache_write=0, total_tokens=0,
                cost=UsageCost(input=0, output=0, cache_read=0, cache_write=0, total=0),
            ),
            stop_reason="stop",
            timestamp=int(time.time() * 1000),
        )

        try:
            # 获取 API key
            api_key = (options and options.api_key) or ""
            if not api_key:
                import os
                api_key = os.environ.get("ANTHROPIC_API_KEY", "")

            # 创建客户端
            client = anthropic.Anthropic(api_key=api_key)

            # 构建参数
            msgs = convert_messages(context.messages, model)
            params: dict[str, Any] = {
                "model": model.id,
                "messages": msgs,
                "max_tokens": (options and options.max_tokens) or (model.max_tokens // 3),
                "stream": True,
            }

            if context.system_prompt:
                params["system"] = context.system_prompt

            if context.tools:
                params["tools"] = convert_tools(context.tools)

            # 发起流式请求
            event_stream.push({"type": "start", "partial": output})

            # 用于追踪 content block 索引的辅助结构
            # key: anthropic event.index, value: 我们 output.content 中的 index
            block_index_map: dict[int, int] = {}

            with client.messages.stream(**params) as anthropic_stream:
                for event in anthropic_stream:
                    if event.type == "message_start":
                        # 初始 token 用量
                        usage = event.message.usage
                        output.usage.input = getattr(usage, "input_tokens", 0) or 0
                        output.usage.output = getattr(usage, "output_tokens", 0) or 0
                        output.usage.cache_read = getattr(usage, "cache_read_input_tokens", 0) or 0
                        output.usage.cache_write = getattr(usage, "cache_creation_input_tokens", 0) or 0
                        output.usage.total_tokens = (
                            output.usage.input + output.usage.output
                            + output.usage.cache_read + output.usage.cache_write
                        )
                        calculate_cost(model, output.usage)

                    elif event.type == "content_block_start":
                        cb = event.content_block
                        if cb.type == "text":
                            block = TextContent(type="text", text="")
                            output.content.append(block)
                            idx = len(output.content) - 1
                            block_index_map[event.index] = idx
                            event_stream.push({
                                "type": "text_start",
                                "content_index": idx,
                                "partial": output,
                            })
                        elif cb.type == "thinking":
                            block = ThinkingContent(
                                type="thinking", thinking="", thinking_signature="",
                            )
                            output.content.append(block)
                            idx = len(output.content) - 1
                            block_index_map[event.index] = idx
                            event_stream.push({
                                "type": "thinking_start",
                                "content_index": idx,
                                "partial": output,
                            })
                        elif cb.type == "tool_use":
                            block = ToolCall(
                                type="toolCall",
                                id=cb.id,
                                name=cb.name,
                                arguments=getattr(cb, "input", {}) or {},
                            )
                            output.content.append(block)
                            idx = len(output.content) - 1
                            block_index_map[event.index] = idx
                            # 用于增量 JSON 拼接
                            block._partial_json = ""
                            event_stream.push({
                                "type": "toolcall_start",
                                "content_index": idx,
                                "partial": output,
                            })

                    elif event.type == "content_block_delta":
                        # TODO: 学生实现 content_block_delta 的处理
                        #
                        # 根据 event.delta.type 分三种情况：
                        #
                        # 1. "text_delta":
                        #    - 通过 block_index_map[event.index] 找到对应块
                        #    - 追加 event.delta.text 到 block.text
                        #    - 推送 text_delta 事件
                        #
                        # 2. "thinking_delta":
                        #    - 追加 event.delta.thinking 到 block.thinking
                        #    - 推送 thinking_delta 事件
                        #
                        # 3. "input_json_delta":
                        #    - 追加 event.delta.partial_json 到 block._partial_json
                        #    - 尝试解析 JSON: json.loads(block._partial_json)
                        #      （解析失败忽略，保留旧 arguments）
                        #    - 推送 toolcall_delta 事件
                        #
                        raise NotImplementedError("请实现 content_block_delta 处理")

                    elif event.type == "content_block_stop":
                        idx = block_index_map.get(event.index)
                        if idx is not None:
                            block = output.content[idx]
                            if block.type == "text":
                                event_stream.push({
                                    "type": "text_end",
                                    "content_index": idx,
                                    "content": block.text,
                                    "partial": output,
                                })
                            elif block.type == "thinking":
                                event_stream.push({
                                    "type": "thinking_end",
                                    "content_index": idx,
                                    "content": block.thinking,
                                    "partial": output,
                                })
                            elif block.type == "toolCall":
                                # 最终解析 JSON
                                try:
                                    block.arguments = json.loads(block._partial_json)
                                except (json.JSONDecodeError, AttributeError):
                                    pass
                                event_stream.push({
                                    "type": "toolcall_end",
                                    "content_index": idx,
                                    "tool_call": block,
                                    "partial": output,
                                })

                    elif event.type == "message_delta":
                        if hasattr(event.delta, "stop_reason") and event.delta.stop_reason:
                            output.stop_reason = map_stop_reason(event.delta.stop_reason)
                        # 更新最终 usage
                        usage = event.usage
                        if getattr(usage, "input_tokens", None) is not None:
                            output.usage.input = usage.input_tokens
                        if getattr(usage, "output_tokens", None) is not None:
                            output.usage.output = usage.output_tokens
                        output.usage.total_tokens = (
                            output.usage.input + output.usage.output
                            + output.usage.cache_read + output.usage.cache_write
                        )
                        calculate_cost(model, output.usage)

            # 流正常结束
            event_stream.push({"type": "done", "reason": output.stop_reason, "message": output})
            event_stream.end()

        except Exception as e:
            output.stop_reason = "error"
            output.error_message = str(e)
            event_stream.push({"type": "error", "reason": output.stop_reason, "error": output})
            event_stream.end()

    # 启动异步任务
    asyncio.get_event_loop().create_task(_run())

    return event_stream


def stream_simple_anthropic(
    model: Model,
    context: Context,
    options: SimpleStreamOptions | None = None,
) -> AssistantMessageEventStream:
    """简化选项的 Anthropic 流式调用。

    将 SimpleStreamOptions 转换为完整的 StreamOptions 后委托给 stream_anthropic。
    """
    stream_options = StreamOptions(
        api_key=options.api_key if options else None,
        max_tokens=options.max_tokens if options else None,
    )
    return stream_anthropic(model, context, stream_options)
```

---

## 练习题

### 练习 1: 实现 `content_block_delta` 的处理

在 `stream_anthropic()` 的事件循环中，补全 `content_block_delta` 分支。需要处理三种 delta 类型：
- `text_delta`: 追加文本
- `thinking_delta`: 追加思考内容
- `input_json_delta`: 追加工具参数 JSON 片段

**提示**：使用 `block_index_map[event.index]` 找到对应块，然后根据块类型更新内容。

### 练习 2: 实现 `convert_tools`

将统一的 `Tool` 定义列表转换为 Anthropic API 格式。核心映射：

```
Tool.name        -> name
Tool.description -> description
Tool.parameters  -> input_schema (提取 properties 和 required)
```

### 练习 3: 实现 assistant 和 toolResult 消息转换

在 `convert_messages()` 中完成 `assistant` 和 `toolResult` 分支。

assistant 分支需要处理三种内容块：
- `TextContent` -> `{"type": "text", "text": "..."}`
- `ThinkingContent` -> `{"type": "thinking", "thinking": "...", "signature": "..."}`（需要检查 signature 是否存在）
- `ToolCall` -> `{"type": "tool_use", "id": "...", "name": "...", "input": {...}}`

toolResult 分支的关键是**合并连续的 toolResult 消息**：

```python
# 收集连续 toolResult
tool_results = []
j = i
while j < len(messages) and messages[j].role == "toolResult":
    tr = messages[j]
    tool_results.append({
        "type": "tool_result",
        "tool_use_id": tr.tool_call_id,
        "content": ...,  # 提取文本内容
        "is_error": tr.is_error,
    })
    j += 1
i = j - 1  # 跳过已处理的消息
params.append({"role": "user", "content": tool_results})
```

### 练习 4: 运行验证

设置 `ANTHROPIC_API_KEY` 环境变量，使用骨架代码进行真实 API 调用：

```python
import asyncio
import os
from pi_ai.api_registry import register_api_provider, stream
from pi_ai.providers.anthropic import stream_anthropic, stream_simple_anthropic
from pi_ai.types import Context, Model

# 注册 Anthropic 供应商
class AnthropicProvider:
    api = "anthropic-messages"
    stream = staticmethod(stream_anthropic)
    stream_simple = staticmethod(stream_simple_anthropic)

register_api_provider(AnthropicProvider())

# 创建模型和上下文
model = Model(
    api="anthropic-messages",
    id="claude-sonnet-4-20250514",
    provider="anthropic",
    max_tokens=8192,
    # ... 其他字段
)
context = Context(
    messages=[{"role": "user", "content": "Say hello in one sentence."}],
    system_prompt=None,
    tools=None,
)

async def main():
    s = stream(model, context)
    async for event in s:
        if event["type"] == "text_delta":
            print(event["delta"], end="", flush=True)
        elif event["type"] == "done":
            print()
            print(f"Stop reason: {event['reason']}")
            msg = event["message"]
            print(f"Usage: input={msg.usage.input}, output={msg.usage.output}")

asyncio.run(main())
```

---

## 产出文件

完成练习后，你应该有一个可工作的 `pi_ai/providers/anthropic.py`，它：
- 实现了 `stream_anthropic()` 函数，完整处理所有 SSE 事件类型
- 实现了 `convert_messages()` 函数，支持 user/assistant/toolResult 三种消息类型
- 实现了 `convert_tools()` 函数
- 实现了 `map_stop_reason()` 函数
- 能通过真实 Anthropic API 调用进行流式对话
