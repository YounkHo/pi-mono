# Lesson 06: OpenAI Completions 供应商实现

## 课程概述

本课实现**第二个供应商** -- OpenAI Chat Completions API。这是验证统一类型系统价值的关键一步：如果两个完全不同的供应商 API 能被同一套类型系统和注册表架构统一，那这个抽象就是成功的。

你将深入学习：
- OpenAI 和 Anthropic SSE 格式的差异
- 增量 tool call JSON 解析（OpenAI 的 tool call 参数以多个 delta 到达）
- `transform-messages.ts` 的跨供应商消息兼容逻辑
- 为什么同一个 `stream()` 调用可以无缝切换供应商

**前置知识**：Lesson 05（Anthropic 供应商的完整流程）。

---

## TS 源码导读

涉及两个源文件：
- `packages/ai/src/providers/openai-completions.ts` -- OpenAI Completions 供应商
- `packages/ai/src/providers/transform-messages.ts` -- 跨供应商消息转换

### 1. Anthropic vs OpenAI SSE 格式差异

两个供应商的流式协议有本质区别：

| 维度 | Anthropic | OpenAI |
|---|---|---|
| **事件粒度** | 明确的 block_start / block_delta / block_stop 事件 | 只有 `choices[0].delta` 增量 |
| **块追踪** | 每个事件有 `event.index` 标识 | 没有显式块边界，靠内容类型变化推断 |
| **工具调用** | `content_block_start(tool_use)` 携带完整 id/name | `delta.tool_calls[i]` 分多次到达 id、name、arguments |
| **JSON 参数** | `input_json_delta` 事件类型 | `tool_calls[i].function.arguments` 字符串增量 |
| **用量** | `message_start` 和 `message_delta` 分开报告 | `chunk.usage`（需要 `stream_options.include_usage`） |
| **停止原因** | `message_delta.delta.stop_reason` | `choices[0].finish_reason` |
| **思考内容** | `thinking` 类型的 content_block | 非标准扩展字段（`reasoning_content`、`reasoning`） |

### 2. streamOpenAICompletions -- 核心流式函数

```typescript
export const streamOpenAICompletions: StreamFunction<"openai-completions", OpenAICompletionsOptions> = (
    model, context, options?,
): AssistantMessageEventStream => {
    const stream = new AssistantMessageEventStream();

    (async () => {
        const output: AssistantMessage = { /* 同 Anthropic 的初始化模式 */ };

        try {
            const client = createClient(model, context, apiKey, options?.headers);
            const params = buildParams(model, context, options);
            const openaiStream = await client.chat.completions.create(params, { signal: options?.signal });

            let currentBlock: TextContent | ThinkingContent | (ToolCall & { partialArgs?: string }) | null = null;
            const finishCurrentBlock = (block) => { /* 推送 _end 事件 */ };

            for await (const chunk of openaiStream) {
                // 处理 usage
                // 处理 finish_reason
                // 处理 delta.content (文本)
                // 处理 delta.reasoning_content (思考)
                // 处理 delta.tool_calls (工具调用)
            }

            finishCurrentBlock(currentBlock);
            stream.push({ type: "done", ... });
            stream.end();
        } catch (error) { ... }
    })();

    return stream;
};
```

关键区别：Anthropic 使用 `event.index` 来追踪块，OpenAI 则使用 `currentBlock` 变量 -- 因为 OpenAI 没有显式的块边界事件，需要自己检测"当前在处理什么类型的内容"。

#### currentBlock 状态机

```
null  ──(收到 text delta)──>  TextContent
null  ──(收到 reasoning)──>  ThinkingContent
null  ──(收到 tool_call)──>  ToolCall

TextContent     ──(收到 tool_call)──>  finish TextContent, 切换到 ToolCall
ThinkingContent ──(收到 text delta)──> finish ThinkingContent, 切换到 TextContent
ToolCall        ──(收到新 tool_call.id)──> finish ToolCall, 创建新 ToolCall
```

每次类型切换前，先通过 `finishCurrentBlock` 推送当前块的 `_end` 事件。

### 3. 增量 Tool Call JSON 解析（重点）

