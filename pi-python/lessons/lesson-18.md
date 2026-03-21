# Lesson 18: AgentSession 编排层

## 课程概述

到目前为止，我们有了三个独立的组件：
- **Agent**（来自 `pi_agent`）-- 负责 LLM 交互和工具执行循环
- **SessionManager**（Lesson 17）-- 负责会话持久化和树结构管理
- **系统提示词构建器**（Lesson 16）-- 负责组装系统提示词

但这三者互不知道对方的存在。Agent 不知道消息要存到文件，SessionManager 不知道消息来自 LLM，系统提示词构建器不知道当前有哪些工具。**AgentSession** 就是把它们粘在一起的**编排层**（orchestration layer）。

本课我们将：
1. 阅读 `agent-session.ts` 的核心架构，理解事件驱动的持久化和自动压缩
2. 讨论编排层的设计理念
3. 用 Python 实现等价的 AgentSession

**前置知识**：Lesson 10-12（Agent 类、事件系统、工具），Lesson 16-17。

**产出文件**：`pi_coding/agent_session.py`

---

## TS 源码导读

源文件：`packages/coding-agent/src/core/agent-session.ts`（约 1400 行）

### 1. AgentSession 的职责

```typescript
export class AgentSession {
    readonly agent: Agent;
    readonly sessionManager: SessionManager;
    readonly settingsManager: SettingsManager;
    // ... 事件监听器、压缩状态、重试状态 ...
}
```

AgentSession 管理以下关切：
- **事件订阅与持久化**：监听 Agent 的事件，将消息写入 SessionManager
- **系统提示词管理**：构建和更新系统提示词
- **工具注册**：管理内置工具和扩展工具
- **自动压缩**：当上下文接近 token 上限时自动压缩
- **上下文溢出恢复**：当 LLM 返回溢出错误时，压缩并重试
- **模型切换**：在不同模型之间切换

### 2. 事件驱动的持久化

这是 AgentSession 最核心的设计。Agent 在执行过程中会发出事件流（`message_start`, `message_update`, `message_end`, `agent_end` 等）。AgentSession 订阅这些事件并自动持久化：

```typescript
constructor(config: AgentSessionConfig) {
    this.agent = config.agent;
    this.sessionManager = config.sessionManager;

    // 订阅 Agent 事件，内部处理
    this._unsubscribeAgent = this.agent.subscribe(this._handleAgentEvent);
}

private async _processAgentEvent(event: AgentEvent): Promise<void> {
    // 通知扩展
    await this._emitExtensionEvent(event);

    // 通知外部监听器
    this._emit(event);

    // 持久化：在 message_end 时将消息写入 SessionManager
    if (event.type === "message_end") {
        if (event.message.role === "custom") {
            this.sessionManager.appendCustomMessageEntry(
                event.message.customType, event.message.content,
                event.message.display, event.message.details,
            );
        } else if (
            event.message.role === "user" ||
            event.message.role === "assistant" ||
            event.message.role === "toolResult"
        ) {
            this.sessionManager.appendMessage(event.message);
        }
    }

    // 在 agent_end 时检查自动压缩
    if (event.type === "agent_end" && this._lastAssistantMessage) {
        await this._checkCompaction(this._lastAssistantMessage);
    }
}
```

关键点：**持久化发生在 `message_end` 而不是 `message_start`**。因为 `message_start` 时消息可能还不完整（assistant 消息是流式构建的），只有 `message_end` 时消息才是完整的。

### 3. prompt() -- 主入口

```typescript
async prompt(text: string, options?: PromptOptions): Promise<void> {
    // 1. 处理扩展命令
    // 2. 处理输入钩子
    // 3. 展开技能命令和提示模板
    // 4. 如果正在流式响应，排队（steer 或 followUp）
    // 5. 刷新待发送的 bash 消息
    // 6. 验证模型
    // 7. 更新系统提示词（附加扩展修改）
    // 8. 恢复会话上下文到 Agent
    // 9. 调用 agent.prompt(text, images)
    // 10. 等待可能的重试完成
}
```

步骤 8 是关键 -- 每次 prompt 之前，AgentSession 会从 SessionManager 恢复完整的消息历史到 Agent。这意味着 Agent 本身可以是无状态的（消息由 SessionManager 管理）。

### 4. 自动压缩

