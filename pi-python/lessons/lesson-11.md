# Lesson 11: 编程工具 (Read, Bash, Write)

## 课程概述

本课实现编程助手的核心武器 -- **三个编程工具**。它们让 agent 能够真正与文件系统和操作系统交互：

- **Read** -- 读取文件内容（文本和图片），支持偏移/限制，大文件自动截断
- **Bash** -- 执行 shell 命令，支持超时、流式输出、大输出截断
- **Write** -- 写入文件，自动创建父目录

这三个工具遵循相同的**工厂模式**：`create_xxx_tool(cwd)` 返回一个绑定了工作目录的 `AgentTool` 实例。这种设计让工具可以在不同的工作目录下独立运行。

学完本课，你将掌握：
- 工具工厂模式的设计和实现
- Python `asyncio.create_subprocess_shell` 替代 Node.js `spawn`
- 文件读取的偏移/限制和截断策略
- `asyncio.Event` 替代 `AbortSignal` 实现取消机制

**前置知识**：Lesson 08（AgentTool 接口），Python asyncio 基础。

---

## TS 源码导读

涉及三个源文件：
- `packages/coding-agent/src/core/tools/bash.ts`
- `packages/coding-agent/src/core/tools/read.ts`
- `packages/coding-agent/src/core/tools/write.ts`

### 1. Bash 工具 -- 子进程管理

#### Schema 定义

```typescript
const bashSchema = Type.Object({
    command: Type.String({ description: "Bash command to execute" }),
    timeout: Type.Optional(Type.Number({ description: "Timeout in seconds" })),
});
```

LLM 只需要提供命令和可选的超时参数。

#### 工厂函数

```typescript
export function createBashTool(cwd: string, options?: BashToolOptions): AgentTool<typeof bashSchema> {
    const ops = options?.operations ?? defaultBashOperations;

    return {
        name: "bash",
        label: "bash",
        description: `Execute a bash command...`,
        parameters: bashSchema,
        execute: async (_toolCallId, { command, timeout }, signal?, onUpdate?) => {
            // ... execution logic
        },
    };
}
```

`createBashTool` 通过闭包捕获 `cwd`，返回的 `AgentTool` 的所有命令都在该目录下执行。

#### 子进程管理

```typescript
const defaultBashOperations: BashOperations = {
    exec: (command, cwd, { onData, signal, timeout, env }) => {
        return new Promise((resolve, reject) => {
            const { shell, args } = getShellConfig();
            const child = spawn(shell, [...args, command], {
                cwd,
                detached: true,
                env: env ?? getShellEnv(),
                stdio: ["ignore", "pipe", "pipe"],
            });

            // Timeout handling
            let timedOut = false;
            if (timeout > 0) {
                timeoutHandle = setTimeout(() => {
                    timedOut = true;
                    killProcessTree(child.pid);
                }, timeout * 1000);
            }

            // Stream stdout and stderr
            child.stdout.on("data", onData);
            child.stderr.on("data", onData);

            // Handle abort signal
            const onAbort = () => { killProcessTree(child.pid); };
            if (signal) { signal.addEventListener("abort", onAbort, { once: true }); }

            // Handle process exit
            child.on("close", (code) => {
                if (signal?.aborted) { reject(new Error("aborted")); return; }
                if (timedOut) { reject(new Error(`timeout:${timeout}`)); return; }
                resolve({ exitCode: code });
            });
        });
    },
};
```

关键设计：
- **`detached: true`** -- 在独立的进程组中运行，方便整树杀进程
- **stdout 和 stderr 合并** -- 通过 `onData` 回调统一处理
- **超时机制** -- `setTimeout` + `killProcessTree`
- **取消机制** -- 监听 `AbortSignal`，触发时杀掉进程树

#### 输出截断

```typescript
execute: async (_toolCallId, { command, timeout }, signal?, onUpdate?) => {
    return new Promise((resolve, reject) => {
        const chunks: Buffer[] = [];
        let chunksBytes = 0;
        let totalBytes = 0;
        let tempFilePath: string | undefined;

        const handleData = (data: Buffer) => {
            totalBytes += data.length;

            // Start writing to temp file when output exceeds threshold
            if (totalBytes > DEFAULT_MAX_BYTES && !tempFilePath) {
                tempFilePath = getTempFilePath();
                // Write all buffered chunks to file
            }

            // Keep rolling buffer of recent data
            chunks.push(data);
            chunksBytes += data.length;

            // Trim old chunks
            while (chunksBytes > maxChunksBytes && chunks.length > 1) {
                const removed = chunks.shift()!;
                chunksBytes -= removed.length;
            }

            // Stream partial output via onUpdate callback
            if (onUpdate) {
                const truncation = truncateTail(Buffer.concat(chunks).toString("utf-8"));
                onUpdate({ content: [...], details: { truncation, fullOutputPath: tempFilePath } });
            }
        };
    });
}
```

