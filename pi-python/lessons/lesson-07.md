# Lesson 07: 验证与包组装

## 课程概述

本课是 AI 层的收尾。我们将实现两个实用模块 -- **工具参数验证**和**上下文溢出检测** -- 然后组装整个 `pi_ai` 包的公开 API，并编写端到端集成测试。

完成本课后，`pi_ai` 包将是一个完整的、可工作的多供应商 LLM 客户端库。

你将掌握：
- JSON Schema 验证工具参数的流程（AJV -> jsonschema 的迁移）
- 基于正则模式的上下文溢出检测策略
- Python 包的 `__init__.py` 组装和公开 API 设计
- 端到端集成测试的设计思路

**前置知识**：Lesson 01-06 的全部内容。

---

## TS 源码导读

涉及两个源文件：
- `packages/ai/src/utils/validation.ts` -- 工具参数验证
- `packages/ai/src/utils/overflow.ts` -- 上下文溢出检测

### 1. 工具参数验证 (validation.ts)

#### AJV 初始化

```typescript
import AjvModule from "ajv";
import addFormatsModule from "ajv-formats";

const Ajv = (AjvModule as any).default || AjvModule;
const addFormats = (addFormatsModule as any).default || addFormatsModule;

let ajv: any = null;
if (!isBrowserExtension) {
    try {
        ajv = new Ajv({
            allErrors: true,    // 收集所有错误（不是遇到第一个就停止）
            strict: false,      // 允许非标准关键字
            coerceTypes: true,  // 自动类型强转（如 "123" -> 123）
        });
        addFormats(ajv);  // 支持 email, uri, date 等格式校验
    } catch (_e) {
        console.warn("AJV validation disabled due to CSP restrictions");
    }
}
```

AJV (Another JSON Validator) 是 JS 生态最流行的 JSON Schema 验证库。`coerceTypes: true` 是一个重要选项 -- LLM 有时会把数字作为字符串返回（例如 `"123"` 而不是 `123`），AJV 会自动修正这种类型不匹配。

Python 中使用 `jsonschema` 库替代 AJV。两者都遵循 JSON Schema 标准，但行为细节有差异（Python 的 jsonschema 默认不做类型强转）。

#### validateToolCall -- 入口函数

```typescript
export function validateToolCall(tools: Tool[], toolCall: ToolCall): any {
    const tool = tools.find((t) => t.name === toolCall.name);
    if (!tool) {
        throw new Error(`Tool "${toolCall.name}" not found`);
    }
    return validateToolArguments(tool, toolCall);
}
```

两步操作：先按名称查找工具定义，再验证参数。简单但重要 -- LLM 有时会"发明"��存在的工具名。

#### validateToolArguments -- 核心验证

```typescript
export function validateToolArguments(tool: Tool, toolCall: ToolCall): any {
    if (!ajv || isBrowserExtension) {
        return toolCall.arguments;  // 无法验证时直接信任 LLM
    }

    const validate = ajv.compile(tool.parameters);
    const args = structuredClone(toolCall.arguments);  // 深拷贝，避免 AJV 修改原对象

    if (validate(args)) {
        return args;  // 验证通过，返回可能被类型强转的参数
    }

    // 格式化错误信息
    const errors = validate.errors
        ?.map((err: any) => {
            const path = err.instancePath
                ? err.instancePath.substring(1)
                : err.params.missingProperty || "root";
            return `  - ${path}: ${err.message}`;
        })
        .join("\n") || "Unknown validation error";

    const errorMessage = `Validation failed for tool "${toolCall.name}":\n${errors}`
        + `\n\nReceived arguments:\n${JSON.stringify(toolCall.arguments, null, 2)}`;

    throw new Error(errorMessage);
}
```

关键设计决策：
- **深拷贝后验证**：`structuredClone` 确保 AJV 的类型强转不会修改原始参数。
- **错误信息包含完整上下文**：工具名、哪个字段出错、收到的实际参数值。这些信息会反馈给 LLM，帮助它在下一轮纠正参数。
- **优雅降级**：在浏览器扩展等受限环境中，跳过验证直接信任 LLM 输出。

