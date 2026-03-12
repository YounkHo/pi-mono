# Pi Monorepo Onboarding Guide

这份文档面向第一次接手 `pi-mono` 的维护者。目标是用最短路径建立三个认知：

1. 仓库分层是什么
2. 一次请求是怎么穿过这些层的
3. 出问题时该先看哪一层

配套总览见 `ARCHITECTURE_OVERVIEW.md`，`packages/coding-agent` 的细节见 `packages/coding-agent/docs/architecture.md`。

如果你要按层深入，建议对应阅读：

- `packages/ai/docs/architecture.md`
- `packages/agent/docs/architecture.md`
- `packages/coding-agent/docs/architecture.md`

## 1. 用一句话理解仓库

`pi-mono` 是一个以统一 LLM 接口和 agent runtime 为底座、以 `packages/coding-agent` 为产品编排层、再向终端、Web、Slack 和远程模型基础设施扩展的 monorepo。

## 2. 第一张图：仓库分层

```mermaid
flowchart TB
  subgraph Foundation["Foundation"]
    AI["packages/ai\n统一 provider / model / stream"]
  end

  subgraph Runtime["Runtime"]
    Agent["packages/agent\nAgent state + turn loop + tool execution"]
  end

  subgraph Product["Product Orchestration"]
    Coding["packages/coding-agent\nsessions + resources + extensions + modes"]
  end

  subgraph Hosts["Hosts"]
    TUI["packages/tui\nterminal UI"]
    Web["packages/web-ui\nbrowser UI"]
    Mom["packages/mom\nSlack bot"]
    Pods["packages/pods\nGPU pod / vLLM tooling"]
  end

  AI --> Agent
  AI --> Coding
  AI --> Web
  AI --> Mom
  Agent --> Coding
  Agent --> Web
  Agent --> Mom
  Agent --> Pods
  TUI --> Coding
```

这张图要记住的不是“谁 import 谁”，而是职责边界：

- `packages/ai` 统一模型调用
- `packages/agent` 统一 agent 回合和工具执行
- `packages/coding-agent` 统一产品层工作流
- 其他包多数是宿主或适配层

## 3. 第二张图：最关键的运行链路

```mermaid
flowchart LR
  Input["用户输入 / CLI / RPC"] --> Main["main.ts"]
  Main --> SDK["createAgentSession()"]
  SDK --> Resources["DefaultResourceLoader"]
  SDK --> Models["AuthStorage + ModelRegistry"]
  SDK --> Sessions["SessionManager"]
  SDK --> Runtime["AgentSession"]
  Runtime --> Prompt["buildSystemPrompt + buildSessionContext + convertToLlm"]
  Runtime --> Agent["Agent"]
  Agent --> Loop["agentLoop"]
  Loop --> LLM["pi-ai streamSimple()"]
  LLM --> Provider["Anthropic/OpenAI/Google/..."]
  Loop --> Tools["built-in tools + extension tools"]
  Runtime --> UI["InteractiveMode / Print / RPC"]
```

如果你只能记一条主线，就记这条：

`main.ts -> createAgentSession() -> AgentSession -> Agent -> agentLoop -> pi-ai`

## 4. 第三张图：启动和恢复时序

```mermaid
sequenceDiagram
  participant User as User
  participant Main as main.ts
  participant SDK as createAgentSession()
  participant Auth as AuthStorage
  participant Models as ModelRegistry
  participant Loader as DefaultResourceLoader
  participant Store as SessionManager
  participant Session as AgentSession
  participant Mode as InteractiveMode/Print/RPC

  User->>Main: 启动 pi
  Main->>SDK: createAgentSession(options)
  SDK->>Auth: 初始化凭证存储
  SDK->>Models: 加载内置模型 + models.json + provider overrides
  SDK->>Loader: 扫描 resources
  SDK->>Store: 打开或创建 session
  Store-->>SDK: 恢复已保存 model/thinking/leaf
  SDK->>Session: 创建产品层 runtime
  Main->>Mode: 进入具体模式
  Mode->>Session: 绑定 UI / command / extension context
```

这一步里最常见的维护问题有三类：

- 资源没有被发现
- session 恢复到了意外的 model
- extension 在启动期改写了 provider 或命令集合

## 5. 第四张图：一次带工具调用的 prompt

```mermaid
sequenceDiagram
  participant UI as InteractiveMode
  participant Session as AgentSession
  participant Ext as ExtensionRunner
  participant Agent as Agent
  participant AL as agentLoop
  participant AI as pi-ai
  participant Tool as Tool Executor
  participant Store as SessionManager

  UI->>Session: prompt("修复这个 bug")
  Session->>Ext: input / before_agent_start
  Session->>Session: rebuild system prompt + resolve context
  Session->>Agent: prompt(messages)
  Agent->>AL: run
  AL->>AI: streamSimple()
  AI-->>AL: text/toolcall/thinking events
  AL->>Ext: tool_call hooks
  AL->>Tool: executeToolCalls()
  Tool-->>AL: tool results
  AL->>Ext: tool_result hooks
  AL-->>Agent: assistant + tool result messages
  Agent-->>Session: message events
  Session->>Store: append JSONL entries
  Session-->>UI: rerender
```

