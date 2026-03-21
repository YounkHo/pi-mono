# Lesson 22: 上下文压缩与跨供应商切换

## 课程概述

本课处理两个**高级问题**，它们在实际使用 coding agent 时不可避免：

1. **上下文压缩（Compaction）**-- 当对话历史超过模型的上下文窗口时，如何智能地压缩旧消息，保留关键信息？
2. **跨供应商切换（Cross-Provider Handoff）**-- 用户中途从 Claude 切换到 GPT 时，如何处理 thinking block、tool call ID 格式等不兼容问题？

这两个问题都来源于同一个根本挑战：**LLM 的有限上下文窗口和多样化的 API 格式**。pi-mono 用优雅的方式解决了它们：压缩使用 LLM 本身生成摘要，跨供应商切换则通过消息变换管道自动规范化格式。

完成本课后，你将掌握：
- 上下文窗口管理的完整生命周期：估算 -> 检测溢出 -> 切割 -> 摘要 -> 重试
- thinking block 的剥离和转换策略
- tool call ID 格式规范化
- 整个 22 课项目的架构回顾

**前置知识**：Lesson 04（token 估算）、Lesson 11（Agent 运行循环）、Lesson 20-21（运行模式）。

**产出文件**：`pi_coding/compaction.py`, `pi_coding/__init__.py`

---

## 上下文压缩

### 为什么需要压缩？

每个 LLM 都有上下文窗口限制（如 Claude 200K tokens、GPT-4o 128K tokens）。一次长时间的编程会话很容易超过这个限制 -- 每次文件读取、工具执行结果、代码 diff 都会消耗大量 tokens。

pi-mono 的策略不是简单截断，而是用 LLM 自身生成**结构化摘要**来替代旧消息。这比截断好得多：

- 保留了关键决策和上下文
- 记录了文件操作（哪些文件被读取/修改）
- 迭代更新：后续压缩会合并前一次的摘要

### Token 估算

在决定是否需要压缩之前，需要估算当前上下文占用了多少 tokens。pi-mono 使用两种来源：

```typescript
// 1. 从 LLM 的 usage 报告中获取（精确）
function calculateContextTokens(usage: Usage): number {
    return usage.totalTokens
        || usage.input + usage.output + usage.cacheRead + usage.cacheWrite;
}

// 2. 用字符数估算（粗略但始终可用）
function estimateTokens(message: AgentMessage): number {
    // 提取所有文本内容的字符数
    let chars = 0;
    // ... 遍历各种消息类型 ...
    return Math.ceil(chars / 4);  // 1 token ~= 4 chars
}
```

最终的估算逻辑很巧妙：如果有 LLM 的 usage 报告，直接使用；对于 usage 报告之后新增的消息（还没发给 LLM），则用字符估算补充：

```typescript
function estimateContextTokens(messages: AgentMessage[]): ContextUsageEstimate {
    const usageInfo = getLastAssistantUsageInfo(messages);

    if (!usageInfo) {
        // 没有 usage 报告，全部估算
        let estimated = 0;
        for (const message of messages) estimated += estimateTokens(message);
        return { tokens: estimated, ... };
    }

    // 使用 usage 报告 + 新增消息的估算
    const usageTokens = calculateContextTokens(usageInfo.usage);
    let trailingTokens = 0;
    for (let i = usageInfo.index + 1; i < messages.length; i++) {
        trailingTokens += estimateTokens(messages[i]);
    }
    return { tokens: usageTokens + trailingTokens, ... };
}
```

### 压缩触发

触发条件很简单：当估算的 token 数超过 `contextWindow - reserveTokens` 时触发。`reserveTokens` 默认 16384，留给模型生成回复：

```typescript
function shouldCompact(contextTokens, contextWindow, settings): boolean {
    if (!settings.enabled) return false;
    return contextTokens > contextWindow - settings.reserveTokens;
}
```

压缩有两种触发方式：
- **阈值触发**（proactive）：每次 agent 回复结束后检查
- **溢出触发**（reactive）：LLM 返回 context overflow 错误时

### 切割点选择

