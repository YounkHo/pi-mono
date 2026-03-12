# `packages/agent` 深入设计

这份文档只关注 `packages/agent`。目标是解释它如何在不关心 UI、session 文件格式和产品策略的前提下，完成 agent 的回合调度、工具执行和事件流输出。

## 1. 这个包在 monorepo 里的角色

`packages/agent` 是通用 agent runtime。

它位于：

- 下层：`packages/ai`
- 上层：`packages/coding-agent`、`packages/web-ui`、`packages/mom` 等产品或宿主层

它负责：

- 保存 agent 当前状态
- 接收 prompt 并驱动多轮回合
- 把 `AgentMessage[]` 转成真正喂给 LLM 的 `Message[]`
- 执行工具调用并回填 tool result
- 暴露可订阅的事件流
- 支持 steering 和 follow-up 这两类队列化用户干预

它不负责：

- 资源发现
- system prompt 组装策略
- session 持久化
- tree/fork/compaction
- 终端或浏览器 UI

所以这一层本质上是“回合运行时”，不是“产品运行时”。

## 2. 顶层架构

```mermaid
flowchart TB
  Caller["product / app / sdk"]
  Agent["Agent"]
  Loop["agentLoop / agentLoopContinue"]
  Convert["transformContext + convertToLlm"]
  AI["pi-ai streamSimple"]
  Tools["AgentTool.execute()"]
  Events["AgentEvent stream"]

  Caller --> Agent
  Agent --> Loop
  Loop --> Convert
  Convert --> AI
  Loop --> Tools
  Loop --> Events
  Agent --> Events
```

这个结构里的关键分工是：

- `Agent`: 长生命周期状态容器
- `agentLoop`: 一次运行的回合调度器
- `convertToLlm` / `transformContext`: 应用层与 LLM 边界的转换点

## 3. 最重要的抽象

### 3.1 `AgentMessage`

`AgentMessage` 不是纯 LLM message，而是“应用层消息”。

它默认包含：

- `user`
- `assistant`
- `toolResult`

同时允许通过 declaration merging 扩展自定义消息类型。

这意味着 `packages/agent` 本身不强迫上层把所有内部状态都编码成 LLM message。它只要求在真正调用模型前，必须能被 `convertToLlm()` 转成模型理解的消息。

### 3.2 `transformContext` 和 `convertToLlm`

这两个钩子解决的是两个不同问题：

- `transformContext(messages)`: 仍然在 `AgentMessage[]` 级别工作，适合 pruning、注入外部上下文、compaction
- `convertToLlm(messages)`: 把 `AgentMessage[]` 变成真正的 `Message[]`

这个拆分非常关键。否则一旦把 pruning、过滤、类型转换混在一起，应用层就会越来越难维护。

### 3.3 `AgentTool`

`AgentTool` 继承自 `pi-ai` 的 `Tool` 定义，但多了：

- `label`
- `execute(toolCallId, params, signal, onUpdate)`

其中 `onUpdate` 允许工具流式回报进度，最终会转成 `tool_execution_update` 事件给 UI 或日志系统使用。

### 3.4 `AgentEvent`

Agent 对外暴露的是一整套生命周期事件：

- `agent_start` / `agent_end`
- `turn_start` / `turn_end`
- `message_start` / `message_update` / `message_end`
- `tool_execution_start` / `tool_execution_update` / `tool_execution_end`

这使得上层能精细地做：

- 增量 UI 渲染
- 状态栏更新
- pending tool call 追踪
- 自动重试和日志埋点

## 4. `Agent` 和 `agentLoop` 为什么分开

很多系统把状态和执行揉在一个类里，但这里分成了：

- `Agent`: 可长期存在的状态容器和 facade
- `agentLoop`: 一次运行的纯回合逻辑

这样拆开的价值在于：

- `Agent` 可以管理订阅、队列、abort、waitForIdle
- `agentLoop` 可以被单独测试和嵌入
- 不同宿主可以绕过 `Agent`，直接调用 low-level loop
- 代理模式可以替换 `streamFn`，而不改 loop 算法

这是一个非常稳的边界。

## 5. `Agent` 负责什么

### 5.1 状态容器

`AgentState` 里最重要的字段有：

- `systemPrompt`
- `model`
- `thinkingLevel`
- `tools`
- `messages`
- `isStreaming`
- `streamMessage`
- `pendingToolCalls`
- `error`

这里可以看到：`Agent` 不只保存历史消息，也保存“当前是否在流式响应中”和“当前有哪些 tool call 正在执行”。

### 5.2 长生命周期控制

`Agent` 还负责：

