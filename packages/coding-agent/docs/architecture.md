# `packages/coding-agent` 深入设计

这份文档只关注 `packages/coding-agent`。目标不是重复 CLI 用法，而是解释它如何把 `pi-ai`、`pi-agent-core`、session tree、资源系统、扩展系统和多种交互模式装配成一个可用产品。

## 1. 这个包在 monorepo 里的角色

可以把 `packages/coding-agent` 理解成“产品编排层”。

它自己不实现底层模型协议，也不直接实现 agent turn loop，而是负责：

- 把配置、认证、模型、资源和会话恢复成一套运行时状态
- 把 `Agent` 包成面向产品需求的 `AgentSession`
- 把 session、compaction、fork/tree、bash、slash commands、extensions 接到同一个外观接口
- 把同一个核心运行时接到 interactive、print、RPC 三种宿主模式

从分层上看，它正好夹在 `packages/agent` 和具体 UI/模式之间。

```mermaid
flowchart TB
  CLI["cli.ts / main.ts"]
  SDK["createAgentSession()"]
  Session["AgentSession"]
  Agent["pi-agent-core Agent"]
  Loop["agentLoop"]
  AI["pi-ai"]
  Store["SessionManager"]
  Resources["DefaultResourceLoader"]
  Models["ModelRegistry + AuthStorage"]
  Ext["ExtensionRunner"]
  Modes["Interactive / Print / RPC"]

  CLI --> SDK
  SDK --> Resources
  SDK --> Models
  SDK --> Store
  SDK --> Session
  Session --> Agent
  Agent --> Loop
  Loop --> AI
  Session --> Ext
  Session --> Store
  Modes --> Session
```

## 2. 运行时装配

### 2.1 启动链路

启动入口主要在 `src/cli.ts` 和 `src/main.ts`。它们完成参数解析后，会把工作交给 `src/core/sdk.ts` 的 `createAgentSession()`。

`createAgentSession()` 做的是“把静态配置装配成可运行对象”：

1. 创建或接入 `SettingsManager`
2. 创建 `AuthStorage`
3. 创建 `ModelRegistry`
4. 创建 `DefaultResourceLoader` 并触发资源扫描
5. 选择或恢复 session 文件
6. 从 session 中恢复 model / thinking level
7. 创建 `Agent`
8. 创建 `AgentSession`
9. 根据 mode 把交互层绑定到 `AgentSession`

这里的核心判断是：哪些状态属于“全局配置”，哪些状态属于“当前会话”。

- `AuthStorage`、`ModelRegistry`、用户级资源属于跨 session 的环境能力
- `SessionManager`、`leafId`、当前 branch、compaction 历史属于会话态
- `AgentSession` 把两边桥接起来

### 2.2 为什么 `createAgentSession()` 值得单独看

很多系统把“读配置”和“跑业务”揉在一起，但这里是分开的：

- `main.ts` 决定模式和输入来源
- `sdk.ts` 决定运行时对象图
- `agent-session.ts` 决定产品层行为

这让后续嵌入 SDK、做 RPC 模式、做新宿主时不需要复制整个启动逻辑。

## 3. `AgentSession` 是产品层中枢

`AgentSession` 是整个包最核心的对象。它可以理解成一个 runtime facade。

它统一负责：

- 收到用户 prompt 后如何排队、预处理、扩展和下发
- session 怎么持久化
- 当前 model / thinking level 如何切换
- 什么时候 compaction
- 错误是否自动重试
- 用户 `!bash` 如何执行和入上下文
- session switch / fork / tree navigation
- extension API 如何接入
- system prompt 如何动态重建

`Agent` 在这里更像“纯运行引擎”，`AgentSession` 才是“真正的产品运行时”。

## 4. Prompt 到响应的主链路

### 4.1 正常执行时序

```mermaid
sequenceDiagram
  participant UI as InteractiveMode/Caller
  participant Session as AgentSession
  participant Ext as ExtensionRunner
  participant Agent as Agent
  participant Loop as agentLoop
  participant AI as pi-ai
  participant Tools as Tool Executor
  participant Store as SessionManager

  UI->>Session: prompt(text, options)
  Session->>Session: flush pending bash / expand prompt template / build context
  Session->>Ext: emit input / before_agent_start / context
  Session->>Session: rebuild system prompt
  Session->>Agent: prompt(messages)
  Agent->>Loop: _runLoop()
  Loop->>AI: streamSimple(model, context)
  AI-->>Loop: assistant stream events
  Loop-->>Agent: message_start/update/end
  Loop->>Tools: execute tool calls
  Tools-->>Loop: tool results
  Loop-->>Agent: turn_end / agent_end
  Agent-->>Session: runtime events
  Session->>Store: append entries / persist state
  Session-->>UI: session events
```

### 4.2 关键分层点

这条链路里有几个刻意保留的边界：