```typescript
private async _checkCompaction(assistantMessage: AssistantMessage): Promise<void> {
    // Case 1: 上下文溢出 -- LLM 返回了溢出错误
    if (isContextOverflow(assistantMessage, contextWindow)) {
        if (this._overflowRecoveryAttempted) {
            // 已经尝试过一次，放弃
            return;
        }
        this._overflowRecoveryAttempted = true;
        // 移除错误消息，压缩，重试
        this.agent.replaceMessages(messages.slice(0, -1));
        await this._runAutoCompaction("overflow", true);
        return;
    }

    // Case 2: 阈值压缩 -- 使用量超过阈值
    if (shouldCompact(usage, contextWindow, settings)) {
        await this._runAutoCompaction("threshold", false);
    }
}
```

两种触发方式：
- **溢出恢复**：LLM 已经报错了，必须压缩后重试。去掉错误消息，压缩历史，重新发送。
- **阈值预防**：还没报错，但用量已经接���上限（例如 80%），提前压缩以避免溢出。

### 5. 会话切换

```typescript
async switchSession(sessionFile: string | undefined): Promise<void> {
    // 1. 中止正在进行的操作
    this.agent.abort();
    // 2. 切换到新会话文件
    this.sessionManager.setSessionFile(sessionFile);
    // 3. 恢复上下文
    const context = this.sessionManager.buildSessionContext();
    this.agent.replaceMessages(context.messages);
    // 4. 恢复模型和思考级别
}
```

---

## 设计解析

### 为什么需要编排层？

如果没有 AgentSession，调用方需要手动协调：每次 LLM 返回消息后调用 `sessionManager.appendMessage()`，每次 prompt 前调用 `sessionManager.buildSessionContext()`，手动检测溢出并处理。这些逻辑如果分散在 UI 层，会导致严重的代码重复和逻辑遗漏。

AgentSession 的价值在于**关注点分离**：
- Agent 只关心 LLM 通信和工具执行
- SessionManager 只关心数据持久化和树结构
- AgentSession 负责协调两者，并处理横切关注点（压缩、重试、模型切换）

这种分层使得每个组件都可以独立测试和替换。例如，可以用 `SessionManager.in_memory()` 运行不持久化的 Agent，或者替换 Agent 实现而不影响持久化逻辑。

### 事件驱动 vs 直接调用

为什么用事件订阅而不是在 `agent.prompt()` 后直接保存？因为 Agent 的执行是**多轮**的 -- 一次 `prompt()` 可能触发多次工具调用，每次工具调用都会产生新的消息。事件驱动允许在每条消息完成时立即持久化，而不是等整个对话轮次结束。

---

## Python 骨架代码

