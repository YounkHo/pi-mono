# Lesson 21: 打印模式与 CLI

## 课程概述

交互模式适合日常开发，但很多场景需要**非交互**使用：脚本自动化、管道组合、CI/CD 集成。本课实现两个模块：

1. **Print Mode** -- 单次执行模式：接收命令行提示词，输出结果，退出
2. **CLI 参数解析** -- 解析命令行参数，支持模型选择、模式切换等

pi-mono 中的 print mode 实现在 `packages/coding-agent/src/modes/print-mode.ts`（仅 124 行），是整个项目中最简洁的模块之一。CLI 参数解析在 `packages/coding-agent/src/cli/args.ts`，模型模糊匹配在 `packages/coding-agent/src/core/model-resolver.ts`。

完成本课后，你将掌握：
- 非交互模式的设计：输出纯文本 vs JSON 事件流
- 命令行参数解析的手写实现 vs argparse
- 模型 ID 模糊匹配算法
- `pyproject.toml` 配置使 `python -m pi_coding` 可用

**前置知识**：Lesson 20（交互模式）。

**产出文件**：`pi_coding/print_mode.py`, `pi_coding/cli.py`, `pyproject.toml`

---

## TS 源码导读

### 1. print-mode.ts -- 完整源码分析

这个文件只有 124 行，我们可以完整分析。首先看接口定义：

```typescript
export interface PrintModeOptions {
    /** 输出模式: "text" 只输出最终回复, "json" 输出所有事件 */
    mode: "text" | "json";
    /** 额外的后续消息 */
    messages?: string[];
    /** 第一条消息 */
    initialMessage?: string;
    /** 附加图片 */
    initialImages?: ImageContent[];
}
```

核心逻辑：

```typescript
export async function runPrintMode(
    session: AgentSession,
    options: PrintModeOptions,
): Promise<void> {
    const { mode, messages = [], initialMessage } = options;

    // JSON 模式：输出 session header
    if (mode === "json") {
        const header = session.sessionManager.getHeader();
        if (header) console.log(JSON.stringify(header));
    }

    // 绑定扩展（无 UI）
    await session.bindExtensions({ ... });

    // 订阅事件
    session.subscribe((event) => {
        if (mode === "json") {
            // JSON 模式：逐行输出每个事件
            console.log(JSON.stringify(event));
        }
        // text 模式：不处理事件，最后一次性输出
    });

    // 发送消息
    if (initialMessage) {
        await session.prompt(initialMessage);
    }
    for (const message of messages) {
        await session.prompt(message);
    }

    // text 模式：从最终状态提取回复
    if (mode === "text") {
        const state = session.state;
        const lastMessage = state.messages[state.messages.length - 1];
        if (lastMessage?.role === "assistant") {
            if (lastMessage.stopReason === "error" || lastMessage.stopReason === "aborted") {
                console.error(lastMessage.errorMessage || `Request ${lastMessage.stopReason}`);
                process.exit(1);
            }
            for (const content of lastMessage.content) {
                if (content.type === "text") {
                    console.log(content.text);
                }
            }
        }
    }
}
```

注意两种模式的关键差异：

- **text 模式**：完全忽略中间事件，只在最后提取 assistant 回复的文本部分输出到 stdout。这使得 `pi -p "explain this function" | clipboard` 这样的管道操作成为可能。
- **json 模式**：将每个事件序列化为 JSON 逐行输出（JSON Lines 格式）。适合程序化消费，比如构建 Web UI 或日志分析。

### 2. 模型模糊匹配

源文件：`packages/coding-agent/src/core/model-resolver.ts`

用户输入 `--model sonnet` 时，需要匹配到实际的模型 ID `claude-sonnet-4-20250514`。匹配算法分为三级：

