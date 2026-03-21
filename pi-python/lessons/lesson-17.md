# Lesson 17: 会话管理（JSONL 存储）

## 课程概述

Agent 的对话不应该是一次性的 -- 用户需要恢复之前的会话、回溯历史、甚至从某个节点开始新的分支。Pi 使用 **JSONL 文件**（每行一个 JSON 对象）存储会话，并通过 **id/parentId 树结构** 支持分支和撤销，无需修改已有历史。

这种设计结合了两个核心思想：
- **追加写入**：只添加新行，不修改旧行，崩溃安全
- **树结构**：通过 parentId 链接，实现原地分支

本课我们将：
1. 深入阅读 `session-manager.ts` 的核心数据结构和方法
2. 理解 JSONL 格式和树遍历算法
3. 用 Python 实现等价的 SessionManager

**前置知识**：Lesson 08（Agent 消息类型）。

**产出文件**：`pi_coding/session_manager.py`

---

## TS 源码导读

源文件：`packages/coding-agent/src/core/session-manager.ts`

### 1. 文件格式

一个典型的 JSONL 会话文件长这样：

```
{"type":"session","version":3,"id":"abc-123","timestamp":"2025-01-15T10:00:00Z","cwd":"/home/user/project"}
{"type":"message","id":"a1b2c3d4","parentId":null,"timestamp":"2025-01-15T10:00:01Z","message":{"role":"user","content":"Hello"}}
{"type":"message","id":"e5f6g7h8","parentId":"a1b2c3d4","timestamp":"2025-01-15T10:00:02Z","message":{"role":"assistant","content":"Hi!"}}
```

第一行始终是 **SessionHeader**，包含版本号、会话 ID、工作目录。后续每行是一个 **SessionEntry**，通过 `id` 和 `parentId` 构成树。

### 2. Entry 类型

```typescript
export type SessionEntry =
    | SessionMessageEntry      // 对话消息（user/assistant/toolResult）
    | ThinkingLevelChangeEntry // 思考级别变更
    | ModelChangeEntry         // 模型切换
    | CompactionEntry          // 压缩摘要
    | BranchSummaryEntry       // 分支摘要
    | CustomEntry              // 扩展自定义数据（不参与 LLM 上下文）
    | CustomMessageEntry       // 扩展自定义消息（参与 LLM 上下文）
    | LabelEntry               // 用户标签/书签
    | SessionInfoEntry;        // 会话元数据（如显示名称）
```

每种 Entry 都继承 `SessionEntryBase`：

```typescript
export interface SessionEntryBase {
    type: string;
    id: string;           // 8 字符 hex，�� UUID 截取
    parentId: string | null;  // null 表示根节点
    timestamp: string;
}
```

### 3. 树结构的妙处

考虑这样一个对话，用户在第 3 轮 "后悔了"，想从第 2 轮重新来过：

```
  [user: Hello]  ──>  [assistant: Hi!]  ──>  [user: Tell me about X]  ──>  [assistant: X is...]
                                         └──>  [user: Tell me about Y]  ──>  [assistant: Y is...]
```

在文件中，这是纯追加的 -- 旧条目 `[user: Tell me about X]` 和 `[assistant: X is...]` 仍然存在，新的 `[user: Tell me about Y]` 的 `parentId` 指向 `[assistant: Hi!]`。通过改变 `leafId` 指向不同的叶子节点，就能在分支之间切换。

### 4. SessionManager 核心方法

```typescript
export class SessionManager {
    private fileEntries: FileEntry[] = [];
    private byId: Map<string, SessionEntry> = new Map();
    private leafId: string | null = null;

    // 追加消息 -- 创建新 entry，parent 是当前 leaf
    appendMessage(message: Message): string {
        const entry: SessionMessageEntry = {
            type: "message",
            id: generateId(this.byId),
            parentId: this.leafId,
            timestamp: new Date().toISOString(),
            message,
        };
        this._appendEntry(entry);
        return entry.id;
    }

    // 内部追加 -- 更新索引、移动 leaf、写入文件
    private _appendEntry(entry: SessionEntry): void {
        this.fileEntries.push(entry);
        this.byId.set(entry.id, entry);
        this.leafId = entry.id;
        this._persist(entry);
    }

    // 树遍历 -- 从指定节点走到根，收集路径
    getBranch(fromId?: string): SessionEntry[] {
        const path: SessionEntry[] = [];
        const startId = fromId ?? this.leafId;
        let current = startId ? this.byId.get(startId) : undefined;
        while (current) {
            path.unshift(current);
            current = current.parentId ? this.byId.get(current.parentId) : undefined;
        }
        return path;
    }

    // 分支 -- 只是移动 leaf 指针
    branch(branchFromId: string): void {
        if (!this.byId.has(branchFromId)) {
            throw new Error(`Entry ${branchFromId} not found`);
        }
        this.leafId = branchFromId;
    }
}
```