压缩不是简单地从头删除消息。算法从最新消息往前走，累加 token 数，直到达到 `keepRecentTokens`（默认 20000）为止。切割点必须在合法位置 -- 不能切在 tool result 处（因为它必须跟在对应的 tool call 后面）：

```typescript
function findCutPoint(entries, startIndex, endIndex, keepRecentTokens): CutPointResult {
    // 找到所有合法切割点（user、assistant、custom 消息位置）
    const cutPoints = findValidCutPoints(entries, startIndex, endIndex);

    // 从最新往前累加
    let accumulatedTokens = 0;
    for (let i = endIndex - 1; i >= startIndex; i--) {
        accumulatedTokens += estimateTokens(entries[i].message);
        if (accumulatedTokens >= keepRecentTokens) {
            // 找到最近的合法切割点
            cutIndex = closestValidCutPoint(cutPoints, i);
            break;
        }
    }

    return { firstKeptEntryIndex: cutIndex, ... };
}
```

### 摘要生成

被切掉的旧消息会被序列化为文本，然后用 LLM 生成结构化摘要。摘要格式是固定的：

```
## Goal
[用户想要完成什么]

## Constraints & Preferences
- [用户提到的约束和偏好]

## Progress
### Done
- [x] [已完成的任务]
### In Progress
- [ ] [进行中的工作]

## Key Decisions
- **[决策]**: [简要理由]

## Next Steps
1. [下一步操作]

## Critical Context
- [继续工作所需的关键上下文]
```

如果已有前一次压缩的摘要，则使用更新提示词，要求 LLM 将新信息合并到已有摘要中（而不是重新生成）。

摘要末尾还会附加文件操作清单：

```xml
<read-files>
src/main.py
src/utils.py
</read-files>
<modified-files>
src/app.py
tests/test_app.py
</modified-files>
```

---

## 跨供应商切换

### 问题场景

用户在 Claude 上开始会话，中途切换到 GPT。这时对话历史中存在 Claude 的消息，需要作为上下文发送给 GPT。但两家的消息格式有不兼容之处：

1. **Thinking blocks**：Claude 有 thinking/reasoning blocks，GPT 有 reasoning blocks。它们的格式不同，且**不能跨模型重放**（redacted thinking 包含加密内容，只有原始模型能解密）。
2. **Tool call IDs**：OpenAI Responses API 生成的 ID 可能包含 `|` 字符和超长字符串，而 Anthropic 要求 ID 匹配 `^[a-zA-Z0-9_-]+$` 且最多 64 字符。
3. **ThinkingSignature**：OpenAI 的 reasoning effort 签名只对同模型有效。

### 消息变换管道

pi-mono 用一个统一的 `transformMessages()` 函数处理所有这些问题：

```typescript
export function transformMessages<TApi extends Api>(
    messages: Message[],
    model: Model<TApi>,
    normalizeToolCallId?: (id: string, model, source) => string,
): Message[] {
    const toolCallIdMap = new Map<string, string>();

    const transformed = messages.map((msg) => {
        // User 消息：直接通过
        if (msg.role === "user") return msg;

        // Tool result：如果有 ID 映射，替换 ID
        if (msg.role === "toolResult") {
            const normalizedId = toolCallIdMap.get(msg.toolCallId);
            if (normalizedId) return { ...msg, toolCallId: normalizedId };
            return msg;
        }

        // Assistant 消息：需要变换
        if (msg.role === "assistant") {
            const isSameModel = msg.provider === model.provider
                && msg.api === model.api
                && msg.model === model.id;

            const transformedContent = msg.content.flatMap((block) => {
                if (block.type === "thinking") {
                    // 加密的 redacted thinking -- 只有同模型可用
                    if (block.redacted) {
                        return isSameModel ? block : [];
                    }
                    // 带签名的 thinking（OpenAI reasoning）-- 同模型保留
                    if (isSameModel && block.thinkingSignature) return block;
                    // 空 thinking -- 跳过
                    if (!block.thinking?.trim()) return [];
                    // 同模型保留原始 thinking，跨模型转为普通文本
                    if (isSameModel) return block;
                    return { type: "text", text: block.thinking };
                }

                if (block.type === "toolCall") {
                    let normalized = block;
                    // 跨模型时移除 thoughtSignature
                    if (!isSameModel && block.thoughtSignature) {
                        normalized = { ...block };
                        delete normalized.thoughtSignature;
                    }
                    // 跨模型时规范化 tool call ID
                    if (!isSameModel && normalizeToolCallId) {
                        const newId = normalizeToolCallId(block.id, model, msg);
                        if (newId !== block.id) {
                            toolCallIdMap.set(block.id, newId);
                            normalized = { ...normalized, id: newId };
                        }
                    }
                    return normalized;
                }

                return block;
            });

            return { ...msg, content: transformedContent };
        }
        return msg;
    });

    // 第二轮：为孤立的 tool call 插入合成的 tool result
    // （防止 API 报错"tool call without result"）
    // ...
    return result;
}
```