```python
# pi_coding/agent_session.py
"""
AgentSession - Orchestration layer tying together Agent + SessionManager.

Responsibilities:
- Event-driven session persistence
- System prompt management
- Auto-compaction on context overflow
- Model and thinking level switching
- Session switching and branching
"""

from __future__ import annotations

import os
from dataclasses import dataclass, field
from typing import Any, Callable

# These would be imported from our pi_agent and pi_coding packages
# For now we use simplified stand-ins
from pi_agent.agent import Agent, AgentEvent
from pi_coding.session_manager import SessionManager, SessionContext
from pi_coding.system_prompt import BuildSystemPromptOptions, build_system_prompt


# ---------------------------------------------------------------------------
# Types
# ---------------------------------------------------------------------------

AgentSessionEventListener = Callable[["AgentSessionEvent"], None]

@dataclass
class AgentSessionEvent:
    """Wrapper for agent events with session-specific additions."""
    event: AgentEvent
    session_event_type: str | None = None  # e.g. "auto_compaction_start"


@dataclass
class AgentSessionConfig:
    """Configuration for AgentSession."""
    agent: Agent
    session_manager: SessionManager
    cwd: str
    context_files: list[dict[str, str]] = field(default_factory=list)
    selected_tools: list[str] | None = None
    custom_prompt: str | None = None


@dataclass
class PromptOptions:
    """Options for AgentSession.prompt()."""
    images: list[Any] | None = None
    streaming_behavior: str | None = None  # "steer" or "followUp"


# ---------------------------------------------------------------------------
# AgentSession
# ---------------------------------------------------------------------------

class AgentSession:
    """Orchestrates Agent + SessionManager + system prompt.

    Lifecycle:
    1. __init__: subscribe to agent events, build tools and system prompt
    2. prompt(): send user message -> agent processes -> events persist to session
    3. Events flow: message_end -> persist to SessionManager
    4. On context overflow: compact and retry
    5. dispose(): clean up subscriptions
    """

    def __init__(self, config: AgentSessionConfig) -> None:
        self.agent = config.agent
        self.session_manager = config.session_manager
        self._cwd = config.cwd
        self._context_files = config.context_files
        self._listeners: list[AgentSessionEventListener] = []
        self._overflow_recovery_attempted = False
        self._last_assistant_message: dict[str, Any] | None = None

        # Subscribe to agent events
        self._unsubscribe = self.agent.subscribe(self._handle_agent_event)

        # Build and set system prompt
        self._build_and_set_system_prompt(config)

    def _build_and_set_system_prompt(self, config: AgentSessionConfig) -> None:
        """Build the system prompt from config and set it on the agent."""
        from pi_coding.system_prompt import ContextFile

        context_files = [
            ContextFile(path=cf["path"], content=cf["content"])
            for cf in self._context_files
        ]

        options = BuildSystemPromptOptions(
            custom_prompt=config.custom_prompt,
            selected_tools=config.selected_tools,
            cwd=self._cwd,
            context_files=context_files,
        )

        prompt = build_system_prompt(options)
        self.agent.set_system_prompt(prompt)

    # ----- Event handling -----

    def subscribe(self, listener: AgentSessionEventListener) -> Callable[[], None]:
        """Subscribe to session events. Returns unsubscribe function."""
        self._listeners.append(listener)
        def unsub() -> None:
            if listener in self._listeners:
                self._listeners.remove(listener)
        return unsub

    def _emit(self, event: AgentSessionEvent) -> None:
        """Emit event to all listeners."""
        for listener in self._listeners:
            listener(event)

    def _handle_agent_event(self, event: AgentEvent) -> None:
        """Handle agent events: persist, check compaction, notify listeners.

        This is the core event handler. It should:
        1. Wrap the AgentEvent in an AgentSessionEvent
        2. Notify all external listeners
        3. On message_end: persist the message to SessionManager
        4. Track the last assistant message
        5. On agent_end: check if compaction is needed
        """
        # TODO: Implement event handling
        # Wrap and emit
        session_event = AgentSessionEvent(event=event)
        self._emit(session_event)

        # TODO: Handle message_end -> persist to SessionManager
        # if event.type == "message_end":
        #     msg = event.message
        #     if msg["role"] in ("user", "assistant", "toolResult"):
        #         self.session_manager.append_message(msg)
        #     Track last assistant message for compaction check

        # TODO: Handle agent_end -> check compaction
        # if event.type == "agent_end" and self._last_assistant_message:
        #     self._check_compaction(self._last_assistant_message)
        pass

    # ----- Prompt -----

    def prompt(self, text: str, options: PromptOptions | None = None) -> None:
        """Send a user message to the agent.

        Steps:
        1. Restore session context to agent (messages from SessionManager)
        2. Update system prompt if needed
        3. Call agent.prompt(text)
        4. Wait for completion (events will persist messages automatically)
        """
        # TODO: Implement prompt flow
        # Step 1: Restore context
        # context = self.session_manager.build_session_context()
        # self.agent.replace_messages(context.messages)

        # Step 2: Update system prompt if context changed
        # (for now, skip - system prompt set at init)

        # Step 3: Send to agent
        # self.agent.prompt(text)
        pass

    # ----- Compaction -----

    def _check_compaction(self, assistant_message: dict[str, Any]) -> None:
        """Check if compaction is needed after an agent turn.

        Two cases:
        1. Context overflow: LLM returned an overflow error
           -> Remove error message, compact, retry
        2. Threshold: usage exceeds threshold (e.g. 80% of context window)
           -> Compact proactively

        For simplicity in this skeleton, we only handle case 1.
        """
        # TODO: Implement overflow detection and recovery
        # Check if the assistant message has a stop_reason of "error"
        # and the error indicates context overflow.
        #
        # If overflow and not already attempted:
        #   1. Set _overflow_recovery_attempted = True
        #   2. Remove the error message from agent state
        #   3. Run compaction (call _run_compaction)
        #   4. Retry the last user message
        #
        # If overflow already attempted:
        #   Emit an error event and give up
        pass

    def _run_compaction(self) -> dict[str, Any] | None:
        """Run compaction: summarize old messages, keep recent ones.

        This is a simplified version. The real implementation:
        1. Collects all messages in the current branch
        2. Sends them to the LLM for summarization
        3. Determines which recent messages to keep
        4. Appends a CompactionEntry to the session
        5. Rebuilds agent context with summary + kept messages

        Returns the compaction result or None if compaction failed.
        """
        # TODO: Implement basic compaction
        # For now, this is a placeholder
        return None

    # ----- Session operations -----

    def switch_session(self, session_file: str | None) -> None:
        """Switch to a different session.

        Steps:
        1. Abort any ongoing agent operation
        2. Load the new session (or create new if None)
        3. Restore context from the new session to the agent
        """
        # TODO: Implement session switching
        # self.agent.abort()
        # if session_file:
        #     self.session_manager.load_session(session_file)
        # else:
        #     self.session_manager.new_session()
        # context = self.session_manager.build_session_context()
        # self.agent.replace_messages(context.messages)
        pass

    def branch(self, from_id: str) -> None:
        """Create a new branch from an earlier entry.

        Delegates to SessionManager.branch(), then restores context.
        """
        self.session_manager.branch(from_id)
        context = self.session_manager.build_session_context()
        self.agent.replace_messages(context.messages)

    # ----- Lifecycle -----

    def dispose(self) -> None:
        """Clean up: unsubscribe from agent, clear listeners."""
        if self._unsubscribe:
            self._unsubscribe()
            self._unsubscribe = None  # type: ignore
        self._listeners.clear()

    # ----- Read-only state -----

    @property
    def is_streaming(self) -> bool:
        return self.agent.state.get("is_streaming", False)

    @property
    def messages(self) -> list[dict[str, Any]]:
        return self.agent.state.get("messages", [])

    @property
    def session_file(self) -> str | None:
        return self.session_manager.session_file

    @property
    def session_id(self) -> str:
        return self.session_manager.session_id


# ---------------------------------------------------------------------------
# Quick test
# ---------------------------------------------------------------------------

if __name__ == "__main__":
    # This test requires pi_agent to be importable
    # For standalone testing, you can mock Agent
    print("AgentSession module loaded successfully.")
    print("To test: create Agent and SessionManager, then AgentSession.")
    print()
    print("Example usage:")
    print("  agent = Agent(model=some_model)")
    print("  session_mgr = SessionManager.in_memory()")
    print("  session = AgentSession(AgentSessionConfig(")
    print("      agent=agent, session_manager=session_mgr, cwd=os.getcwd()")
    print("  ))")
    print("  session.prompt('Hello!')")
```