### 5. buildSessionContext -- 构建 LLM 上下文

这是将树结构转换为线性消息列表的关键函数：

```typescript
export function buildSessionContext(
    entries: SessionEntry[],
    leafId?: string | null,
    byId?: Map<string, SessionEntry>,
): SessionContext {
    // 1. 从 leaf 走到 root，收集路径
    const path: SessionEntry[] = [];
    let current = leaf;
    while (current) {
        path.unshift(current);
        current = current.parentId ? byId.get(current.parentId) : undefined;
    }

    // 2. 沿路径提取设置变更和最近的 compaction
    for (const entry of path) {
        if (entry.type === "thinking_level_change") thinkingLevel = entry.thinkingLevel;
        if (entry.type === "compaction") compaction = entry;
    }

    // 3. 如果有 compaction，先输出摘要，再输出保留的消息，再输出 compaction 之后的消息
    // 4. 如果没有 compaction，直接输出所有消息
}
```

Compaction（压缩）的处理是关键 -- 当上下文太长时，Agent 会将旧的对话压缩成一段摘要，只保留最近的几轮。`firstKeptEntryId` 标记了保留区间的起点。

### 6. 延迟写入策略

```typescript
_persist(entry: SessionEntry): void {
    if (!this.persist || !this.sessionFile) return;

    // 等到有 assistant 消息后才开始写文件
    const hasAssistant = this.fileEntries.some(
        (e) => e.type === "message" && e.message.role === "assistant"
    );
    if (!hasAssistant) {
        this.flushed = false;
        return;
    }

    if (!this.flushed) {
        // 首次写入：把所有积累的 entries 一次写入
        for (const e of this.fileEntries) {
            appendFileSync(this.sessionFile, `${JSON.stringify(e)}\n`);
        }
        this.flushed = true;
    } else {
        // 后续：追加写入
        appendFileSync(this.sessionFile, `${JSON.stringify(entry)}\n`);
    }
}
```

为什么要等 assistant 消息？因为用户可能输入了一条消息就取消了。只有当 LLM 实际回复后，这个会话才值得保存。

---

## 设计解析

### 为什么用 JSONL 而不是 JSON？

**追加写入**。JSON 文件修改中间内容需要重写整个文件。JSONL 只需要在末尾追加一行，即使程序崩溃，已写入的行也不会丢失。

**崩溃安全**。如果程序在写入第 50 行时崩溃，前 49 行完好无损。解析时跳过最后一行（可能不完整的 JSON）就能恢复。

**流式友好**。可以在对话进行中逐条写入，不需要等整个对话结束。

### 为什么用树而不是数组？

**分支**。数组只能表示线性对话。树结构允许从任意节点开始新的分支，就像 git 的分支一样。

**不可变历史**。已写入的行永不修改、永不删除。这意味着即使创建新分支，旧分支的完整历史也保留着。

**版本控制**。如果用户想回到之前的对话路径，只需要把 `leafId` 指向旧路径上的某个节点。

---

## Python 骨架代码