Anthropic 的 ID 规范化函数很简单：

```typescript
function normalizeToolCallId(id: string): string {
    return id.replace(/[^a-zA-Z0-9_-]/g, "_").slice(0, 64);
}
```

关键设计：规范化后需要维护一个 `toolCallIdMap`，确保后续 `toolResult` 的 `toolCallId` 也被同步更新。否则 tool call 和 tool result 的 ID 就对不上了。

另一个细节：跨模型时，errored/aborted 的 assistant 消息会被**完全跳过**。这些消息可能包含不完整的内容（如只有 reasoning 没有回复），重放它们可能导致 API 错误。

---

## Python 骨架代码

### compaction.py

```python
"""
pi_coding/compaction.py

上下文压缩 -- 当对话历史超过上下文窗口时，用 LLM 摘要替代旧消息。
"""

from __future__ import annotations

import math
from dataclasses import dataclass, field
from typing import Any


# ============================================================================
# 配置
# ============================================================================

@dataclass
class CompactionSettings:
    """���缩配置。"""
    enabled: bool = True
    reserve_tokens: int = 16384      # 留给模型回复的 token 预算
    keep_recent_tokens: int = 20000  # 保留最近消息的 token 预算


DEFAULT_COMPACTION_SETTINGS = CompactionSettings()


# ============================================================================
# Token 估算
# ============================================================================

def estimate_tokens(message: dict[str, Any]) -> int:
    """估算单条消息的 token 数（字符数 / 4）。

    这是一个保守估算（倾向于高估），用于决定何时触发压缩。

    >>> estimate_tokens({"role": "user", "content": "Hello"})
    2
    >>> estimate_tokens({"role": "assistant", "content": [{"type": "text", "text": "Hi there!"}]})
    3
    """
    chars = 0
    role = message.get("role", "")

    if role == "user":
        content = message.get("content", "")
        if isinstance(content, str):
            chars = len(content)
        elif isinstance(content, list):
            for block in content:
                if isinstance(block, dict) and block.get("type") == "text":
                    chars += len(block.get("text", ""))
    elif role == "assistant":
        for block in message.get("content", []):
            if not isinstance(block, dict):
                continue
            btype = block.get("type", "")
            if btype == "text":
                chars += len(block.get("text", ""))
            elif btype == "thinking":
                chars += len(block.get("thinking", ""))
            elif btype == "toolCall":
                chars += len(block.get("name", ""))
                import json
                chars += len(json.dumps(block.get("arguments", {})))
    elif role == "toolResult":
        content = message.get("content", "")
        if isinstance(content, str):
            chars = len(content)
        elif isinstance(content, list):
            for block in content:
                if isinstance(block, dict) and block.get("type") == "text":
                    chars += len(block.get("text", ""))

    return math.ceil(chars / 4)


@dataclass
class ContextUsageEstimate:
    """上下文使用量估算结果。"""
    tokens: int              # 总估算 tokens
    usage_tokens: int        # 来自 usage 报告的部分
    trailing_tokens: int     # 来自字符估算的部分
    last_usage_index: int | None  # 最后��个有 usage 的消息索引


def estimate_context_tokens(messages: list[dict[str, Any]]) -> ContextUsageEstimate:
    """估算上下文总 token 数。

    优先使用 LLM 的 usage 报告（精确），对报告之后的消息用字符估算补充。
    """
    # TODO: 找到最后一个有 usage 字段的 assistant 消息
    # 提示：
    #   last_usage_idx = None
    #   last_usage = None
    #   for i in range(len(messages) - 1, -1, -1):
    #       msg = messages[i]
    #       if msg.get("role") == "assistant" and msg.get("usage"):
    #           stop_reason = msg.get("stop_reason", "")
    #           if stop_reason not in ("aborted", "error"):
    #               last_usage_idx = i
    #               last_usage = msg["usage"]
    #               break

    # TODO: 如果没有 usage，全部用 estimate_tokens 估算
    # 如果有 usage，计算 usage_tokens + 后续消息的估算
    # 提示：
    #   if last_usage is None:
    #       estimated = sum(estimate_tokens(m) for m in messages)
    #       return ContextUsageEstimate(estimated, 0, estimated, None)
    #
    #   usage_tokens = (last_usage.get("totalTokens", 0)
    #                   or (last_usage.get("input", 0) + last_usage.get("output", 0)
    #                       + last_usage.get("cacheRead", 0) + last_usage.get("cacheWrite", 0)))
    #   trailing = sum(estimate_tokens(messages[i]) for i in range(last_usage_idx + 1, len(messages)))
    #   return ContextUsageEstimate(usage_tokens + trailing, usage_tokens, trailing, last_usage_idx)

    estimated = sum(estimate_tokens(m) for m in messages)
    return ContextUsageEstimate(estimated, 0, estimated, None)


def should_compact(
    context_tokens: int,
    context_window: int,
    settings: CompactionSettings,
) -> bool:
    """判断是否需要触发压缩。"""
    if not settings.enabled:
        return False
    return context_tokens > context_window - settings.reserve_tokens


# ============================================================================
# 切割点
# ============================================================================

def _is_valid_cut_point(message: dict[str, Any]) -> bool:
    """判断消息是否是合法的切割点。

    合法切割点：user、assistant、custom 消息。
    不合法：toolResult（必须跟在 toolCall 后面）。
    """
    role = message.get("role", "")
    return role in ("user", "assistant", "custom")


@dataclass
class CutPointResult:
    """切割结果。"""
    first_kept_index: int   # 保留的第一条���息索引
    is_split_turn: bool     # 是否在一轮对话中间切割


def find_cut_point(
    messages: list[dict[str, Any]],
    keep_recent_tokens: int,
) -> CutPointResult:
    """找到切割点，保留最近 keep_recent_tokens 的消息。

    从最新消息往前走，累加 token 数。当超过预算时，
    在最近的合法切割点处切割。
    """
    # TODO: 实现切割逻辑
    # 提示：
    #   valid_cut_points = [
    #       i for i, m in enumerate(messages) if _is_valid_cut_point(m)
    #   ]
    #   if not valid_cut_points:
    #       return CutPointResult(0, False)
    #
    #   accumulated = 0
    #   cut_index = valid_cut_points[0]
    #   for i in range(len(messages) - 1, -1, -1):
    #       accumulated += estimate_tokens(messages[i])
    #       if accumulated >= keep_recent_tokens:
    #           # 找到 >= i 的最近合法切割点
    #           for cp in valid_cut_points:
    #               if cp >= i:
    #                   cut_index = cp
    #                   break
    #           break
    #
    #   is_split = messages[cut_index].get("role") != "user"
    #   return CutPointResult(cut_index, is_split)

    return CutPointResult(0, False)


# ============================================================================
# 摘要生成
# ============================================================================

SUMMARIZATION_SYSTEM_PROMPT = (
    "You are a conversation summarizer. "
    "Create structured summaries that preserve key context for continuing work."
)

SUMMARIZATION_PROMPT = """The messages above are a conversation to summarize. \
Create a structured context checkpoint summary that another LLM will use to continue the work.

Use this EXACT format:

## Goal
[What is the user trying to accomplish?]

## Constraints & Preferences
- [Any constraints, preferences, or requirements mentioned by user]

## Progress
### Done
- [x] [Completed tasks/changes]

### In Progress
- [ ] [Current work]

## Key Decisions
- **[Decision]**: [Brief rationale]

## Next Steps
1. [Ordered list of what should happen next]

## Critical Context
- [Any data, examples, or references needed to continue]

Keep each section concise. Preserve exact file paths, function names, and error messages."""


async def generate_summary(
    messages: list[dict[str, Any]],
    model: Any,
    api_key: str,
    reserve_tokens: int = 16384,
    previous_summary: str | None = None,
) -> str:
    """使用 LLM 生成对话摘要。

    Args:
        messages: 要摘要的消息列表
        model: LLM 模型
        api_key: API 密钥
        reserve_tokens: 摘要最大 token 数
        previous_summary: 前一次压缩的摘要（如果有，会合并更新）

    Returns:
        结构化摘要文本
    """
    # TODO: 将消息序列化为文本，调用 LLM 生成摘要
    # 提示：
    #   from pi_ai.stream import complete_simple
    #
    #   max_tokens = int(0.8 * reserve_tokens)
    #   prompt = SUMMARIZATION_PROMPT
    #   if previous_summary:
    #       prompt = UPDATE_SUMMARIZATION_PROMPT  # 使用更新版提示词
    #
    #   conversation_text = serialize_messages(messages)
    #   user_prompt = f"<conversation>\n{conversation_text}\n</conversation>\n\n{prompt}"
    #
    #   response = await complete_simple(
    #       model,
    #       system_prompt=SUMMARIZATION_SYSTEM_PROMPT,
    #       messages=[{"role": "user", "content": user_prompt}],
    #       max_tokens=max_tokens,
    #       api_key=api_key,
    #   )
    #   return extract_text(response)

    raise NotImplementedError("Implement LLM-based summarization")


# ============================================================================
# 文件操作跟踪
# ============================================================================

@dataclass
class FileOperations:
    """跟踪会话中的文件操作。"""
    read: set[str] = field(default_factory=set)
    written: set[str] = field(default_factory=set)
    edited: set[str] = field(default_factory=set)


def extract_file_ops(messages: list[dict[str, Any]]) -> FileOperations:
    """从消息中提取文件操作记录。"""
    ops = FileOperations()

    for msg in messages:
        if msg.get("role") != "assistant":
            continue
        for block in msg.get("content", []):
            if not isinstance(block, dict) or block.get("type") != "toolCall":
                continue
            args = block.get("arguments", {})
            path = args.get("path", "")
            if not path:
                continue

            name = block.get("name", "")
            if name == "read":
                ops.read.add(path)
            elif name == "write":
                ops.written.add(path)
            elif name == "edit":
                ops.edited.add(path)

    return ops


def format_file_operations(ops: FileOperations) -> str:
    """将文件操作格式化为 XML 标签，附加到摘要末尾。"""
    modified = ops.written | ops.edited
    read_only = sorted(ops.read - modified)
    modified_sorted = sorted(modified)

    sections = []
    if read_only:
        sections.append(f"<read-files>\n{chr(10).join(read_only)}\n</read-files>")
    if modified_sorted:
        sections.append(f"<modified-files>\n{chr(10).join(modified_sorted)}\n</modified-files>")

    if not sections:
        return ""
    return "\n\n" + "\n\n".join(sections)


# ============================================================================
# 主压缩函数
# ============================================================================

@dataclass
class CompactionResult:
    """压缩结果。"""
    summary: str              # 生成的摘要
    first_kept_index: int     # 保留的第一条消息索引
    tokens_before: int        # 压缩前的估算 token 数


async def compact(
    messages: list[dict[str, Any]],
    model: Any,
    context_window: int,
    api_key: str,
    settings: CompactionSettings | None = None,
) -> CompactionResult | None:
    """执行上下文压缩。

    完整流程：
    1. 估算当前 token 数
    2. 找到切割点
    3. 将旧消息摘要化
    4. 返回摘要和切割信息

    Args:
        messages: 当前所有消息
        model: 用于生成摘要的 LLM 模型
        context_window: 模型上下文窗口大小
        api_key: API 密钥
        settings: 压缩配置

    Returns:
        CompactionResult 或 None（如果不需要压缩）
    """
    if settings is None:
        settings = DEFAULT_COMPACTION_SETTINGS

    # TODO: 实现完整的压缩流程
    # 提示：
    #   # 1. 估算 tokens
    #   estimate = estimate_context_tokens(messages)
    #   if not should_compact(estimate.tokens, context_window, settings):
    #       return None
    #
    #   # 2. 找切割点
    #   cut = find_cut_point(messages, settings.keep_recent_tokens)
    #
    #   # 3. 分割消息
    #   messages_to_summarize = messages[:cut.first_kept_index]
    #   if not messages_to_summarize:
    #       return None
    #
    #   # 4. 生成摘要
    #   summary = await generate_summary(
    #       messages_to_summarize, model, api_key, settings.reserve_tokens
    #   )
    #
    #   # 5. 附加文件操作
    #   file_ops = extract_file_ops(messages_to_summarize)
    #   summary += format_file_operations(file_ops)
    #
    #   return CompactionResult(
    #       summary=summary,
    #       first_kept_index=cut.first_kept_index,
    #       tokens_before=estimate.tokens,
    #   )

    return None


# ============================================================================
# 跨供应商消息变换
# ============================================================================

def normalize_tool_call_id(tool_call_id: str) -> str:
    """规范化 tool call ID，确保跨供应商兼容。

    Anthropic 要求: ^[a-zA-Z0-9_-]+$，最多 64 字符。
    OpenAI Responses API 可能生成 450+ 字符的 ID，包含 | 等特殊字符。
    """
    import re
    normalized = re.sub(r"[^a-zA-Z0-9_-]", "_", tool_call_id)
    return normalized[:64]


def transform_messages_for_provider(
    messages: list[dict[str, Any]],
    target_model: dict[str, Any],
) -> list[dict[str, Any]]:
    """变换消息格式以兼容目标供应商。

    处理：
    1. Thinking blocks -- 跨模型转为纯文本或移除
    2. Tool call ID -- 规范化格式
    3. Errored/aborted 消息 -- 跳过
    4. 孤立的 tool call -- 插入合成的 tool result

    Args:
        messages: 原始消息列表
        target_model: 目标模型信息 {"provider": ..., "api": ..., "id": ...}

    Returns:
        变换后的消息列表
    """
    target_provider = target_model.get("provider", "")
    target_api = target_model.get("api", "")
    target_id = target_model.get("id", "")

    # 维护 tool call ID 映射
    id_map: dict[str, str] = {}

    # TODO: 第一轮：变换消息内容
    # 提示：
    #   transformed = []
    #   for msg in messages:
    #       if msg["role"] == "user":
    #           transformed.append(msg)
    #           continue
    #
    #       if msg["role"] == "toolResult":
    #           new_id = id_map.get(msg["toolCallId"])
    #           if new_id:
    #               transformed.append({**msg, "toolCallId": new_id})
    #           else:
    #               transformed.append(msg)
    #           continue
    #
    #       if msg["role"] == "assistant":
    #           # 跳过 errored/aborted
    #           if msg.get("stop_reason") in ("error", "aborted"):
    #               continue
    #
    #           is_same = (msg.get("provider") == target_provider
    #                      and msg.get("api") == target_api
    #                      and msg.get("model") == target_id)
    #
    #           new_content = []
    #           for block in msg.get("content", []):
    #               btype = block.get("type", "")
    #
    #               if btype == "thinking":
    #                   if block.get("redacted"):
    #                       if is_same: new_content.append(block)
    #                       continue  # 跨模型丢弃
    #                   if is_same and block.get("thinkingSignature"):
    #                       new_content.append(block)
    #                       continue
    #                   thinking_text = block.get("thinking", "").strip()
    #                   if not thinking_text: continue
    #                   if is_same:
    #                       new_content.append(block)
    #                   else:
    #                       new_content.append({"type": "text", "text": thinking_text})
    #
    #               elif btype == "toolCall":
    #                   normalized = dict(block)
    #                   if not is_same and "thoughtSignature" in normalized:
    #                       del normalized["thoughtSignature"]
    #                   if not is_same:
    #                       new_id = normalize_tool_call_id(block["id"])
    #                       if new_id != block["id"]:
    #                           id_map[block["id"]] = new_id
    #                           normalized["id"] = new_id
    #                   new_content.append(normalized)
    #
    #               else:
    #                   new_content.append(block)
    #
    #           transformed.append({**msg, "content": new_content})
    #           continue
    #
    #       transformed.append(msg)

    # TODO: 第二轮：为孤立的 tool call 插入合成 tool result
    # 提示：找到没有对应 toolResult 的 toolCall，插入错误结果

    return messages  # 替换为 transformed
```

