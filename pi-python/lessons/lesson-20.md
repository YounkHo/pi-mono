# Lesson 20: 交互模式 - REPL

## 课程概述

本课是整个项目的**集成层** -- 我们要把前面所有课程构建的组件串联起来，实现一个完整的交互式 REPL（Read-Eval-Print Loop）。这是用户与 coding agent 交互的主要界面：用户输入消息，agent 调用 LLM 和工具处理请求，结果流式渲染到终端。

pi-mono 中的交互模式实现在 `packages/coding-agent/src/modes/interactive/interactive-mode.ts`，这是整个项目最大的单文件（2000+ 行），包含了丰富的 UI 组件和事件处理逻辑。但我们不需要复现所有细节 -- 我们会使用 `rich` 和 `prompt_toolkit` 来简化 UI 层，聚焦于核心的事件驱动架构。

完成本课后，你将掌握：
- REPL 主循环的完整生命周期：输入 -> Agent -> 流式输出 -> 渲染
- 事件驱动 UI 更新的设计模式
- 如何用 Python 生态的 `rich` 和 `prompt_toolkit` 替代自建 TUI

**前置知识**：Lesson 08-12（Agent 运行时）、Lesson 13-15（TUI 组件）。

**产出文件**：`pi_coding/interactive.py`

---

## 架构图

交互模式的数据流是一个清晰的单向管道：

```
              ┌──────────────────────────────────────────────────┐
              │                   InteractiveMode                │
              │                                                  │
  User ──> [ Input (prompt_toolkit) ]                            │
              │         │                                        │
              │         ▼                                        │
              │   AgentSession.prompt(message)                   │
              │         │                                        │
              │         ▼                                        │
              │     Agent.prompt()                               │
              │         │                                        │
              │    ┌────┴────┐                                   │
              │    ▼         ▼                                   │
              │  LLM     Tools                                   │
              │    │         │                                    │
              │    └────┬────┘                                   │
              │         │                                        │
              │         ▼                                        │
              │   Events (AgentEvent)                            │
              │         │                                        │
              │         ▼                                        │
              │   [ UI Renderer (rich.live + rich.markdown) ]    │
              │         │                                        │
              │         ▼                                        │
  Terminal <── Rendered Output                                   │
              └──────────────────────────────────────────────────┘
```

这里有两个核心设计决策：

**1. AgentSession 是中间层**。InteractiveMode 不直接调用 Agent，而是通过 AgentSession。AgentSession 在 Agent 之上封装了会话持久化、自动压缩、模型管理等逻辑。这种分层让 print mode、RPC mode 等不同运行模式可以复用同一套会话管理逻辑。

**2. 事件驱动解耦**。Agent 运行时通过事件（`AgentEvent`）向上报告状态变化，InteractiveMode 订阅这些事件并渲染 UI。Agent 本身不知道也不关心是交互模式还是打印模式在消费它的输出。

---

## TS 源码导读

### AgentSession -- 中间层

源文件：`packages/coding-agent/src/core/agent-session.ts`

AgentSession 的核心职责：
- 包装 `agent.prompt()` 调用，在前后做额外处理（扩展 prompt template、附加图片等）
- 订阅 Agent 事件，做会话持久化（将消息写入 JSONL 文件）
- 管理自动压缩：当上下文窗口接近满时自动触发压缩
- 管理模型切换、thinking level 切换

最关键的方法是 `prompt()`：

```typescript
// AgentSession.prompt() -- 简化版
async prompt(text: string, options?: PromptOptions): Promise<void> {
    // 1. 扩展 prompt template（例如 /commit 命令）
    if (options?.expandPromptTemplates !== false) {
        text = expandPromptTemplate(text, this._resourceLoader);
    }

    // 2. 构建消息内容（可能包含图片）
    const content = options?.images
        ? [{ type: "text", text }, ...options.images]
        : text;

    // 3. 调用 agent.prompt()
    await this.agent.prompt(content);

    // 4. 等待可能的自动重试
    await this._waitForRetry();
}
```

### InteractiveMode -- 事件处理

源文件：`packages/coding-agent/src/modes/interactive/interactive-mode.ts`

InteractiveMode 在 `init()` 中订阅 Agent 事件：

```typescript
private subscribeToAgent(): void {
    this.unsubscribe = this.session.subscribe(async (event) => {
        await this.handleEvent(event);
    });
}
```

`handleEvent` 是一个巨大的 switch-case，处理每种事件类型：