---

## 练习题

### 练习 1：实现事件监听并持久化到 SessionManager

补全 `_handle_agent_event` 方法。当收到 `message_end` 事件时，根据消息角色调用 `session_manager.append_message()`。同时记录最后一个 assistant 消息。

验证方法：创建一个 mock Agent 和 in-memory SessionManager，发送一条消息，检查 SessionManager 中的 entry 数量。

### 练习 2：实现 `prompt()` 方法

补全 prompt 方法的三个步骤：恢复上下文、更新提示词、发送到 Agent。重点理解：为什么每次 prompt 前都要从 SessionManager 恢复上下文？（因为 SessionManager 是 source of truth，Agent 的内存状态可能被压缩或分支操作改变了）

### 练习 3：实现上下文溢出时的自动压缩

补全 `_check_compaction` 方法。检测溢出错误（检查 `stop_reason == "error"`），移除错误消息，调用 `_run_compaction`。

提示：可以先实现一个简化版的 `_run_compaction`，直接丢弃前一半的消息（不做 LLM 摘要），验证流程是否通畅。

### 练习 4：实现 `switch_session`

补全会话切换逻辑。测试方法：创建两个会话，在第一个会话中发几条消息，切换到第二个空会话，验证 Agent 的消息列表为��。再切回第一个会话，验证消息恢复。

### 练习 5（进阶）：实现阈值压缩

扩展 `_check_compaction`，在 assistant 消息的 `usage` 字段中检查 token 使用量。如果超过上下文窗口的 80%，触发压缩。这需要知道当前模型的 `context_window` 大小。

---

## 产出文件

完成所有练习后，你应该得到一个 `pi_coding/agent_session.py`，能够：
- 自动持久化 Agent 事件到 SessionManager
- 在每次 prompt 前恢复会话上下文
- 检测上下文溢出并尝试恢复
- 切换和分支会话