### pi_coding/\_\_init\_\_.py

```python
"""
pi_coding -- 一个用 Python 重建的编程 Agent。

模块结构：
    pi_ai/          - LLM 抽象层（Lesson 01-07）
    pi_agent/       - Agent 运行时（Lesson 08-12）
    pi_tui/         - 终端 UI 组件（Lesson 13-15）
    pi_coding/      - 编程 Agent 应用层（Lesson 16-22）
        system_prompt.py   - 系统提示词构建（Lesson 16）
        session.py         - 会话管理（Lesson 17）
        tools/             - 编程工具（Lesson 18-19）
        interactive.py     - 交互模式 REPL（Lesson 20）
        print_mode.py      - 打印模式（Lesson 21）
        cli.py             - CLI 入口（Lesson 21）
        compaction.py      - 上下文压缩（Lesson 22）
"""

__version__ = "0.1.0"
```

---

## 最终验证

完成本课后，你应该能运行完整的端到端测试：

```bash
# 确保已安装
pip install -e .

# 打印模式 -- 基本测试
python -m pi_coding -p -m claude-sonnet "Hello, what model are you?"

# 交互模式
python -m pi_coding -m claude-sonnet

# 在交互模式中测试：
# 1. 发送消息，观察流式 Markdown 渲染
# 2. 让 Agent 读取文件，��察工具执行显示
# 3. 用 /compact 手动触发压缩
# 4. 用 /model gpt-5 切换模型，验证跨供应商兼容
# 5. 用 Ctrl+D 退出
```

