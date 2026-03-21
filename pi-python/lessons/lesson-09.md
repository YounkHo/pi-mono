# Lesson 09: Agent 循环

## 课程概述

本课是 Agent 层的核心 -- **agent loop** 算法。这是整个编程助手的"心脏"：接收用户输入，调用 LLM 生成响应，执行工具调用，再把结果返回给 LLM，如此循环直到 LLM 不再需要调用工具为止。

agent loop 的算法本身并不复杂，但实现中有许多精巧的细节：双层循环结构（内层处理工具调用，外层处理后续消息）、消息转换管道（AgentMessage -> Message -> LLM 调用）、以及 steering 机制（用户可以在工具执行期间中断 agent）。

学完本课，你将掌握：
- Agent loop 的双层循环结构及其设计动机
- `streamAssistantResponse` 的消息转换管道
- `executeToolCalls` 的顺序执行和 steering 中断机制
- 如何用 Python async/await 实现同样的循环

**前置知识**：Lesson 08（AgentTool、AgentEvent 等类型），Lesson 02（EventStream）。

---

## TS 源码导读

源文件位于 `packages/agent/src/agent-loop.ts`，约 418 行。我们拆解三个核心函数。

### 1. agentLoop -- 入口函数

```typescript
export function agentLoop(
    prompts: AgentMessage[],
    context: AgentContext,
    config: AgentLoopConfig,
    signal?: AbortSignal,
    streamFn?: StreamFn,
): EventStream<AgentEvent, AgentMessage[]> {
    const stream = createAgentStream();

    (async () => {
        const newMessages: AgentMessage[] = [...prompts];
        const currentContext: AgentContext = {
            ...context,
            messages: [...context.messages, ...prompts],
        };

        stream.push({ type: "agent_start" });
        stream.push({ type: "turn_start" });
        for (const prompt of prompts) {
            stream.push({ type: "message_start", message: prompt });
            stream.push({ type: "message_end", message: prompt });
        }

        await runLoop(currentContext, newMessages, config, signal, stream, streamFn);
    })();

    return stream;
}
```

关键设计：函数创建 `EventStream` 后立即返回，实际的循环逻辑在异步 IIFE 中执行。这让调用者可以立即开始监听事件，而不需要等待循环结束。这和 Lesson 02 中的 `EventStream` 模式一致 -- 生产者异步推送事件，消费者通过 `async for` 消费。

还有一个 `agentLoopContinue` 变体，用于从现有上下文继续（比如重试或处理排队消息）：

```typescript
export function agentLoopContinue(
    context: AgentContext,
    config: AgentLoopConfig,
    signal?: AbortSignal,
    streamFn?: StreamFn,
): EventStream<AgentEvent, AgentMessage[]> {
    if (context.messages.length === 0) {
        throw new Error("Cannot continue: no messages in context");
    }
    if (context.messages[context.messages.length - 1].role === "assistant") {
        throw new Error("Cannot continue from message role: assistant");
    }
    // ... similar to agentLoop but without adding prompt messages
}
```

### 2. runLoop -- 双层循环

这是核心算法。理解这个函数就理解了整个 agent loop。

