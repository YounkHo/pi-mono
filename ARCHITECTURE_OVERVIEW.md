# Pi Monorepo 架构概览

这份文档面向想快速建立整体认知、并继续深入源码的维护者或贡献者。目标不是重复各包 README 的使用说明，而是解释这个 monorepo 的分层结构、运行时链路、核心抽象以及关键设计选择。

## 配套文档

如果你需要继续往下读，建议配合下面几份文档：

- `ARCHITECTURE_ONBOARDING.md`: 图解版上手文档，适合第一次接触仓库时快速建立路径感
- `packages/ai/docs/architecture.md`: `packages/ai` 的深入设计文档，专门解释统一模型接入层
- `packages/agent/docs/architecture.md`: `packages/agent` 的深入设计文档，专门解释通用 agent runtime
- `packages/coding-agent/docs/architecture.md`: `packages/coding-agent` 的深入设计文档，专门解释产品层运行时的装配与实现细节

## 1. 项目定位

`pi-mono` 是一个围绕“LLM + 工具调用 + 可扩展交互界面”构建的 monorepo。它不是单一产品，而是一组可以组合使用的能力层：

- `packages/ai`: 统一多家 LLM provider 的调用接口
- `packages/agent`: 通用 agent runtime，负责 LLM 回合、工具执行和事件流
- `packages/coding-agent`: 面向终端编码场景的 CLI/TUI harness
- `packages/tui`: 终端 UI 渲染框架
- `packages/web-ui`: 浏览器端 chat UI / artifact UI
- `packages/mom`: 把 coding agent 接到 Slack 的机器人
- `packages/pods`: 面向 GPU pod 和 vLLM 部署的管理工具

从依赖关系看，这个仓库基本遵循“底层能力 -> 通用 runtime -> 具体产品”的方向。

## 2. 核心设计目标

从源码可以看出，这个项目长期坚持以下设计方向：

1. 统一抽象不同模型和 provider 的差异。
2. 把“Agent 的回合控制”和“具体 UI / 产品形态”解耦。
3. 把会话历史当作可分叉、可压缩、可恢复的树，而不是简单线性聊天记录。
4. 把技能、提示模板、扩展、主题、项目约束文件都视为运行时资源动态加载。
5. 在不把核心做重的前提下，允许产品层按需扩展。

这也是为什么 `pi-coding-agent` 本身并不内建很多“固定工作流”，而是把大量能力开放给 `extensions`、`skills` 和配置系统。

## 3. 分层总览

```mermaid
flowchart TB
  AI["packages/ai\n统一模型/Provider 流式接口"]
  Agent["packages/agent\nAgent loop / tool execution / event stream"]
  TUI["packages/tui\nTerminal UI"]
  Coding["packages/coding-agent\nCLI / TUI / sessions / resources"]
  Web["packages/web-ui\nWeb chat UI / artifacts"]
  Mom["packages/mom\nSlack bot"]
  Pods["packages/pods\nGPU pod / vLLM 管理"]

  AI --> Agent
  AI --> Coding
  AI --> Web
  AI --> Mom

  Agent --> Coding
  Agent --> Web
  Agent --> Mom
  Agent --> Pods

  TUI --> Coding
  Coding --> Mom
```

### 分层理解

- `packages/ai` 是统一模型接入层。
- `packages/agent` 是与 UI 无关的 agent runtime。
- `packages/coding-agent` 是“终端编码助手产品层”。
- `packages/tui` 只关心终端渲染，不关心 LLM。
- `packages/web-ui` 把 agent runtime 接到浏览器组件体系。
- `packages/mom` 把同一套 runtime 接到 Slack。
- `packages/pods` 不是聊天产品，而是为 agent 工作负载准备远程模型服务。

## 4. 各包职责与关键入口