### 2. 上下文溢出检测 (overflow.ts)

#### 溢出模式表

```typescript
const OVERFLOW_PATTERNS = [
    /prompt is too long/i,                        // Anthropic
    /input is too long for requested model/i,      // Amazon Bedrock
    /exceeds the context window/i,                 // OpenAI
    /input token count.*exceeds the maximum/i,     // Google (Gemini)
    /maximum prompt length is \d+/i,               // xAI (Grok)
    /reduce the length of the messages/i,          // Groq
    /maximum context length is \d+ tokens/i,       // OpenRouter
    /exceeds the limit of \d+/i,                   // GitHub Copilot
    /exceeds the available context size/i,         // llama.cpp
    /greater than the context length/i,            // LM Studio
    /context window exceeds limit/i,               // MiniMax
    /exceeded model token limit/i,                 // Kimi
    /too large for model with \d+ maximum context length/i,  // Mistral
    /model_context_window_exceeded/i,              // z.ai
    /context[_ ]length[_ ]exceeded/i,              // 通用 fallback
    /too many tokens/i,                            // 通用 fallback
    /token limit exceeded/i,                       // 通用 fallback
];
```

这是一个经典的**模式匹配策略** -- 不同供应商返回不同格式的错误消息，通过正则表达式集来统一检测。

为什么不只检查 HTTP 状态码？因为：
- 有些供应商返回 400，有些返回 413
- 同一个状态码可能代表不同错误（400 可能是参数无效、也可能是上下文溢出）
- 通过 proxy 调用时，状态码可能被转换

#### isContextOverflow -- 主检测函数

```typescript
export function isContextOverflow(message: AssistantMessage, contextWindow?: number): boolean {
    // Case 1: 错误消息模式匹配
    if (message.stopReason === "error" && message.errorMessage) {
        if (OVERFLOW_PATTERNS.some((p) => p.test(message.errorMessage!))) {
            return true;
        }
        // Cerebras 特殊情况：400/413 无 body
        if (/^4(00|13)\s*(status code)?\s*\(no body\)/i.test(message.errorMessage)) {
            return true;
        }
    }

    // Case 2: 静默溢出（z.ai 风格）-- 请求成功但 token 用量超标
    if (contextWindow && message.stopReason === "stop") {
        const inputTokens = message.usage.input + message.usage.cacheRead;
        if (inputTokens > contextWindow) {
            return true;
        }
    }

    return false;
}
```

两种检测策略：
1. **显式错误**：多数供应商在上下文溢出时返回错误。通过正则匹配错误消息。
2. **静默溢出**：少数供应商（如 z.ai）接受溢出请求但可能截断。通过比较 `usage.input` 和 `contextWindow` 检测。

---

## Python 骨架代码

### `pi_ai/validation.py`

