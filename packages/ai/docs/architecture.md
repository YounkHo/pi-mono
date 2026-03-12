# `packages/ai` 深入设计

这份文档只关注 `packages/ai`。目标是解释它如何把不同 LLM provider 的模型、认证、消息格式和流式响应统一成一套稳定接口，供 `packages/agent` 和更上层产品复用。

## 1. 这个包在 monorepo 里的角色

`packages/ai` 是整个仓库的统一模型接入层。

它负责：

- 定义统一的 `Model` / `Context` / `Message` / `Tool` / `Usage` 抽象
- 维护 API provider 注册表
- 把不同厂商 SDK 的流式响应归一化成同一组事件
- 提供统一的 `stream` / `complete` / `streamSimple` / `completeSimple`
- 维护模型元数据和 provider 发现入口
- 处理跨 provider 消息重放时的兼容性转换
- 提供工具参数校验和 OAuth helper

它刻意不做的事也很重要：

- 不保存会话状态
- 不做产品层 prompt 组装
- 不决定何时重试、compaction、fork 或 UI 呈现
- 不负责 `auth.json` 之类的持久化认证存储

也就是说，这一层解决的是“如何安全、统一地调模型”，而不是“如何做一个产品”。

## 2. 顶层架构

```mermaid
flowchart TB
  Caller["agent / app / sdk caller"]
  Stream["stream / complete / streamSimple / completeSimple"]
  Registry["API Registry"]
  Provider["provider implementation"]
  Transform["transformMessages"]
  Validation["validateToolArguments"]
  Models["models.generated.ts + models.ts"]
  OAuth["env-api-keys + oauth helpers"]
  API["Vendor API / SDK"]
  Events["AssistantMessageEventStream"]

  Caller --> Stream
  Caller --> Models
  Stream --> Registry
  Registry --> Provider
  Provider --> Transform
  Provider --> Validation
  Provider --> OAuth
  Provider --> API
  API --> Provider
  Provider --> Events
```

这张图里最关键的设计点有三个：

1. 顶层入口非常薄，只做分发，不做 provider 逻辑。
2. 真正复杂的兼容工作下沉在 provider 实现和 `transformMessages()`。
3. 输出统一成 `AssistantMessageEventStream`，上层只消费事件，不消费各家 SDK 原始对象。

## 3. 最重要的抽象

### 3.1 `Api`、`Provider`、`Model`

`packages/ai` 把“品牌”和“调用协议”拆开了：

- `provider`: 逻辑来源，例如 `anthropic`、`openai`、`google`
- `api`: 具体协议实现，例如 `anthropic-messages`、`openai-responses`
- `model`: 具体模型实例，带上 `baseUrl`、能力、价格、上下文上限

这样做的价值是：

- 一个 provider 可以对应多个 API
- 自定义 provider 可以复用已有 API
- 模型元数据和底层协议都能独立扩展

例如：

- `openai` 既可能走 `openai-responses`，也可能走 `openai-completions`
- `github-copilot` 的部分模型会映射到 `anthropic-messages`，部分映射到 OpenAI 协议
- `openrouter`、`vLLM`、`LiteLLM` 这类兼容层可以直接复用 OpenAI-compatible 实现

### 3.2 `Context` 和 `Message`

统一上下文结构只有三件事：

- `systemPrompt`
- `messages`
- `tools`

消息类型也只保留三种真正会发给模型的角色：

- `user`
- `assistant`
- `toolResult`

这和上层 `AgentMessage` 的设计不同。`packages/ai` 只保留模型真正能理解的核心消息抽象。

### 3.3 `AssistantMessageEventStream`

这是整个包最重要的统一输出。无论底层 provider 是 SSE、WebSocket、SDK callback 还是 HTTP chunked stream，最后都必须归一到这组事件：

- `start`
- `text_start` / `text_delta` / `text_end`
- `thinking_start` / `thinking_delta` / `thinking_end`
- `toolcall_start` / `toolcall_delta` / `toolcall_end`
- `done`
- `error`

配套的 `EventStream` 还提供了 `.result()`，所以调用方可以同时获得：

- 过程事件
- 最终完整 `AssistantMessage`

这使得 UI、agent runtime、日志系统都不必知道底层 provider 的流协议差异。

## 4. 顶层入口为什么很薄

`src/stream.ts` 几乎只做一件事：按 `model.api` 找到 provider，然后转发调用。

```mermaid
flowchart LR
  Call["streamSimple(model, context, options)"] --> Resolve["resolveApiProvider(model.api)"]
  Resolve --> Provider["provider.streamSimple(...)"]
  Provider --> Stream["AssistantMessageEventStream"]
```

四个公开入口的职责是：

- `stream()`: 使用 provider-specific options，返回事件流
- `complete()`: 基于 `stream()` 收敛成最终消息
- `streamSimple()`: 使用统一 `SimpleStreamOptions`
- `completeSimple()`: 基于 `streamSimple()` 收敛成最终消息

这层越薄越好，因为一旦把 provider 逻辑掺进来，整个包的扩展点就会变硬。