```python
# pi_coding/session_manager.py
"""
Session management with JSONL storage and tree structure.

Key concepts:
- Sessions are stored as JSONL files (one JSON object per line)
- Entries form a tree via id/parentId (enables branching without modifying history)
- The "leaf" pointer tracks the current position in the tree
- buildSessionContext() walks root->leaf to reconstruct the conversation for the LLM
"""

from __future__ import annotations

import json
import os
import uuid
from dataclasses import dataclass, field
from datetime import datetime
from pathlib import Path
from typing import Any, TypedDict


# ---------------------------------------------------------------------------
# Entry types
# ---------------------------------------------------------------------------

class SessionHeader(TypedDict):
    type: str  # "session"
    version: int
    id: str
    timestamp: str
    cwd: str


class SessionEntryBase(TypedDict):
    type: str
    id: str
    parentId: str | None
    timestamp: str


class MessageEntry(SessionEntryBase):
    message: dict[str, Any]


class CompactionEntry(SessionEntryBase):
    summary: str
    firstKeptEntryId: str
    tokensBefore: int


class BranchSummaryEntry(SessionEntryBase):
    fromId: str
    summary: str


# Union type for all entries
SessionEntry = MessageEntry | CompactionEntry | BranchSummaryEntry | SessionEntryBase


CURRENT_SESSION_VERSION = 3


# ---------------------------------------------------------------------------
# ID generation
# ---------------------------------------------------------------------------

def _generate_id(existing_ids: set[str]) -> str:
    """Generate a unique 8-character hex ID, collision-checked."""
    for _ in range(100):
        new_id = uuid.uuid4().hex[:8]
        if new_id not in existing_ids:
            return new_id
    return uuid.uuid4().hex


# ---------------------------------------------------------------------------
# JSONL parsing
# ---------------------------------------------------------------------------

def parse_jsonl(content: str) -> list[dict[str, Any]]:
    """Parse JSONL content into a list of dicts.

    Skips blank lines and malformed JSON lines.
    """
    entries: list[dict[str, Any]] = []
    for line in content.strip().split("\n"):
        line = line.strip()
        if not line:
            continue
        try:
            entries.append(json.loads(line))
        except json.JSONDecodeError:
            pass  # skip malformed lines
    return entries


# ---------------------------------------------------------------------------
# Context building (standalone function)
# ---------------------------------------------------------------------------

@dataclass
class SessionContext:
    """The resolved conversation context for the LLM."""
    messages: list[dict[str, Any]]
    thinking_level: str = "off"
    model: dict[str, str] | None = None


def build_session_context(
    entries: list[dict[str, Any]],
    leaf_id: str | None = None,
) -> SessionContext:
    """Build the session context by walking from leaf to root.

    Steps:
    1. Build an id -> entry index
    2. Find the leaf entry (by leaf_id, or last entry as fallback)
    3. Walk from leaf to root via parentId, collecting the path
    4. Along the path, track thinking_level changes and compaction entries
    5. If compaction exists:
       - Emit compaction summary first
       - Emit kept messages (from firstKeptEntryId to compaction)
       - Emit messages after compaction
    6. If no compaction: emit all messages from the path

    Returns SessionContext with messages, thinking_level, and model.
    """
    if not entries:
        return SessionContext(messages=[])

    # Build index
    by_id: dict[str, dict[str, Any]] = {}
    for entry in entries:
        if entry.get("type") == "session":
            continue
        entry_id = entry.get("id")
        if entry_id:
            by_id[entry_id] = entry

    # Find leaf
    if leaf_id is None:
        # Default to last entry (if it's not a header)
        non_headers = [e for e in entries if e.get("type") != "session"]
        if not non_headers:
            return SessionContext(messages=[])
        leaf = non_headers[-1]
    else:
        leaf = by_id.get(leaf_id)
        if leaf is None:
            return SessionContext(messages=[])

    # TODO: Walk from leaf to root, collecting path
    # Hint: start at leaf, follow parentId links, unshift (prepend) each entry
    path: list[dict[str, Any]] = []
    current: dict[str, Any] | None = leaf
    # ... implement the walk ...

    # TODO: Extract settings (thinking_level, model) and find compaction
    thinking_level = "off"
    model: dict[str, str] | None = None
    compaction: dict[str, Any] | None = None
    # ... scan path for thinking_level_change, model_change, compaction ...

    # TODO: Build messages list
    # If compaction exists:
    #   1. Add compaction summary message
    #   2. Add kept messages (from firstKeptEntryId to compaction index)
    #   3. Add messages after compaction
    # If no compaction:
    #   Add all message entries from path
    messages: list[dict[str, Any]] = []
    # ... implement message collection ...

    return SessionContext(
        messages=messages,
        thinking_level=thinking_level,
        model=model,
    )


# ---------------------------------------------------------------------------
# SessionManager class
# ---------------------------------------------------------------------------

class SessionManager:
    """Manages conversation sessions as append-only trees in JSONL files.

    Each entry has an id and parentId forming a tree. The leaf pointer
    tracks the current position. Appending creates a child of the current
    leaf. Branching moves the leaf to an earlier entry.
    """

    def __init__(
        self,
        cwd: str,
        session_dir: str,
        persist: bool = True,
    ) -> None:
        self._cwd = cwd
        self._session_dir = session_dir
        self._persist = persist
        self._flushed = False

        self._file_entries: list[dict[str, Any]] = []
        self._by_id: dict[str, dict[str, Any]] = {}
        self._leaf_id: str | None = None
        self._session_id: str = ""
        self._session_file: str | None = None

        # Ensure session directory exists
        if persist and session_dir:
            os.makedirs(session_dir, exist_ok=True)

        # Start a new session
        self.new_session()

    # ----- Properties -----

    @property
    def leaf_id(self) -> str | None:
        return self._leaf_id

    @property
    def session_id(self) -> str:
        return self._session_id

    @property
    def session_file(self) -> str | None:
        return self._session_file

    @property
    def cwd(self) -> str:
        return self._cwd

    # ----- Session lifecycle -----

    def new_session(self) -> str | None:
        """Create a new session with a fresh header."""
        self._session_id = str(uuid.uuid4())
        timestamp = datetime.utcnow().isoformat() + "Z"

        header: dict[str, Any] = {
            "type": "session",
            "version": CURRENT_SESSION_VERSION,
            "id": self._session_id,
            "timestamp": timestamp,
            "cwd": self._cwd,
        }

        self._file_entries = [header]
        self._by_id.clear()
        self._leaf_id = None
        self._flushed = False

        if self._persist:
            file_ts = timestamp.replace(":", "-").replace(".", "-")
            self._session_file = os.path.join(
                self._session_dir,
                f"{file_ts}_{self._session_id}.jsonl",
            )

        return self._session_file

    def load_session(self, file_path: str) -> None:
        """Load an existing session from a JSONL file."""
        with open(file_path, "r", encoding="utf-8") as f:
            content = f.read()

        self._file_entries = parse_jsonl(content)

        if not self._file_entries:
            self.new_session()
            return

        header = self._file_entries[0]
        if header.get("type") != "session":
            self.new_session()
            return

        self._session_id = header.get("id", str(uuid.uuid4()))
        self._session_file = os.path.abspath(file_path)
        self._build_index()
        self._flushed = True

    def _build_index(self) -> None:
        """Rebuild the id -> entry index and find the leaf."""
        self._by_id.clear()
        self._leaf_id = None
        for entry in self._file_entries:
            if entry.get("type") == "session":
                continue
            entry_id = entry.get("id")
            if entry_id:
                self._by_id[entry_id] = entry
                self._leaf_id = entry_id

    # ----- Append operations -----

    def _append_entry(self, entry: dict[str, Any]) -> None:
        """Append an entry: update index, advance leaf, persist."""
        self._file_entries.append(entry)
        entry_id = entry["id"]
        self._by_id[entry_id] = entry
        self._leaf_id = entry_id
        self._persist_entry(entry)

    def _persist_entry(self, entry: dict[str, Any]) -> None:
        """Write entry to the JSONL file.

        Deferred write strategy: don't write until we have an assistant message.
        On first flush, write all accumulated entries. After that, append each new entry.
        """
        # TODO: Implement the deferred write strategy
        # 1. If not persisting or no session file, return
        # 2. Check if any message entry has role "assistant"
        # 3. If no assistant yet, mark flushed=False and return
        # 4. If not flushed: write ALL file_entries, set flushed=True
        # 5. If flushed: append just this entry
        pass

    def append_message(self, message: dict[str, Any]) -> str:
        """Append a message entry as child of current leaf.

        Creates a new entry with:
        - type: "message"
        - id: new unique 8-char hex
        - parentId: current leaf_id
        - timestamp: current ISO time
        - message: the message dict

        Returns the entry id.
        """
        # TODO: Implement
        # Hint: create entry dict, call self._append_entry(entry), return id
        pass

    def append_compaction(
        self,
        summary: str,
        first_kept_entry_id: str,
        tokens_before: int,
    ) -> str:
        """Append a compaction entry."""
        entry: dict[str, Any] = {
            "type": "compaction",
            "id": _generate_id(set(self._by_id.keys())),
            "parentId": self._leaf_id,
            "timestamp": datetime.utcnow().isoformat() + "Z",
            "summary": summary,
            "firstKeptEntryId": first_kept_entry_id,
            "tokensBefore": tokens_before,
        }
        self._append_entry(entry)
        return entry["id"]

    # ----- Tree traversal -----

    def get_branch(self, from_id: str | None = None) -> list[dict[str, Any]]:
        """Walk from an entry to root, returning entries in path order.

        If from_id is None, starts from the current leaf.
        """
        # TODO: Implement tree walk
        # Hint: start at from_id (or leaf), follow parentId, prepend to list
        pass

    def get_entries(self) -> list[dict[str, Any]]:
        """Get all session entries (excludes header)."""
        return [e for e in self._file_entries if e.get("type") != "session"]

    def build_session_context(self) -> SessionContext:
        """Build the LLM context from current leaf position."""
        return build_session_context(self.get_entries(), self._leaf_id)

    # ----- Branching -----

    def branch(self, branch_from_id: str) -> None:
        """Start a new branch from an earlier entry.

        Moves the leaf pointer to the specified entry.
        The next append_message() will create a child of that entry,
        forming a new branch. Existing entries are not modified.
        """
        # TODO: Implement
        # 1. Check that branch_from_id exists in by_id
        # 2. Set leaf_id to branch_from_id
        pass

    def reset_leaf(self) -> None:
        """Reset leaf to None (before any entries).

        Next append creates a new root entry.
        """
        self._leaf_id = None

    # ----- Static factories -----

    @classmethod
    def create(cls, cwd: str, session_dir: str | None = None) -> SessionManager:
        """Create a new session."""
        if session_dir is None:
            session_dir = os.path.join(
                os.path.expanduser("~"), ".pi", "agent", "sessions"
            )
        return cls(cwd, session_dir, persist=True)

    @classmethod
    def in_memory(cls, cwd: str | None = None) -> SessionManager:
        """Create an in-memory session (no file persistence)."""
        return cls(cwd or os.getcwd(), "", persist=False)

    @classmethod
    def from_file(cls, file_path: str) -> SessionManager:
        """Open an existing session file."""
        session_dir = os.path.dirname(os.path.abspath(file_path))
        mgr = cls(os.getcwd(), session_dir, persist=True)
        mgr.load_session(file_path)
        return mgr


# ---------------------------------------------------------------------------
# Quick test
# ---------------------------------------------------------------------------

if __name__ == "__main__":
    # In-memory session test
    mgr = SessionManager.in_memory("/tmp/test")

    # Simulate a conversation
    id1 = mgr.append_message({"role": "user", "content": "Hello"})
    id2 = mgr.append_message({"role": "assistant", "content": "Hi there!"})
    id3 = mgr.append_message({"role": "user", "content": "Tell me about X"})
    id4 = mgr.append_message({"role": "assistant", "content": "X is..."})

    print("=== Linear conversation ===")
    ctx = mgr.build_session_context()
    for msg in ctx.messages:
        print(f"  {msg.get('role')}: {msg.get('content', '')[:50]}")

    # Branch from id2 (after "Hi there!")
    mgr.branch(id2)
    id5 = mgr.append_message({"role": "user", "content": "Tell me about Y"})
    id6 = mgr.append_message({"role": "assistant", "content": "Y is..."})

    print("\n=== After branching ===")
    ctx = mgr.build_session_context()
    for msg in ctx.messages:
        print(f"  {msg.get('role')}: {msg.get('content', '')[:50]}")

    print(f"\nTotal entries: {len(mgr.get_entries())}")
    print(f"Leaf: {mgr.leaf_id}")
```