- `InteractiveMode` 不直接操作 `Agent`
- `AgentSession` 不直接实现 provider 协议
- `agentLoop` 不知道 session 文件如何存
- `SessionManager` 不知道 TUI、工具、provider 或 slash commands

这样每一层都只负责一件事：

- 模式层负责交互
- 产品层负责工作流
- runtime 层负责多轮 turn
- 存储层负责树形历史

## 5. Session 设计

### 5.1 为什么是 append-only tree

对编码 agent 来说，线性会话不够用。常见操作包括：

- 回到旧节点重新提问
- 从某个节点分出一个新分支
- 对失败分支做总结后回主线
- 保留完整历史但只给模型看“摘要 + 最新上下文”

`SessionManager` 因此使用：

- `parentId` 表达树结构
- `leafId` 表达当前活跃路径
- JSONL 追加写入表达不可变历史

### 5.2 session 文件长什么样

简化后的结构如下：

```json
{"type":"session","id":"sess_1","version":3,"timestamp":"2026-03-06T10:00:00.000Z","cwd":"/repo"}
{"id":"u1","parentId":null,"type":"message","timestamp":"2026-03-06T10:00:05.000Z","message":{"role":"user","content":"解释这个仓库"}}
{"id":"a1","parentId":"u1","type":"message","timestamp":"2026-03-06T10:00:08.000Z","message":{"role":"assistant","content":"..."}}
{"id":"m1","parentId":"a1","type":"model_change","timestamp":"2026-03-06T10:01:00.000Z","modelId":"claude-sonnet"}
{"id":"c1","parentId":"m1","type":"compaction","timestamp":"2026-03-06T10:10:00.000Z","summary":"前文摘要","firstKeptEntryId":"a1"}
```

这里的 entry 分成三类：

- 会进入 LLM 上下文的 entry：`message`、`compaction`、`branch_summary`、`custom_message`
- 会影响运行状态但不直接进上下文的 entry：`model_change`、`thinking_level_change`、`session_info`
- 只做扩展持久化的 entry：`custom`、`label`

### 5.3 `buildSessionContext()` 的作用

`SessionManager` 不会把文件原样交给模型。它会根据当前 `leafId`：

1. 从叶子往上回溯当前 branch
2. 识别 `compaction` 节点
3. 把 `compaction.summary` 注入成上下文摘要
4. 从 `firstKeptEntryId` 开始保留较新的原始消息
5. 把 `custom_message` 转成普通 user message

所以 session 文件是“完整历史”，模型上下文是“按当前 branch 解析出来的视图”。

### 5.4 fork 和 tree navigation 的区别

- `fork(entryId)` 会生成新的 session 文件
- tree navigation 仍停留在同一个 session 文件里，只是移动当前 `leafId`

这两个能力都来自同一个树结构，只是作用域不同：

- fork 用于“导出一条新会话”
- tree 用于“在当前会话内部回退和跳转”

## 6. Compaction 与自动重试

### 6.1 compaction 的真实语义

compaction 不是删除历史，而是把一段旧上下文折叠成显式 entry。

结果有两层：

- 存储层保留完整 session tree 和 compaction 节点
- 推理层只看到“summary + 保留区间的新消息”

这让 compaction 具备两个特点：

- 可以被审计
- 可以参与后续分支和恢复逻辑

### 6.2 自动重试如何和 compaction 配合

`AgentSession` 在 `agent_end` 后会看两类问题：

1. 可重试错误，例如过载、限流、网络异常、5xx
2. 上下文溢出

两者处理方式不同：

- 普通可重试错误走指数退避自动重试
- 上下文溢出优先走 compact，再触发一次恢复性重试

设计重点在于：context overflow 不是当成“普通失败”，而是被视为“上下文结构需要重写”的信号。

### 6.3 为什么这两件事放在 `AgentSession`

因为它们都依赖产品层语义：

- retry 需要知道用户看到了什么事件、是否允许后台等待、何时发 UI 状态
- compaction 需要知道 session tree、模型上下文上限、branch 历史和扩展钩子

这不是底层 `Agent` 或 `SessionManager` 单独能决定的。

## 7. 资源系统与 system prompt 组装

### 7.1 资源系统要解决什么问题

`pi-coding-agent` 不把行为只写在一份固定系统提示词里，而是允许运行时组合：

- `AGENTS.md` / `CLAUDE.md`
- `SYSTEM.md`
- `APPEND_SYSTEM.md`
- skills
- prompt templates
- themes
- extensions

`DefaultResourceLoader` 会在启动和 `/reload` 时重新扫描这套资源视图。

### 7.2 system prompt 不是全文拼接

`buildSystemPrompt()` 的策略比较克制：

- 直接注入默认系统提示
- 只列出当前启用工具及其 prompt guideline
- 注入当前时间、工作目录、项目上下文文件
- 对 skills 只暴露 `name/description/location`

skill 的正文不默认进上下文，而是让模型按需去读 skill 文件。这是为了控制 token 成本，也减少无关噪音。

### 7.3 为什么要保留 `AGENTS.md` 的祖先目录扫描