Bash 工具的截断策略是 **tail truncation** -- 保留最后 N 行。这是因为命令输出通常最后几行最重要（错误信息、最终结果）。超大输出会保存到临时文件，截断后的输出附带文件路径供后续查看。

### 2. Read 工具 -- 文件读取

```typescript
export function createReadTool(cwd: string, options?: ReadToolOptions): AgentTool<typeof readSchema> {
    return {
        name: "read",
        execute: async (_toolCallId, { path, offset, limit }, signal?) => {
            const absolutePath = resolveReadPath(path, cwd);

            // Check if image
            const mimeType = await ops.detectImageMimeType(absolutePath);

            if (mimeType) {
                // Read as image -> return ImageContent
                const buffer = await ops.readFile(absolutePath);
                const base64 = buffer.toString("base64");
                return { content: [
                    { type: "text", text: `Read image file [${mimeType}]` },
                    { type: "image", data: base64, mimeType },
                ], details: undefined };
            } else {
                // Read as text
                const buffer = await ops.readFile(absolutePath);
                const allLines = buffer.toString("utf-8").split("\n");

                // Apply offset (1-indexed)
                const startLine = offset ? Math.max(0, offset - 1) : 0;

                // Apply limit
                let selectedContent;
                if (limit !== undefined) {
                    selectedContent = allLines.slice(startLine, startLine + limit).join("\n");
                } else {
                    selectedContent = allLines.slice(startLine).join("\n");
                }

                // Apply head truncation
                const truncation = truncateHead(selectedContent);
                // ... build output with truncation notice
            }
        },
    };
}
```

Read 工具的截断策略是 **head truncation** -- 保留前 N 行。这和 Bash 工具相反。原因是读文件通常从头开始，前面的内容更重要。截断后会提示 "Use offset=X to continue"，让 LLM 可以分段读取大文件。

关键特性：
- **偏移/限制** -- `offset` 是 1-indexed（行号），`limit` 是行数
- **图片检测** -- 自动检测图片文件，返回 base64 编码的 ImageContent
- **大行处理** -- 如果单行超过 30KB，提示用 bash 的 sed 命令来读取

### 3. Write 工具 -- 文件写入

```typescript
export function createWriteTool(cwd: string, options?: WriteToolOptions): AgentTool<typeof writeSchema> {
    return {
        name: "write",
        execute: async (_toolCallId, { path, content }, signal?) => {
            const absolutePath = resolveToCwd(path, cwd);
            const dir = dirname(absolutePath);

            // Create parent directories
            await ops.mkdir(dir);

            // Write file
            await ops.writeFile(absolutePath, content);

            return {
                content: [{ type: "text", text: `Successfully wrote ${content.length} bytes to ${path}` }],
                details: undefined,
            };
        },
    };
}
```

Write 工具最简单 -- 自动创建父目录，然后写入文件。返回一条确认消息。

### 可插拔的 Operations 接口

三个工具都定义了 Operations 接口（`BashOperations`、`ReadOperations`、`WriteOperations`），允许替换底层操作。这是为了支持**远程执行** -- 比如通过 SSH 在远程机器上执行命令、读写文件。

```typescript
export interface BashOperations {
    exec: (command: string, cwd: string, options: {...}) => Promise<{ exitCode: number | null }>;
}

export interface ReadOperations {
    readFile: (absolutePath: string) => Promise<Buffer>;
    access: (absolutePath: string) => Promise<void>;
    detectImageMimeType?: (absolutePath: string) => Promise<string | null | undefined>;
}
```

---

## TS -> Python 映射