---

## 练习题

### 练习 1：实现 `append_message`

补全 `append_message` 方法。创建一个 `MessageEntry` 字典并调用 `_append_entry`。验证方法：

```python
mgr = SessionManager.in_memory()
entry_id = mgr.append_message({"role": "user", "content": "test"})
assert len(entry_id) == 8
assert mgr.leaf_id == entry_id
```

### 练习 2：实现 `build_session_context` 的树遍历

补全 `build_session_context` 函数中的三个 TODO 部分：
1. 从 leaf 走到 root 收集路径
2. 提取设置信息
3. 构建消息列表（先不考虑 compaction）

验证方法：运行 `__main__` 中的测试，确认线性对话输出 4 条消息。

### 练习 3：实现 `branch` 和 `get_branch`

补全分支相关方法。验证方法：运行 `__main__` 中的分支测试，确认分支后的上下文只包含 "Hello" -> "Hi there!" -> "Tell me about Y" -> "Y is..."。

### ���习 4：实现 `_persist_entry` 的延迟写入

补全持久化逻辑。使用 `SessionManager.create()` 创建持久化会话，追加几条消息，检查 JSONL 文件内容是否正确。

### 练习 5（进阶）：实现 compaction 处理

在 `build_session_context` 中补全 compaction 逻辑。添加一个 compaction entry，验证上下文中的消息只包含摘要和保留的消息。

---

## 产出文件

完成所有练习后，你应该得到一个可以独立运行的 `pi_coding/session_manager.py`，支持：
- 追加消息和树遍历
- 分支操作
- JSONL 文件持久化
- 从文件恢复会话