```typescript
async function runLoop(
    currentContext: AgentContext,
    newMessages: AgentMessage[],
    config: AgentLoopConfig,
    signal: AbortSignal | undefined,
    stream: EventStream<AgentEvent, AgentMessage[]>,
    streamFn?: StreamFn,
): Promise<void> {
    let firstTurn = true;
    let pendingMessages: AgentMessage[] = (await config.getSteeringMessages?.()) || [];

    // Outer loop: continues when follow-up messages arrive
    while (true) {
        let hasMoreToolCalls = true;
        let steeringAfterTools: AgentMessage[] | null = null;

        // Inner loop: process tool calls and steering messages
        while (hasMoreToolCalls || pendingMessages.length > 0) {
            if (!firstTurn) {
                stream.push({ type: "turn_start" });
            } else {
                firstTurn = false;
            }

            // Inject pending messages
            if (pendingMessages.length > 0) {
                for (const message of pendingMessages) {
                    stream.push({ type: "message_start", message });
                    stream.push({ type: "message_end", message });
                    currentContext.messages.push(message);
                    newMessages.push(message);
                }
                pendingMessages = [];
            }

            // Stream assistant response
            const message = await streamAssistantResponse(
                currentContext, config, signal, stream, streamFn
            );
            newMessages.push(message);

            // Check for errors or abort
            if (message.stopReason === "error" || message.stopReason === "aborted") {
                stream.push({ type: "turn_end", message, toolResults: [] });
                stream.push({ type: "agent_end", messages: newMessages });
                stream.end(newMessages);
                return;
            }

            // Check for tool calls
            const toolCalls = message.content.filter((c) => c.type === "toolCall");
            hasMoreToolCalls = toolCalls.length > 0;

            const toolResults: ToolResultMessage[] = [];
            if (hasMoreToolCalls) {
                const toolExecution = await executeToolCalls(
                    currentContext.tools, message, signal, stream,
                    config.getSteeringMessages,
                );
                toolResults.push(...toolExecution.toolResults);
                steeringAfterTools = toolExecution.steeringMessages ?? null;

                for (const result of toolResults) {
                    currentContext.messages.push(result);
                    newMessages.push(result);
                }
            }

            stream.push({ type: "turn_end", message, toolResults });

            // Get steering messages after turn completes
            if (steeringAfterTools && steeringAfterTools.length > 0) {
                pendingMessages = steeringAfterTools;
                steeringAfterTools = null;
            } else {
                pendingMessages = (await config.getSteeringMessages?.()) || [];
            }
        }

        // Check for follow-up messages
        const followUpMessages = (await config.getFollowUpMessages?.()) || [];
        if (followUpMessages.length > 0) {
            pendingMessages = followUpMessages;
            continue;
        }

        break;
    }

    stream.push({ type: "agent_end", messages: newMessages });
    stream.end(newMessages);
}
```

#### 双层循环的设计动机

**内层循环**（`while (hasMoreToolCalls || pendingMessages.length > 0)`）处理的是一次连续的工具调用链。LLM 回复时可能包含多个工具调用，执行完后结果返回给 LLM，LLM 可能再次调用工具 -- 直到 LLM 不再需要工具为止。

内层循环还处理 **steering 消息** -- 用户在 agent 执行工具时输入的新指令。如果检测到 steering 消息，它会被注入到下一轮的上下文中。

**外层循环**（`while (true)`）处理 **follow-up 消息**。当内层循环结束（没有更多工具调用也没有 steering 消息）时，agent 本应停止。但此时检查 follow-up 队列 -- 如果有排队的消息，就将它们设为 pending 并继续内层循环。

这种设计让 UI 可以在 agent 工作时排队消息，而不需要等待 agent 完成。

### 3. streamAssistantResponse -- 消息转换管道

```typescript
async function streamAssistantResponse(
    context: AgentContext,
    config: AgentLoopConfig,
    signal: AbortSignal | undefined,
    stream: EventStream<AgentEvent, AgentMessage[]>,
    streamFn?: StreamFn,
): Promise<AssistantMessage> {
    // 1. Apply context transform (AgentMessage[] -> AgentMessage[])
    let messages = context.messages;
    if (config.transformContext) {
        messages = await config.transformContext(messages, signal);
    }

    // 2. Convert to LLM format (AgentMessage[] -> Message[])
    const llmMessages = await config.convertToLlm(messages);

    // 3. Build LLM context
    const llmContext: Context = {
        systemPrompt: context.systemPrompt,
        messages: llmMessages,
        tools: context.tools,
    };

    // 4. Resolve API key and call LLM
    const resolvedApiKey = (config.getApiKey
        ? await config.getApiKey(config.model.provider)
        : undefined) || config.apiKey;

    const response = await streamFunction(config.model, llmContext, {
        ...config, apiKey: resolvedApiKey, signal,
    });

    // 5. Iterate streaming events and emit AgentEvents
    for await (const event of response) {
        switch (event.type) {
            case "start":
                // Push partial message into context
                break;
            case "text_delta":
            case "toolcall_delta":
                // Update partial message, emit message_update
                break;
            case "done":
            case "error":
                // Finalize message, emit message_end
                return finalMessage;
        }
    }
}
```

转换管道分为五步：