```python
"""
工具参数验证。

使用 jsonschema 库验证 LLM 返回的工具调用参数是否符合 JSON Schema。

对应 TS 源码: packages/ai/src/utils/validation.ts
"""

from __future__ import annotations

import copy
import json
from typing import Any

from pi_ai.types import Tool, ToolCall


# ---------------------------------------------------------------------------
# jsonschema 初始化（延迟导入，失败时优雅降级）
# ---------------------------------------------------------------------------

_validator_available = False
try:
    import jsonschema
    _validator_available = True
except ImportError:
    pass


# ---------------------------------------------------------------------------
# 验证函数
# ---------------------------------------------------------------------------

def validate_tool_call(tools: list[Tool], tool_call: ToolCall) -> Any:
    """按名称查找工具并验证参数。

    对应 TS 的 validateToolCall()。

    Args:
        tools: 可用工具定��列表
        tool_call: LLM 返回的工具调用

    Returns:
        验证通过的参数（可能经过类型修正）

    Raises:
        ValueError: 工具名不存在
        ValueError: 参数验证失败
    """
    tool = next((t for t in tools if t.name == tool_call.name), None)
    if tool is None:
        raise ValueError(f'Tool "{tool_call.name}" not found')
    return validate_tool_arguments(tool, tool_call)


def validate_tool_arguments(tool: Tool, tool_call: ToolCall) -> Any:
    """验证工具调用参数是否符合工具定义的 JSON Schema。

    对应 TS 的 validateToolArguments()。

    TODO: 学生实现

    步骤：
    1. 如果 jsonschema 不可用（_validator_available == False），
       直接返回 tool_call.arguments（优雅降级）
    2. 深拷贝 tool_call.arguments（避免修改原对象）
    3. 使用 jsonschema.validate(args, tool.parameters) 验证
    4. 验证通过则返回 args
    5. 验证失败（jsonschema.ValidationError）则：
       - 构建详细错误信息，包含：
         a. 工具名
         b. 哪个字段出错 (error.json_path)
         c. 错误描述 (error.message)
         d. 收到的实际参数 (JSON 格式)
       - 抛出 ValueError

    提示：
    - jsonschema.validate() 验证通过时不返回值（返回 None）
    - 验证失败时抛出 jsonschema.ValidationError
    - error.json_path 指向出错的字段路径
    - error.message 描述具体错误
    """
    # TODO: 实现验证逻辑
    raise NotImplementedError("请实现 validate_tool_arguments")


# ---------------------------------------------------------------------------
# 辅助函数
# ---------------------------------------------------------------------------

def _format_validation_error(tool_name: str, error: Any, arguments: Any) -> str:
    """格式化验证错误信息，便于 LLM 理解和纠正。

    格式：
    Validation failed for tool "tool_name":
      - field_path: error message

    Received arguments:
    { ... }
    """
    path = error.json_path if hasattr(error, "json_path") else "root"
    error_detail = f"  - {path}: {error.message}"
    return (
        f'Validation failed for tool "{tool_name}":\n'
        f"{error_detail}\n\n"
        f"Received arguments:\n{json.dumps(arguments, indent=2)}"
    )
```

### `pi_ai/overflow.py`

```python
"""
上下文溢出检测。

通过正则模式匹配和 token 用量检查，检测 LLM 响应是否因上下文溢出导致。

对应 TS 源码: packages/ai/src/utils/overflow.ts
"""

from __future__ import annotations

import re
from typing import Any

from pi_ai.types import AssistantMessage


# ---------------------------------------------------------------------------
# 溢出模式
# ---------------------------------------------------------------------------

OVERFLOW_PATTERNS: list[re.Pattern[str]] = [
    re.compile(r"prompt is too long", re.IGNORECASE),                        # Anthropic
    re.compile(r"input is too long for requested model", re.IGNORECASE),     # Amazon Bedrock
    re.compile(r"exceeds the context window", re.IGNORECASE),                # OpenAI
    re.compile(r"input token count.*exceeds the maximum", re.IGNORECASE),    # Google
    re.compile(r"maximum prompt length is \d+", re.IGNORECASE),              # xAI
    re.compile(r"reduce the length of the messages", re.IGNORECASE),         # Groq
    re.compile(r"maximum context length is \d+ tokens", re.IGNORECASE),      # OpenRouter
    re.compile(r"exceeds the limit of \d+", re.IGNORECASE),                  # GitHub Copilot
    # TODO: 学生补充更多模式
    # 以下供应商的错误消息模式需要添加：
    # - llama.cpp: "exceeds the available context size"
    # - LM Studio: "greater than the context length"
    # - MiniMax: "context window exceeds limit"
    # - Kimi: "exceeded model token limit"
    # - Mistral: "too large for model with \d+ maximum context length"
    # - 通用 fallback: "context[_ ]length[_ ]exceeded"
    # - 通用 fallback: "too many tokens"
    # - 通用 fallback: "token limit exceeded"
]

# Cerebras 特殊模式：400/413 无 body
_CEREBRAS_PATTERN = re.compile(
    r"^4(00|13)\s*(status code)?\s*\(no body\)", re.IGNORECASE
)


# ---------------------------------------------------------------------------
# 检测函数
# ---------------------------------------------------------------------------

def is_context_overflow(
    message: AssistantMessage,
    context_window: int | None = None,
) -> bool:
    """检测 assistant message 是否因上下文溢出导致。

    对应 TS 的 isContextOverflow()。

    两种检测策略：
    1. 错误消息模式匹配（多数供应商）
    2. 静默溢出检测：请求成功但 token 用量超过 context_window

    TODO: 学生实现

    步骤：
    1. Case 1 -- 错误模式匹配:
       - 检查 message.stop_reason == "error" 且 message.error_message 存在
       - 遍历 OVERFLOW_PATTERNS，用 pattern.search(error_message) 匹配
       - 检查 Cerebras 特殊模式
       - 任一匹配则返回 True

    2. Case 2 -- 静默溢出:
       - 检查 context_window 是否提供且 stop_reason == "stop"
       - 计算 input_tokens = usage.input + usage.cache_read
       - 如果 input_tokens > context_window 则返回 True

    3. 都不匹配返回 False

    Args:
        message: LLM 响应消息
        context_window: 可选的上下文窗口大小（token 数）

    Returns:
        True 如果检测到上下文溢出
    """
    # TODO: 实现检测逻辑
    raise NotImplementedError("请实现 is_context_overflow")


def get_overflow_patterns() -> list[re.Pattern[str]]:
    """返回溢出模式列表的副本。用于测试。"""
    return list(OVERFLOW_PATTERNS)
```