| 包 | 角色 | 关键文件 |
| --- | --- | --- |
| `packages/ai` | 统一 provider API、模型列表、认证接入、标准化流事件 | `src/stream.ts`, `src/providers/register-builtins.ts`, `src/types.ts` |
| `packages/agent` | Agent 状态、消息队列、工具执行、回合控制 | `src/agent.ts`, `src/agent-loop.ts`, `src/types.ts` |
| `packages/coding-agent` | CLI 启动、会话管理、系统提示拼装、扩展/技能/主题加载、交互模式 | `src/main.ts`, `src/core/sdk.ts`, `src/core/agent-session.ts`, `src/core/session-manager.ts`, `src/modes/interactive/interactive-mode.ts` |
| `packages/tui` | 终端组件树、增量渲染、overlay、输入和光标定位 | `src/tui.ts`, `src/components/*` |
| `packages/web-ui` | Web components 聊天界面、Artifact 面板、浏览器端存储和工具渲染 | `src/ChatPanel.ts`, `src/components/*`, `src/storage/*`, `src/tools/*` |
| `packages/mom` | Slack 事件接入、workspace 持久化、Sandbox 和工具代理 | `src/main.ts`, `src/agent.ts`, `src/slack.ts`, `src/context.ts`, `src/store.ts` |
| `packages/pods` | Pod 配置、SSH、模型启动、vLLM 参数管理 | `src/cli.ts`, `src/commands/*`, `src/config.ts`, `src/ssh.ts` |

## 5. 最重要的抽象

### 5.1 `Model` / `Api` / `Provider`

`packages/ai` 把“模型是谁”和“它通过什么 API 调用”拆开：

- `provider`: 品牌或来源，例如 `anthropic`、`openai`、`google`
- `api`: 实际协议或实现，例如 `anthropic-messages`、`openai-responses`
- `model`: 具体模型元数据，包括 `id`、`contextWindow`、`reasoning`、`input`、`cost`

这使得：

- 同一 provider 可以挂不同 API
- 自定义 provider 可以复用已支持 API
- 上层代码几乎不直接处理各厂商 SDK 差异

### 5.2 `AssistantMessageEventStream`

`packages/ai` 的关键输出不是“某家 SDK 的原始响应”，而是统一事件流：

- `start`
- `text_start` / `text_delta` / `text_end`
- `thinking_start` / `thinking_delta` / `thinking_end`
- `toolcall_start` / `toolcall_delta` / `toolcall_end`
- `done`
- `error`

上层 UI 和 agent runtime 都围绕这套事件工作，因此 provider 可以替换，UI 不需要跟着改。

### 5.3 `AgentMessage` vs LLM `Message`

`packages/agent` 和 `packages/coding-agent` 区分两类消息：

- `AgentMessage`: 运行时内部消息，允许有自定义角色
- `Message`: 真正发给 LLM 的消息

例如 `packages/coding-agent/src/core/messages.ts` 里定义了：

- `bashExecution`
- `custom`
- `branchSummary`
- `compactionSummary`

这些都不是原生 LLM message role，但可以在真正调用模型前转换成普通 `user` 消息文本。这样系统既保留内部状态的表达力，又不污染底层 LLM 接口。

### 5.4 `SessionEntry` 树

`packages/coding-agent` 的 session 不是简单数组，而是 append-only tree。

每个 entry 都有：

- `id`
- `parentId`
- `timestamp`
- `type`

常见类型包括：

- `message`
- `thinking_level_change`
- `model_change`
- `compaction`
- `branch_summary`
- `custom`
- `custom_message`
- `label`
- `session_info`

当前活跃会话位置由 `leafId` 决定。通过移动 `leafId`，系统就能在不改历史的情况下实现：

- `/tree`
- `/fork`
- branch 回退
- summary-based branch return

### 5.5 运行时资源

`pi-coding-agent` 把下面这些都当成“资源”统一加载：

- `AGENTS.md` / `CLAUDE.md`
- `SYSTEM.md`
- `APPEND_SYSTEM.md`
- skills
- prompt templates
- themes
- extensions

这些资源由 `DefaultResourceLoader` 统一扫描和去重，再参与系统提示词构建或 UI 初始化。

### 5.6 资源发现顺序与来源

`DefaultResourceLoader` 不是简单“读几个固定目录”，而是在启动和 `/reload` 时重建一张运行时资源视图。