1. **transformContext** -- 在 AgentMessage 层面做预处理（如上下文裁剪）
2. **convertToLlm** -- 将 AgentMessage 转为 LLM 能理解的 Message（过滤掉自定义消息类型）
3. **构建 Context** -- 组装 system prompt + messages + tools
4. **调用 LLM** -- 通过 streamSimple 或自定义 streamFn 发起流式请求
5. **事件转发** -- 将 AI 层的流式事件转为 Agent 层的 AgentEvent

### 4. executeToolCalls -- 顺序执行 + steering 检查

```typescript
async function executeToolCalls(
    tools: AgentTool<any>[] | undefined,
    assistantMessage: AssistantMessage,
    signal: AbortSignal | undefined,
    stream: EventStream<AgentEvent, AgentMessage[]>,
    getSteeringMessages?: AgentLoopConfig["getSteeringMessages"],
): Promise<{ toolResults: ToolResultMessage[]; steeringMessages?: AgentMessage[] }> {
    const toolCalls = assistantMessage.content.filter((c) => c.type === "toolCall");
    const results: ToolResultMessage[] = [];

    for (let index = 0; index < toolCalls.length; index++) {
        const toolCall = toolCalls[index];
        const tool = tools?.find((t) => t.name === toolCall.name);

        stream.push({ type: "tool_execution_start", ... });

        try {
            if (!tool) throw new Error(`Tool ${toolCall.name} not found`);
            const validatedArgs = validateToolArguments(tool, toolCall);
            result = await tool.execute(toolCall.id, validatedArgs, signal, (partialResult) => {
                stream.push({ type: "tool_execution_update", ... });
            });
        } catch (e) {
            result = { content: [{ type: "text", text: e.message }], details: {} };
            isError = true;
        }

        stream.push({ type: "tool_execution_end", ... });
        results.push(toolResultMessage);

        // Check for steering -- skip remaining tools if user interrupted
        if (getSteeringMessages) {
            const steering = await getSteeringMessages();
            if (steering.length > 0) {
                steeringMessages = steering;
                // Skip remaining tool calls
                for (const skipped of toolCalls.slice(index + 1)) {
                    results.push(skipToolCall(skipped, stream));
                }
                break;
            }
        }
    }

    return { toolResults: results, steeringMessages };
}
```

关键设计：工具调用是**顺序执行**的（不是并行）。每次执行完一个工具后都会检查 steering 消息。如果用户发送了中断指令，剩余的工具调用会被跳过（标记为 "Skipped due to queued user message"），用户的新指令会在下一轮被处理。

为什么不并行执行工具？因为编程工具之间经常有依赖关系 -- 比如先 read 一个文件，再 write 修改后的内容。并行执行可能导致竞态条件。

---

## 流程图

```
                    agentLoop(prompts)
                         |
                    [agent_start]
                    [turn_start]
                         |
                 +-------+-------+
                 |  runLoop 开始  |
                 +-------+-------+
                         |
              +----------v-----------+
              |   外层 while(true)   |<-----------+
              +----------+-----------+            |
                         |                        |
              +----------v-----------+            |
              | 内层 while(toolCalls |<------+    |
              |  || pendingMsgs)     |       |    |
              +----------+-----------+       |    |
                         |                   |    |
              +----------v-----------+       |    |
              | streamAssistantResp  |       |    |
              | (transform->convert  |       |    |
              |  ->callLLM->stream)  |       |    |
              +----------+-----------+       |    |
                         |                   |    |
                  error/abort?               |    |
                   / Yes: return             |    |
                  / No:                      |    |
                 v                           |    |
              有 toolCalls?                  |    |
              / No: 结束内层循环             |    |
             / Yes:                          |    |
            v                                |    |
     +------+-------+                        |    |
     | executeTools  |                        |    |
     | (顺序执行,    |                        |    |
     |  检查steering)|                        |    |
     +------+--------+                        |    |
            |                                 |    |
     有 steering?----+                        |    |
     / Yes: set pending, 跳过剩余工具         |    |
     / No: 检查更多 steering                  |    |
            |                                 |    |
            +-----> hasMoreToolCalls?---Yes----+    |
                    || pendingMsgs?                 |
                         |                          |
                         No                         |
                         |                          |
              +----------v-----------+              |
              | 有 follow-up 消息?   |--Yes---------+
              +----------+-----------+
                         |
                         No
                         |
                   [agent_end]
```

---

## Python 骨架代码

### pi_agent/agent_loop.py