### `pi_ai/__init__.py`

```python
"""
pi_ai -- 统一多供应商 LLM 客户端库。

这是整个 AI 层的公开 API 入口。

对应 TS 项目的 packages/ai/src/ 目录。

TODO: 学生实现

将以下模块的公开 API 导出：

1. 类型系统 (types.py):
   - Model, Api, Context, Message, UserMessage, AssistantMessage
   - ToolResultMessage, TextContent, ThinkingContent, ToolCall
   - Tool, Usage, UsageCost, StopReason
   - StreamOptions, SimpleStreamOptions

2. 事件流 (event_stream.py):
   - AssistantMessageEventStream, EventStream

3. 模型注册表 (models.py):
   - get_model, get_models, get_providers
   - register_model, calculate_cost

4. 供应商注册表 (api_registry.py):
   - register_api_provider, get_api_provider, clear_api_providers
   - stream, complete, stream_simple, complete_simple

5. 工具验证 (validation.py):
   - validate_tool_call, validate_tool_arguments

6. 溢出检测 (overflow.py):
   - is_context_overflow

提示：使用 from pi_ai.xxx import ... 形式导入，
然后在 __all__ 中列出所有公开名称。
"""

# TODO: 学生实现导入和 __all__ 列表

__all__: list[str] = []
```

---

## 集成测试设计

完成所有模块后，编写一个端到端测试验证整个 AI 层的集成：

