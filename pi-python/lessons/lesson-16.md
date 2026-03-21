# Lesson 16: 系统提示词构建

## 课程概述

系统提示词（system prompt）是 Agent 的"操作手册"。它告诉 LLM 自己是谁、有哪些工具可用、项目上下文是什么、当前时间日期等。好的系统提示词直接决定了 Agent 的行为质量。

在 pi-mono 中，系统提示词不是一段静态文本，而是**动态组装**的 -- 根据当前启用的工具、项目中的上下文文件（如 CLAUDE.md）、技能列表等因素，每次会话开始时重新构建。

本课我们将：
1. 深入阅读 `system-prompt.ts` 的源码，理解组装流程
2. 讨论动态组装的设计理由
3. 用 Python 实现一个等价的系统提示词构建器

**前置知识**：Lesson 08-12（Agent 运行时，特别是 Tool 定义）。

**产出文件**：`pi_coding/system_prompt.py`

---

## TS 源码导读

源文件：`packages/coding-agent/src/core/system-prompt.ts`

### 1. 工具描述注册表

```typescript
const toolDescriptions: Record<string, string> = {
    read: "Read file contents",
    bash: "Execute bash commands (ls, grep, find, etc.)",
    edit: "Make surgical edits to files (find exact text and replace)",
    write: "Create or overwrite files",
    grep: "Search file contents for patterns (respects .gitignore)",
    find: "Find files by glob pattern (respects .gitignore)",
    ls: "List directory contents",
};
```

这是一个简单的字典，为每个内置工具提供一句话描述。当 Agent 自定义工具时，可以通过 `toolSnippets` 字段覆盖或补充这些描述。

### 2. BuildSystemPromptOptions 接口

```typescript
export interface BuildSystemPromptOptions {
    customPrompt?: string;
    selectedTools?: string[];
    toolSnippets?: Record<string, string>;
    promptGuidelines?: string[];
    appendSystemPrompt?: string;
    cwd?: string;
    contextFiles?: Array<{ path: string; content: string }>;
    skills?: Skill[];
}
```

这个接口定义了构建系统提示词所需的全部输入。关键字段：
- `customPrompt` -- 如果提供，替换默认提示词（但仍然附加上下文和环境信息）
- `selectedTools` -- 选择哪些工具可用（默认 `[read, bash, edit, write]`）
- `contextFiles` -- 项目上下文文件（如 CLAUDE.md、.pirc 等）
- `skills` -- 已注册的技能列表

### 3. buildSystemPrompt -- 主函数

函数的核心流程分两条路径：

**路径 A：自定义提示词** -- 如果 `customPrompt` 存在，以它为基础，附加上下文文件、技能、日期时间和工作目录。

**路径 B：默认提示词** -- 动态组装完整提示词，包含以下部分：

```typescript
// 1. 工具列表
const toolsList = tools.map((name) => {
    const snippet = toolSnippets?.[name] ?? toolDescriptions[name] ?? name;
    return `- ${name}: ${snippet}`;
}).join("\n");

// 2. 使用指南（根据可用工具动态生成）
if (hasBash && (hasGrep || hasFind || hasLs)) {
    addGuideline("Prefer grep/find/ls tools over bash for file exploration");
}
if (hasRead && hasEdit) {
    addGuideline("Use read to examine files before editing.");
}

// 3. 项目上下文文件
if (contextFiles.length > 0) {
    prompt += "\n\n# Project Context\n\n";
    for (const { path, content } of contextFiles) {
        prompt += `## ${path}\n\n${content}\n\n`;
    }
}

// 4. 技能描述
if (hasRead && skills.length > 0) {
    prompt += formatSkillsForPrompt(skills);
}

// 5. 环境信息（最后附加）
prompt += `\nCurrent date and time: ${dateTime}`;
prompt += `\nCurrent working directory: ${resolvedCwd}`;
```

### 4. 使用指南的去重机制

```typescript
const guidelinesList: string[] = [];
const guidelinesSet = new Set<string>();
const addGuideline = (guideline: string): void => {
    if (guidelinesSet.has(guideline)) return;
    guidelinesSet.add(guideline);
    guidelinesList.push(guideline);
};
```

用 Set 去重，保证同一条指南不会出现两次。外部（通过 `promptGuidelines`）和内部生成的指南合并后统一去重。

---

## 设计解析

### 为什么系统提示词要动态组装？

**工具列表可变**。不同的运行模式启用不同的工具。例如只读模式只有 `read` 和 `grep`，完整模式有全部七个工具。指南也要跟着变 -- 没有 `grep` 工具时，不应该告诉 LLM "优先用 grep 而不是 bash"。

**上下文文件可变**。项目根目录可能有 `CLAUDE.md`、`.pirc` 或自定义配置文件。这些文件的内容在运行时读取并注入系统提示词。不同项目、甚至同一项目的不同时间点，上下文文件的内容都不同。

**日期时间需要更新**。LLM 不知道当前时间，系统提示词中包含时间戳可以让 LLM 正确理解 "今天"、"最近" 等时间概念。

**可扩展性**。Extension 系统允许第三方插件注入额外的指南和工具描述。静态文本无法支持这种扩展。

### 为什么工具描述和使用指南分开？

工具描述是**客观的功能说明**（"Read file contents"），而使��指南是**行为约束**（"Use read to examine files before editing"）。指南根据工具组合动态生成 -- 只有当 `read` 和 `edit` 同时存在时，才需要 "先 read 再 edit" 的指南。

---

## Python 骨架代码

```python
# pi_coding/system_prompt.py
"""
System prompt construction for the coding agent.

Dynamically assembles the system prompt from:
- Tool descriptions and usage guidelines
- Project context files (e.g. CLAUDE.md)
- Working directory and environment info
- Current date/time
- Skills descriptions
"""

