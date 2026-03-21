# Lesson 19: Edit 和 Grep 工具

## 课程概述

编程 Agent 最常用的三个工具是 **Edit**（精确编辑文件）、**Grep**（搜索文件内容）和 **Find**（发现文件）。这三个工具构成了 Agent 与代码库交互的基础能力。

本课的核心挑战：
- **Edit** 工具需要找到文件中**唯一**的文本片段并替换，还要处理空白差异和行尾符
- **Grep** 工具需要调用外部程序 `ripgrep`（rg），处理 JSON 输出、结果截断和上下文行
- **Find** 工具需要调用 `fd` 或使用 Python 的 `pathlib.glob`，尊重 `.gitignore`

本课我们将：
1. 阅读三个工具的 TS 源码，理解核心算法
2. 讨论 Python 实现策略
3. 用 Python 实现等价的工具

**前置知识**：Lesson 12（Agent 工具定义和执行循环）。

**产出文件**：`pi_agent/tools/edit.py`, `pi_agent/tools/grep.py`, `pi_agent/tools/find.py`

---

## TS 源码导读

### 1. Edit 工具

源文件：`packages/coding-agent/src/core/tools/edit.ts` 和 `edit-diff.ts`

#### 核心流程

```typescript
execute: async (_toolCallId, { path, oldText, newText }) => {
    // 1. 读取文件
    const rawContent = await ops.readFile(absolutePath);

    // 2. 处理 BOM 和行尾
    const { bom, text: content } = stripBom(rawContent);
    const originalEnding = detectLineEnding(content);
    const normalizedContent = normalizeToLF(content);

    // 3. 模糊匹配查找
    const matchResult = fuzzyFindText(normalizedContent, normalizedOldText);
    if (!matchResult.found) {
        reject(new Error(`Could not find the exact text in ${path}`));
    }

    // 4. 唯一性检查
    const occurrences = fuzzyContent.split(fuzzyOldText).length - 1;
    if (occurrences > 1) {
        reject(new Error(`Found ${occurrences} occurrences...`));
    }

    // 5. 执行替换
    const newContent = baseContent.substring(0, matchResult.index)
        + normalizedNewText
        + baseContent.substring(matchResult.index + matchResult.matchLength);

    // 6. 恢复行尾并写入
    const finalContent = bom + restoreLineEndings(newContent, originalEnding);
    await ops.writeFile(absolutePath, finalContent);

    // 7. 生成 diff
    const diffResult = generateDiffString(baseContent, newContent);
}
```

#### 模糊匹配算法

```typescript
export function fuzzyFindText(content: string, oldText: string): FuzzyMatchResult {
    // 第一步：精确匹配
    const exactIndex = content.indexOf(oldText);
    if (exactIndex !== -1) {
        return { found: true, index: exactIndex, usedFuzzyMatch: false, ... };
    }

    // 第二步：模糊匹配（标准化空白和 Unicode 字符后匹配）
    const fuzzyContent = normalizeForFuzzyMatch(content);
    const fuzzyOldText = normalizeForFuzzyMatch(oldText);
    const fuzzyIndex = fuzzyContent.indexOf(fuzzyOldText);
    // ...
}
```

`normalizeForFuzzyMatch` 做了几件事：
- 去除每行尾部空白
- 将 Unicode 引号（如 `'` `'`）转换为 ASCII 引号
- 将各种 Unicode 破折号转换为 ASCII 连字符
- 将特殊空格（如不换行空格）转换为普通空格

这些标准化解决了 LLM 常见的"字符替换"问题 -- LLM 有时会将 ASCII 引号替换为 Unicode 智能引号。

#### Diff 生成

```typescript
export function generateDiffString(oldContent: string, newContent: string): {
    diff: string;
    firstChangedLine: number | undefined;
} {
    const parts = Diff.diffLines(oldContent, newContent);
    // 生成带行号的 unified diff，包含上下文行
    // +42 added line
    // -42 removed line
    //  42 context line
}
```

### 2. Grep 工具

源文件：`packages/coding-agent/src/core/tools/grep.ts`

#### 核心流程