```typescript
private async handleEvent(event: AgentSessionEvent): Promise<void> {
    this.footer.invalidate();

    switch (event.type) {
        case "agent_start":
            // 显示 loading 动画
            this.loadingAnimation = new Loader(this.ui, ...);
            this.statusContainer.addChild(this.loadingAnimation);
            break;

        case "message_start":
            if (event.message.role === "user") {
                // 在聊天区域显示用户消息
                this.addMessageToChat(event.message);
            } else if (event.message.role === "assistant") {
                // 创建流式渲染组件
                this.streamingComponent = new AssistantMessageComponent(...);
                this.chatContainer.addChild(this.streamingComponent);
            }
            break;

        case "message_update":
            // 更新流式渲染内容（Markdown 增量渲染）
            if (this.streamingComponent) {
                this.streamingComponent.updateContent(event.message);
            }
            break;

        case "tool_execution_start":
            // 创建工具执行显示组件
            const component = new ToolExecutionComponent(toolName, args);
            this.pendingTools.set(toolCallId, component);
            break;

        case "tool_execution_end":
            // 更新工具执行结果
            const tool = this.pendingTools.get(toolCallId);
            tool.setResult(result);
            break;

        case "agent_end":
            // 停止 loading 动画，恢复输入焦点
            this.loadingAnimation.stop();
            break;
    }
    this.ui.requestRender();
}
```

### 主循环

交互模式的主循环非常简洁：

```typescript
async run(): Promise<void> {
    await this.init();

    // 处理初始消息（如 pi "help me with..."）
    if (initialMessage) {
        await this.session.prompt(initialMessage);
    }

    // 主循环
    while (true) {
        const userInput = await this.getUserInput();
        try {
            await this.session.prompt(userInput);
        } catch (error) {
            this.showError(error.message);
        }
    }
}
```

注意 `session.prompt()` 是阻塞的 -- 它等到 Agent 完全处理完一个请求（包括所有工具调用）才返回。在此期间，事件通过订阅回调驱动 UI 更新。

---

## 事件驱动 UI 更新

Agent 事件到 UI 更新的映射���系如下：

| AgentEvent 类型 | UI 行为 |
|---|---|
| `agent_start` | 显示 spinner/loading 动画 |
| `message_start` (user) | 渲染用户消息气泡 |
| `message_start` (assistant) | 创建 Markdown 渲染区域 |
| `message_update` | 增量更新 Markdown 内容 |
| `message_end` | 完成渲染，冻结组件 |
| `tool_execution_start` | 显示"正在执行工具..."面板 |
| `tool_execution_update` | 更新工具执行进度 |
| `tool_execution_end` | 显示工具执行结果 |
| `turn_end` | 一轮工具调用结束 |
| `agent_end` | 停止 loading，恢复输入焦点 |

这种设计的好处是 **Agent 运行时和 UI 完全解耦**。相同的 Agent 可以驱动交互式 TUI、打印模式、Web UI 或 RPC 接口，只需要不同的事件消费者。

在我们的 Python 实现中，我们用 `rich` 的 `Console` 和 `Live` 来消费这些事件。这比 pi-mono 自建的 TUI 框架简单得多，但足以展示核心概念。

---

## 简化策略

pi-mono 的 TUI 是自建的差分渲染引擎（参见 Lesson 13-15），但 Python 生态有成熟的替代品：

| pi-mono 组件 | Python 替代 | 用途 |
|---|---|---|
| `TUI` (差分渲染器) | `rich.console.Console` | 终端输出 |
| `Markdown` 组件 | `rich.markdown.Markdown` | Markdown 渲染 |
| `Loader` 组件 | `rich.spinner.Spinner` | 加载动画 |
| `Container` 布局 | `rich.panel.Panel` | 内容分组 |
| `Editor` 组件 | `prompt_toolkit` | 多行输入 |
| `Live` 实时更新 | `rich.live.Live` | 流式内容更新 |

`rich.live.Live` 是关键 -- 它提供了一个可以原地更新的渲染区域，完美适配流式 Markdown 渲染场景。`prompt_toolkit` 则提供了专业的终端输入，支持多行编辑、历史记录和自动补全。

---

## Python 骨架代码