from __future__ import annotations

import os
from dataclasses import dataclass, field
from datetime import datetime
from typing import Any


# ---------------------------------------------------------------------------
# Tool descriptions registry
# ---------------------------------------------------------------------------

TOOL_DESCRIPTIONS: dict[str, str] = {
    "read": "Read file contents",
    "bash": "Execute bash commands (ls, grep, find, etc.)",
    "edit": "Make surgical edits to files (find exact text and replace)",
    "write": "Create or overwrite files",
    "grep": "Search file contents for patterns (respects .gitignore)",
    "find": "Find files by glob pattern (respects .gitignore)",
    "ls": "List directory contents",
}


@dataclass
class ContextFile:
    """A project context file (path + content)."""
    path: str
    content: str


@dataclass
class Skill:
    """A registered skill with name and description."""
    name: str
    description: str
    # TODO: Add location, parameters, etc.


@dataclass
class BuildSystemPromptOptions:
    """Options for building the system prompt."""
    custom_prompt: str | None = None
    selected_tools: list[str] | None = None
    tool_snippets: dict[str, str] = field(default_factory=dict)
    prompt_guidelines: list[str] = field(default_factory=list)
    append_system_prompt: str | None = None
    cwd: str | None = None
    context_files: list[ContextFile] = field(default_factory=list)
    skills: list[Skill] = field(default_factory=list)


# ---------------------------------------------------------------------------
# Section builders
# ---------------------------------------------------------------------------

def _build_tool_section(tools: list[str], snippets: dict[str, str]) -> str:
    """Build the 'Available tools' section.

    For each tool name, look up its description from:
    1. Custom snippets (override)
    2. TOOL_DESCRIPTIONS (built-in)
    3. Fall back to the tool name itself

    Returns a string like:
        - read: Read file contents
        - bash: Execute bash commands
    """
    # TODO: Implement tool list generation
    # Hint: for each tool in `tools`, get snippet or description or name
    # Join with newlines, prefix each with "- "
    pass


def _build_guidelines(
    tools: list[str],
    extra_guidelines: list[str],
) -> str:
    """Build the 'Guidelines' section based on available tools.

    Rules:
    - If bash is available but not grep/find/ls:
      add "Use bash for file operations like ls, rg, find"
    - If bash AND (grep or find or ls) are available:
      add "Prefer grep/find/ls tools over bash for file exploration"
    - If read AND edit are available:
      add "Use read to examine files before editing."
    - If edit is available:
      add "Use edit for precise changes (old text must match exactly)"
    - If write is available:
      add "Use write only for new files or complete rewrites"
    - Always add: "Be concise in your responses"
    - Always add: "Show file paths clearly when working with files"
    - Deduplicate guidelines (preserve order)
    """
    seen: set[str] = set()
    guidelines: list[str] = []

    def add(g: str) -> None:
        if g not in seen:
            seen.add(g)
            guidelines.append(g)

    has_bash = "bash" in tools
    has_edit = "edit" in tools
    has_write = "write" in tools
    has_grep = "grep" in tools
    has_find = "find" in tools
    has_ls = "ls" in tools
    has_read = "read" in tools

    # TODO: Implement conditional guideline logic (see docstring above)
    # About 10-15 lines of if/elif statements

    # Add extra guidelines from caller
    for g in extra_guidelines:
        stripped = g.strip()
        if stripped:
            add(stripped)

    # Always-present guidelines
    add("Be concise in your responses")
    add("Show file paths clearly when working with files")

    return "\n".join(f"- {g}" for g in guidelines)


def _build_context_section(context_files: list[ContextFile]) -> str:
    """Build the 'Project Context' section from context files.

    Format:
        # Project Context

        Project-specific instructions and guidelines:

        ## path/to/file.md

        <file content>

    Returns empty string if no context files.
    """
    # TODO: Implement context section generation
    # Hint: iterate context_files, format each as ## path + content
    pass