## 5. API 注册表和 provider 机制

### 5.1 注册表是什么

`src/api-registry.ts` 维护了一张 `api -> provider implementation` 的映射表。

provider 注册时会被包装，确保：

- `model.api` 和 provider 声明的 `api` 必须匹配
- `stream` 和 `streamSimple` 都通过统一签名暴露
- 可以通过 `sourceId` 成组注销某批 provider

这让 `packages/ai` 同时支持：

- 内置 provider
- 测试期 provider override
- 上层动态注册自定义 API provider

### 5.2 内置 provider 的注册

`src/providers/register-builtins.ts` 在模块加载时自动注册内置 provider。

当前内置注册包括：

- `anthropic-messages`
- `openai-completions`
- `mistral-conversations`
- `openai-responses`
- `azure-openai-responses`
- `openai-codex-responses`
- `google-generative-ai`
- `google-gemini-cli`
- `google-vertex`
- `bedrock-converse-stream`

### 5.3 为什么 Bedrock 是 lazy load

Bedrock provider 没有在默认路径直接静态引入，而是延迟加载。

原因很实际：

- AWS 依赖更重
- 不是所有运行环境都需要 Bedrock
- 默认启动路径不应该被冷门 provider 拖慢

所以 Bedrock 走的是：

1. 先注册一个 lazy wrapper
2. 真正调用时再动态加载模块
3. 加载失败就生成一个标准化 `error` 事件和 error message

这说明 provider 注册表不只是一张函数表，它还承担了“把复杂依赖隔离到按需路径”的责任。

## 6. `streamSimple()` 到 provider-specific options 的映射

### 6.1 为什么要有 `SimpleStreamOptions`

如果让上层直接面对所有厂商的 reasoning 参数，上层会马上被 provider 差异污染：

- OpenAI 用 `reasoning_effort`
- Anthropic 用 `thinkingEnabled` / `thinkingBudgetTokens`
- Google 用 `thinking.enabled` / `budgetTokens`

所以 `SimpleStreamOptions` 提供一个统一入口：

- `reasoning`
- `thinkingBudgets`
- `temperature`
- `maxTokens`
- `sessionId`
- `headers`
- `metadata`

### 6.2 映射策略

`src/providers/simple-options.ts` 做了两个基础工作：

1. 把共用字段构造成 provider 基础 options
2. 把统一 reasoning level 映射到 provider 需要的 token budget 或 effort

里面有几个值得注意的实现点：

- `xhigh` 在不支持的 provider 上会被降到 `high`
- thinking budget 会和 `model.maxTokens` 一起重新计算，避免“思考预算把输出 token 全吃光”
- base options 会把 `apiKey`、`sessionId`、`headers`、`onPayload`、`metadata` 这些统一透传给 provider

这意味着 `streamSimple()` 不是弱化版接口，而是“跨 provider 的稳定语义层”。

## 7. provider 实现必须完成什么

一个 provider 文件真正要做的事通常有四步：

1. 把统一 `Context` 转成该厂商接受的 payload
2. 把工具 schema 转成该厂商的 tool/function 格式
3. 解析流式响应，重建 `AssistantMessage`
4. 把厂商事件翻译成统一事件流

也就是说，provider 不是简单“包一下 SDK”，而是一个完整的协议适配器。

对于上层来说，provider 必须满足两个契约：

- 输入契约：接受统一 `Model + Context + Options`
- 输出契约：产生统一 `AssistantMessageEventStream`

## 8. 跨 provider handoff 为什么复杂

这部分是 `packages/ai` 最容易被低估的设计点。

一个会话里如果从 Claude 切到 GPT，再切到 Gemini，历史里会混进：

- 不同 provider 的 thinking block
- 不同格式的 tool call ID
- 不同 provider 特有的签名字段
- 中途 aborted/error 的不完整 assistant message

这时不能把历史原样重放给下一个 provider，否则很容易触发 API 校验错误。

### 8.1 `transformMessages()` 的职责

`src/providers/transform-messages.ts` 专门解决这个问题。它做的事包括：

- 同模型重放时保留 thinking block 和签名，支持真正的多轮连续性
- 跨模型重放时，把 thinking 转成普通 text，避免 provider-specific thinking 格式污染
- 丢弃 redacted/opaque thinking，除非还是同一个模型
- 规范化 tool call ID，解决 OpenAI 长 ID 与 Anthropic 短 ID 规则不兼容的问题
- 为 orphaned tool call 自动补 synthetic tool result，满足 provider 对 tool-use 成对出现的要求
- 跳过 `error` / `aborted` assistant message，避免把不完整回合再次喂给模型

### 8.2 这套转换的意义

它让 `Context` 真正具备这几个性质：

- 可序列化
- 可持久化
- 可跨 provider 迁移
- 可在失败或中断后继续

如果没有这一层，`packages/agent` 的 continue、上层的 model switch、session 恢复都会脆弱很多。

## 9. 工具调用和参数校验

### 9.1 统一工具抽象