```python
"""
Agent loop -- core algorithm: LLM -> tool calls -> execute -> loop.

Corresponds to: packages/agent/src/agent-loop.ts
"""

from __future__ import annotations

import asyncio
import time
from typing import Any, Callable, Optional, Sequence

from pi_ai.event_stream import EventStream
from pi_ai.stream import stream_simple
from pi_ai.types import (
    AssistantMessage,
    Context,
    Message,
    ToolCall,
    ToolResultMessage,
)

from .types import (
    AgentContext,
    AgentEndEvent,
    AgentEvent,
    AgentLoopConfig,
    AgentMessage,
    AgentStartEvent,
    AgentTool,
    AgentToolResult,
    MessageEndEvent,
    MessageStartEvent,
    MessageUpdateEvent,
    ToolExecutionEndEvent,
    ToolExecutionStartEvent,
    ToolExecutionUpdateEvent,
    TurnEndEvent,
    TurnStartEvent,
)


# Type alias for the stream function
StreamFn = Callable  # Simplified; match your pi_ai.stream.stream_simple signature


def _create_agent_stream() -> EventStream[AgentEvent, list[AgentMessage]]:
    """Create an EventStream that completes on agent_end."""

    def is_complete(event: AgentEvent) -> bool:
        return isinstance(event, AgentEndEvent)

    def extract_result(event: AgentEvent) -> list[AgentMessage]:
        if isinstance(event, AgentEndEvent):
            return event.messages
        return []

    return EventStream(is_complete, extract_result)


def agent_loop(
    prompts: list[AgentMessage],
    context: AgentContext,
    config: AgentLoopConfig,
    signal: Optional[asyncio.Event] = None,
    stream_fn: Optional[StreamFn] = None,
) -> EventStream[AgentEvent, list[AgentMessage]]:
    """Start an agent loop with new prompt messages.

    Returns an EventStream immediately. The actual loop runs asynchronously.
    """
    stream = _create_agent_stream()

    async def _run():
        new_messages: list[AgentMessage] = list(prompts)
        current_context = AgentContext(
            system_prompt=context.system_prompt,
            messages=list(context.messages) + list(prompts),
            tools=context.tools,
        )

        stream.push(AgentStartEvent())
        stream.push(TurnStartEvent())

        for prompt in prompts:
            stream.push(MessageStartEvent(message=prompt))
            stream.push(MessageEndEvent(message=prompt))

        await _run_loop(current_context, new_messages, config, signal, stream, stream_fn)

    # Schedule the loop to run asynchronously
    asyncio.ensure_future(_run())

    return stream


def agent_loop_continue(
    context: AgentContext,
    config: AgentLoopConfig,
    signal: Optional[asyncio.Event] = None,
    stream_fn: Optional[StreamFn] = None,
) -> EventStream[AgentEvent, list[AgentMessage]]:
    """Continue an agent loop from existing context (for retries)."""
    if not context.messages:
        raise ValueError("Cannot continue: no messages in context")
    if context.messages[-1].role == "assistant":
        raise ValueError("Cannot continue from message role: assistant")

    stream = _create_agent_stream()

    async def _run():
        new_messages: list[AgentMessage] = []
        current_context = AgentContext(
            system_prompt=context.system_prompt,
            messages=list(context.messages),
            tools=context.tools,
        )
        stream.push(AgentStartEvent())
        stream.push(TurnStartEvent())
        await _run_loop(current_context, new_messages, config, signal, stream, stream_fn)

    asyncio.ensure_future(_run())
    return stream


async def _run_loop(
    current_context: AgentContext,
    new_messages: list[AgentMessage],
    config: AgentLoopConfig,
    signal: Optional[asyncio.Event],
    stream: EventStream[AgentEvent, list[AgentMessage]],
    stream_fn: Optional[StreamFn] = None,
) -> None:
    """Main loop logic shared by agent_loop and agent_loop_continue.

    Implements a two-level loop:
    - Inner loop: processes tool calls and steering messages
    - Outer loop: processes follow-up messages after agent would stop
    """
    first_turn = True

    # Check for steering messages at start
    pending_messages: list[AgentMessage] = []
    if config.get_steering_messages:
        pending_messages = await config.get_steering_messages() or []

    # --- Outer loop: continues when follow-up messages arrive ---
    while True:
        has_more_tool_calls = True
        steering_after_tools: Optional[list[AgentMessage]] = None

        # --- Inner loop: process tool calls and steering ---
        while has_more_tool_calls or len(pending_messages) > 0:

            if not first_turn:
                stream.push(TurnStartEvent())
            else:
                first_turn = False

            # TODO: Inject pending messages into context.
            # For each pending message:
            #   1. Push MessageStartEvent and MessageEndEvent
            #   2. Append to current_context.messages
            #   3. Append to new_messages
            # Then clear pending_messages.

            # TODO: Call _stream_assistant_response to get the LLM's reply.
            # Store the returned AssistantMessage.

            # TODO: Check if the message has stopReason "error" or "aborted".
            # If so, push TurnEndEvent and AgentEndEvent, call stream.end(), return.

            # TODO: Extract tool calls from the assistant message.
            # Filter content blocks where type == "toolCall".
            # Set has_more_tool_calls based on whether there are tool calls.

            # TODO: If there are tool calls, call _execute_tool_calls.
            # Add tool results to current_context.messages and new_messages.

            # TODO: Push TurnEndEvent with the message and tool results.

            # TODO: Check for steering messages.
            # If steering_after_tools is non-empty, use those as pending.
            # Otherwise, poll config.get_steering_messages().
            pass

        # TODO: Check for follow-up messages via config.get_follow_up_messages().
        # If follow-up messages exist, set them as pending_messages and continue.
        # Otherwise, break out of the outer loop.
        break

    stream.push(AgentEndEvent(messages=new_messages))
    stream.end(new_messages)


async def _stream_assistant_response(
    context: AgentContext,
    config: AgentLoopConfig,
    signal: Optional[asyncio.Event],
    stream: EventStream[AgentEvent, list[AgentMessage]],
    stream_fn: Optional[StreamFn] = None,
) -> AssistantMessage:
    """Stream an assistant response from the LLM.

    Implements the message transformation pipeline:
    1. transformContext (AgentMessage[] -> AgentMessage[])
    2. convertToLlm (AgentMessage[] -> Message[])
    3. Build Context for LLM
    4. Call stream_simple (or custom stream_fn)
    5. Forward streaming events as AgentEvents
    """
    # Step 1: Apply context transform if configured
    messages = context.messages
    if config.transform_context:
        messages = await config.transform_context(messages, signal)

    # Step 2: Convert to LLM-compatible messages
    llm_messages = config.convert_to_llm(messages)
    if asyncio.iscoroutine(llm_messages):
        llm_messages = await llm_messages

    # Step 3: Build LLM context
    llm_context = Context(
        system_prompt=context.system_prompt,
        messages=llm_messages,
        tools=context.tools,
    )

    # Step 4: Resolve API key and call LLM
    # TODO: Resolve API key via config.get_api_key if available.
    # TODO: Call stream_fn or stream_simple with the context.

    # Step 5: Iterate streaming events
    # TODO: For each event from the LLM stream:
    #   - "start": push MessageStartEvent, add partial message to context
    #   - "text_delta" / "toolcall_delta": push MessageUpdateEvent
    #   - "done" / "error": push MessageEndEvent, return final message

    raise NotImplementedError("Implement _stream_assistant_response")


async def _execute_tool_calls(
    tools: list[AgentTool],
    assistant_message: AssistantMessage,
    signal: Optional[asyncio.Event],
    stream: EventStream[AgentEvent, list[AgentMessage]],
    get_steering_messages: Optional[Callable] = None,
) -> dict:
    """Execute tool calls from an assistant message, sequentially.

    After each tool execution, checks for steering messages.
    If steering is detected, remaining tool calls are skipped.

    Returns:
        {"tool_results": list[ToolResultMessage], "steering_messages": list[AgentMessage] | None}
    """
    tool_calls = [c for c in assistant_message.content if isinstance(c, ToolCall)]
    results: list[ToolResultMessage] = []
    steering_messages: Optional[list[AgentMessage]] = None

    for index, tool_call in enumerate(tool_calls):
        # Find the tool by name
        tool = next((t for t in tools if t.name == tool_call.name), None)

        # Emit tool_execution_start
        stream.push(ToolExecutionStartEvent(
            tool_call_id=tool_call.id,
            tool_name=tool_call.name,
            args=tool_call.arguments,
        ))

        is_error = False

        try:
            if tool is None:
                raise ValueError(f"Tool {tool_call.name} not found")

            # TODO: Validate tool arguments (call validate_tool_arguments).

            # TODO: Execute the tool with signal and on_update callback.
            # The on_update callback should push ToolExecutionUpdateEvent.
            result = await tool.execute(
                tool_call.id,
                tool_call.arguments,
                signal,
                # TODO: Pass on_update callback
            )
        except Exception as e:
            result = AgentToolResult(
                content=[{"type": "text", "text": str(e)}],
                details={},
            )
            is_error = True

        # Emit tool_execution_end
        stream.push(ToolExecutionEndEvent(
            tool_call_id=tool_call.id,
            tool_name=tool_call.name,
            result=result,
            is_error=is_error,
        ))

        # Build ToolResultMessage
        tool_result_message = ToolResultMessage(
            role="toolResult",
            tool_call_id=tool_call.id,
            tool_name=tool_call.name,
            content=result.content,
            details=result.details,
            is_error=is_error,
            timestamp=time.time(),
        )
        results.append(tool_result_message)

        stream.push(MessageStartEvent(message=tool_result_message))
        stream.push(MessageEndEvent(message=tool_result_message))

        # TODO: Check for steering messages after each tool execution.
        # If steering messages exist:
        #   1. Store them in steering_messages
        #   2. Skip remaining tool calls (push skip events for each)
        #   3. Break out of the loop

    return {"tool_results": results, "steering_messages": steering_messages}


def _skip_tool_call(tool_call: ToolCall, stream) -> ToolResultMessage:
    """Create a skipped tool result when steering interrupts execution."""
    result = AgentToolResult(
        content=[{"type": "text", "text": "Skipped due to queued user message."}],
        details={},
    )

    stream.push(ToolExecutionStartEvent(
        tool_call_id=tool_call.id,
        tool_name=tool_call.name,
        args=tool_call.arguments,
    ))
    stream.push(ToolExecutionEndEvent(
        tool_call_id=tool_call.id,
        tool_name=tool_call.name,
        result=result,
        is_error=True,
    ))

    msg = ToolResultMessage(
        role="toolResult",
        tool_call_id=tool_call.id,
        tool_name=tool_call.name,
        content=result.content,
        details={},
        is_error=True,
        timestamp=time.time(),
    )
    stream.push(MessageStartEvent(message=msg))
    stream.push(MessageEndEvent(message=msg))
    return msg
```