```typescript
execute: async (_toolCallId, { pattern, path, glob, ignoreCase, literal, context, limit }) => {
    // 1. 获取 ripgrep 路径
    const rgPath = await ensureTool("rg", true);

    // 2. 构建命令行参数
    const args = ["--json", "--line-number", "--color=never", "--hidden"];
    if (ignoreCase) args.push("--ignore-case");
    if (literal) args.push("--fixed-strings");
    if (glob) args.push("--glob", glob);
    args.push(pattern, searchPath);

    // 3. 启动 ripgrep 子进程
    const child = spawn(rgPath, args);

    // 4. 流式解析 JSON 输出
    rl.on("line", (line) => {
        const event = JSON.parse(line);
        if (event.type === "match") {
            matchCount++;
            matches.push({ filePath: event.data.path.text, lineNumber: event.data.line_number });
            if (matchCount >= effectiveLimit) {
                child.kill();  // 达到限制就停止
            }
        }
    });

    // 5. 格式化结果（包含上下文行）
    for (const match of matches) {
        const block = await formatBlock(match.filePath, match.lineNumber);
        outputLines.push(...block);
    }

    // 6. 截断和通知
    const truncation = truncateHead(rawOutput, { maxLines: MAX_SAFE_INTEGER });
}
```

关键设计：使用 `--json` 模式获取结构化输出，而不是解析人类可读的文本。这使得匹配位置的提取更可靠。然后自己读取源文件获取上下文行，而不是用 rg 的 `-C` 参数 -- 这样可以更精细地控制输出格式。

### 3. Find 工具

源文件：`packages/coding-agent/src/core/tools/find.ts`

```typescript
// 使用 fd 命令搜索文件
const args = ["--glob", "--color=never", "--hidden", "--max-results", String(effectiveLimit)];

// 收集并尊重 .gitignore
const gitignoreFiles = new Set<string>();
for (const gitignorePath of gitignoreFiles) {
    args.push("--ignore-file", gitignorePath);
}

args.push(pattern, searchPath);
const result = spawnSync(fdPath, args);

// 结果路径相对化
const relativized = lines.map(line => path.relative(searchPath, line));
```

Find 使用 `fd`（一个快速的 `find` 替代品），通过 `--glob` 模式匹配文件名。如果 `fd` 不可用，可以 fallback 到 Node.js 的 `glob` 库。

---

## Python 实现策略

### Edit 工具
- 纯 Python 字符串操作，不需要外部依赖
- 用 `difflib` 替代 JS 的 `diff` 库生成 diff
- 模糊匹配用 Python 的 `str.translate` 和 `re` 实现 Unicode 标准化

### Grep 工具
- 优先调用 `subprocess.run(["rg", ...])` 使用 ripgrep
- Fallback 到 Python 的 `re` 模块逐文件搜索
- 使用 `shutil.which("rg")` 检测 ripgrep 是否可用

### Find 工具
- 使用 `pathlib.Path.glob()` 实现文件搜索
- 通过 `pathspec` 库或手动解析 `.gitignore` 实现忽略规则
- 简化版可以直接用 `glob` 模块

---

## Python 骨架代码

### edit.py