```typescript
function tryMatchModel(
    modelPattern: string,
    availableModels: Model<Api>[],
): Model<Api> | undefined {
    // 级别 1：provider/modelId 精确匹配
    const slashIndex = modelPattern.indexOf("/");
    if (slashIndex !== -1) {
        const provider = modelPattern.substring(0, slashIndex);
        const modelId = modelPattern.substring(slashIndex + 1);
        const match = availableModels.find(
            (m) => m.provider.toLowerCase() === provider.toLowerCase()
                && m.id.toLowerCase() === modelId.toLowerCase()
        );
        if (match) return match;
    }

    // 级别 2：精确 ID 匹配（不区分大小写）
    const exactMatch = availableModels.find(
        (m) => m.id.toLowerCase() === modelPattern.toLowerCase()
    );
    if (exactMatch) return exactMatch;

    // 级别 3：部分匹配（ID 或 name 包含模式）
    const matches = availableModels.filter(
        (m) => m.id.toLowerCase().includes(modelPattern.toLowerCase())
            || m.name?.toLowerCase().includes(modelPattern.toLowerCase())
    );

    if (matches.length === 0) return undefined;

    // 优先选别名（无日期后缀），否则选最新的日期版本
    const aliases = matches.filter((m) => isAlias(m.id));
    const dated = matches.filter((m) => !isAlias(m.id));

    if (aliases.length > 0) {
        aliases.sort((a, b) => b.id.localeCompare(a.id));
        return aliases[0];
    } else {
        dated.sort((a, b) => b.id.localeCompare(a.id));
        return dated[0];
    }
}
```

别名判断逻辑很简单 -- 检查 ID 是否以日期模式 `-YYYYMMDD` 结尾：

```typescript
function isAlias(id: string): boolean {
    if (id.endsWith("-latest")) return true;
    const datePattern = /-\d{8}$/;
    return !datePattern.test(id);
}
```

还有一个高级特性：模型模式可以附带 thinking level 后缀，如 `sonnet:high`。解析时用最后一个冒号分割，检查后缀是否是合法的 thinking level：

```typescript
export function parseModelPattern(pattern, availableModels): ParsedModelResult {
    // 先尝试整体匹配
    const exactMatch = tryMatchModel(pattern, availableModels);
    if (exactMatch) return { model: exactMatch, thinkingLevel: undefined };

    // 无匹配，尝试在最后一个冒号处分割
    const lastColonIndex = pattern.lastIndexOf(":");
    if (lastColonIndex === -1) return { model: undefined };

    const prefix = pattern.substring(0, lastColonIndex);
    const suffix = pattern.substring(lastColonIndex + 1);

    if (isValidThinkingLevel(suffix)) {
        // 递归匹配前缀部分
        const result = parseModelPattern(prefix, availableModels);
        if (result.model) return { model: result.model, thinkingLevel: suffix };
    }
    // ...
}
```

这种递归设计巧妙地处理了模型 ID 本身包含冒号的情况（如 OpenRouter 的 `openai/gpt-4o:extended`）。

### 3. CLI 参数解析

源文件：`packages/coding-agent/src/cli/args.ts`

pi-mono 手写了 CLI 参数解析（而不是用 commander.js 或 yargs），这是因为它需要处理一些特殊情况：未知 flag 转发给扩展、位置参数作为消息等。

核心接口：

```typescript
export interface Args {
    provider?: string;
    model?: string;
    apiKey?: string;
    systemPrompt?: string;
    thinking?: ThinkingLevel;
    continue?: boolean;
    resume?: boolean;
    mode?: Mode;           // "text" | "json" | "rpc"
    models?: string[];     // --models 限制可用模型范围
    print?: boolean;       // -p 标志
    messages: string[];    // 位置参数，作为消息
    // ...更多选项
}
```

我们在 Python 中用 `argparse` 即可，因为 Python 没有扩展系统需要转发未知 flag。

---

## Python 骨架代码

### print_mode.py