这是 OpenAI 和 Anthropic 最大的差异之一。看具体代码：

```typescript
if (choice?.delta?.tool_calls) {
    for (const toolCall of choice.delta.tool_calls) {
        if (
            !currentBlock ||
            currentBlock.type !== "toolCall" ||
            (toolCall.id && currentBlock.id !== toolCall.id)
        ) {
            // 新的 tool call 开始
            finishCurrentBlock(currentBlock);
            currentBlock = {
                type: "toolCall",
                id: toolCall.id || "",
                name: toolCall.function?.name || "",
                arguments: {},
                partialArgs: "",  // <-- 关键：累积 JSON 字符串
            };
            output.content.push(currentBlock);
            stream.push({ type: "toolcall_start", ... });
        }

        if (currentBlock.type === "toolCall") {
            if (toolCall.id) currentBlock.id = toolCall.id;
            if (toolCall.function?.name) currentBlock.name = toolCall.function.name;
            if (toolCall.function?.arguments) {
                // 追加 JSON 片段
                currentBlock.partialArgs += toolCall.function.arguments;
                // 尝试解析当前累积的 JSON
                currentBlock.arguments = parseStreamingJson(currentBlock.partialArgs);
            }
            stream.push({ type: "toolcall_delta", ... });
        }
    }
}
```

OpenAI 的 tool call 参数作为 JSON 字符串分多个 chunk 到达。例如：

```
chunk 1: { "function": { "arguments": '{"fi' } }
chunk 2: { "function": { "arguments": 'le_pa' } }
chunk 3: { "function": { "arguments": 'th": "' } }
chunk 4: { "function": { "arguments": 'test.py"' } }
chunk 5: { "function": { "arguments": '}' } }
```

`partialArgs` 逐步累积：`'{"fi'` -> `'{"file_pa'` -> `'{"file_path": "'` -> ...

`parseStreamingJson` 尝试在每一步解析 JSON。部分 JSON 会解析失败（比如 `'{"fi'`），但不会报错，只是返回空对象。最终完整的 JSON 会被成功解析。

### 4. finishCurrentBlock -- 块结束处理

```typescript
const finishCurrentBlock = (block?: typeof currentBlock) => {
    if (block) {
        if (block.type === "text") {
            stream.push({ type: "text_end", contentIndex: blockIndex(), content: block.text, partial: output });
        } else if (block.type === "thinking") {
            stream.push({ type: "thinking_end", contentIndex: blockIndex(), content: block.thinking, partial: output });
        } else if (block.type === "toolCall") {
            // 最终解析 JSON
            block.arguments = parseStreamingJson(block.partialArgs);
            delete block.partialArgs;
            stream.push({ type: "toolcall_end", contentIndex: blockIndex(), toolCall: block, partial: output });
        }
    }
};
```

在流结束时也要调用一次 `finishCurrentBlock(currentBlock)` 来关闭最后一个打开的块。

### 5. transform-messages.ts -- 跨供应商消息兼容

当用户在 Anthropic 模型上开始对话，中途切换到 OpenAI 模型时，历史消息中可能包含 Anthropic 特有的内容（如 thinking 签名）。`transformMessages` 负责清理这些不兼容的内容。

```typescript
export function transformMessages<TApi extends Api>(
    messages: Message[],
    model: Model<TApi>,
    normalizeToolCallId?: (id: string, model: Model<TApi>, source: AssistantMessage) => string,
): Message[] {
    const toolCallIdMap = new Map<string, string>();

    const transformed = messages.map((msg) => {
        if (msg.role === "user") return msg;

        if (msg.role === "toolResult") {
            // 如果 toolCallId 被标准化了，跟着更新
            const normalizedId = toolCallIdMap.get(msg.toolCallId);
            if (normalizedId) return { ...msg, toolCallId: normalizedId };
            return msg;
        }

        if (msg.role === "assistant") {
            const isSameModel = /* 检查 provider + api + model 是否一致 */;
            const transformedContent = assistantMsg.content.flatMap((block) => {
                if (block.type === "thinking") {
                    if (block.redacted) return isSameModel ? block : [];  // 加密思考只对同模型有效
                    if (isSameModel) return block;
                    return { type: "text", text: block.thinking };  // 跨模型：降级为文本
                }
                if (block.type === "toolCall" && !isSameModel && normalizeToolCallId) {
                    // 标准化 tool call ID（不同供应商的 ID 格式不同）
                }
                return block;
            });
        }
    });

    // 第二遍：插入合成的空 tool result（处理孤立的 tool call）
    // ...
}
```