可以把来源分成五类：

1. 内置或 package manager 解析出的资源。
2. 用户目录下的资源，通常位于 `~/.pi/` 或 agent 目录。
3. 当前项目下 `.pi/` 目录中的资源。
4. CLI 显式传入的临时资源路径。
5. extensions 通过 `resources_discover` 事件动态贡献的资源路径。

其中有几个实现细节比较关键：

- `AGENTS.md` / `CLAUDE.md` 会先读全局目录，再从文件系统根一路扫描到当前 `cwd`，因此 prompt 中拿到的是“全局约束 + 祖先目录约束 + 当前项目约束”。
- `SYSTEM.md` 和 `APPEND_SYSTEM.md` 采用“项目优先、全局兜底”的查找方式；也就是说，项目里的 `.pi/SYSTEM.md` 会覆盖全局 `SYSTEM.md`。
- skills、prompts、themes、extensions 都会做去重和冲突诊断，资源本身还会记录 `source/scope/origin` 元数据，便于界面或日志解释“它是从哪里来的”。
- extensions 不只是“额外加工具”，它们还能在运行时继续向资源系统增量注入 skill/prompt/theme 路径。

## 6. `pi-coding-agent` 的主运行链路

下面这条链路是仓库最核心的实现主线。

```mermaid
flowchart LR
  U["用户输入"] --> IM["InteractiveMode / CLI"]
  IM --> SDK["createAgentSession()"]
  SDK --> RL["ResourceLoader"]
  SDK --> MR["ModelRegistry"]
  SDK --> SS["SessionManager"]
  SDK --> AS["AgentSession"]
  AS --> SP["buildSystemPrompt + convertToLlm"]
  AS --> A["Agent"]
  A --> LOOP["agentLoop"]
  LOOP --> AI["pi-ai streamSimple()"]
  AI --> API["具体 Provider API"]
  API --> AI
  LOOP --> TOOL["工具执行"]
  TOOL --> LOOP
  LOOP --> A
  A --> AS
  AS --> SS
  AS --> IM
```

### 6.1 启动阶段

入口在 `packages/coding-agent/src/cli.ts` 和 `packages/coding-agent/src/main.ts`。

启动时主要做这些事：

1. 解析 CLI 参数。
2. 初始化 `SettingsManager`、`AuthStorage`、`ModelRegistry`。
3. 创建 `DefaultResourceLoader` 并扫描资源。
4. 提前加载 extensions，允许扩展 CLI flags 和 provider 注册。
5. 解析 model scope、session 选择、resume/fork 等状态。
6. 调用 `createAgentSession()`。
7. 根据模式进入：
   - `InteractiveMode`
   - print mode
   - RPC mode

### 6.2 `createAgentSession()` 做了什么

`packages/coding-agent/src/core/sdk.ts` 是从“配置世界”进入“运行时世界”的桥。

它负责：

- 选择或恢复 session
- 解析当前 model 和 thinking level
- 创建 `Agent`
- 创建 `AgentSession`
- 把 `ResourceLoader`、`ModelRegistry`、`SessionManager` 等依赖接起来

这里的关键点是：

- `Agent` 只关心 agent loop 和状态
- `AgentSession` 才负责产品层逻辑，例如 compaction、retry、bash、session switch、extensions

### 6.3 一次普通 prompt 的执行过程

当用户在 TUI 中提交消息时：

1. `InteractiveMode` 收到输入。
2. 调用 `AgentSession.prompt()`。
3. `AgentSession` 准备 next-turn context、系统提示、工具和队列状态。
4. `Agent.prompt()` 进入 `_runLoop()`。
5. `agentLoop()` 开始一个或多个 turn。
6. `agentLoop.streamAssistantResponse()` 调用 `pi-ai streamSimple()`。
7. 模型流式返回事件，转换为 `message_start/update/end`。
8. 如果出现 tool calls，`executeToolCalls()` 逐个执行工具。
9. tool result 被追加到上下文，下一轮 assistant 再继续。
10. `AgentSession` 接收事件并持久化到 `SessionManager`。
11. `InteractiveMode` 订阅这些事件并刷新 TUI。