```python
# pi_agent/tools/edit.py
"""
Edit tool: find unique text in a file and replace it.

Algorithm:
1. Read file, detect line ending (CRLF/LF) and BOM
2. Normalize to LF for matching
3. Try exact match, then fuzzy match (whitespace/unicode normalization)
4. Verify uniqueness (must be exactly 1 occurrence)
5. Perform replacement, restore original line endings
6. Generate unified diff for display
"""

from __future__ import annotations

import difflib
import os
import re
import unicodedata
from dataclasses import dataclass
from typing import Any


@dataclass
class EditResult:
    """Result of an edit operation."""
    success: bool
    message: str
    diff: str = ""
    first_changed_line: int | None = None


# ---------------------------------------------------------------------------
# Line ending utilities
# ---------------------------------------------------------------------------

def detect_line_ending(content: str) -> str:
    """Detect the dominant line ending in content.

    Returns '\\r\\n' if CRLF appears before LF, otherwise '\\n'.
    """
    crlf_idx = content.find("\r\n")
    lf_idx = content.find("\n")
    if lf_idx == -1:
        return "\n"
    if crlf_idx == -1:
        return "\n"
    return "\r\n" if crlf_idx < lf_idx else "\n"


def normalize_to_lf(text: str) -> str:
    """Normalize all line endings to LF."""
    return text.replace("\r\n", "\n").replace("\r", "\n")


def restore_line_endings(text: str, ending: str) -> str:
    """Restore line endings to the original style."""
    if ending == "\r\n":
        return text.replace("\n", "\r\n")
    return text


def strip_bom(content: str) -> tuple[str, str]:
    """Strip UTF-8 BOM if present. Returns (bom, text)."""
    if content.startswith("\ufeff"):
        return "\ufeff", content[1:]
    return "", content


# ---------------------------------------------------------------------------
# Fuzzy matching
# ---------------------------------------------------------------------------

def normalize_for_fuzzy_match(text: str) -> str:
    """Normalize text for fuzzy matching.

    - Strip trailing whitespace from each line
    - Normalize smart quotes to ASCII
    - Normalize Unicode dashes to ASCII hyphen
    - Normalize special spaces to regular space
    """
    # TODO: Implement normalization
    # 1. Split by \n, strip trailing whitespace from each line, rejoin
    # 2. Replace smart single quotes (U+2018, U+2019, U+201A, U+201B) with '
    # 3. Replace smart double quotes (U+201C, U+201D, U+201E, U+201F) with "
    # 4. Replace various dashes (U+2010-U+2015, U+2212) with -
    # 5. Replace special spaces (U+00A0, U+2002-U+200A, U+202F, U+205F, U+3000) with space
    pass


@dataclass
class FuzzyMatchResult:
    """Result of a fuzzy text search."""
    found: bool
    index: int = -1
    match_length: int = 0
    used_fuzzy: bool = False
    content_for_replacement: str = ""


def fuzzy_find_text(content: str, old_text: str) -> FuzzyMatchResult:
    """Find old_text in content, trying exact match first, then fuzzy.

    When fuzzy matching is used, content_for_replacement is the
    normalized version of content.
    """
    # Exact match first
    idx = content.find(old_text)
    if idx != -1:
        return FuzzyMatchResult(
            found=True,
            index=idx,
            match_length=len(old_text),
            used_fuzzy=False,
            content_for_replacement=content,
        )

    # TODO: Fuzzy match
    # 1. Normalize both content and old_text with normalize_for_fuzzy_match
    # 2. Try find again on normalized versions
    # 3. If found, return with used_fuzzy=True and content_for_replacement=fuzzy_content
    # 4. If not found, return found=False
    pass


# ---------------------------------------------------------------------------
# Diff generation
# ---------------------------------------------------------------------------

def generate_diff(old_content: str, new_content: str, context_lines: int = 4) -> tuple[str, int | None]:
    """Generate a unified diff string with line numbers.

    Returns (diff_string, first_changed_line).
    Uses Python's difflib for the heavy lifting.
    """
    old_lines = old_content.splitlines(keepends=True)
    new_lines = new_content.splitlines(keepends=True)

    diff = difflib.unified_diff(
        old_lines, new_lines,
        fromfile="before", tofile="after",
        n=context_lines,
    )

    diff_str = "".join(diff)

    # Find first changed line number
    first_changed: int | None = None
    for line in diff_str.splitlines():
        if line.startswith("@@"):
            # Parse @@ -old,count +new,count @@
            match = re.search(r"\+(\d+)", line)
            if match:
                first_changed = int(match.group(1))
                break

    return diff_str, first_changed


# ---------------------------------------------------------------------------
# Edit tool definition
# ---------------------------------------------------------------------------

EDIT_TOOL_SCHEMA = {
    "type": "object",
    "properties": {
        "path": {"type": "string", "description": "Path to the file to edit"},
        "oldText": {"type": "string", "description": "Exact text to find and replace"},
        "newText": {"type": "string", "description": "New text to replace with"},
    },
    "required": ["path", "oldText", "newText"],
}


def execute_edit(cwd: str, path: str, old_text: str, new_text: str) -> EditResult:
    """Execute the edit operation.

    Steps:
    1. Resolve path relative to cwd
    2. Read file, strip BOM, detect line ending
    3. Normalize to LF
    4. Find old_text (exact then fuzzy)
    5. Check uniqueness
    6. Perform replacement
    7. Restore line endings, write file
    8. Generate diff

    Returns EditResult with success status, message, and diff.
    """
    abs_path = os.path.join(cwd, path) if not os.path.isabs(path) else path

    # Check file exists
    if not os.path.isfile(abs_path):
        return EditResult(success=False, message=f"File not found: {path}")

    # Read file
    with open(abs_path, "r", encoding="utf-8") as f:
        raw_content = f.read()

    # Strip BOM and detect line ending
    bom, content = strip_bom(raw_content)
    original_ending = detect_line_ending(content)
    normalized = normalize_to_lf(content)
    normalized_old = normalize_to_lf(old_text)
    normalized_new = normalize_to_lf(new_text)

    # Find the text
    match = fuzzy_find_text(normalized, normalized_old)
    if not match.found:
        return EditResult(
            success=False,
            message=f"Could not find the exact text in {path}. "
                    "The old text must match exactly including whitespace.",
        )

    # TODO: Check uniqueness
    # Count occurrences using fuzzy-normalized content
    # If > 1, return error with count
    # Hint: use normalize_for_fuzzy_match on both content and old_text,
    #       then count with .count() or split().

    # TODO: Perform replacement
    # Use match.content_for_replacement, match.index, match.match_length
    # new_content = before + normalized_new + after

    # TODO: Verify change was made (old != new)

    # TODO: Restore line endings and write
    # final_content = bom + restore_line_endings(new_content, original_ending)
    # Write to file

    # TODO: Generate diff
    # diff_str, first_line = generate_diff(base_content, new_content)

    return EditResult(
        success=True,
        message=f"Successfully replaced text in {path}.",
        # diff=diff_str,
        # first_changed_line=first_line,
    )


def create_edit_tool(cwd: str) -> dict[str, Any]:
    """Create the edit tool definition for the Agent."""
    return {
        "name": "edit",
        "description": "Edit a file by replacing exact text. "
                       "The oldText must match exactly (including whitespace).",
        "parameters": EDIT_TOOL_SCHEMA,
        "execute": lambda tool_call_id, args, signal=None: execute_edit(
            cwd, args["path"], args["oldText"], args["newText"]
        ),
    }
```