```python
"""
pi_coding/interactive.py

交互模式 REPL -- 串联 Agent、LLM、工具和终端 UI。

用 rich 做渲染，prompt_toolkit 做输入。
"""

from __future__ import annotations

import sys
from dataclasses import dataclass, field
from typing import Any, Callable

from rich.console import Console
from rich.live import Live
from rich.markdown import Markdown
from rich.panel import Panel
from rich.spinner import Spinner
from rich.text import Text

from prompt_toolkit import PromptSession
from prompt_toolkit.history import FileHistory
from prompt_toolkit.formatted_text import HTML

from pi_agent.agent import Agent, AgentEvent
from pi_agent.types import AgentMessage
from pi_coding.session import AgentCodingSession


# ============================================================================
# 事件渲染器 -- 将 AgentEvent 映射为终端输出
# ============================================================================

class EventRenderer:
    """将 Agent 事件渲染到终端。

    职责：
    - 维护当前的 Live 渲染上下文（用于流式 Markdown）
    - 跟踪进行中的工具执行
    - 格式化不同类型的消息
    """

    def __init__(self, console: Console) -> None:
        self.console = console
        self._live: Live | None = None
        self._streaming_text: str = ""
        self._pending_tools: dict[str, dict[str, Any]] = {}
        self._spinner_active: bool = False

    def handle_event(self, event: AgentEvent) -> None:
        """根据事件类型分发到具体处理方法。"""
        event_type = event["type"]
        handler = getattr(self, f"_on_{event_type}", None)
        if handler:
            handler(event)

    # -- Agent 生命周期 --

    def _on_agent_start(self, event: AgentEvent) -> None:
        """Agent 开始处理，显示 spinner。"""
        # TODO: 使用 rich.spinner.Spinner 显示 "Working..." 动画
        # 提示：可以用 self.console.status("Working...") 或手动管理 spinner
        self._spinner_active = True
        pass

    def _on_agent_end(self, event: AgentEvent) -> None:
        """Agent 处理完成，停止 spinner，清理状态。"""
        # TODO: 停止 spinner，关闭任何活跃的 Live 上下文
        self._spinner_active = False
        self._stop_live()
        self.console.print()  # 空行分隔

    # -- 消息生命周期 --

    def _on_message_start(self, event: AgentEvent) -> None:
        """消息开始。根据 role 决定渲染策略。"""
        message = event["message"]
        role = message["role"]

        if role == "user":
            self._render_user_message(message)
        elif role == "assistant":
            # TODO: 启动 Live 上下文，准备流式渲染 Markdown
            # 提示：
            #   self._streaming_text = ""
            #   self._live = Live(..., console=self.console, ...)
            #   self._live.start()
            pass

    def _on_message_update(self, event: AgentEvent) -> None:
        """流式更新 -- 增量渲染 assistant 消息。"""
        if not self._live:
            return

        message = event["message"]
        # TODO: 从 message["content"] 中提取文本，累加到 self._streaming_text
        # 然后调用 self._live.update(Markdown(self._streaming_text))
        # 提示：content 是列表，每个元素有 type 字段
        #   text_parts = []
        #   for block in message.get("content", []):
        #       if block["type"] == "text":
        #           text_parts.append(block["text"])
        #   self._streaming_text = "\n".join(text_parts)
        #   self._live.update(Markdown(self._streaming_text))
        pass

    def _on_message_end(self, event: AgentEvent) -> None:
        """消息结束，冻结渲染。"""
        message = event["message"]
        if message["role"] == "assistant":
            self._stop_live()

    # -- 工具执行生命周期 --

    def _on_tool_execution_start(self, event: AgentEvent) -> None:
        """工具开始执行，显示工具名和参数摘要。"""
        tool_call_id = event["toolCallId"]
        tool_name = event["toolName"]
        args = event["args"]

        # TODO: 记录 pending tool，渲染工具执行面板
        # 提示：
        #   self._pending_tools[tool_call_id] = {"name": tool_name, "args": args}
        #   summary = self._format_tool_args(tool_name, args)
        #   self.console.print(Panel(summary, title=f"Tool: {tool_name}", ...))
        pass

    def _on_tool_execution_end(self, event: AgentEvent) -> None:
        """工具执行完成，显示结果。"""
        tool_call_id = event["toolCallId"]
        tool_name = event["toolName"]
        result = event.get("result", "")
        is_error = event.get("isError", False)

        # TODO: 移除 pending tool，渲染结果
        # 如果 is_error 为 True，用红色渲染
        # 截断过长的结果（例如超过 200 行）
        self._pending_tools.pop(tool_call_id, None)
        pass

    # -- 辅助方法 --

    def _render_user_message(self, message: AgentMessage) -> None:
        """渲染用户消息。"""
        content = message.get("content", "")
        if isinstance(content, str):
            text = content
        elif isinstance(content, list):
            text = " ".join(
                block.get("text", "") for block in content
                if block.get("type") == "text"
            )
        else:
            text = str(content)

        # 截断长消息的显示
        display_text = text if len(text) <= 200 else text[:200] + "..."
        self.console.print(
            Panel(display_text, title="You", border_style="blue")
        )

    def _format_tool_args(self, tool_name: str, args: dict[str, Any]) -> str:
        """格式化工具参数为可读摘要。"""
        if tool_name == "bash":
            return f"$ {args.get('command', '...')}"
        elif tool_name == "read":
            return f"Reading: {args.get('path', '...')}"
        elif tool_name == "edit":
            path = args.get("path", "...")
            return f"Editing: {path}"
        elif tool_name == "write":
            path = args.get("path", "...")
            return f"Writing: {path}"
        elif tool_name == "grep":
            pattern = args.get("pattern", "...")
            return f'Searching: "{pattern}"'
        else:
            import json
            return json.dumps(args, indent=2, ensure_ascii=False)[:500]

    def _stop_live(self) -> None:
        """安全停止 Live 渲染上下文。"""
        if self._live:
            try:
                self._live.stop()
            except Exception:
                pass
            self._live = None


# ============================================================================
# InteractiveMode -- REPL 主循环
# ============================================================================

class InteractiveMode:
    """交互式 REPL 模式。

    核心职责：
    1. 管理 prompt_toolkit 输入会话
    2. 将用户输入传给 AgentCodingSession
    3. 订阅 Agent 事件并渲染 UI
    """

    def __init__(
        self,
        session: AgentCodingSession,
        *,
        initial_message: str | None = None,
        history_file: str = "~/.pi_history",
    ) -> None:
        self.session = session
        self.console = Console()
        self.renderer = EventRenderer(self.console)
        self.initial_message = initial_message

        # TODO: 初始化 prompt_toolkit 的 PromptSession
        # 提示：
        #   self.prompt_session = PromptSession(
        #       history=FileHistory(os.path.expanduser(history_file)),
        #       multiline=False,
        #   )
        self.prompt_session: PromptSession | None = None
        pass

    def _subscribe_events(self) -> None:
        """订阅 AgentCodingSession 的事件。"""
        # TODO: 调用 session.subscribe()，将事件转发给 renderer
        # 提示：
        #   self.session.subscribe(self.renderer.handle_event)
        pass

    def _show_header(self) -> None:
        """显示启动头部信息。"""
        model = self.session.current_model
        model_name = f"{model.provider}/{model.id}" if model else "No model"
        self.console.print(
            Text.assemble(
                ("pi-coding", "bold cyan"),
                (" | Model: ", ""),
                (model_name, "green"),
            )
        )
        self.console.print(
            "Type your message. Press Ctrl+C to interrupt, Ctrl+D to exit.",
            style="dim",
        )
        self.console.print()

    async def _get_user_input(self) -> str:
        """获取用户输入。

        Returns:
            用户输入的文本，或空字符串。

        Raises:
            EOFError: 用户按 Ctrl+D 退出。
        """
        # TODO: 使用 prompt_toolkit 获取输入
        # 提示：
        #   result = await self.prompt_session.prompt_async(
        #       HTML("<b>&gt; </b>"),
        #   )
        #   return result.strip()
        raise NotImplementedError("Implement user input with prompt_toolkit")

    async def run(self) -> None:
        """运行 REPL 主循环。

        生命周期：
        1. 订阅事件
        2. 显示头部
        3. 处理初始消息（如果有）
        4. 进入主循环：输入 -> prompt -> 渲染 -> 输入
        """
        # 1. 订阅事件
        self._subscribe_events()

        # 2. 显示头部
        self._show_header()

        # 3. 处理初始消息
        if self.initial_message:
            try:
                await self.session.prompt(self.initial_message)
            except Exception as e:
                self.console.print(f"[red]Error: {e}[/red]")

        # 4. 主循环
        while True:
            try:
                user_input = await self._get_user_input()
                if not user_input:
                    continue

                # TODO: 处理斜杠命令（/exit, /model, /compact 等）
                # 提示：
                #   if user_input.startswith("/"):
                #       handled = await self._handle_slash_command(user_input)
                #       if handled:
                #           continue

                await self.session.prompt(user_input)

            except EOFError:
                # Ctrl+D 退出
                self.console.print("\n[dim]Goodbye.[/dim]")
                break
            except KeyboardInterrupt:
                # Ctrl+C 中断当前操作
                self.console.print("\n[yellow]Interrupted.[/yellow]")
                continue
            except Exception as e:
                self.console.print(f"[red]Error: {e}[/red]")

    async def _handle_slash_command(self, command: str) -> bool:
        """处理斜杠命令。返回 True 表示已处理。"""
        parts = command.split(maxsplit=1)
        cmd = parts[0].lower()
        arg = parts[1] if len(parts) > 1 else ""

        if cmd == "/exit" or cmd == "/quit":
            raise EOFError()

        elif cmd == "/model":
            # TODO: 切换模型
            # 提示：调用 self.session.set_model(arg) 或显示模型列表
            self.console.print("[yellow]Model switching not yet implemented.[/yellow]")
            return True

        elif cmd == "/compact":
            # TODO: 手动触发上下文压缩
            self.console.print("[yellow]Compaction not yet implemented.[/yellow]")
            return True

        elif cmd == "/clear":
            self.console.clear()
            return True

        elif cmd == "/help":
            self.console.print(Panel(
                "/exit    - Exit the REPL\n"
                "/model   - Switch model\n"
                "/compact - Compact context\n"
                "/clear   - Clear screen\n"
                "/help    - Show this help",
                title="Commands",
            ))
            return True

        return False  # 未识别的命令，作为普通消息发送


# ============================================================================
# 入口函数
# ============================================================================

async def run_interactive(
    session: AgentCodingSession,
    *,
    initial_message: str | None = None,
) -> None:
    """启动交互模式的便捷函数。"""
    mode = InteractiveMode(session, initial_message=initial_message)
    await mode.run()
```