### 6.4 认证与模型解析链路

模型选择成功后，请求并不会立刻直接打到 provider。中间还有一层认证解析链路：

1. `ModelRegistry` 负责给出“当前选中的模型”和它所属的 provider/api。
2. `AuthStorage` 负责解析这个 provider 的可用凭证。
3. `packages/ai` 再把模型和凭证映射成具体 provider 请求。

`AuthStorage.getApiKey()` 的优先级是明确编码过的：

1. CLI 运行时覆盖，例如 `--api-key`
2. `auth.json` 中保存的 API key
3. `auth.json` 中保存的 OAuth 凭证
4. 环境变量
5. 自定义 fallback resolver，例如 `models.json` 里定义的 provider key

这里最值得注意的是 OAuth 处理：

- token 过期时不会盲目刷新，而是通过带锁的 `auth.json` 访问来避免多个 `pi` 实例并发刷新。
- 如果本实例刷新失败，会重新读取磁盘，检查是不是另一个实例已经刷新成功。
- 认证层因此不只是“读配置”，而是一个带并发控制和自动恢复能力的凭证协调器。

## 7. `packages/ai`: 统一 LLM 接入层

### 7.1 入口非常薄

`packages/ai/src/stream.ts` 非常刻意地保持薄层：

- `stream()`
- `complete()`
- `streamSimple()`
- `completeSimple()`

它只做一件事：根据 `model.api` 找到 provider 实现，然后把请求转发出去。

这意味着：

- provider 差异不会泄漏到调用方
- 上层不需要知道具体 SDK
- 动态 provider 注册也很自然

### 7.2 provider 注册机制

`packages/ai/src/providers/register-builtins.ts` 在初始化时注册所有内置 API provider。

这个文件的价值在于把“统一接口”和“具体实现”绑定起来，例如：

- `anthropic-messages`
- `openai-completions`
- `openai-responses`
- `google-generative-ai`
- `google-gemini-cli`
- `google-vertex`
- `bedrock-converse-stream`

Bedrock 还做了 lazy load，避免默认启动路径被 AWS 依赖拖重。

### 7.3 模型列表与认证

`packages/ai` 本身维护内置 models，`packages/coding-agent` 再通过 `ModelRegistry` 叠加：

- `models.json` 中的自定义 provider
- provider 级别的 baseUrl / header / apiKey override
- OAuth provider 的动态注册

最终效果是：

- built-in 模型和自定义模型走同一套选择逻辑
- 认证方式可以来自 env、auth.json、runtime override
- extensions 可以动态注册 provider

## 8. `packages/agent`: 通用 agent runtime

### 8.1 `Agent` 是状态容器

`packages/agent/src/agent.ts` 中的 `Agent` 主要负责：

- 保存当前状态
- 暴露 `prompt()` / `continue()` / `abort()`
- 维护 steering queue 和 follow-up queue
- 把 `agentLoop` 产生的事件同步到内部 state

它不直接知道 TUI、Web UI、Slack，也不负责 session 文件格式。

### 8.2 `agentLoop` 是真正的回合调度器

`packages/agent/src/agent-loop.ts` 负责：

1. 把 `AgentMessage[]` 转成真正给 LLM 的 `Message[]`
2. 发起 assistant 流式响应
3. 解析 tool call
4. 校验工具参数
5. 执行工具
6. 把 tool result 再喂回模型
7. 处理 steering / follow-up

它本质上是一个“多轮 turn runner”。

### 8.3 为什么要分 `Agent` 和 `agentLoop`

这是一个很重要的解耦：

- `Agent` 负责长生命周期状态
- `agentLoop` 负责一次运行过程

这样更容易：

- 做 SDK 嵌入
- 做测试
- 换掉 streamFn
- 做浏览器代理或自定义 transport

## 9. `packages/coding-agent`: 产品层核心设计

### 9.1 `AgentSession` 是产品层中枢