### grep.py

```python
# pi_agent/tools/grep.py
"""
Grep tool: search file contents using ripgrep (rg) with Python fallback.

Strategy:
- Try ripgrep via subprocess (fast, respects .gitignore)
- Fallback to Python re + os.walk (slower but always available)
"""

from __future__ import annotations

import json
import os
import re
import shutil
import subprocess
from dataclasses import dataclass
from typing import Any


DEFAULT_LIMIT = 100
MAX_OUTPUT_BYTES = 64 * 1024  # 64 KB
MAX_LINE_LENGTH = 500


@dataclass
class GrepMatch:
    """A single grep match."""
    file_path: str
    line_number: int
    line_text: str


@dataclass
class GrepResult:
    """Result of a grep operation."""
    output: str
    match_count: int
    truncated: bool = False
    limit_reached: bool = False


# ---------------------------------------------------------------------------
# ripgrep integration
# ---------------------------------------------------------------------------

def _find_rg() -> str | None:
    """Find ripgrep binary. Returns path or None."""
    return shutil.which("rg")


def _run_rg(
    pattern: str,
    search_path: str,
    *,
    glob_filter: str | None = None,
    ignore_case: bool = False,
    literal: bool = False,
    limit: int = DEFAULT_LIMIT,
) -> list[GrepMatch]:
    """Run ripgrep and parse JSON output.

    Returns a list of GrepMatch objects, up to `limit` matches.
    """
    rg_path = _find_rg()
    if rg_path is None:
        raise FileNotFoundError("ripgrep (rg) not found")

    args = [rg_path, "--json", "--line-number", "--color=never", "--hidden"]
    if ignore_case:
        args.append("--ignore-case")
    if literal:
        args.append("--fixed-strings")
    if glob_filter:
        args.extend(["--glob", glob_filter])
    args.extend([pattern, search_path])

    # TODO: Run subprocess, parse JSON output, collect matches
    # Hint:
    # result = subprocess.run(args, capture_output=True, text=True, timeout=30)
    # Parse each line of stdout as JSON
    # For lines where event["type"] == "match":
    #   extract file_path = event["data"]["path"]["text"]
    #   extract line_number = event["data"]["line_number"]
    #   extract line_text = event["data"]["lines"]["text"]
    #   append GrepMatch
    #   stop if len(matches) >= limit
    matches: list[GrepMatch] = []
    return matches


# ---------------------------------------------------------------------------
# Python fallback
# ---------------------------------------------------------------------------

def _python_grep(
    pattern: str,
    search_path: str,
    *,
    glob_filter: str | None = None,
    ignore_case: bool = False,
    literal: bool = False,
    limit: int = DEFAULT_LIMIT,
) -> list[GrepMatch]:
    """Pure Python grep fallback using re + os.walk.

    Slower than ripgrep but always available.
    Does not respect .gitignore (simplified).
    """
    if literal:
        regex = re.compile(re.escape(pattern), re.IGNORECASE if ignore_case else 0)
    else:
        flags = re.IGNORECASE if ignore_case else 0
        try:
            regex = re.compile(pattern, flags)
        except re.error as e:
            raise ValueError(f"Invalid regex pattern: {e}")

    matches: list[GrepMatch] = []

    if os.path.isfile(search_path):
        # Search single file
        try:
            with open(search_path, "r", encoding="utf-8", errors="replace") as f:
                for i, line in enumerate(f, 1):
                    if regex.search(line):
                        matches.append(GrepMatch(search_path, i, line.rstrip("\n\r")))
                        if len(matches) >= limit:
                            return matches
        except (OSError, UnicodeDecodeError):
            pass
        return matches

    # Walk directory
    for root, _dirs, files in os.walk(search_path):
        # Skip hidden/build directories
        if "/.git/" in root or "/node_modules/" in root or "/__pycache__/" in root:
            continue

        for fname in files:
            # TODO: Apply glob filter if provided
            # Hint: use fnmatch.fnmatch(fname, glob_filter)

            fpath = os.path.join(root, fname)
            try:
                with open(fpath, "r", encoding="utf-8", errors="replace") as f:
                    for i, line in enumerate(f, 1):
                        if regex.search(line):
                            matches.append(GrepMatch(fpath, i, line.rstrip("\n\r")))
                            if len(matches) >= limit:
                                return matches
            except (OSError, UnicodeDecodeError):
                continue

    return matches


# ---------------------------------------------------------------------------
# Result formatting
# ---------------------------------------------------------------------------

def _format_matches(
    matches: list[GrepMatch],
    search_path: str,
    context_lines: int = 0,
) -> str:
    """Format grep matches into a readable string.

    Each match shows: relative_path:line_number: line_text
    Lines are truncated to MAX_LINE_LENGTH characters.
    """
    # TODO: Implement formatting
    # For each match:
    # 1. Compute relative path from search_path
    # 2. Truncate line_text if longer than MAX_LINE_LENGTH
    # 3. Format as "relative_path:line_number: line_text"
    # Join with newlines
    #
    # For context_lines > 0, read the file and include surrounding lines
    # (marked with - instead of : for non-match lines)
    lines: list[str] = []
    for m in matches:
        rel_path = os.path.relpath(m.file_path, search_path)
        text = m.line_text
        if len(text) > MAX_LINE_LENGTH:
            text = text[:MAX_LINE_LENGTH] + "..."
        lines.append(f"{rel_path}:{m.line_number}: {text}")
    return "\n".join(lines)


# ---------------------------------------------------------------------------
# Grep tool definition
# ---------------------------------------------------------------------------

GREP_TOOL_SCHEMA = {
    "type": "object",
    "properties": {
        "pattern": {"type": "string", "description": "Search pattern (regex or literal)"},
        "path": {"type": "string", "description": "Directory or file to search"},
        "glob": {"type": "string", "description": "Filter files by glob pattern"},
        "ignoreCase": {"type": "boolean", "description": "Case-insensitive search"},
        "literal": {"type": "boolean", "description": "Treat pattern as literal string"},
        "context": {"type": "integer", "description": "Context lines before/after match"},
        "limit": {"type": "integer", "description": "Maximum matches to return"},
    },
    "required": ["pattern"],
}


def execute_grep(
    cwd: str,
    pattern: str,
    path: str | None = None,
    glob_filter: str | None = None,
    ignore_case: bool = False,
    literal: bool = False,
    context: int = 0,
    limit: int = DEFAULT_LIMIT,
) -> GrepResult:
    """Execute grep: try ripgrep first, fall back to Python."""
    search_path = os.path.join(cwd, path) if path and not os.path.isabs(path) else (path or cwd)

    if not os.path.exists(search_path):
        raise FileNotFoundError(f"Path not found: {search_path}")

    # Try ripgrep first
    try:
        matches = _run_rg(
            pattern, search_path,
            glob_filter=glob_filter,
            ignore_case=ignore_case,
            literal=literal,
            limit=limit,
        )
    except FileNotFoundError:
        # ripgrep not available, use Python fallback
        matches = _python_grep(
            pattern, search_path,
            glob_filter=glob_filter,
            ignore_case=ignore_case,
            literal=literal,
            limit=limit,
        )

    if not matches:
        return GrepResult(output="No matches found", match_count=0)

    output = _format_matches(matches, search_path, context)

    # Check truncation
    limit_reached = len(matches) >= limit
    truncated = len(output.encode("utf-8")) > MAX_OUTPUT_BYTES
    if truncated:
        output = output.encode("utf-8")[:MAX_OUTPUT_BYTES].decode("utf-8", errors="ignore")

    notices: list[str] = []
    if limit_reached:
        notices.append(f"{limit} matches limit reached")
    if truncated:
        notices.append(f"{MAX_OUTPUT_BYTES // 1024}KB limit reached")
    if notices:
        output += f"\n\n[{'. '.join(notices)}]"

    return GrepResult(
        output=output,
        match_count=len(matches),
        truncated=truncated,
        limit_reached=limit_reached,
    )


def create_grep_tool(cwd: str) -> dict[str, Any]:
    """Create the grep tool definition for the Agent."""
    return {
        "name": "grep",
        "description": f"Search file contents for a pattern. Respects .gitignore. "
                       f"Truncated to {DEFAULT_LIMIT} matches or {MAX_OUTPUT_BYTES // 1024}KB.",
        "parameters": GREP_TOOL_SCHEMA,
        "execute": lambda tool_call_id, args, signal=None: execute_grep(
            cwd,
            args["pattern"],
            path=args.get("path"),
            glob_filter=args.get("glob"),
            ignore_case=args.get("ignoreCase", False),
            literal=args.get("literal", False),
            context=args.get("context", 0),
            limit=args.get("limit", DEFAULT_LIMIT),
        ),
    }
```