它让规则具备层级性：

- 全局目录可以放通用规则
- monorepo 根目录可以放仓库级规则
- 子项目目录可以放子模块规则

最终行为不是来自“一份神秘 prompt”，而是来自路径层级上的可解释组合。

## 8. 扩展系统

### 8.1 扩展能做什么

扩展不是单纯加几个工具。它可以：

- 注册工具
- 注册命令
- 注册快捷键
- 注册 CLI flag
- 注册自定义消息 renderer
- 注册或覆盖 provider
- 订阅输入、上下文、工具、session 生命周期事件

### 8.2 扩展运行的两个阶段

扩展系统实际上有两个阶段：

1. 加载阶段
2. 绑定阶段

加载阶段里，extension factory 只是在共享 runtime 上注册资源和 handler。等 `AgentSession.bindExtensions()` 之后：

- `ExtensionRunner.bindCore()` 把真正的 session actions、context actions 绑定进去
- 启动期排队的 provider registration 被冲刷进 `ModelRegistry`
- 后续再调用 `registerProvider()` 就会立即生效

这让扩展既能参与启动时装配，也能参与运行时动态变更。

### 8.3 扩展能在哪些点干预默认行为

常用拦截点包括：

- `input`: 改写用户输入，或直接声明已处理
- `context`: 改写本轮发给模型的 `AgentMessage[]`
- `before_agent_start`: 注入自定义消息或替换 system prompt
- `tool_call`: 阻止某个工具调用
- `tool_result`: 改写工具结果
- `session_before_compact`: 取消或自定义 compaction
- `session_before_tree`: 自定义 branch summary
- `resources_discover`: 注入新的 skill/prompt/theme 路径

从维护角度看，这意味着出现“奇怪行为”时，不能只查 core 代码，也要先看当前 extension 是否在改输入、改上下文或改工具结果。

## 9. 认证、模型和 provider 装配

### 9.1 `ModelRegistry` 做什么

`ModelRegistry` 把三类东西统一起来：

- 内置模型
- `models.json` 里的自定义模型或 provider override
- extension 动态注册的 provider

它不只是模型列表，还负责：

- 解析 provider 级别的 `baseUrl` / `headers` / `apiKey`
- 将 OAuth provider 接到模型系统
- 为运行时提供“当前模型能否真的调用”的判断

### 9.2 `AuthStorage` 的优先级

provider 调用前，`AuthStorage` 会按固定优先级找 credential：

1. CLI runtime override
2. `auth.json` API key
3. `auth.json` OAuth 凭证
4. env var
5. `models.json` fallback resolver

其中 OAuth 刷新使用文件锁，目的是避免多个 `pi` 实例同时刷新同一份 token。

### 9.3 为什么认证和模型要分开

因为“模型是什么”和“凭证从哪里来”是两个变化频率不同的问题：

- 模型元数据会随 provider、pricing、baseUrl、compat 变化
- 凭证会随运行环境、登录状态、命令行参数变化

拆开之后：

- model selection 更稳定
- auth resolution 更可替换
- 自定义 provider 更容易接入

## 10. 模式适配层

`packages/coding-agent` 最后会把同一个会话核心接到不同宿主：

- interactive mode
- print mode
- RPC mode

它们共享：

- `AgentSession`
- `SessionManager`
- `ModelRegistry`
- `ResourceLoader`
- 扩展系统

不同点主要在交互能力：

- interactive mode 有完整 TUI、selector、editor、footer、overlay
- print mode 更接近一次性执行
- RPC mode 面向程序调用

这也是为什么扩展 UI context 是一组抽象接口，而不是直接暴露 TUI 组件实现。

## 11. 维护者视角的排障地图

遇到不同类型的问题，可以先看这些文件：

- 启动阶段出问题：`src/main.ts`, `src/core/sdk.ts`
- 模型找不到或 provider 行为异常：`src/core/model-registry.ts`, `src/core/auth-storage.ts`
- prompt 不符合预期：`src/core/system-prompt.ts`, `src/core/resource-loader.ts`
- 会话恢复、fork、tree 出错：`src/core/session-manager.ts`, `src/core/agent-session.ts`
- 工具执行或工具渲染异常：`src/core/tools/*`, `src/core/extensions/*`
- 输入队列、自动重试、compaction 异常：`src/core/agent-session.ts`
- 界面问题：`src/modes/interactive/interactive-mode.ts`

## 12. 推荐配套阅读

如果你已经读完这份文档，接着建议看这些专项文档：

- `docs/session.md`
- `docs/tree.md`
- `docs/compaction.md`
- `docs/extensions.md`
- `docs/skills.md`
- `docs/models.md`
- `docs/prompt-templates.md`
- `docs/tui.md`

一句话总结：

`packages/coding-agent` 的本质不是“一个 CLI”，而是一层把 agent runtime、树形 session、动态资源、扩展系统和多宿主交互模式装配到一起的产品运行时。