`packages/coding-agent/src/core/agent-session.ts` 是整个项目最值得优先阅读的文件之一。

它统一协调：

- agent 事件订阅
- session 持久化
- model / thinking level 切换
- auto-compaction
- auto-retry
- bash 执行
- session switching / forking / tree navigation
- extensions 生命周期
- system prompt 组装

可以把它理解为“面向产品需求的 runtime facade”。

### 9.2 `SessionManager` 是 append-only tree store

`packages/coding-agent/src/core/session-manager.ts` 实现了几个关键思想：

1. 会话文件是 JSONL。
2. 历史是 append-only，不在原地改写过去的 entry。
3. 分支通过 `parentId` 和 `leafId` 表达。
4. `buildSessionContext()` 根据当前 branch 解析真正要发给模型的消息序列。
5. compaction 和 branch summary 不是外部缓存，而是 session 中的一等 entry。

这带来的结果是：

- 可追溯性很强
- `/tree` 和 `/fork` 很自然
- compaction 是显式历史，而不是黑盒
- session 可以恢复 model 和 thinking level

### 9.2.1 Session 文件结构示意

session 文件本质上是 JSONL。第一行是 header，后面每一行是一个 append-only entry。下面是简化示意，省略了部分可选字段：

```json
{"type":"session","id":"sess_1","version":3,"timestamp":"2026-03-06T10:00:00.000Z","cwd":"/repo"}
{"id":"u1","parentId":null,"type":"message","timestamp":"2026-03-06T10:00:05.000Z","message":{"role":"user","content":"解释这个仓库"}}
{"id":"a1","parentId":"u1","type":"message","timestamp":"2026-03-06T10:00:08.000Z","message":{"role":"assistant","content":"..."}}
{"id":"m1","parentId":"a1","type":"model_change","timestamp":"2026-03-06T10:01:00.000Z","modelId":"claude-sonnet"}
{"id":"c1","parentId":"m1","type":"compaction","timestamp":"2026-03-06T10:10:00.000Z","summary":"前文摘要","firstKeptEntryId":"a1"}
{"id":"b1","parentId":"c1","type":"branch_summary","timestamp":"2026-03-06T10:12:00.000Z","summary":"从失败分支返回主线时的总结"}
```

几个要点：

- header 记录 session 自身元信息，例如 `id`、`version`、`cwd`，新分叉 session 还会记录 `parentSession`。
- 真正当前所在分支不靠重写文件，而是由内存里的 `leafId` 指向某个 entry。
- `buildSessionContext()` 会沿着当前 `leafId` 回溯出一条有效路径，再把 `compaction`、`branch_summary`、`custom_message` 等 entry 转换成真正给模型的上下文。
- `custom` entry 只是扩展的持久化状态，不进入 LLM 上下文；`custom_message` 才会在上下文重建时转成 user message。

### 9.3 compaction 不是简单删历史

`AgentSession` 在 assistant turn 结束后会判断是否需要 compaction。

compaction 的语义不是“清空旧消息”，而是：

- 把较老上下文总结成一条 `compaction` entry
- 保留从 `firstKeptEntryId` 开始的较新上下文
- `buildSessionContext()` 在重建上下文时注入 summary message

因此：

- 模型看到的是“摘要 + 新消息”
- 文件里保留的是“完整树 + 历史摘要节点”

### 9.4 资源加载是产品的一部分

`packages/coding-agent/src/core/resource-loader.ts` 会加载：

- 用户级、项目级资源
- package 安装带来的资源
- CLI 显式传入的资源
- extensions runtime

它还会处理：

- 路径来源元数据
- 资源碰撞
- `AGENTS.md` / `CLAUDE.md` 的祖先目录扫描
- `SYSTEM.md` / `APPEND_SYSTEM.md`

这使得 `pi` 的“行为上下文”是动态组合的，而不是只来自一份系统提示词。

### 9.5 系统提示构建方式

`packages/coding-agent/src/core/system-prompt.ts` 组合了几种输入：