```python
"""
pi_coding/print_mode.py

打印模式 -- 非交互式单次执行。

支持两种输出：
- text: 只输出最终 assistant 回复的文本
- json: 逐行输出所有 Agent 事件（JSON Lines）
"""

from __future__ import annotations

import json
import sys
from typing import Literal

from pi_agent.agent import AgentEvent
from pi_coding.session import AgentCodingSession


OutputMode = Literal["text", "json"]


async def run_print_mode(
    session: AgentCodingSession,
    *,
    mode: OutputMode = "text",
    initial_message: str | None = None,
    messages: list[str] | None = None,
) -> None:
    """运行打印模式。

    Args:
        session: Agent 会话
        mode: 输出模式 -- "text" 或 "json"
        initial_message: 第一条消息
        messages: 后续消息列表
    """
    messages = messages or []

    # JSON 模式：订阅事件并逐行输出
    if mode == "json":
        # TODO: 订阅事件，每个事件 JSON 序列化后输出到 stdout
        # 提示：
        #   def on_event(event: AgentEvent) -> None:
        #       print(json.dumps(event, default=str))
        #   session.subscribe(on_event)
        pass

    # 发送初始消息
    if initial_message:
        # TODO: 调用 session.prompt(initial_message)
        # 注意要 catch 异常并输出到 stderr
        pass

    # 发送后续消息
    for msg in messages:
        # TODO: 调用 session.prompt(msg)
        pass

    # Text 模式：提取最终回复
    if mode == "text":
        # TODO: 从 session.state.messages 中获取最后一条 assistant 消息
        # 提取所有 type == "text" 的内容块，输出到 stdout
        # 如果 stop_reason 是 "error" 或 "aborted"，输出到 stderr 并退出
        # 提示：
        #   state = session.state
        #   last_msg = state.messages[-1] if state.messages else None
        #   if last_msg and last_msg["role"] == "assistant":
        #       if last_msg.get("stop_reason") in ("error", "aborted"):
        #           print(last_msg.get("error_message", "Error"), file=sys.stderr)
        #           sys.exit(1)
        #       for block in last_msg.get("content", []):
        #           if block["type"] == "text":
        #               print(block["text"])
        pass

    # 确保 stdout 刷新
    sys.stdout.flush()
```

### cli.py