| TypeScript | Python |
|-----------|--------|
| `spawn(shell, args, { cwd })` | `asyncio.create_subprocess_shell(cmd, cwd=cwd)` |
| `child.stdout.on("data", cb)` | `await process.stdout.read(chunk_size)` |
| `AbortSignal` | `asyncio.Event` (set when cancelled) |
| `setTimeout(fn, ms)` | `asyncio.wait_for(coro, timeout=secs)` |
| `killProcessTree(pid)` | `os.killpg(pgid, signal.SIGTERM)` |
| `Buffer.toString("base64")` | `base64.b64encode(data).decode("ascii")` |
| `path.resolve(cwd, path)` | `os.path.join(cwd, path)` / `Path(cwd) / path` |
| `fs.readFile(path)` | `aiofiles.open(path, "rb")` 或 `Path(path).read_bytes()` |
| `fs.writeFile(path, data)` | `aiofiles.open(path, "w")` 或 `Path(path).write_text(data)` |
| `fs.mkdir(dir, {recursive:true})` | `os.makedirs(dir, exist_ok=True)` |

---

## Python 骨架代码

### pi_agent/tools/bash.py

```python
"""
Bash tool -- execute shell commands with timeout and output truncation.

Corresponds to: packages/coding-agent/src/core/tools/bash.ts
"""

from __future__ import annotations

import asyncio
import os
import signal as sig
import tempfile
from pathlib import Path
from typing import Any, Optional

from ..types import AgentTool, AgentToolResult

# Constants for output truncation
DEFAULT_MAX_LINES = 500
DEFAULT_MAX_BYTES = 30 * 1024  # 30KB


def _truncate_tail(text: str, max_lines: int = DEFAULT_MAX_LINES, max_bytes: int = DEFAULT_MAX_BYTES) -> dict:
    """Truncate text keeping the last N lines or last max_bytes.

    Returns:
        {
            "content": str,        # truncated text
            "truncated": bool,     # whether truncation occurred
            "total_lines": int,
            "output_lines": int,
            "truncated_by": "lines" | "bytes" | None,
        }
    """
    lines = text.split("\n")
    total_lines = len(lines)

    # Check line limit
    if total_lines > max_lines:
        lines = lines[-max_lines:]
        content = "\n".join(lines)
        return {
            "content": content,
            "truncated": True,
            "total_lines": total_lines,
            "output_lines": len(lines),
            "truncated_by": "lines",
        }

    # Check byte limit
    if len(text.encode("utf-8")) > max_bytes:
        # TODO: Truncate by bytes keeping last max_bytes.
        # Walk from the end of lines backwards, accumulating bytes
        # until we exceed max_bytes.
        pass

    return {
        "content": text,
        "truncated": False,
        "total_lines": total_lines,
        "output_lines": total_lines,
        "truncated_by": None,
    }


def create_bash_tool(cwd: str) -> AgentTool:
    """Create a bash tool bound to the given working directory.

    Args:
        cwd: Working directory for command execution
    """

    tool = AgentTool(
        name="bash",
        description=(
            f"Execute a bash command in the working directory. "
            f"Output is truncated to last {DEFAULT_MAX_LINES} lines "
            f"or {DEFAULT_MAX_BYTES // 1024}KB. "
            f"Optionally provide a timeout in seconds."
        ),
        parameters={
            "type": "object",
            "properties": {
                "command": {"type": "string", "description": "Bash command to execute"},
                "timeout": {"type": "number", "description": "Timeout in seconds (optional)"},
            },
            "required": ["command"],
        },
        label="bash",
    )

    async def execute(
        tool_call_id: str,
        params: dict[str, Any],
        signal: Optional[asyncio.Event] = None,
        on_update=None,
    ) -> AgentToolResult:
        command = params["command"]
        timeout = params.get("timeout")

        # Verify working directory exists
        if not os.path.isdir(cwd):
            raise FileNotFoundError(f"Working directory does not exist: {cwd}")

        # TODO: Implement bash tool execution.
        #
        # 1. Create subprocess:
        #    process = await asyncio.create_subprocess_shell(
        #        command,
        #        cwd=cwd,
        #        stdout=asyncio.subprocess.PIPE,
        #        stderr=asyncio.subprocess.PIPE,
        #        preexec_fn=os.setsid,  # Create new process group (like detached: true)
        #    )
        #
        # 2. Read stdout and stderr concurrently:
        #    Use asyncio.gather or a loop reading from both streams.
        #    Accumulate output in a list of chunks.
        #
        # 3. Handle timeout:
        #    Wrap the read loop in asyncio.wait_for(coro, timeout=timeout).
        #    If TimeoutError, kill the process group:
        #      os.killpg(os.getpgid(process.pid), sig.SIGTERM)
        #
        # 4. Handle cancellation (signal):
        #    Check signal.is_set() periodically or use asyncio.wait
        #    with the signal event.
        #
        # 5. Stream partial output:
        #    If on_update is provided, call it with partial results
        #    as data arrives.
        #
        # 6. Apply truncation:
        #    After command completes, apply _truncate_tail to the output.
        #    If truncated, save full output to a temp file.
        #
        # 7. Check exit code:
        #    If non-zero, raise an error with the output.
        #
        # 8. Return AgentToolResult with truncated output.

        # -- Placeholder implementation (replace with full version) --
        try:
            process = await asyncio.create_subprocess_shell(
                command,
                cwd=cwd,
                stdout=asyncio.subprocess.PIPE,
                stderr=asyncio.subprocess.STDOUT,
                preexec_fn=os.setsid,
            )

            async def read_output():
                chunks = []
                while True:
                    chunk = await process.stdout.read(4096)
                    if not chunk:
                        break
                    chunks.append(chunk)
                    # TODO: Stream partial output via on_update
                return b"".join(chunks)

            if timeout:
                try:
                    output_bytes = await asyncio.wait_for(read_output(), timeout=timeout)
                except asyncio.TimeoutError:
                    os.killpg(os.getpgid(process.pid), sig.SIGTERM)
                    raise TimeoutError(f"Command timed out after {timeout} seconds")
            else:
                output_bytes = await read_output()

            await process.wait()
            output = output_bytes.decode("utf-8", errors="replace")

            # Apply truncation
            truncation = _truncate_tail(output)
            output_text = truncation["content"] or "(no output)"

            if process.returncode != 0:
                output_text += f"\n\nCommand exited with code {process.returncode}"
                raise RuntimeError(output_text)

            return AgentToolResult(
                content=[{"type": "text", "text": output_text}],
                details={"truncation": truncation if truncation["truncated"] else None},
            )

        except (TimeoutError, RuntimeError):
            raise
        except Exception as e:
            raise RuntimeError(str(e))

    tool.execute = execute  # type: ignore[assignment]
    return tool
```