```python
"""
端到端集成测试：通过两个供应商进行多轮带工具调用的对话。

测试场景：
1. 定义一个 "get_weather" 工具
2. 发送 "What's the weather in Tokyo?"
3. 期望模型发起 tool call
4. 验证 tool call 参数
5. 返回 tool result
6. 期望模型根据 tool result 生成最终回答

对两个供应商（Anthropic 和 OpenAI）分别运行同样的流程。
"""

import asyncio
import os
import json

from pi_ai import (
    stream,
    register_api_provider,
    validate_tool_call,
    is_context_overflow,
    Model,
    Context,
    Tool,
    AssistantMessage,
)
from pi_ai.providers.anthropic import stream_anthropic, stream_simple_anthropic
from pi_ai.providers.openai_completions import (
    stream_openai_completions, stream_simple_openai_completions,
)


# 定义测试工具
weather_tool = Tool(
    name="get_weather",
    description="Get the current weather for a city",
    parameters={
        "type": "object",
        "properties": {
            "city": {"type": "string", "description": "The city name"},
            "unit": {
                "type": "string",
                "enum": ["celsius", "fahrenheit"],
                "description": "Temperature unit",
            },
        },
        "required": ["city"],
    },
)


async def run_tool_call_conversation(model: Model) -> None:
    """运行一次带工具调用的对话。"""

    # Round 1: 发送用户消息
    context = Context(
        messages=[{"role": "user", "content": "What's the weather in Tokyo?"}],
        system_prompt="You are a helpful assistant. Use the get_weather tool to answer weather questions.",
        tools=[weather_tool],
    )

    result = await stream(model, context).result()

    # 验证：不应该是溢出
    assert not is_context_overflow(result)

    # 验证：应该是 tool call
    assert result.stop_reason == "toolUse", f"Expected toolUse, got {result.stop_reason}"

    # 找到 tool call
    tool_calls = [b for b in result.content if b.type == "toolCall"]
    assert len(tool_calls) > 0, "Expected at least one tool call"

    tc = tool_calls[0]
    print(f"  Tool call: {tc.name}({json.dumps(tc.arguments)})")

    # 验证参数
    validated_args = validate_tool_call([weather_tool], tc)
    assert "city" in validated_args

    # Round 2: 返回 tool result，获取最终回答
    context.messages.append(result)  # 添加 assistant 消息
    context.messages.append({
        "role": "toolResult",
        "tool_call_id": tc.id,
        "content": [{"type": "text", "text": "Sunny, 25 degrees Celsius"}],
        "is_error": False,
    })

    final_result = await stream(model, context).result()
    assert final_result.stop_reason == "stop"

    text_blocks = [b for b in final_result.content if b.type == "text"]
    assert len(text_blocks) > 0
    print(f"  Final answer: {text_blocks[0].text[:100]}...")
    print(f"  Total usage: input={final_result.usage.input}, output={final_result.usage.output}")


async def main():
    # 注册供应商
    # ...

    providers = {
        "Anthropic": Model(api="anthropic-messages", id="claude-sonnet-4-20250514", ...),
        "OpenAI": Model(api="openai-completions", id="gpt-4o", ...),
    }

    for name, model in providers.items():
        api_key_var = "ANTHROPIC_API_KEY" if name == "Anthropic" else "OPENAI_API_KEY"
        if not os.environ.get(api_key_var):
            print(f"  Skipping {name} (no {api_key_var})")
            continue

        print(f"\n=== Testing {name} ===")
        await run_tool_call_conversation(model)

    print("\nAll tests passed!")


if __name__ == "__main__":
    asyncio.run(main())
```

---

## 练习题

### 练习 1: 实现 `validate_tool_arguments`

补全验证函数。关键点：
- 使用 `jsonschema.validate(args, schema)` 进行验证
- 捕获 `jsonschema.ValidationError`
- 错误信息要包含字段路径和实际收到的参数

测试用例：

```python
tool = Tool(
    name="read_file",
    parameters={
        "type": "object",
        "properties": {
            "path": {"type": "string"},
            "encoding": {"type": "string", "enum": ["utf-8", "ascii"]},
        },
        "required": ["path"],
    },
)

# 通过
tc1 = ToolCall(type="toolCall", id="1", name="read_file", arguments={"path": "/tmp/test.txt"})
assert validate_tool_arguments(tool, tc1) == {"path": "/tmp/test.txt"}

# 缺少必填字段
tc2 = ToolCall(type="toolCall", id="2", name="read_file", arguments={})
try:
    validate_tool_arguments(tool, tc2)
    assert False, "Should have raised"
except ValueError as e:
    assert "path" in str(e)

# 工具不存在
tc3 = ToolCall(type="toolCall", id="3", name="nonexistent", arguments={})
try:
    validate_tool_call([tool], tc3)
    assert False, "Should have raised"
except ValueError as e:
    assert "not found" in str(e)
```