- `prompt()`
- `continue()`
- `abort()`
- `waitForIdle()`
- `steer()`
- `followUp()`
- queue 清理

此外它还持有这些运行参数：

- `sessionId`
- `getApiKey`
- `thinkingBudgets`
- `transport`
- `maxRetryDelayMs`

也就是说，`Agent` 不只是消息容器，它还是每次 LLM 调用配置的持有者。

### 5.3 事件和状态同步

`Agent` 内部会消费 loop 产出的事件，并把它们反映到 state 上，例如：

- `message_update` 时更新 `streamMessage`
- `message_end` 时把完整消息 append 到历史
- `tool_execution_start/end` 时更新 `pendingToolCalls`
- `turn_end` 时记录错误消息

它随后再把原始事件转发给订阅者。

这让调用方同时拥有：

- 同步可读的 `agent.state`
- 异步可订阅的 `AgentEvent`

## 6. `agentLoop` 的真实算法

### 6.1 两层循环

`agentLoop` 的核心不是单次“问模型 -> 返回结果”，而是一个双层循环。

```mermaid
flowchart TD
  Start["start / continue"] --> Outer["outer loop"]
  Outer --> Inner["inner loop"]
  Inner --> Msg["inject pending messages"]
  Msg --> LLM["stream assistant response"]
  LLM --> ToolCheck{"tool calls?"}
  ToolCheck -- yes --> Tools["executeToolCalls"]
  Tools --> SteeringCheck{"steering queued?"}
  SteeringCheck -- yes --> Skip["skip remaining tools\ninject steering"]
  SteeringCheck -- no --> Inner
  ToolCheck -- no --> FollowCheck{"follow-up queued?"}
  FollowCheck -- yes --> Outer
  FollowCheck -- no --> End["agent_end"]
```

这个结构里：

- 内层循环处理“assistant -> tools -> assistant”的连续回合
- 外层循环处理“agent 本来该停了，但又来了 follow-up”的情况

### 6.2 `agentLoop()` 和 `agentLoopContinue()`

两者共享同一个 `runLoop()`，差别只是起点：

- `agentLoop(prompts, ...)`：带新 prompt 开始
- `agentLoopContinue(context, ...)`：从已有上下文继续

`continue()` 的约束也很明确：

- context 不能为空
- 最后一条消息不能是 `assistant`

因为继续运行时，模型必须看到一个“需要它继续响应”的上下文终点。

## 7. LLM 调用边界是怎么建立的

### 7.1 `streamAssistantResponse()`

真正从 `AgentMessage[]` 进入 `pi-ai` 的边界就在这里：

1. 拿到当前 `AgentContext.messages`
2. 先跑 `transformContext`
3. 再跑 `convertToLlm`
4. 拼成 `pi-ai` 的 `Context`
5. 解析动态 API key
6. 调 `streamFn`（默认是 `streamSimple`）

这是整个包最重要的边界之一：

- `packages/agent` 之前，消息仍然是应用层消息
- 过了这个边界，消息就必须是 LLM 真正能消费的结构

### 7.2 为什么 `convertToLlm` 不是在 appendMessage 时做

因为转换必须发生在“每次真正调用模型之前”，而不是“消息进入历史时”。

这样才能支持：

- 上下文裁剪
- 运行时注入外部信息
- session compaction 摘要
- 自定义消息在不同 turn 里用不同方式投影到 LLM

## 8. assistant streaming 的处理方式

`streamAssistantResponse()` 会把 `pi-ai` 的 `AssistantMessageEventStream` 再映射成 `AgentEvent`。

时序大致是这样：

```mermaid
sequenceDiagram
  participant Loop as agentLoop
  participant AI as pi-ai stream
  participant State as currentContext.messages
  participant UI as subscribers

  Loop->>AI: streamSimple(model, llmContext)
  AI-->>Loop: start(partial)
  Loop->>State: push partial assistant message
  Loop-->>UI: message_start
  AI-->>Loop: delta events
  Loop->>State: replace last partial
  Loop-->>UI: message_update
  AI-->>Loop: done/error
  Loop->>State: replace partial with final message
  Loop-->>UI: message_end
```

这里最重要的实现选择是：

- assistant partial message 会先进入上下文占位
- 后续 delta 只是不断覆盖最后一条 partial
- 结束时再替换成最终消息

这样做的好处是当前上下文始终保持“最新可继续”的状态。

## 9. 工具执行链路

### 9.1 `executeToolCalls()`

assistant message 结束后，loop 会检查 `content` 中的 `toolCall`。

对每个 tool call，它会：