---

## 练习题

### 练习 1: 实现 `_run_loop` 的内层循环

上面骨架代码中 `_run_loop` 的内层循环体全部标为 TODO。参考 TS 源码，完成以下步骤：

1. 注入 pending messages 到上下文
2. 调用 `_stream_assistant_response` 获取 LLM 回复
3. 检查错误/中止状态
4. 提取工具调用并执行
5. 推送 turn_end 事件
6. 检查 steering 消息

提示：Python 中没有 `content.filter(c => c.type === "toolCall")` 语法，使用列表推导 `[c for c in content if isinstance(c, ToolCall)]` 或 `[c for c in content if c.type == "toolCall"]`。

### 练习 2: 实现 `_execute_tool_calls` 的 steering 检查

在 `_execute_tool_calls` 函数中，完成 steering 检查的 TODO：

```python
# 在每次工具执行后：
if get_steering_messages:
    steering = await get_steering_messages()
    if steering:
        # 1. 保存 steering 消息
        # 2. 跳过剩余工具调用
        # 3. 跳出循环
        pass
```

验证：创建一个测试场景，其中 LLM 返回 3 个工具调用，但在执行第 1 个后 steering 消息到达，验证第 2 和第 3 个工具调用被正确跳过。

### 练习 3: 解释 steering 机制的作用

回答以下问题：

1. 没有 steering 机制时，用户在 agent 执行长时间工具调用期间无法做什么？
2. Steering 和 follow-up 消息的区别是什么？各自在什么时候被检查？
3. 为什么 `skipToolCall` 要为被跳过的工具调用生成 `ToolResultMessage`？（提示：想想 LLM 的对话格式要求。）

---

## 产出文件

完成本课后，你应该拥有以下文件：

- `pi_agent/agent_loop.py` -- Agent loop 核心算法

下一课我们将构建有状态的 `Agent` 类来封装这个循环。