### 练习 2: 补充 overflow 模式

在 `OVERFLOW_PATTERNS` 中补充剩余供应商的错误消息模式。参考 TS 源码中的完整列表和注释。

测试用例：

```python
# 各供应商的真实错误消息
test_cases = [
    ("prompt is too long: 213462 tokens > 200000 maximum", True),
    ("Your input exceeds the context window of this model", True),
    ("The input token count (1196265) exceeds the maximum number of tokens allowed (1048575)", True),
    ("This model's maximum prompt length is 131072 but the request contains 537812 tokens", True),
    ("the request exceeds the available context size, try increasing it", True),
    ("context window exceeds limit", True),
    ("exceeded model token limit: 128000 (requested: 200000)", True),
    ("Rate limit exceeded", False),  # 限流不是溢出
    ("Invalid API key", False),       # 认证错误不是溢出
]

for error_msg, expected in test_cases:
    msg = AssistantMessage(stop_reason="error", error_message=error_msg, ...)
    assert is_context_overflow(msg) == expected, f"Failed for: {error_msg}"
```

### 练习 3: 写 `__init__.py`

补全 `pi_ai/__init__.py` 的导入和 `__all__` 列表。要求：

1. 从各子模块导入所有公开 API
2. 在 `__all__` 中列出所有导出的名称
3. 确保 `from pi_ai import stream, complete, Model, Tool` 可以工作

### 练习 4: 运行集成测试

设置环境变量，运行端到端测试：

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
export OPENAI_API_KEY="sk-..."
python -m pytest tests/test_integration.py -v
```

或直接运行测试脚本：

```bash
python tests/test_integration.py
```

---

## 阶段验证：第一阶段完成检查清单

恭喜！如果所有练习都完成，你已经从零构建了一个完整的多供应商 LLM 客户端库。检查以下清单：

### 代码文件

| 文件 | 来源课程 | 状态 |
|---|---|---|
| `pi_ai/types.py` | Lesson 01 | [ ] |
| `pi_ai/event_stream.py` | Lesson 02 | [ ] |
| `pi_ai/models.py` | Lesson 03 | [ ] |
| `pi_ai/api_registry.py` | Lesson 04 | [ ] |
| `pi_ai/providers/anthropic.py` | Lesson 05 | [ ] |
| `pi_ai/providers/openai_completions.py` | Lesson 06 | [ ] |
| `pi_ai/validation.py` | Lesson 07 | [ ] |
| `pi_ai/overflow.py` | Lesson 07 | [ ] |
| `pi_ai/__init__.py` | Lesson 07 | [ ] |

### 功能验证

- [ ] 类型定义完整：Model, Message, Tool, Usage 等
- [ ] EventStream 支持异步迭代和 `result()` 等待
- [ ] 模型注册表支持 CRUD 操作
- [ ] 供应商注册表支持注册、查询、卸载
- [ ] `stream()` 能根据 model.api 分发到正确的供应商
- [ ] Anthropic 供应商处理所有 SSE 事件类型
- [ ] OpenAI 供应商处理增量 tool call JSON
- [ ] 两个供应商的输出格式完全一致
- [ ] 工具参数验证正确报告错误
- [ ] 上下文溢出检测覆盖主要供应商
- [ ] 端到端测试通过：多轮带工具调用的对话

### 架构验证

- [ ] 新增供应商只需实现 stream 函数 + 调用 `register_api_provider()`，不需要修改任何现有代码
- [ ] `stream()` 调用方不需要条件分支来区分供应商
- [ ] 工具验证和溢出检测与供应商无关

完成上述检查后，你就准备好进入第二阶段 -- **Agent 运行时**了。Agent 层将在 `pi_ai` 之上构建工具执行循环、多轮对话管理和状态持久化。

---

## 产出文件

- `pi_ai/validation.py` -- 工具参数 JSON Schema 验证
- `pi_ai/overflow.py` -- 上下文溢出检测
- `pi_ai/__init__.py` -- 包公开 API 导出