1. 发 `tool_execution_start`
2. 按名称找到 `AgentTool`
3. 用 `validateToolArguments()` 校验参数
4. 调 `tool.execute(...)`
5. 中途把 `onUpdate` 转成 `tool_execution_update`
6. 收敛成 `ToolResultMessage`
7. 发 `tool_execution_end`
8. 再发一对 `message_start/message_end` 表示 tool result 已入上下文

### 9.2 失败和找不到工具怎么处理

异常不会炸掉整个 loop，而是被转成：

- `isError: true` 的 tool result
- 文本内容里携带错误信息

这使得模型可以根据错误消息自己修正下一轮工具调用。

### 9.3 为什么 steering 会跳过剩余工具

这是一个很强的产品语义，但被放在通用 runtime 层实现。

当前工具执行完后，如果 `getSteeringMessages()` 返回了新用户消息：

- 已完成的工具结果保留
- 尚未执行的 tool call 会被标记为 skipped
- loop 立即把 steering 消息注入下一轮

设计意图很明确：用户中断应该尽快生效，不该等一整批工具跑完。

## 10. Steering 和 Follow-up 是什么

### 10.1 Steering

steering 是“中途打断当前工作流”的消息队列。

特点：

- 在工具执行后立即轮询
- 一旦有消息，剩余工具会被跳过
- 这些消息在下一轮 assistant 响应前注入上下文

### 10.2 Follow-up

follow-up 是“本来要停了，但再继续做点事”的消息队列。

特点：

- 只有当没有 tool call、也没有 steering 时才检查
- 一旦存在 follow-up，outer loop 会继续跑一轮

### 10.3 为什么要分成两种队列

因为这两种消息的语义完全不同：

- steering 是中断语义
- follow-up 是续做语义

如果混成一个队列，工具执行阶段和 stop 阶段的行为就会互相污染。

## 11. 错误、abort 和 continue 语义

### 11.1 loop 内的错误

如果 provider 返回 `error` 或 `aborted`：

- loop 会发 `turn_end`
- 紧接着发 `agent_end`
- 最终消息仍然是一条 `assistant`，只是 `stopReason` 为 `error` 或 `aborted`

这很重要，因为上层不需要处理“有时返回消息，有时抛异常”的双重协议。

### 11.2 `Agent` 的兜底错误处理

`Agent._runLoop()` 外层还有一层 catch：

- 会构造一条 synthetic assistant error message
- append 到历史
- 记录 `state.error`
- 发出 `agent_end`

这让上层即使遇到 loop 外错误，也能看到统一的 agent 结束语义。

### 11.3 partial assistant message 的保留策略

如果异常发生时已经收到了部分 assistant 内容：

- 只要内容不是全空，就会把 partial message 保留下来
- 如果只是完全空壳并且请求被 abort，则会直接作为 abort 处理

这个细节很重要，因为它直接影响“中断后能否继续”和“用户能否看到已返回的部分内容”。

## 12. 代理模式和 transport 抽象

`packages/agent` 并不强依赖直接调用 provider。

它允许通过 `streamFn` 注入自定义流函数，例如 `streamProxy()`：

- 客户端把 `model/context/options` 交给代理服务
- 服务端真正调用 provider
- 客户端根据轻量代理事件重建 partial assistant message

这让 `Agent` 可以运行在：

- 直接联网的 Node 环境
- 浏览器 + 代理后端
- 企业内部网关

这也是为什么 `streamFn` 被做成可替换，而不是写死调用 `pi-ai streamSimple`。

## 13. 对上层产品的真实价值

`packages/agent` 给上层最关键的三样东西是：

1. 一套稳定的回合调度算法
2. 一套稳定的工具执行与中断语义
3. 一套稳定的事件流

有了这三样，上层 `packages/coding-agent` 才能专注于：

- session tree
- compaction
- slash commands
- TUI / RPC / resources / extensions

## 14. 维护者视角的排障地图

不同问题优先看这些文件：

- 状态不同步、`isStreaming` 异常：`src/agent.ts`
- 回合次序异常、continue 失败：`src/agent-loop.ts`
- 自定义消息没进模型：`convertToLlm` 调用方和 `src/types.ts`
- 工具执行异常：`src/agent-loop.ts`
- steering/follow-up 行为异常：`src/agent.ts`, `src/agent-loop.ts`
- 代理模式事件重建异常：`src/proxy.ts`

## 15. 推荐阅读顺序

建议按这个顺序读：

1. `README.md`
2. `src/types.ts`
3. `src/agent.ts`
4. `src/agent-loop.ts`
5. `src/proxy.ts`

一句话总结：

`packages/agent` 的核心不是“包装一次 LLM 调用”，而是把应用层消息、模型调用、工具执行、用户中断和事件发射组织成一套稳定的多轮回合运行时。