---

## 课程总结

恭喜 -- 你已经完成了整个 22 课的学习旅程。让我们回顾一下你构建的完整系统。

### 分层架构总览

```
┌─────────────────────────────────────────────────────┐
│  pi_coding (Lesson 16-22)                           │
│  编程 Agent 应用层                                    │
│  - 系统提示词构建    - 会话管理                         │
│  - 编程工具 (bash/read/write/edit/grep/find)         │
│  - 交互模式 REPL    - 打印模式 + CLI                  │
│  - 上下文压缩       - 跨供应商切换                      │
├─────────────────────────────────────────────────────┤
│  pi_agent (Lesson 08-12)                            │
│  Agent 运行时                                        │
│  - Agent 类型系统    - 事件驱动架构                     │
│  - 提示-工具循环     - 工具定义和执行                    │
│  - 消息转换 (AgentMessage -> LLM Message)            │
├─────────────────────────────────────────────────────┤
│  pi_ai (Lesson 01-07)                               │
│  LLM 抽象层                                          │
│  - 类型系统 (Model, Message, Tool)                    │
│  - EventStream 异步流                                 │
│  - 模型注册表 + 费用计算                                │
│  - Provider 适配器 (Anthropic, OpenAI, Google, ...)  │
│  - 流式请求 + 错误处理                                  │
├─────────────────────────────────────────────────────┤
│  pi_tui (Lesson 13-15)                              │
│  终端 UI                                             │
│  - 组件系统         - Markdown 渲染                    │
│  - 差分渲染引擎      - 输入处理                         │
└─────────────────────────────────────────────────────┘
```