---

## 练习题

### 练习 1：实现事件处理回调

补全 `EventRenderer` 中所有标记为 TODO 的方法。重点是：

1. `_on_agent_start`：使用 `rich.status` 或 `Spinner` 显示 loading 动画。注意 `rich.status` 会占用整行，需要在 agent_end 时停止。

2. `_on_message_start`（assistant 分支）：启动 `Live` 上下文。关键参数：
   ```python
   self._live = Live(
       Markdown(""),
       console=self.console,
       refresh_per_second=10,
       vertical_overflow="visible",
   )
   ```

3. `_on_message_update`：从事件的 `message["content"]` 列表中提取所有 `type == "text"` 的文本，拼接后用 `Markdown()` 渲染并调用 `self._live.update()`。

**验证方法**：创建一个 mock Agent，让它发出一系列事件，检查终端输出是否正确。

### 练习 2：实现工具执行显示

补全 `_on_tool_execution_start` 和 `_on_tool_execution_end`。要求：

1. 工具开始时，显示一个 `Panel`，标题为工具名，内容为参数摘要
2. 工具结束时，显示结果（成功用绿色边框，失败用红���边框）
3. 如果结果超过 200 行，截断并显示 `"... (truncated, N lines total)"`
4. bash 工具要特殊处理：显示命令和输出