关键设计思想：
- **同模型**保留原始内容（包括 thinking 签名、加密思考等）
- **跨模型**降级：thinking -> 普通文本，删除不兼容的签名
- **Tool call ID 标准化**：OpenAI 的 ID 可能包含 `|` 和特殊字符，Anthropic 要求 `^[a-zA-Z0-9_-]+$`
- **孤立 tool call 修复**：如果 assistant 消息包含 tool call 但没有对应的 tool result，插入合成的错误结果

### 6. mapStopReason 差异

```typescript
// Anthropic
"end_turn"   -> "stop"
"max_tokens" -> "length"
"tool_use"   -> "toolUse"

// OpenAI
"stop"           -> "stop"
"length"         -> "length"
"tool_calls"     -> "toolUse"
"function_call"  -> "toolUse"
"content_filter" -> "error"
```

---

## Python 骨架代码

### `pi_ai/providers/openai_completions.py`

```python
"""
OpenAI Chat Completions 供应商实现。

使用 openai Python SDK 实现流式调用，将 OpenAI SSE 事件
转换为统一的 AssistantMessageEvent 序列。

对应 TS 源码: packages/ai/src/providers/openai-completions.ts
"""

from __future__ import annotations

import asyncio
import json
import os
import time
from typing import Any

import openai

from pi_ai.types import (
    AssistantMessage,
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

def map_stop_reason(reason: str | None) -> StopReason:
    """将 OpenAI 的 finish_reason 映射为统一 StopReason。"""
    if reason is None:
        return "stop"
    mapping: dict[str, StopReason] = {
        "stop": "stop",
        "length": "length",
        "tool_calls": "toolUse",
        "function_call": "toolUse",
        "content_filter": "error",
    }
    result = mapping.get(reason)
    if result is None:
        raise ValueError(f"Unhandled stop reason: {reason}")
    return result


# ---------------------------------------------------------------------------
# 消息转换
# ---------------------------------------------------------------------------

def convert_messages(
    model: Model,
    context: Context,
) -> list[dict[str, Any]]:
    """将统一消息列表转换为 OpenAI Chat Completions API 格式。

    对应 TS 的 convertMessages()。

    转换规则：
    - system_prompt -> { role: "system", content: ... }
    - UserMessage   -> { role: "user", content: str | list[text/image_url parts] }
    - AssistantMessage -> { role: "assistant", content: str, tool_calls: [...] }
    - ToolResultMessage -> { role: "tool", content: str, tool_call_id: ... }

    注意与 Anthropic 的区别：
    - assistant 的 content 是字符串（不是块数组）
    - tool_calls 是顶层字段（不是嵌在 content 里）
    - toolResult 用 role="tool"（不是放在 user message 里）
    - tool call arguments 序列化为 JSON 字符串

    TODO: 学生补充 assistant 和 toolResult 分支
    """
    params: list[dict[str, Any]] = []

    # system prompt
    if context.system_prompt:
        params.append({"role": "system", "content": context.system_prompt})

    for i, msg in enumerate(context.messages):
        if msg.role == "user":
            if isinstance(msg.content, str):
                params.append({"role": "user", "content": msg.content})
            else:
                content = []
                for item in msg.content:
                    if item.type == "text":
                        content.append({"type": "text", "text": item.text})
                    elif item.type == "image":
                        content.append({
                            "type": "image_url",
                            "image_url": {
                                "url": f"data:{item.mime_type};base64,{item.data}",
                            },
                        })
                if content:
                    params.append({"role": "user", "content": content})

        elif msg.role == "assistant":
            # TODO: 学生实现
            #
            # 1. 从 msg.content 中分离 text blocks、thinking blocks、tool call blocks
            # 2. 文本块合并为单个字符串作为 content
            # 3. 工具调用转为 tool_calls 列表：
            #    [{"id": tc.id, "type": "function",
            #      "function": {"name": tc.name, "arguments": json.dumps(tc.arguments)}}]
            # 4. 跳过没有 content 也没有 tool_calls 的空消息
            #
            raise NotImplementedError("请实现 assistant 消息转换")

        elif msg.role == "toolResult":
            # TODO: 学生实现
            #
            # 与 Anthropic 不同，OpenAI 的 tool result 很简单：
            # { "role": "tool", "content": <text>, "tool_call_id": msg.tool_call_id }
            #
            # 提取 msg.content 中的文本，拼接为字符串
            #
            raise NotImplementedError("请实现 toolResult 消息转换")

    return params


def convert_tools(tools: list[Tool]) -> list[dict[str, Any]]:
    """将统一 Tool 定义转换为 OpenAI API 格式。

    OpenAI 格式：
    {
        "type": "function",
        "function": {
            "name": tool.name,
            "description": tool.description,
            "parameters": tool.parameters,  # 直接使用 JSON Schema
        }
    }
    """
    return [
        {
            "type": "function",
            "function": {
                "name": tool.name,
                "description": tool.description,
                "parameters": tool.parameters,
            },
        }
        for tool in tools
    ]


# ---------------------------------------------------------------------------
# 增量 JSON 解析
# ---------------------------------------------------------------------------

def parse_streaming_json(partial: str | None) -> dict[str, Any]:
    """尝试解析可能不完整的 JSON 字符串。

    如果解析失败，返回空字典。用于流式 tool call 参数的增量解析。

    TODO: 学生实现
    - 如果 partial 为 None 或空字符串，返回 {}
    - 尝试 json.loads(partial)
    - 成功则返回结果（如果是 dict）
    - JSONDecodeError 则返回 {}
    """
    # TODO: 实现增量 JSON 解析
    raise NotImplementedError("请实现 parse_streaming_json")


# ---------------------------------------------------------------------------
# 流式调用
# ---------------------------------------------------------------------------

def stream_openai_completions(
    model: Model,
    context: Context,
    options: StreamOptions | None = None,
) -> AssistantMessageEventStream:
    """OpenAI Chat Completions 流式调用的主函数。

    对应 TS 的 streamOpenAICompletions()。

    与 Anthropic 的关键区别：
    - 没有显式的 block_start/block_stop 事件
    - 使用 currentBlock 状态变量追踪当前块类型
    - 类型切换时需要手动 finish 当前块
    - tool call 参数作为 JSON 字符串增量到达
    """
    event_stream = AssistantMessageEventStream()

    async def _run() -> None:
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
            api_key = (options and options.api_key) or os.environ.get("OPENAI_API_KEY", "")
            client = openai.OpenAI(
                api_key=api_key,
                base_url=getattr(model, "base_url", None),
            )

            msgs = convert_messages(model, context)
            params: dict[str, Any] = {
                "model": model.id,
                "messages": msgs,
                "stream": True,
                "stream_options": {"include_usage": True},
            }

            if options and options.max_tokens:
                params["max_completion_tokens"] = options.max_tokens

            if context.tools:
                params["tools"] = convert_tools(context.tools)

            openai_stream = client.chat.completions.create(**params)
            event_stream.push({"type": "start", "partial": output})

            # 状态机：追踪当前正在构建的块
            current_block: TextContent | ThinkingContent | ToolCall | None = None
            blocks = output.content

            def block_index() -> int:
                return len(blocks) - 1

            def finish_current_block(block: Any | None) -> None:
                """推送当前块的 _end 事件。"""
                if block is None:
                    return
                if block.type == "text":
                    event_stream.push({
                        "type": "text_end",
                        "content_index": block_index(),
                        "content": block.text,
                        "partial": output,
                    })
                elif block.type == "thinking":
                    event_stream.push({
                        "type": "thinking_end",
                        "content_index": block_index(),
                        "content": block.thinking,
                        "partial": output,
                    })
                elif block.type == "toolCall":
                    block.arguments = parse_streaming_json(
                        getattr(block, "_partial_args", None)
                    )
                    event_stream.push({
                        "type": "toolcall_end",
                        "content_index": block_index(),
                        "tool_call": block,
                        "partial": output,
                    })

            for chunk in openai_stream:
                # 处理 usage
                if chunk.usage:
                    cached = getattr(
                        chunk.usage, "prompt_tokens_details", None
                    )
                    cached_tokens = (
                        getattr(cached, "cached_tokens", 0) if cached else 0
                    ) or 0
                    input_tokens = (chunk.usage.prompt_tokens or 0) - cached_tokens
                    output_tokens = chunk.usage.completion_tokens or 0
                    output.usage.input = input_tokens
                    output.usage.output = output_tokens
                    output.usage.cache_read = cached_tokens
                    output.usage.total_tokens = input_tokens + output_tokens + cached_tokens
                    calculate_cost(model, output.usage)

                choice = chunk.choices[0] if chunk.choices else None
                if not choice:
                    continue

                # 处理 finish_reason
                if choice.finish_reason:
                    output.stop_reason = map_stop_reason(choice.finish_reason)

                if not choice.delta:
                    continue

                # --- 文本增量 ---
                if choice.delta.content:
                    if current_block is None or current_block.type != "text":
                        finish_current_block(current_block)
                        current_block = TextContent(type="text", text="")
                        blocks.append(current_block)
                        event_stream.push({
                            "type": "text_start",
                            "content_index": block_index(),
                            "partial": output,
                        })

                    current_block.text += choice.delta.content
                    event_stream.push({
                        "type": "text_delta",
                        "content_index": block_index(),
                        "delta": choice.delta.content,
                        "partial": output,
                    })

                # --- 思考增量（非标准扩展字段） ---
                reasoning = (
                    getattr(choice.delta, "reasoning_content", None)
                    or getattr(choice.delta, "reasoning", None)
                )
                if reasoning:
                    if current_block is None or current_block.type != "thinking":
                        finish_current_block(current_block)
                        current_block = ThinkingContent(
                            type="thinking", thinking="", thinking_signature="",
                        )
                        blocks.append(current_block)
                        event_stream.push({
                            "type": "thinking_start",
                            "content_index": block_index(),
                            "partial": output,
                        })

                    current_block.thinking += reasoning
                    event_stream.push({
                        "type": "thinking_delta",
                        "content_index": block_index(),
                        "delta": reasoning,
                        "partial": output,
                    })

                # --- 工具调用增量 ---
                # TODO: 学生实现
                #
                # 检查 choice.delta.tool_calls 是否存在
                # 如果存在，遍历每个 tool_call：
                #   1. 如果是新的 tool_call（id 不同或 currentBlock 不是 toolCall）：
                #      - finish_current_block(current_block)
                #      - 创建新的 ToolCall 块（设置 _partial_args = ""）
                #      - 添加到 blocks，推送 toolcall_start
                #   2. 累加 tool_call.function.arguments 到 _partial_args
                #   3. 调用 parse_streaming_json 更新 arguments
                #   4. 推送 toolcall_delta 事件
                #
                # 提示：OpenAI 的 tool_call ��构：
                # tool_call.id: str | None
                # tool_call.function.name: str | None
                # tool_call.function.arguments: str (JSON 片段)

            # 流结束，关闭最后一个块
            finish_current_block(current_block)

            event_stream.push({
                "type": "done",
                "reason": output.stop_reason,
                "message": output,
            })
            event_stream.end()

        except Exception as e:
            output.stop_reason = "error"
            output.error_message = str(e)
            event_stream.push({
                "type": "error",
                "reason": output.stop_reason,
                "error": output,
            })
            event_stream.end()

    asyncio.get_event_loop().create_task(_run())
    return event_stream


def stream_simple_openai_completions(
    model: Model,
    context: Context,
    options: SimpleStreamOptions | None = None,
) -> AssistantMessageEventStream:
    """简化选项的 OpenAI 流式调用。"""
    stream_options = StreamOptions(
        api_key=options.api_key if options else None,
        max_tokens=options.max_tokens if options else None,
    )
    return stream_openai_completions(model, context, stream_options)
```