### 设计模式回顾

在 22 课中，我们学习并应用了以下设计模式：

**1. 类型驱动设计（Lesson 01, 08）**
通过精确的类型定义驱动整个系统的设计。`Model<Api>` 的泛型参数确保了类型安全的 provider 调用。`AgentMessage` 的联合类型为消息路由提供了编译时保证。Python 中我们用 `TypedDict` 和 `Literal` 类型来近似表达。

**2. 异步迭代器模式（Lesson 02）**
`EventStream` 用 `async for` 抽象了 SSE 流，让消费者可以用简洁的循环语法处理流式数据。Python 的 `async for` + `AsyncIterator` 协议提供了同样的优雅语法。

**3. 注册表模式（Lesson 03, 05）**
`ModelRegistry` 聚合多个 provider 的模型信息，提供统一的发现和查询接口。Provider 适配器也是一种注册表 -- 将 API 标识符映射到具体的流式函数。

**4. 适配器模式（Lesson 05-06）**
每个 LLM provider 有不同的 API 格式。适配器层将统一的 `Message` 类型转换为 provider 特定的请求格式，将 provider 特定的响应解析为统一的事件流。

**5. 事件驱动架构（Lesson 02, 09, 20）**
Agent 通过 `AgentEvent` 向上层报告状态变化。UI 层订阅事件并渲染。这种发布-订阅模式实现了 Agent 逻辑和 UI 的完全解耦。