排查这条链路时，可以按层切开：

- 输入没生效：先看 `input` extension hook 和 slash command 处理
- system prompt 不对：看 `resource-loader.ts` 和 `system-prompt.ts`
- 工具参数怪异：看 `agent-loop.ts` 和扩展 tool hook
- 会话历史异常：看 `session-manager.ts`

## 6. 第五张图：session tree、fork 和 compaction

```mermaid
flowchart TD
  H["session header"] --> U1["u1 user"]
  U1 --> A1["a1 assistant"]
  A1 --> U2["u2 user"]
  U2 --> A2["a2 assistant"]
  A2 --> C1["c1 compaction\nsummary + firstKeptEntryId"]
  C1 --> U3["u3 user"]
  U3 --> A3["a3 assistant"]
  U2 --> B1["fork / branch"]
  B1 --> BA["branch_summary"]
```

这个设计有三个重要后果：

1. 历史是不可变的，所有变化都以新 entry 追加
2. 当前 branch 只是 `leafId` 所指向的视图
3. compaction 是一等历史节点，不是黑盒缓存

这也是为什么这个仓库支持：

- `/tree`
- `/fork`
- branch summary 返回
- 基于摘要的上下文缩减

## 7. 第六张图：资源和扩展如何注入行为

```mermaid
flowchart LR
  Global["~/.pi/*"] --> Loader["DefaultResourceLoader"]
  Project["./.pi/*"] --> Loader
  Ancestors["ancestor AGENTS.md / CLAUDE.md"] --> Loader
  CLI["CLI resource paths"] --> Loader
  Ext["extensions -> resources_discover"] --> Loader

  Loader --> Skills["skills"]
  Loader --> Prompts["prompt templates"]
  Loader --> Themes["themes"]
  Loader --> Context["AGENTS / SYSTEM / APPEND_SYSTEM"]
  Loader --> Runtime["AgentSession / InteractiveMode"]
```

从维护角度，资源问题通常不是“文件没写”，而是这些原因之一：

- 路径没被纳入扫描范围
- 同名资源被更高优先级资源覆盖
- 扩展在运行时又注入了一个同名资源
- 项目级 `SYSTEM.md` 覆盖了全局系统提示

## 8. 维护者的源码阅读顺序

第一轮建议只读这些文件：

1. `README.md`
2. `ARCHITECTURE_OVERVIEW.md`
3. `packages/ai/docs/architecture.md`
4. `packages/agent/docs/architecture.md`
5. `packages/coding-agent/docs/architecture.md`
6. `packages/coding-agent/src/main.ts`
7. `packages/coding-agent/src/core/sdk.ts`
8. `packages/coding-agent/src/core/agent-session.ts`
9. `packages/coding-agent/src/core/session-manager.ts`
10. `packages/agent/src/agent.ts`
11. `packages/agent/src/agent-loop.ts`
12. `packages/ai/src/stream.ts`

第二轮按专题读：

- provider / auth：`packages/ai/src/*`, `packages/coding-agent/src/core/model-registry.ts`, `auth-storage.ts`
- session / compaction：`packages/coding-agent/src/core/session-manager.ts`, `docs/tree.md`, `docs/compaction.md`
- extensions：`packages/coding-agent/src/core/extensions/*`, `docs/extensions.md`
- UI：`packages/tui/src/tui.ts`, `packages/coding-agent/src/modes/interactive/interactive-mode.ts`

## 9. 出问题时先看哪

| 现象 | 先看哪一层 | 关键文件 |
| --- | --- | --- |
| 模型不存在、provider 401、OAuth 异常 | 模型与认证层 | `packages/coding-agent/src/core/model-registry.ts`, `packages/coding-agent/src/core/auth-storage.ts`, `packages/ai/src/stream.ts` |
| prompt 规则不对、skills 没生效 | 资源与 prompt 层 | `packages/coding-agent/src/core/resource-loader.ts`, `system-prompt.ts` |
| 工具没有执行或结果被改写 | agent / extension 层 | `packages/agent/src/agent-loop.ts`, `packages/coding-agent/src/core/extensions/*` |
| 分支、恢复、compaction 异常 | session 层 | `packages/coding-agent/src/core/session-manager.ts`, `agent-session.ts` |
| TUI 刷新、选择器、输入法问题 | UI 层 | `packages/tui/src/tui.ts`, `packages/coding-agent/src/modes/interactive/interactive-mode.ts` |

## 10. 十条心智模型

1. `packages/ai` 输出的是统一事件流，不是原始 SDK 响应。
2. `packages/agent` 是通用 turn runner，不知道 TUI 和 session 文件。
3. `packages/coding-agent` 是产品编排层，不是底层模型层。
4. `AgentSession` 是产品层中枢。
5. session 是树，不是线性聊天记录。
6. `leafId` 决定当前 branch 视图。
7. compaction 是显式历史节点。
8. resources 决定行为，prompt 只是资源组合后的结果。
9. extensions 可以改输入、改上下文、改工具、改 provider。
10. 调问题时，先判断它属于哪一层，再看对应文件。

如果把这十条记住，基本就能在仓库里快速定位问题了。