---

## 练习题

### 练习 1: 实现 `parse_streaming_json`

实现增量 JSON 解析函数。这个函数在整个项目中被频繁使用。

```python
# 测试用例
assert parse_streaming_json(None) == {}
assert parse_streaming_json("") == {}
assert parse_streaming_json('{"fi') == {}  # 不完整，返回空
assert parse_streaming_json('{"file_path": "test.py"}') == {"file_path": "test.py"}
assert parse_streaming_json('{"a": 1, "b"') == {}  # 不完整
assert parse_streaming_json('{"a": 1, "b": [1,2]}') == {"a": 1, "b": [1, 2]}
```

### 练习 2: 实现工具调用增量处理

在 `stream_openai_completions()` 的事件循环中，补全工具调用增量处理部分。

核心逻辑：
1. 检测到新的 tool_call 时，先结束当前块，再创建新的 ToolCall
2. 每次收到 arguments 片段时，追加到 `_partial_args` 并尝试解析
3. 推送 `toolcall_delta` 事件

### 练习 3: 实现 assistant 和 toolResult 消息转换

补全 `convert_messages()` 中的 assistant 和 toolResult 分支。

与 Anthropic 的关键区别：
- assistant 的文本内容合并为**单个字符串**（不是数组），参见 TS 源码注释：避免某些模型在收到数组格式时镜像输出结构
- tool_calls 是 assistant message 的**顶层字段**
- tool result 使用 `role: "tool"`（不是放在 user message 里）