**验证方法**：
```python
renderer = EventRenderer(Console())
renderer.handle_event({
    "type": "tool_execution_start",
    "toolCallId": "tc_1",
    "toolName": "bash",
    "args": {"command": "ls -la"},
})
renderer.handle_event({
    "type": "tool_execution_end",
    "toolCallId": "tc_1",
    "toolName": "bash",
    "result": "total 42\ndrwxr-xr-x ...",
    "isError": False,
})
```

### 练习 3：运行完整交互会话

1. 初始化 `prompt_toolkit.PromptSession`，支持文件历史
2. 实现 `_get_user_input` 方法
3. 实现斜杠命令处理（至少 /exit、/clear、/help）
4. 连接到真实 Agent，运行完整的交互会话

**验证方法**：
```bash
python -c "
import asyncio
from pi_coding.interactive import run_interactive
from pi_coding.session import AgentCodingSession

session = AgentCodingSession(model='claude-sonnet-4-20250514')
asyncio.run(run_interactive(session))
"
```

应该能看到：
- 启动头部（模型信息）
- 输入提示符
- 输入消息后看到 spinner -> 流式 Markdown 输出 -> 工具执行面板
- /help 显示命令列表
- Ctrl+D 退出

---

## 阶段验证

完成本课后，你应该拥有以下能力：

**第四阶段 -- 交互模式检查清单**：

- [ ] `EventRenderer` 能正确处理所有 Agent 事件类型
- [ ] 流式 Markdown 渲染工作正常（使用 `rich.live.Live`）
- [ ] 工具执行显示工具名、参数和结果
- [ ] `prompt_toolkit` 输入支持历史记录
- [ ] 斜杠命令可以处理 /exit、/clear、/help
- [ ] 完整的 REPL 循环可以与真实 LLM 交互

如果以上全部通过，恭喜 -- 你已经有了一个可工作的交互式 coding agent。

---

## 产出文件

| 文件 | 说明 |
|---|---|
| `pi_coding/interactive.py` | 交互模式 REPL，包含 EventRenderer 和 InteractiveMode |