### find.py

```python
# pi_agent/tools/find.py
"""
Find tool: search for files by glob pattern.

Strategy: use pathlib.glob (always available).
Optionally use fd via subprocess for speed.
"""

from __future__ import annotations

import os
from pathlib import Path
from typing import Any


DEFAULT_LIMIT = 1000
MAX_OUTPUT_BYTES = 64 * 1024

# Directories to always skip
SKIP_DIRS = {".git", "node_modules", "__pycache__", ".venv", "venv", ".tox"}


def execute_find(
    cwd: str,
    pattern: str,
    path: str | None = None,
    limit: int = DEFAULT_LIMIT,
) -> dict[str, Any]:
    """Find files matching a glob pattern.

    Uses pathlib.glob for simplicity. Skips common non-project directories.

    Returns dict with:
    - content: list of text blocks
    - details: truncation info if applicable
    """
    search_path = Path(os.path.join(cwd, path)) if path and not os.path.isabs(path) else Path(path or cwd)

    if not search_path.exists():
        raise FileNotFoundError(f"Path not found: {search_path}")

    # TODO: Implement file search
    # 1. Use search_path.glob(pattern) to find matching files
    # 2. Filter out files in SKIP_DIRS
    # 3. Collect up to `limit` results
    # 4. Make paths relative to search_path
    # 5. Sort alphabetically
    # 6. Join with newlines
    # 7. Apply byte truncation if needed
    #
    # Hint:
    # results = []
    # for match in search_path.glob(pattern):
    #     if any(skip in match.parts for skip in SKIP_DIRS):
    #         continue
    #     results.append(str(match.relative_to(search_path)))
    #     if len(results) >= limit:
    #         break
    results: list[str] = []

    if not results:
        return {
            "content": [{"type": "text", "text": "No files found matching pattern"}],
            "details": None,
        }

    output = "\n".join(results)

    notices: list[str] = []
    details: dict[str, Any] = {}

    if len(results) >= limit:
        notices.append(f"{limit} results limit reached")
        details["resultLimitReached"] = limit

    if len(output.encode("utf-8")) > MAX_OUTPUT_BYTES:
        output = output.encode("utf-8")[:MAX_OUTPUT_BYTES].decode("utf-8", errors="ignore")
        notices.append(f"{MAX_OUTPUT_BYTES // 1024}KB limit reached")
        details["truncated"] = True

    if notices:
        output += f"\n\n[{'. '.join(notices)}]"

    return {
        "content": [{"type": "text", "text": output}],
        "details": details if details else None,
    }


FIND_TOOL_SCHEMA = {
    "type": "object",
    "properties": {
        "pattern": {
            "type": "string",
            "description": "Glob pattern to match files, e.g. '*.py', '**/*.json'",
        },
        "path": {"type": "string", "description": "Directory to search in"},
        "limit": {"type": "integer", "description": "Maximum results"},
    },
    "required": ["pattern"],
}


def create_find_tool(cwd: str) -> dict[str, Any]:
    """Create the find tool definition for the Agent."""
    return {
        "name": "find",
        "description": f"Search for files by glob pattern. Respects .gitignore. "
                       f"Truncated to {DEFAULT_LIMIT} results or {MAX_OUTPUT_BYTES // 1024}KB.",
        "parameters": FIND_TOOL_SCHEMA,
        "execute": lambda tool_call_id, args, signal=None: execute_find(
            cwd,
            args["pattern"],
            path=args.get("path"),
            limit=args.get("limit", DEFAULT_LIMIT),
        ),
    }
```