### 练习 4: 用同一个 `stream()` 调用切换 Anthropic 和 OpenAI

这是验证统一架构价值的核心练习。

```python
import asyncio
from pi_ai.api_registry import register_api_provider, stream, clear_api_providers
from pi_ai.providers.anthropic import stream_anthropic, stream_simple_anthropic
from pi_ai.providers.openai_completions import (
    stream_openai_completions, stream_simple_openai_completions,
)

# 注册两个供应商
# ... (注册代码)

prompt = "What is 2 + 2? Answer in one word."

async def test_both_providers():
    for provider_name, model in [
        ("anthropic", Model(api="anthropic-messages", id="claude-sonnet-4-20250514", ...)),
        ("openai", Model(api="openai-completions", id="gpt-4o", ...)),
    ]:
        print(f"\n--- {provider_name} ---")
        context = Context(
            messages=[{"role": "user", "content": prompt}],
            system_prompt=None,
            tools=None,
        )
        s = stream(model, context)
        result = await s.result()
        # 两个供应商返回的 result 都是 AssistantMessage 类型
        # 都有统一的 .content, .usage, .stop_reason 字段
        print(f"Answer: {result.content[0].text}")
        print(f"Usage: input={result.usage.input}, output={result.usage.output}")
        print(f"Stop reason: {result.stop_reason}")

asyncio.run(test_both_providers())
```