- 默认系统提示
- 当前启用工具清单
- prompt guidelines
- `AGENTS.md` / `CLAUDE.md`
- skills 描述列表
- 当前时间和 cwd
- 可选的自定义或追加系统提示

重点在于：

- skill 不会直接把全文塞进 prompt，只会把 `name/description/location` 放进 `<available_skills>`
- 需要时由模型自己读取 skill 文件
- 项目上下文来自层级扫描到的 `AGENTS.md`

这是一个比较节制的 prompt assembly 方案，避免默认把所有资源全文塞进上下文。

### 9.6 `InteractiveMode` 只负责交互，不主导业务

`packages/coding-agent/src/modes/interactive/interactive-mode.ts` 虽然很大，但职责相对清晰：

- 搭 TUI 组件树
- 处理键盘、slash commands、bash 前缀输入
- 订阅 `AgentSession` 事件并渲染
- 管理 overlays、状态区、footer、选择器

真正的业务逻辑大多仍然下沉在 `AgentSession`。

这是好事，因为：

- print mode / RPC mode 可以共享同一会话核心
- TUI 不会绑死运行时设计

### 9.7 扩展系统不只是“插件工具”

扩展系统的能力边界比普通插件系统更大。一个 extension 可以同时做这些事：

- 注册 LLM 可调用工具
- 注册 slash commands
- 注册键盘快捷键
- 注册 CLI flags
- 注册自定义消息渲染器
- 注册或覆盖 model provider
- 订阅运行时事件并干预默认流程

事件模型覆盖面很广，至少包括：

- 资源事件：`resources_discover`
- session 事件：`session_start`、`session_before_switch`、`session_before_fork`、`session_before_compact`、`session_before_tree`
- agent 事件：`context`、`before_agent_start`、`agent_start`、`turn_start`、`message_update`、`agent_end`
- 工具事件：`tool_call`、`tool_result`、`tool_execution_*`
- 输入事件：`input`
- 模型事件：`model_select`
- 用户 bash 事件：`user_bash`

这套设计的关键不是“事件很多”，而是每类事件都允许做有边界的干预：

- `input` 可以改写用户输入，或者直接声明“这次输入由扩展自己处理”。
- `context` 可以在真正发给模型前重写 `AgentMessage[]`。
- `before_agent_start` 可以注入自定义消息，甚至替换当前 turn 的 system prompt。
- `tool_call` 可以阻止某次工具调用。
- `tool_result` 可以改写工具返回内容和错误标记。
- `session_before_*` 事件可以取消 fork、switch、compact、tree navigation，或者提供自定义 summary/compaction 结果。

provider 注册也做了启动期和运行期两段式处理：

- extension 初始加载阶段调用 `registerProvider()` 时，注册动作会先进入 `pendingProviderRegistrations`。
- `ExtensionRunner.bindCore()` 后，这些 provider 会被一次性刷入 `ModelRegistry`。
- 绑定完成后，再调用 `registerProvider()` / `unregisterProvider()` 就会立即生效，不需要整次重启。

## 10. `packages/tui`: 终端 UI 的具体设计

`packages/tui/src/tui.ts` 的关键设计不是“组件化”，而是“差分渲染”。

它做了这些事：

- 维护组件树
- 渲染成字符串行数组
- 比较上一帧和当前帧
- 仅重绘变化行
- 必要时做全量重绘
- 用 synchronized output 降低闪烁

### 10.1 为什么值得注意

这个 TUI 不是简单 stdout 追加输出，而是一个真正的屏幕状态机。它还处理了：

- overlays
- cursor marker
- IME 光标定位
- 图片协议
- key release 事件

对 `pi-coding-agent` 这种复杂交互界面来说，这个层很关键，因为它决定了：

- 工具输出区域能否稳定更新
- 选择器和 overlay 能否共存
- 中文输入法候选框能否正确定位

## 11. `packages/web-ui`: 浏览器侧产品层

`packages/web-ui` 复用了 `pi-agent-core`，但换了表现层。

其核心组合方式是：