---

## 练习题

### 练习 1：实现 Edit 工具的唯一文本匹配

补全 `edit.py` 中的 `normalize_for_fuzzy_match` 和 `fuzzy_find_text` 函数。测试用例：

```python
# 精确匹配
result = fuzzy_find_text("hello world", "hello")
assert result.found and result.index == 0 and not result.used_fuzzy

# 模糊匹配（尾部空白差异）
result = fuzzy_find_text("hello   \nworld", "hello\nworld")
assert result.found and result.used_fuzzy

# 未找到
result = fuzzy_find_text("hello world", "goodbye")
assert not result.found
```

### 练习 2：实现 Grep 的 ripgrep 集成

补全 `grep.py` 中的 `_run_rg` 函数。使用 `subprocess.run` 调用 rg，解析其 JSON 输出。在你的机器上安装 ripgrep (`brew install ripgrep` 或 `pip install ripgrep`) 后测试：

```python
matches = _run_rg("def ", ".", glob_filter="*.py")
print(f"Found {len(matches)} matches")
for m in matches[:5]:
    print(f"  {m.file_path}:{m.line_number}: {m.line_text[:60]}")
```

### 练习 3：实现 Find 工具的 glob 搜索

补全 `find.py` 中的 `execute_find` 函数。验证：

```python
result = execute_find(".", "**/*.py")
print(result["content"][0]["text"][:500])
```

### 练习 4：用 Agent 测试编辑文件

创建一个临时文件，用 `execute_edit` 修改它，验证文件内容和 diff 输出。测试边界情况：CRLF 文件、BOM 文件、重复文本。

### 练习 5（进阶）：实现 Grep 的上下文行

修改 `_format_matches`，当 `context_lines > 0` 时，读取源文件并输出匹配行前后的上下文行。非匹配行用 `-` 分隔符标记：

```
src/main.py-10- import os
src/main.py:11: import re  # <- match
src/main.py-12- import sys
```

---

## 产出文件

完成所有练习后，你应该得到三个可独立测试的工具模块：
- `pi_agent/tools/edit.py` -- 精确文本替换
- `pi_agent/tools/grep.py` -- 内容搜索（ripgrep + Python fallback）
- `pi_agent/tools/find.py` -- 文件发现（pathlib.glob）