验证：两个供应商返回的 `AssistantMessage` 结构完全一致，调用方不需要任何条件分支。

---

## 验证

完成本课后，运行以下对比测试确认输出格式一致性：

```python
async def verify_consistency():
    """验证两个供应商的输出结构一致性。"""
    # 用两个供应商发送同一个 prompt
    for result in [anthropic_result, openai_result]:
        assert result.role == "assistant"
        assert isinstance(result.content, list)
        assert len(result.content) > 0
        assert result.content[0].type == "text"
        assert isinstance(result.content[0].text, str)
        assert result.stop_reason in ("stop", "length", "toolUse", "error", "aborted")
        assert result.usage.input > 0
        assert result.usage.output > 0
```

这就是统一类型系统的价值 -- 调用方完全不需要关心底层是哪个供应商。

---

## 产出文件

完成练习后，你应该有一个可工作的 `pi_ai/providers/openai_completions.py`，它：
- 实现了 `stream_openai_completions()` 函数，使用 currentBlock 状态机处理 SSE 事件
- 实现了增量 JSON 解析（`parse_streaming_json()`）
- 实现了 `convert_messages()` 和 `convert_tools()`
- 实现了 `map_stop_reason()`
- 能通过真实 OpenAI API 调用进行流式对话
- 输出格式与 Anthropic 供应商完全一致