- `ChatPanel`: 高层容器
- `AgentInterface`: 消息列表、输入区、模型选择等聊天 UI
- `ArtifactsPanel`: HTML / SVG / Markdown / PDF 等 artifact 展示
- `IndexedDBStorageBackend`: 浏览器端存储

这说明整个项目的 agent runtime 并不依赖终端，TUI 只是其中一种宿主。

## 12. `packages/mom`: Slack 适配层

`packages/mom` 的本质是“把 coding-agent 的思路放进 Slack 工作空间”。

它做了几层适配：

- Slack Socket Mode 接入
- channel/workspace 级目录和历史文件
- sandbox 执行环境
- 附件下载与回填
- `log.jsonl` 与 `context.jsonl` 的双层历史

与 `pi-coding-agent` 的关系不是简单调用 CLI，而是复用其 runtime 能力和工具哲学。

## 13. `packages/pods`: 远程模型运行基础设施

`packages/pods` 虽然和聊天 UI 没直接关系，但它补上了另一个重要方向：

- 远程 GPU pod
- vLLM 部署
- 模型启动参数管理
- 通过 OpenAI-compatible endpoint 暴露模型

它相当于给上层 agent 产品提供“可控的自托管模型后端”。

## 14. 几个关键设计选择

### 14.1 为什么统一成事件流

如果上层直接依赖每家 SDK 的响应格式：

- UI 会和 provider 强耦合
- tool call streaming 很难统一
- thinking / usage / abort 语义会碎片化

统一事件流后，上层只关心标准事件。

### 14.2 为什么 session 用树

线性历史适合普通 chat，不适合编码 agent。

编码 agent 常见行为是：

- 回到过去某个点重试
- 派生多个解决方案
- 对失败分支做总结再回主线

树形 session 比线性 session 更贴近真实工作流。

### 14.3 为什么资源是动态加载

这和项目的产品哲学有关：核心最小化，能力外部化。

把技能、主题、扩展、项目规则做成资源，意味着：

- 不用改内核就能扩展行为
- 用户可以按项目覆盖默认行为
- 包安装和本地目录都能成为能力来源

### 14.4 为什么有 `AgentMessage -> Message` 转换层

因为产品层需要很多“内部消息”：

- bash 执行结果
- compaction summary
- branch summary
- extension 自定义消息

但 LLM 只认识有限角色。中间转换层让两边都保持干净。

## 15. 推荐阅读顺序

如果你刚接触这个仓库，推荐按下面顺序读源码：

1. `README.md`
2. `packages/coding-agent/README.md`
3. `packages/coding-agent/src/main.ts`
4. `packages/coding-agent/src/core/sdk.ts`
5. `packages/coding-agent/src/core/agent-session.ts`
6. `packages/coding-agent/src/core/session-manager.ts`
7. `packages/agent/src/agent.ts`
8. `packages/agent/src/agent-loop.ts`
9. `packages/ai/src/stream.ts`
10. `packages/ai/src/providers/register-builtins.ts`
11. `packages/tui/src/tui.ts`

如果你关心某个专项：

- 模型/provider: 先看 `packages/ai`
- 会话树/恢复机制: 先看 `SessionManager`
- 交互模式和界面: 先看 `InteractiveMode` 和 `pi-tui`
- 扩展机制: 先看 `AgentSession`、`ResourceLoader`、`packages/coding-agent/examples/extensions`
- Web 接入: 先看 `packages/web-ui/src/ChatPanel.ts`
- Slack 接入: 先看 `packages/mom/src/main.ts`

## 16. 一个维护者视角的总结

如果只用一句话概括这个项目：

`pi-mono` 是一个以统一 LLM 接口和 agent runtime 为底座、以树形会话和动态资源系统为核心特征、能同时支撑终端、Web、Slack 和远程模型基础设施的多产品 monorepo。

如果只抓最核心的三条设计线：

1. `pi-ai` 统一 provider 差异。
2. `pi-agent-core` 统一 agent turn 与工具执行。
3. `pi-coding-agent` 用树形 session、动态资源和可扩展 UI 把这些能力产品化。