### pi_agent/tools/read.py

```python
"""
Read tool -- read file contents with offset/limit and truncation.

Corresponds to: packages/coding-agent/src/core/tools/read.ts
"""

from __future__ import annotations

import asyncio
import base64
import mimetypes
import os
from pathlib import Path
from typing import Any, Optional

from ..types import AgentTool, AgentToolResult

DEFAULT_MAX_LINES = 500
DEFAULT_MAX_BYTES = 30 * 1024  # 30KB

# Image MIME types we support
SUPPORTED_IMAGE_TYPES = {"image/jpeg", "image/png", "image/gif", "image/webp"}


def _truncate_head(text: str, max_lines: int = DEFAULT_MAX_LINES, max_bytes: int = DEFAULT_MAX_BYTES) -> dict:
    """Truncate text keeping the first N lines or first max_bytes.

    Returns:
        {
            "content": str,
            "truncated": bool,
            "total_lines": int,
            "output_lines": int,
            "truncated_by": "lines" | "bytes" | None,
            "first_line_exceeds_limit": bool,
        }
    """
    lines = text.split("\n")
    total_lines = len(lines)

    # Check if first line alone exceeds byte limit
    if lines and len(lines[0].encode("utf-8")) > max_bytes:
        return {
            "content": "",
            "truncated": True,
            "total_lines": total_lines,
            "output_lines": 0,
            "truncated_by": "bytes",
            "first_line_exceeds_limit": True,
        }

    # Check line limit
    if total_lines > max_lines:
        content = "\n".join(lines[:max_lines])
        return {
            "content": content,
            "truncated": True,
            "total_lines": total_lines,
            "output_lines": max_lines,
            "truncated_by": "lines",
            "first_line_exceeds_limit": False,
        }

    # TODO: Check byte limit.
    # Walk from start of lines, accumulating bytes until max_bytes.
    # If reached before all lines are included, truncate.

    return {
        "content": text,
        "truncated": False,
        "total_lines": total_lines,
        "output_lines": total_lines,
        "truncated_by": None,
        "first_line_exceeds_limit": False,
    }


def _detect_image_mime(filepath: str) -> Optional[str]:
    """Detect if a file is a supported image based on MIME type."""
    mime, _ = mimetypes.guess_type(filepath)
    if mime in SUPPORTED_IMAGE_TYPES:
        return mime
    return None


def _resolve_path(path: str, cwd: str) -> str:
    """Resolve a path relative to cwd. Absolute paths are kept as-is."""
    if os.path.isabs(path):
        return path
    return os.path.normpath(os.path.join(cwd, path))


def create_read_tool(cwd: str) -> AgentTool:
    """Create a read tool bound to the given working directory."""

    tool = AgentTool(
        name="read",
        description=(
            f"Read the contents of a file. Supports text files and images "
            f"(jpg, png, gif, webp). Output is truncated to {DEFAULT_MAX_LINES} lines "
            f"or {DEFAULT_MAX_BYTES // 1024}KB. Use offset/limit for large files."
        ),
        parameters={
            "type": "object",
            "properties": {
                "path": {"type": "string", "description": "Path to the file (relative or absolute)"},
                "offset": {"type": "integer", "description": "Line number to start from (1-indexed)"},
                "limit": {"type": "integer", "description": "Maximum number of lines to read"},
            },
            "required": ["path"],
        },
        label="read",
    )

    async def execute(
        tool_call_id: str,
        params: dict[str, Any],
        signal: Optional[asyncio.Event] = None,
        on_update=None,
    ) -> AgentToolResult:
        path = params["path"]
        offset = params.get("offset")
        limit = params.get("limit")

        absolute_path = _resolve_path(path, cwd)

        # Check file exists
        if not os.path.isfile(absolute_path):
            raise FileNotFoundError(f"File not found: {absolute_path}")

        # Check for cancellation
        if signal and signal.is_set():
            raise RuntimeError("Operation aborted")

        # Detect image type
        mime_type = _detect_image_mime(absolute_path)

        if mime_type:
            # TODO: Read as image.
            # 1. Read file bytes
            # 2. Base64 encode
            # 3. Return AgentToolResult with TextContent + ImageContent
            data = Path(absolute_path).read_bytes()
            b64 = base64.b64encode(data).decode("ascii")
            return AgentToolResult(
                content=[
                    {"type": "text", "text": f"Read image file [{mime_type}]"},
                    {"type": "image", "data": b64, "mimeType": mime_type},
                ],
                details=None,
            )

        # Read as text
        text = Path(absolute_path).read_text(encoding="utf-8", errors="replace")
        all_lines = text.split("\n")
        total_lines = len(all_lines)

        # TODO: Apply offset (1-indexed to 0-indexed).
        # If offset is beyond end of file, raise an error.
        start_line = 0
        if offset:
            start_line = max(0, offset - 1)
            if start_line >= total_lines:
                raise ValueError(f"Offset {offset} is beyond end of file ({total_lines} lines total)")

        # TODO: Apply limit.
        # If limit is specified, slice the lines accordingly.
        if limit is not None:
            selected_lines = all_lines[start_line:start_line + limit]
        else:
            selected_lines = all_lines[start_line:]

        selected_content = "\n".join(selected_lines)

        # Apply head truncation
        truncation = _truncate_head(selected_content)

        # TODO: Build output text with truncation notices.
        # If truncated by lines:
        #   "[Showing lines {start}-{end} of {total}. Use offset={next} to continue.]"
        # If first line exceeds limit:
        #   "[Line N is XKB, exceeds limit. Use bash: sed -n 'Np' {path} | head -c {limit}]"
        output_text = truncation["content"]

        if truncation.get("first_line_exceeds_limit"):
            start_display = start_line + 1
            output_text = (
                f"[Line {start_display} exceeds {DEFAULT_MAX_BYTES // 1024}KB limit. "
                f"Use bash: sed -n '{start_display}p' {path} | head -c {DEFAULT_MAX_BYTES}]"
            )
        elif truncation["truncated"]:
            start_display = start_line + 1
            end_display = start_display + truncation["output_lines"] - 1
            next_offset = end_display + 1
            output_text += (
                f"\n\n[Showing lines {start_display}-{end_display} of {total_lines}. "
                f"Use offset={next_offset} to continue.]"
            )

        return AgentToolResult(
            content=[{"type": "text", "text": output_text}],
            details={"truncation": truncation if truncation["truncated"] else None},
        )

    tool.execute = execute  # type: ignore[assignment]
    return tool
```