**6. 中间件/管道模式（Lesson 10, 22）**
消息在发送给 LLM 之前经过变换管道：`AgentMessage -> convertToLlm -> transformMessages -> provider-specific conversion`。每一层只关心自己的变换逻辑。

**7. 工具循环模式（Lesson 11）**
Agent 的核心循环：发送消息 -> 检查回复 -> 如果有 tool call，执行工具并将结果追加到消息 -> 继续循环。这是所有 LLM Agent 的基础模式。

**8. 差分渲染（Lesson 13）**
TUI 只重绘变化的部分，而不是每次全屏刷新。这种优化在终端环境中至关重要，避免了闪烁和性能问题。我们在 Python 中用 `rich.live.Live` 获得了类似效果。

**9. 上下文窗口管理（Lesson 22）**
通过 LLM 自身生成结构化摘要来压缩旧消息，保留关键上下文的同时释放 token 空间。迭代摘要（合并前一次摘要）避免了信息随着多次压缩而严重退化。

**10. 跨供应商兼容（Lesson 22）**
通过消息变换管道自动处理不同 provider 之间的格式差异，让用户可以无缝切换模型。关键是维护一致的 ID 映射，确保 tool call 和 tool result 的引用完整性。

### 你构建的文件清单

| 模块 | 文件 | 课程 |
|---|---|---|
| pi_ai | `types.py` | 01 |
| pi_ai | `event_stream.py` | 02 |
| pi_ai | `registry.py` | 03 |
| pi_ai | `providers/anthropic.py` | 04 |
| pi_ai | `providers/openai.py` | 05 |
| pi_ai | `providers/google.py` | 05 |
| pi_ai | `stream.py` | 06 |
| pi_ai | `tools.py` | 07 |
| pi_agent | `types.py` | 08 |
| pi_agent | `agent.py` | 09 |
| pi_agent | `convert.py` | 10 |
| pi_agent | `loop.py` | 11 |
| pi_agent | `tools/` | 12 |
| pi_tui | `components.py` | 13 |
| pi_tui | `markdown.py` | 14 |
| pi_tui | `input.py` | 15 |
| pi_coding | `system_prompt.py` | 16 |
| pi_coding | `session.py` | 17 |
| pi_coding | `tools/bash.py`, `read.py`, `write.py` | 18 |
| pi_coding | `tools/edit.py`, `grep.py`, `find.py` | 19 |
| pi_coding | `interactive.py` | 20 |
| pi_coding | `print_mode.py`, `cli.py` | 21 |
| pi_coding | `compaction.py`, `__init__.py` | 22 |

### 延伸方向

如果你想继续深入，以下是一些值得探索的方向：

1. **扩展系统**：pi-mono 支持通过 TypeScript 文件扩展 Agent 功能（自定义工具、命令、UI 组件）。用 Python 实现类似的插件架构。
2. **会话树**：pi-mono 的会话支持分支和导航（类似 git 的 tree 结构）。实现 fork/navigate/merge 操作。
3. **Web UI**：将 Agent 事件通过 WebSocket 推送给浏览器，用 React 或 Vue 构建 Web 版本的界面。
4. **多 Agent 协作**：像 pi-mono 的 mom 包那样，用一个 Agent 协调多个子 Agent。
5. **自定义 Provider**：支持本地模型（如 vLLM）或其他 API 兼容的服务。

---

## 产出文件

| 文件 | 说明 |
|---|---|
| `pi_coding/compaction.py` | 上下文压缩和跨供应商消息变换 |
| `pi_coding/__init__.py` | 包初始化，包含模块结构说明 |