```python
"""
pi_coding/cli.py

CLI 入口 -- 解析命令行参数，决定运行模式。
"""

from __future__ import annotations

import argparse
import asyncio
import re
import sys
from typing import Any

from pi_ai.registry import ModelRegistry
from pi_ai.types import Model


# ============================================================================
# 模型模糊匹配
# ============================================================================

# 合法的 thinking level 值
VALID_THINKING_LEVELS = ("off", "minimal", "low", "medium", "high", "xhigh")


def is_alias(model_id: str) -> bool:
    """判断模型 ID 是否是别名（没有日期后缀）。

    >>> is_alias("claude-sonnet-4")
    True
    >>> is_alias("claude-sonnet-4-20250514")
    False
    >>> is_alias("devstral-medium-latest")
    True
    """
    if model_id.endswith("-latest"):
        return True
    return not bool(re.search(r"-\d{8}$", model_id))


def fuzzy_match_model(
    pattern: str,
    available_models: list[Model],
) -> Model | None:
    """模糊匹配模型 ID。

    匹配优先级：
    1. provider/id 精确匹配
    2. id 精确匹配（不区分大小写）
    3. id 或 name 部分匹配

    多个匹配时，优先选别名，否则选最新日期版本。

    >>> models = [
    ...     Model(id="claude-sonnet-4", provider="anthropic", ...),
    ...     Model(id="claude-sonnet-4-20250514", provider="anthropic", ...),
    ... ]
    >>> fuzzy_match_model("sonnet", models).id
    'claude-sonnet-4'
    """
    # TODO: 实现三级匹配逻辑
    # 级别 1: provider/id 格式
    # 提示：
    #   if "/" in pattern:
    #       provider_part, id_part = pattern.split("/", 1)
    #       match = next(
    #           (m for m in available_models
    #            if m.provider.lower() == provider_part.lower()
    #            and m.id.lower() == id_part.lower()),
    #           None,
    #       )
    #       if match:
    #           return match

    # 级别 2: 精确 ID 匹配
    # TODO

    # 级别 3: 部分匹配
    # TODO

    # 从匹配结果中选最佳：别名优先，否则最新日期版本
    # TODO

    return None


def parse_model_pattern(
    pattern: str,
    available_models: list[Model],
) -> tuple[Model | None, str | None]:
    """解析模型模式，可能包含 thinking level 后缀。

    例如 "sonnet:high" -> (Model(claude-sonnet-4), "high")

    Returns:
        (model, thinking_level) 元组
    """
    # TODO: 先尝试整体匹配
    # 如果失败，在最后一个冒号处分割
    # 检查后缀是否是合法的 thinking level
    # 如果是，递归匹配前缀
    # 提示：
    #   model = fuzzy_match_model(pattern, available_models)
    #   if model:
    #       return (model, None)
    #
    #   colon_idx = pattern.rfind(":")
    #   if colon_idx == -1:
    #       return (None, None)
    #
    #   prefix = pattern[:colon_idx]
    #   suffix = pattern[colon_idx + 1:]
    #
    #   if suffix in VALID_THINKING_LEVELS:
    #       model, _ = parse_model_pattern(prefix, available_models)
    #       if model:
    #           return (model, suffix)
    #
    #   return (None, None)

    return (None, None)


# ============================================================================
# 参数解析
# ============================================================================

def build_parser() -> argparse.ArgumentParser:
    """构建 argparse 解析器。"""
    parser = argparse.ArgumentParser(
        prog="pi-coding",
        description="Pi Coding Agent - An AI coding assistant",
    )

    # 模型选择
    parser.add_argument(
        "--model", "-m",
        help="Model to use (supports fuzzy matching, e.g. 'sonnet', 'opus:high')",
    )
    parser.add_argument(
        "--provider",
        help="LLM provider (e.g. anthropic, openai, google)",
    )
    parser.add_argument(
        "--api-key",
        help="API key for the provider",
    )

    # 运行模式
    parser.add_argument(
        "-p", "--print",
        action="store_true",
        dest="print_mode",
        help="Print mode: output response and exit",
    )
    parser.add_argument(
        "--mode",
        choices=["text", "json"],
        default="text",
        help="Output mode for print mode (default: text)",
    )

    # 会话管理
    parser.add_argument(
        "-c", "--continue",
        action="store_true",
        dest="continue_session",
        help="Continue the most recent session",
    )

    # 思考级别
    parser.add_argument(
        "--thinking",
        choices=VALID_THINKING_LEVELS,
        help="Thinking level for the model",
    )

    # 系统提示词
    parser.add_argument(
        "--system-prompt",
        help="Custom system prompt",
    )

    # 模型列表
    parser.add_argument(
        "--list-models",
        nargs="?",
        const=True,
        help="List available models (optional filter pattern)",
    )

    # 位置参数：消息
    parser.add_argument(
        "messages",
        nargs="*",
        help="Messages to send (in print mode)",
    )

    return parser


# ============================================================================
# 主函数
# ============================================================================

async def async_main(args: argparse.Namespace) -> None:
    """异步主函数。"""
    # TODO: 实现完整的 CLI 逻辑
    # 1. 初始化 ModelRegistry
    # 2. 如果 --list-models，打印模型列表并退出
    # 3. 解析 --model（使用 fuzzy_match_model）
    # 4. 创建 AgentCodingSession
    # 5. 根据 --print 标志决定运行模式
    #
    # 提示：
    #   from pi_ai.registry import ModelRegistry
    #   from pi_coding.session import AgentCodingSession
    #   from pi_coding.interactive import run_interactive
    #   from pi_coding.print_mode import run_print_mode
    #
    #   registry = ModelRegistry()
    #   await registry.discover()
    #
    #   if args.list_models:
    #       for model in registry.get_available():
    #           print(f"  {model.provider}/{model.id}")
    #       return
    #
    #   # 模型解析
    #   model = None
    #   if args.model:
    #       available = registry.get_available()
    #       model, thinking = parse_model_pattern(args.model, available)
    #       if not model:
    #           print(f"Error: Model '{args.model}' not found.", file=sys.stderr)
    #           sys.exit(1)
    #
    #   session = AgentCodingSession(model=model, registry=registry)
    #
    #   if args.print_mode or args.messages:
    #       initial = " ".join(args.messages) if args.messages else None
    #       await run_print_mode(session, mode=args.mode, initial_message=initial)
    #   else:
    #       await run_interactive(session)
    pass


def main() -> None:
    """CLI 入口点。"""
    parser = build_parser()
    args = parser.parse_args()

    try:
        asyncio.run(async_main(args))
    except KeyboardInterrupt:
        print("\nInterrupted.", file=sys.stderr)
        sys.exit(130)


if __name__ == "__main__":
    main()
```

### pyproject.toml

```toml
[project]
name = "pi-coding"
version = "0.1.0"
description = "A Python coding agent inspired by pi-mono"
requires-python = ">=3.11"
dependencies = [
    "httpx>=0.27",
    "rich>=13.0",
    "prompt-toolkit>=3.0",
]

[project.scripts]
pi-coding = "pi_coding.cli:main"

# 使 python -m pi_coding 可用
# 需要 pi_coding/__main__.py 文件
```

还需要一个 `__main__.py`：

```python
"""
pi_coding/__main__.py

使 `python -m pi_coding` 可用。
"""

from pi_coding.cli import main

main()
```

---