def _build_skills_section(skills: list[Skill]) -> str:
    """Build the skills description section.

    Format:
        # Available Skills

        - skill_name: description
        ...

    Returns empty string if no skills.
    """
    if not skills:
        return ""
    lines = ["# Available Skills", ""]
    for skill in skills:
        lines.append(f"- {skill.name}: {skill.description}")
    return "\n".join(lines)


def _build_environment_section(cwd: str) -> str:
    """Build the environment info (date/time + working directory).

    Returns two lines:
        Current date and time: <formatted datetime>
        Current working directory: <cwd>
    """
    now = datetime.now()
    date_str = now.strftime("%A, %B %d, %Y %I:%M:%S %p")
    return f"Current date and time: {date_str}\nCurrent working directory: {cwd}"


# ---------------------------------------------------------------------------
# Main builder
# ---------------------------------------------------------------------------

def build_system_prompt(options: BuildSystemPromptOptions | None = None) -> str:
    """Build the complete system prompt.

    Two paths:
    1. If custom_prompt is provided, use it as base and append context/skills/env.
    2. Otherwise, assemble the default prompt from sections.

    The default prompt structure:
        <identity paragraph>

        Available tools:
        <tool list>

        Guidelines:
        <guideline list>

        <append_system_prompt if any>

        # Project Context
        <context files>

        # Available Skills
        <skills>

        Current date and time: ...
        Current working directory: ...
    """
    if options is None:
        options = BuildSystemPromptOptions()

    cwd = options.cwd or os.getcwd()
    tools = options.selected_tools or ["read", "bash", "edit", "write"]

    # --- Path A: custom prompt ---
    if options.custom_prompt:
        prompt = options.custom_prompt
        if options.append_system_prompt:
            prompt += f"\n\n{options.append_system_prompt}"
        ctx = _build_context_section(options.context_files)
        if ctx:
            prompt += f"\n\n{ctx}"
        has_read = not options.selected_tools or "read" in tools
        if has_read:
            skills_section = _build_skills_section(options.skills)
            if skills_section:
                prompt += f"\n\n{skills_section}"
        prompt += f"\n{_build_environment_section(cwd)}"
        return prompt

    # --- Path B: default prompt ---
    # TODO: Assemble the full default prompt
    # 1. Identity paragraph
    # 2. Tool section from _build_tool_section()
    # 3. Guidelines from _build_guidelines()
    # 4. Append section (if any)
    # 5. Context section (if any)
    # 6. Skills section (if any, and if read tool is available)
    # 7. Environment section (always last)
    #
    # Use the helper functions above. About 15-20 lines.
    pass


# ---------------------------------------------------------------------------
# Quick test
# ---------------------------------------------------------------------------

if __name__ == "__main__":
    # Test with defaults
    prompt = build_system_prompt()
    print("=== Default prompt ===")
    print(prompt)
    print()

    # Test with context files
    options = BuildSystemPromptOptions(
        context_files=[
            ContextFile("CLAUDE.md", "# Project Rules\n\n- No any types"),
        ],
        skills=[
            Skill("commit", "Create a git commit with a message"),
        ],
        selected_tools=["read", "bash", "edit", "write", "grep", "find"],
    )
    prompt = build_system_prompt(options)
    print("=== Full prompt ===")
    print(prompt)
```

---

## 练习题

### 练习 1：实现 `_build_tool_section`

补全 `_build_tool_section` 函数。对于每个工具名，优先使用 `snippets` 字典中的描述，其次使用 `TOOL_DESCRIPTIONS` 中的描述，最后用工具名本身作为兜底。

验证方法：
```python
result = _build_tool_section(["read", "bash", "custom_tool"], {"custom_tool": "My custom tool"})
assert "- read: Read file contents" in result
assert "- custom_tool: My custom tool" in result
```

### 练习 2：实现 `_build_guidelines` 中的条件逻辑

根据函数 docstring 中的规则，补全条件判断部分。重点理解：为什么当 `bash` 和 `grep` 同时存在时要提示"优先用 grep"？

验证方法：
```python
g = _build_guidelines(["bash", "grep", "read", "edit"], [])
assert "Prefer grep" in g
assert "Use read to examine files before editing" in g
```

### 练习 3：实现 `_build_context_section`

补全上下文文件的格式化逻辑。注意空行的处理 -- 每个文件之间需要空行分隔。

### 练习 4：组装完整的默认系统提示词

补全 `build_system_prompt` 函数的 Path B。运行 `__main__` 测试，确保输出包含所有预期部分：身份声明、工具列表、指南、上下文、日期时间。

### 练习 5（进阶）：实现工具感知的指南生成

修改 `_build_guidelines`，使其在 `edit` 或 `write` 可用时添加："When summarizing your actions, output plain text directly - do NOT use cat or bash to display what you did"。想一想：为什么只有在可以写文件时才需要这条指南？

---

## 产出文件

完成所有练习后，你应该得到一个可以独立运行的 `pi_coding/system_prompt.py`，能够根据配置动态生成系统提示词。