`packages/ai` 的 `Tool` 只定义：

- `name`
- `description`
- `parameters`（TypeBox schema）

它不关心工具怎么执行。执行是上层 `packages/agent` 的职责。

### 9.2 为什么 `packages/ai` 还提供参数校验

虽然工具执行在上层，但 schema 校验必须和工具定义同层。

`src/utils/validation.ts` 使用 AJV 做这些事：

- 按 TypeBox schema 校验参数
- 支持类型 coercion
- 统一错误格式
- 允许上层把错误回传给模型，让模型自我纠正参数

这里还有一个很实际的妥协：

- 浏览器扩展环境受 CSP 限制，AJV 可能无法工作
- 此时会跳过校验，直接信任模型输出

这说明 `packages/ai` 的设计不是只追求“最严格”，而是同时考虑不同运行环境下的可运行性。

## 10. 模型目录不是手写常量

### 10.1 运行时模型视图

`src/models.ts` 暴露了几个关键函数：

- `getModel(provider, modelId)`
- `getProviders()`
- `getModels(provider)`
- `calculateCost(model, usage)`
- `supportsXhigh(model)`
- `modelsAreEqual(a, b)`

这层看起来像静态 registry，但背后依赖的是 `models.generated.ts`。

### 10.2 生成脚本做了什么

`scripts/generate-models.ts` 会从多个外部来源抓取模型元数据，再生成 `src/models.generated.ts`。

可以从脚本里看出几个设计原则：

- 只收录支持 tool calling 的模型
- 同一 provider 下按模型 ID 去重
- 会对部分上游错误元数据做修正或补丁
- 某些 provider 采用显式静态补充列表，而不是完全依赖上游目录

这说明 `packages/ai` 的模型目录并不是“纯手工维护”，而是“自动拉取 + 本地修正 + 统一生成”的混合模式。

## 11. 认证模型

### 11.1 这一层负责什么，不负责什么

`packages/ai` 只负责“如何从环境或 OAuth helper 拿到调用所需凭证”，不负责凭证持久化。

例如：

- `getEnvApiKey()`：从已知环境变量推断 provider 凭证
- `oauth.ts`：导出 OAuth 登录、刷新和 token 处理能力

真正的 `auth.json` 存储、锁、优先级控制在 `packages/coding-agent` 里。

### 11.2 `getEnvApiKey()` 的特点

它不是机械地查一个 env map，还处理了 provider-specific 逻辑：

- `anthropic` 优先 `ANTHROPIC_OAUTH_TOKEN`
- `github-copilot` 会回退到 `GH_TOKEN` / `GITHUB_TOKEN`
- `google-vertex` 不用 API key，而是检查 ADC + project + location
- `amazon-bedrock` 也不是固定 key，而是检测 AWS 多种 credential 来源

也就是说，这个函数返回的并不总是“真正 API key”，有时只是“当前环境已可认证”的哨兵值。

## 12. 浏览器、Node 和代理场景

从源码里可以看出，`packages/ai` 明确考虑了多运行环境：

- `env-api-keys.ts` 避免在浏览器环境里硬依赖 Node builtins
- Bedrock 明确不适合浏览器直接使用
- `stream` 接口本身不假设一定运行在 Node
- OAuth 能力从主入口拆到 `@mariozechner/pi-ai/oauth`

因此这个包适合作为：

- Node 端直接调模型的底座
- 浏览器侧通过显式传入 `apiKey` 的轻量调用层
- 上层代理模式的消息协议层

## 13. 对上层的真实价值

`packages/ai` 给上层真正提供的是三件事：

1. 稳定的模型与消息抽象
2. 稳定的事件流语义
3. 稳定的跨 provider 重放语义

有了这三件事，上层 `packages/agent` 才能把注意力放在：

- 回合控制
- 工具执行
- session 与 UI

而不是每接一个 provider 就重写一遍整条链路。

## 14. 维护者视角的排障地图

遇到问题时，可以先看这些文件：

- 顶层调度/入口问题：`src/stream.ts`, `src/api-registry.ts`
- provider 注册或懒加载问题：`src/providers/register-builtins.ts`
- 消息跨 provider 重放异常：`src/providers/transform-messages.ts`
- 工具参数校验问题：`src/utils/validation.ts`
- 模型目录或价格问题：`src/models.ts`, `scripts/generate-models.ts`
- 环境认证问题：`src/env-api-keys.ts`, `src/oauth.ts`

## 15. 推荐阅读顺序

如果你准备深入这个包，建议按这个顺序读：

1. `README.md`
2. `src/types.ts`
3. `src/stream.ts`
4. `src/api-registry.ts`
5. `src/providers/register-builtins.ts`
6. `src/providers/simple-options.ts`
7. `src/providers/transform-messages.ts`
8. `src/models.ts`
9. `src/env-api-keys.ts`
10. `scripts/generate-models.ts`

一句话总结：

`packages/ai` 的核心价值不是“支持很多 provider”，而是把 provider 差异压平到统一事件流、统一消息抽象和统一跨 provider 重放语义之下。