## 模型模糊匹配详解

模糊匹配是 CLI 体验的核心。以下是一些匹配示例：

| 用户输入 | 匹配结果 | 匹配级别 |
|---|---|---|
| `anthropic/claude-sonnet-4` | `claude-sonnet-4` (anthropic) | provider/id 精确 |
| `claude-sonnet-4` | `claude-sonnet-4` (anthropic) | id 精确 |
| `sonnet` | `claude-sonnet-4` (anthropic) | 部分匹配，选别名 |
| `gpt-5` | `gpt-5.4` (openai) | 部分匹配 |
| `opus:high` | `claude-opus-4-6` + thinking=high | 模式+后缀 |

别名优先的设计理由：用户通常希望使用最新版本。别名（如 `claude-sonnet-4`）会自动指向最新的底层版本，而带日期的 ID（如 `claude-sonnet-4-20250514`）则锁定特定版本。

递归处理冒号的设计理由：某些模型 ID 本身包含冒号（如 OpenRouter 的 `openai/gpt-4o:extended`）。先尝试整体匹配可以避免误将 ID 中的冒号当作 thinking level 分隔符。

---

## 练习题

### 练习 1：实现模型模糊匹配

补全 `fuzzy_match_model` 和 `parse_model_pattern` 函数。

**测试用例**：

```python
from pi_coding.cli import fuzzy_match_model, parse_model_pattern, is_alias

# 构造测试模型列表
models = [
    Model(id="claude-sonnet-4", provider="anthropic", api="anthropic-messages", ...),
    Model(id="claude-sonnet-4-20250514", provider="anthropic", api="anthropic-messages", ...),
    Model(id="claude-opus-4-6", provider="anthropic", api="anthropic-messages", ...),
    Model(id="gpt-5.4", provider="openai", api="openai-responses", ...),
    Model(id="gemini-2.5-pro", provider="google", api="google", ...),
]

# 别名判断
assert is_alias("claude-sonnet-4") == True
assert is_alias("claude-sonnet-4-20250514") == False
assert is_alias("devstral-medium-latest") == True

# 精确匹配
assert fuzzy_match_model("claude-sonnet-4", models).id == "claude-sonnet-4"

# 部分匹配 -- 优先别名
assert fuzzy_match_model("sonnet", models).id == "claude-sonnet-4"

# provider/id 格式
assert fuzzy_match_model("anthropic/claude-opus-4-6", models).id == "claude-opus-4-6"

# 带 thinking level
model, level = parse_model_pattern("opus:high", models)
assert model.id == "claude-opus-4-6"
assert level == "high"

# ID 本身无冒号，无效后缀
model, level = parse_model_pattern("sonnet:invalid", models)
assert model is None or level is None
```

### 练习 2：实现 print_mode

补全 `run_print_mode` 函数，支持 text 和 json 两种输出模式。

**验证方法**：

```bash
# Text 模式（默认）
python -m pi_coding -p "What is 2+2?"
# 应输出: 4 (或类似简短回复)

# JSON 模式
python -m pi_coding -p --mode json "What is 2+2?"
# 应输出 JSON Lines:
# {"type": "agent_start"}
# {"type": "message_start", "message": {"role": "user", ...}}
# {"type": "message_start", "message": {"role": "assistant", ...}}
# ...
# {"type": "agent_end", "messages": [...]}

# 管道使用
python -m pi_coding -p "List 5 random words" | wc -l
```

### 练习 3：配置 pyproject.toml

1. 创建 `pyproject.toml`，声明依赖和入口点
2. 创建 `pi_coding/__main__.py`，使 `python -m pi_coding` 可用
3. 安装为开发包：`pip install -e .`
4. 验证 CLI 入口点可用：`pi-coding --help`

**验证方法**：

```bash
# 安装
pip install -e .

# 验证入口点
pi-coding --help

# 验证模块入口
python -m pi_coding --help

# 列出模型
pi-coding --list-models

# 完整端到端测试
pi-coding -p -m sonnet "Hello, what model are you?"
```

---

## 产出文件

| 文件 | 说明 |
|---|---|
| `pi_coding/print_mode.py` | 非交互式打印模式 |
| `pi_coding/cli.py` | CLI 参数解析和入口点 |
| `pi_coding/__main__.py` | `python -m pi_coding` 入口 |
| `pyproject.toml` | 项目配置和依赖声明 |