### pi_agent/tools/write.py

```python
"""
Write tool -- write content to files with automatic directory creation.

Corresponds to: packages/coding-agent/src/core/tools/write.ts
"""

from __future__ import annotations

import asyncio
import os
from pathlib import Path
from typing import Any, Optional

from ..types import AgentTool, AgentToolResult


def _resolve_to_cwd(path: str, cwd: str) -> str:
    """Resolve path relative to cwd."""
    if os.path.isabs(path):
        return path
    return os.path.normpath(os.path.join(cwd, path))


def create_write_tool(cwd: str) -> AgentTool:
    """Create a write tool bound to the given working directory."""

    tool = AgentTool(
        name="write",
        description=(
            "Write content to a file. Creates the file if it doesn't exist, "
            "overwrites if it does. Automatically creates parent directories."
        ),
        parameters={
            "type": "object",
            "properties": {
                "path": {"type": "string", "description": "Path to the file (relative or absolute)"},
                "content": {"type": "string", "description": "Content to write to the file"},
            },
            "required": ["path", "content"],
        },
        label="write",
    )

    async def execute(
        tool_call_id: str,
        params: dict[str, Any],
        signal: Optional[asyncio.Event] = None,
        on_update=None,
    ) -> AgentToolResult:
        path = params["path"]
        content = params["content"]

        absolute_path = _resolve_to_cwd(path, cwd)

        # Check for cancellation
        if signal and signal.is_set():
            raise RuntimeError("Operation aborted")

        # TODO: Implement write tool.
        #
        # 1. Create parent directories:
        #    os.makedirs(os.path.dirname(absolute_path), exist_ok=True)
        #
        # 2. Check for cancellation again
        #
        # 3. Write the file:
        #    Path(absolute_path).write_text(content, encoding="utf-8")
        #
        # 4. Return success message with byte count

        parent_dir = os.path.dirname(absolute_path)
        os.makedirs(parent_dir, exist_ok=True)

        if signal and signal.is_set():
            raise RuntimeError("Operation aborted")

        Path(absolute_path).write_text(content, encoding="utf-8")

        return AgentToolResult(
            content=[{"type": "text", "text": f"Successfully wrote {len(content)} bytes to {path}"}],
            details=None,
        )

    tool.execute = execute  # type: ignore[assignment]
    return tool
```

---

## 练习题

### 练习 1: 实现 bash 工具的超时逻辑

完善 `create_bash_tool` 中的超时逻辑：

```python
async def test_bash_timeout():
    tool = create_bash_tool("/tmp")
    try:
        result = await tool.execute("call-1", {"command": "sleep 10", "timeout": 1})
        assert False, "Should have raised TimeoutError"
    except TimeoutError as e:
        assert "timed out" in str(e).lower()
        assert "1" in str(e)  # timeout value in error message
```

要求：
1. 超时后必须杀死整个进程组（不只是主进程）
2. 已输出的内容应该包含在错误消息中
3. 取消信号 (`signal`) 也需要杀死进程组

### 练习 2: 实现 read 工具的偏移/限制

完善 `create_read_tool` 中的偏移和限制逻辑：

```python
async def test_read_offset_limit():
    # Create a test file with 100 lines
    import tempfile
    with tempfile.NamedTemporaryFile(mode="w", suffix=".txt", delete=False) as f:
        for i in range(1, 101):
            f.write(f"Line {i}\n")
        test_file = f.name

    tool = create_read_tool("/tmp")

    # Read lines 10-20
    result = await tool.execute("call-1", {"path": test_file, "offset": 10, "limit": 11})
    text = result.content[0]["text"]
    assert "Line 10" in text
    assert "Line 20" in text
    assert "Line 9" not in text
    assert "Line 21" not in text

    # Offset beyond file
    try:
        await tool.execute("call-2", {"path": test_file, "offset": 200})
        assert False
    except ValueError as e:
        assert "beyond" in str(e).lower()
```

### 练习 3: 用 Agent + 三个工具测试文件操作

编写一个集成测试，让 agent 使用工具完成一个简单任务：

```python
async def test_agent_file_operations():
    """Test: Agent uses read/write/bash to modify a file."""
    import tempfile
    tmpdir = tempfile.mkdtemp()

    agent = Agent()
    agent.set_model(my_model)
    agent.set_system_prompt("You are a coding assistant with file tools.")
    agent.set_tools([
        create_read_tool(tmpdir),
        create_write_tool(tmpdir),
        create_bash_tool(tmpdir),
    ])

    # TODO: Write a test file, then ask agent to:
    # 1. Read the file
    # 2. Modify it (e.g., add a header comment)
    # 3. Verify the modification with bash (cat or diff)
    #
    # Verify the final file content is correct.
```

---

## 产出文件

完成本课后，你应该拥有以下文件：

- `pi_agent/tools/read.py` -- 文件读取工具
- `pi_agent/tools/bash.py` -- Shell 命令执行工具
- `pi_agent/tools/write.py` -- 文件写入工具

下一课我们将编写集成测试，验证整个 Agent 层的端到端功能。
