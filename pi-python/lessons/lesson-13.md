# Lesson 13: 组件模型与文本渲染

## 课程概述

从本课开始，我们进入 Pi 的第三层 -- **终端 UI (TUI)**。TUI 层负责把 Agent 的输出渲染到终端，同时处理用户键盘输入。

Pi 的 TUI 架构有一个极其简洁的核心抽象：**每个组件实现 `render(width) -> list[str]`**。组件不直接操作终端，而是返回一个字符串数组，每个元素代表一行终端输出。TUI 引擎负责对比新旧行，只重绘变化的部分（差异化渲染）。

本课你将掌握：
- Component 接口的设计理念（为什么返回 `string[]`）
- Container 的组合模式（children 依次渲染、flatMap 拼接）
- Text 组件的 ANSI-aware word wrapping（包含转义码的文本换行）
- ANSI 转义码的基本格式和可见宽度计算

**前置知识**：Lesson 01-12 的全部内容，对终端转义码有基本了解。

---

## TS 源码导读

涉及两个核心文件：
- `packages/tui/src/tui.ts` -- Component 接口、Container 类、TUI 类
- `packages/tui/src/components/text.ts` -- Text 文本组件

### 1. Component 接口 -- 组件协议

```typescript
// packages/tui/src/tui.ts

export interface Component {
    /**
     * Render the component to lines for the given viewport width
     * @param width - Current viewport width
     * @returns Array of strings, each representing a line
     */
    render(width: number): string[];

    /**
     * Optional handler for keyboard input when component has focus
     */
    handleInput?(data: string): void;

    /**
     * If true, component receives key release events (Kitty protocol).
     * Default is false - release events are filtered out.
     */
    wantsKeyRelease?: boolean;

    /**
     * Invalidate any cached rendering state.
     * Called when theme changes or when component needs to re-render from scratch.
     */
    invalidate(): void;
}
```

这个接口只有三个成员：`render(width)`、可选的 `handleInput(data)`、以及 `invalidate()`。设计极其精简。

**为什么 `render()` 返回 `string[]` 而不是单个字符串？** 因为 TUI 引擎需要逐行对比新旧输出来实现差异化渲染。如果返回单个字符串，引擎就必须自己 split 成行，而且无法区分「行内有 `\n`」和「真正的行边界」。返回行数组让 diff 逻辑变得简洁：逐行 `===` 比较即可。

### 2. Focusable 接口 -- 焦点与光标

```typescript
export interface Focusable {
    /** Set by TUI when focus changes. Component should emit CURSOR_MARKER when true. */
    focused: boolean;
}

export function isFocusable(component: Component | null): component is Component & Focusable {
    return component !== null && "focused" in component;
}

export const CURSOR_MARKER = "\x1b_pi:c\x07";
```

`Focusable` 是一个标记接口。当组件获得焦点时，TUI 设置 `focused = true`，组件在 `render()` 输出中嵌入 `CURSOR_MARKER`（一个零宽度的 APC 序列），TUI 找到这个标记后将硬件光标移动到对应位置。这是为了支持 IME 输入法的候选窗口定位。

`isFocusable` 是一个类型守卫（type guard），用 duck typing 检测组件是否实现了 `Focusable`。

### 3. Container -- 组合容器

```typescript
export class Container implements Component {
    children: Component[] = [];

    addChild(component: Component): void {
        this.children.push(component);
    }

    removeChild(component: Component): void {
        const index = this.children.indexOf(component);
        if (index !== -1) {
            this.children.splice(index, 1);
        }
    }

    clear(): void {
        this.children = [];
    }

    invalidate(): void {
        for (const child of this.children) {
            child.invalidate?.();
        }
    }

    render(width: number): string[] {
        const lines: string[] = [];
        for (const child of this.children) {
            lines.push(...child.render(width));
        }
        return lines;
    }
}
```

Container 是一个极其简单的组合容器：它持有一个 `children` 数组，`render()` 时依次调用每个子组件的 `render(width)` 并拼接结果。这就是经典的组合模式 (Composite Pattern) -- Container 自身也是 Component，可以嵌套。

注意 `render()` 的实现：用扩展运算符 `...` 把每个子组件的行数组展开后 push 到 `lines` 中。在 Python 中等价于 `lines.extend(child.render(width))`。

### 4. Text 组件 -- ANSI 感知换行

```typescript
// packages/tui/src/components/text.ts

export class Text implements Component {
    private text: string;
    private paddingX: number;
    private paddingY: number;
    private customBgFn?: (text: string) => string;

    // Cache for rendered output
    private cachedText?: string;
    private cachedWidth?: number;
    private cachedLines?: string[];

    render(width: number): string[] {
        // Check cache
        if (this.cachedLines && this.cachedText === this.text && this.cachedWidth === width) {
            return this.cachedLines;
        }

        if (!this.text || this.text.trim() === "") {
            // ...return empty
        }

        // Replace tabs with 3 spaces
        const normalizedText = this.text.replace(/\t/g, "   ");

        // Calculate content width (subtract left/right margins)
        const contentWidth = Math.max(1, width - this.paddingX * 2);

        // Wrap text (this preserves ANSI codes but does NOT pad)
        const wrappedLines = wrapTextWithAnsi(normalizedText, contentWidth);

        // Add margins and background to each line
        const leftMargin = " ".repeat(this.paddingX);
        const rightMargin = " ".repeat(this.paddingX);
        const contentLines: string[] = [];

        for (const line of wrappedLines) {
            const lineWithMargins = leftMargin + line + rightMargin;

            if (this.customBgFn) {
                contentLines.push(applyBackgroundToLine(lineWithMargins, width, this.customBgFn));
            } else {
                // No background - just pad to width with spaces
                const visibleLen = visibleWidth(lineWithMargins);
                const paddingNeeded = Math.max(0, width - visibleLen);
                contentLines.push(lineWithMargins + " ".repeat(paddingNeeded));
            }
        }

        // Add top/bottom padding (empty lines)
        const emptyLine = " ".repeat(width);
        const emptyLines: string[] = [];
        for (let i = 0; i < this.paddingY; i++) {
            emptyLines.push(emptyLine);
        }

        const result = [...emptyLines, ...contentLines, ...emptyLines];
        // Update cache...
        return result.length > 0 ? result : [""];
    }
}
```

Text 组件的核心流程：

1. **缓存检查** -- 如果文本和宽度都没变，直接返回缓存结果，避免重复计算
2. **Tab 规范化** -- 把 `\t` 替换成 3 个空格
3. **计算内容宽度** -- 从总宽度减去左右 padding
4. **ANSI-aware 换行** -- `wrapTextWithAnsi()` 是关键函数，它在做 word wrapping 时要跳过 ANSI 转义码，只按可见字符计算宽度
5. **添加 padding** -- 左右 margin + 上下空行
6. **每行填满** -- 用空格把每行填充到 `width`，确保背景色覆盖整行

---

## 设计解析

### 为什么返回 `string[]` 而不是单个字符串？

这是 Pi TUI 最关键的设计决策。返回行数组使得差异化渲染成为可能：

```
旧输出:  ["Hello world", "foo bar", "baz"]
新输出:  ["Hello world", "foo BAR", "baz"]
                          ^^^^^^^^
diff 发现只有第 2 行变了，只需重绘这一行
```

如果返回单个字符串 `"Hello world\nfoo bar\nbaz"`，引擎需要额外的 split 步骤，而且在处理包含 ANSI 转义码的行时，split 逻辑会变得复杂（转义��可能跨越 `\n`）。

### ANSI 转义码不影响可见宽度

终端文本中混杂着大量 ANSI 转义码（颜色、粗体、下划线等）。计算文本宽度时必须跳过这些转义码。例如：

```
"\033[31mHello\033[0m"
```

可见内容是 `Hello`（5 列），但字符串长度是 16。`visibleWidth()` 函数通过剥离所有 ANSI 转义序列后再计算宽度来解决这个问题。

---

## TS -> Python 映射

| TypeScript | Python | 说明 |
|---|---|---|
| `interface Component` | `Protocol` (typing) | Python 的结构化子类型，等价于 TS interface |
| `class Container implements Component` | `class Container` (实现 Protocol 的方法即可) | Python 不需要显式 `implements` |
| `visibleWidth(str)` | `wcwidth` 库 + 自定义 strip_ansi | 计算终端可见宽度 |
| `wrapTextWithAnsi()` | 自己实现（约 60 行） | 包含 ANSI 码的文本换行 |
| `child.invalidate?.()` | `if hasattr(child, 'invalidate'): child.invalidate()` | 可选调用 |
| `string[]` | `list[str]` | 行数组 |

---

## ANSI 可见宽度知识点

### ANSI 转义码格式

ANSI 转义码用于终端文本样式控制。最常见的格式是 **CSI 序列**：

```
\033[<参数>m
 ^    ^     ^
 |    |     |
ESC   [    终止符 m (Select Graphic Rendition)
```

常见参数：
- `0` -- 重置所有属性
- `1` -- 粗体
- `3` -- 斜体
- `4` -- 下划线
- `7` -- 反转前景/背景色
- `31`-`37` -- 前景色（红、绿、黄、蓝、紫、青、白）
- `38;5;N` -- 256 色前景
- `38;2;R;G;B` -- RGB 前景
- `41`-`47` -- 背景色

**OSC 序列**（用于超链接等）：
```
\033]8;;<url>\007<文本>\033]8;;\007
```

**APC 序列**（应用程序私有命令）：
```
\033_<数据>\007
```

### 剥离 ANSI 码计算可见宽度

计算可见宽度的核心逻辑：

1. 扫描字符串，遇到 `\033` 就进入转义码解析模式
2. 根据 `\033` 后面的字符判断序列类型（`[` = CSI, `]` = OSC, `_` = APC）
3. 找到序列终止符后跳过整个序列
4. 对剩余的可见字符，按 grapheme cluster 分割，用 East Asian Width 属性判断字符宽度（CJK 字符占 2 列）

TS 源码中的 `extractAnsiCode()` 函数展示了这个解析过程：

```typescript
export function extractAnsiCode(str: string, pos: number): { code: string; length: number } | null {
    if (pos >= str.length || str[pos] !== "\x1b") return null;

    const next = str[pos + 1];

    // CSI sequence: ESC [ ... m/G/K/H/J
    if (next === "[") {
        let j = pos + 2;
        while (j < str.length && !/[mGKHJ]/.test(str[j]!)) j++;
        if (j < str.length) return { code: str.substring(pos, j + 1), length: j + 1 - pos };
        return null;
    }

    // OSC sequence: ESC ] ... BEL or ESC ] ... ST
    if (next === "]") {
        let j = pos + 2;
        while (j < str.length) {
            if (str[j] === "\x07") return { code: str.substring(pos, j + 1), length: j + 1 - pos };
            if (str[j] === "\x1b" && str[j + 1] === "\\")
                return { code: str.substring(pos, j + 2), length: j + 2 - pos };
            j++;
        }
        return null;
    }

    // APC sequence: ESC _ ... BEL or ESC _ ... ST
    if (next === "_") { /* similar to OSC */ }

    return null;
}
```

---

## Python 骨架代码

### pi_tui/component.py -- 组件协议

```python
"""
TUI 组件协议定义。

所有 TUI 组件实现 Component protocol:
- render(width) -> list[str] : 渲染为终端行
- invalidate()               : 清除缓存
- handle_input(data) (可选)   : 处理键盘输入
"""

from __future__ import annotations

from typing import Protocol, runtime_checkable


@runtime_checkable
class Component(Protocol):
    """TUI 组件协议。

    每个组件必须实现 render(width) -> list[str]，
    返回的每个字符串代表终端中的一行。
    """

    def render(self, width: int) -> list[str]:
        """将组件渲染为行列表。

        Args:
            width: 当前终端视口宽度（列数）

        Returns:
            字符串列表，每个元素是一行终端输出
        """
        ...

    def invalidate(self) -> None:
        """清除缓存的渲染状态。"""
        ...


@runtime_checkable
class Focusable(Protocol):
    """可聚焦组件协议。

    当 focused 为 True 时，组件应在 render 输出中
    嵌入 CURSOR_MARKER 标记光标位置。
    """

    focused: bool


# 光标位置标记 -- APC 序列，终端会忽略此零宽度序列
CURSOR_MARKER = "\x1b_pi:c\x07"


def is_focusable(component: Component | None) -> bool:
    """检查组件是否实现了 Focusable 协议。"""
    # TODO: 实现 duck typing 检测
    # 提示: 检查 component 是否不为 None 且具有 'focused' 属性
    pass
```

### pi_tui/container.py -- 组合容器

```python
"""
Container -- 将多个子组件的 render 输出纵向拼接。
"""

from __future__ import annotations

from pi_tui.component import Component


class Container:
    """组合容器，依次渲染子组件并拼接���输出。

    实现 Component 协议。
    """

    def __init__(self) -> None:
        self.children: list[Component] = []

    def add_child(self, component: Component) -> None:
        """添加子组件到末尾。"""
        self.children.append(component)

    def remove_child(self, component: Component) -> None:
        """移除指定子组件。"""
        # TODO: 实现移除逻辑
        # 提示: 使用 list.remove()，注意处理 ValueError（组件不存在时）
        pass

    def clear(self) -> None:
        """移除所有子组件。"""
        self.children = []

    def invalidate(self) -> None:
        """递归 invalidate 所有子组件。"""
        # TODO: 实现递归 invalidate
        # 提示: 遍历 children，对每个 child 调用 invalidate()
        pass

    def render(self, width: int) -> list[str]:
        """依次渲染子组件，拼接所有行。

        Args:
            width: 终端视口宽度

        Returns:
            所有子组件的行输出拼接成的列表
        """
        # TODO: 实现渲染逻辑
        # 提示: 遍历 children，收集每个 child.render(width) 的结果
        # 使用 list.extend() 而非 +=，性能更好
        pass
```

### pi_tui/components/text.py -- ANSI 感知文本组件

```python
"""
Text 组件 -- 显示带 ANSI 样式的多行文本，支持自动换行。
"""

from __future__ import annotations

import re
from typing import Callable

from pi_tui.component import Component


# ---- ANSI 工具函数 ----

# 匹配 ANSI CSI 序列: ESC[ ... m/G/K/H/J
# 匹配 ANSI OSC 序列: ESC] ... BEL 或 ESC] ... ST
# 匹配 ANSI APC 序列: ESC_ ... BEL 或 ESC_ ... ST
_ANSI_ESCAPE_RE = re.compile(
    r"\x1b"
    r"(?:"
    r"\[[0-9;]*[mGKHJ]"       # CSI sequences
    r"|"
    r"\][^\x07\x1b]*(?:\x07|\x1b\\)"  # OSC sequences
    r"|"
    r"_[^\x07\x1b]*(?:\x07|\x1b\\)"   # APC sequences
    r")"
)


def strip_ansi(text: str) -> str:
    """移除字符串中的所有 ANSI 转义序列。

    Args:
        text: 可能包含 ANSI 转义码的字符串

    Returns:
        剥离所有转义序列后的纯文本

    Examples:
        >>> strip_ansi("\\033[31mHello\\033[0m")
        'Hello'
        >>> strip_ansi("plain text")
        'plain text'
    """
    # TODO: 实现 ANSI 剥离
    # 提示: 使用 _ANSI_ESCAPE_RE.sub("", text)
    pass


def visible_width(text: str) -> int:
    """计算字符串在终端中的可见宽度（列数）。

    需要：
    1. 剥离 ANSI 转义码
    2. 按 grapheme cluster 遍历
    3. 对 CJK / emoji 等全角字符算 2 列

    Args:
        text: 可能包含 ANSI 转义码的字符串

    Returns:
        终端显示宽度（列数）
    """
    # TODO: 实现可见宽度计算
    # 提示:
    #   1. 调用 strip_ansi(text)
    #   2. 使用 wcwidth 库的 wcswidth() 计算宽度
    #   3. wcswidth 对不可打印字符返回 -1，需要处理
    #
    # 简化版：先用 len(strip_ansi(text))，CJK 支持后续迭代
    pass


def wrap_text_with_ansi(text: str, width: int) -> list[str]:
    """对包含 ANSI 转义码的文本进行自动换行。

    核心难点：ANSI 转义码不占显示宽度，但换行时需要正确传递
    样式状态到下一行。

    算法概要：
    1. 按 '\\n' 拆分成物理行
    2. 对每个物理行，按 token（单词/空格/ANSI码）拆分
    3. 逐 token 累加可见宽度，超出 width 时换行
    4. 换行时在新行开头重新施加活跃的 ANSI 样式码

    Args:
        text: 包含 ANSI 码的文本
        width: 目标行宽（可见字符数）

    Returns:
        换行后的行列表
    """
    if not text:
        return [""]

    # 按物理换行符拆分
    input_lines = text.split("\n")
    result: list[str] = []

    for input_line in input_lines:
        if not input_line:
            result.append("")
            continue

        # TODO: 实现单行换行逻辑
        # 步骤:
        #   1. 用正则把行拆分为 tokens: ANSI 序列 | 连续空白 | 非空白单词
        #   2. 维护 current_line (str) 和 current_width (int)
        #   3. 逐 token 处理:
        #      - 如果 token 是 ANSI 序列: 直接追加（不影响宽度）
        #      - 如果 current_width + token_width > width: 开始新行
        #      - 否则追加 token
        #   4. 追踪活跃的 ANSI 样式码，换行时在新行开头重新施加
        #
        # 简化版实现（不追踪 ANSI 状态跨行）:
        wrapped = _wrap_single_line_simple(input_line, width)
        result.extend(wrapped)

    return result if result else [""]


def _wrap_single_line_simple(line: str, width: int) -> list[str]:
    """简化版单行换行（不追踪 ANSI 状态跨行）。

    TODO: 实现完整版本（追踪 ANSI 状态）
    """
    if visible_width(line) <= width:
        return [line]

    # TODO: 实现换行逻辑
    # 1. 将行拆分为 tokens（ANSI序列、单词、空格）
    # 2. 逐 token 累加宽度
    # 3. 超出 width 时换行
    #
    # Token 拆分正则参考:
    #   _TOKEN_RE = re.compile(r'(\x1b(?:\[[0-9;]*[mGKHJ]|...)|[ \t]+|[^ \t\x1b]+)')
    #
    # 骨架:
    lines: list[str] = []
    current_line = ""
    current_width = 0

    # 拆分为 tokens
    token_re = re.compile(
        r"("
        + _ANSI_ESCAPE_RE.pattern
        + r"|[ \t]+"
        + r"|[^ \t\x1b]+)"
    )
    tokens = token_re.findall(line)

    for token in tokens:
        # 判断是否是 ANSI 序列
        if token.startswith("\x1b"):
            current_line += token
            continue

        token_width = visible_width(token)

        if current_width + token_width > width and current_width > 0:
            # 超出宽度，换行
            lines.append(current_line.rstrip())
            current_line = "" if token.isspace() else token
            current_width = 0 if token.isspace() else token_width
        else:
            current_line += token
            current_width += token_width

    if current_line:
        lines.append(current_line)

    return lines if lines else [""]


# ---- Text 组件 ----

class Text:
    """文本组件 -- 显示带 padding 和 ANSI 样式的多行文本。

    实现 Component 协议。
    """

    def __init__(
        self,
        text: str = "",
        padding_x: int = 1,
        padding_y: int = 1,
        custom_bg_fn: Callable[[str], str] | None = None,
    ) -> None:
        self._text = text
        self._padding_x = padding_x
        self._padding_y = padding_y
        self._custom_bg_fn = custom_bg_fn

        # 渲染缓存
        self._cached_text: str | None = None
        self._cached_width: int | None = None
        self._cached_lines: list[str] | None = None

    def set_text(self, text: str) -> None:
        """更新文本内容并清除缓存。"""
        self._text = text
        self.invalidate()

    def invalidate(self) -> None:
        """清除渲染缓存。"""
        self._cached_text = None
        self._cached_width = None
        self._cached_lines = None

    def render(self, width: int) -> list[str]:
        """渲染文本，应用 padding、换行和背景色。

        Args:
            width: 终端视口宽度

        Returns:
            渲染后的行列表，每行宽度恰好等于 width
        """
        # 检查缓存
        if (
            self._cached_lines is not None
            and self._cached_text == self._text
            and self._cached_width == width
        ):
            return self._cached_lines

        # 空文本
        if not self._text or not self._text.strip():
            result: list[str] = []
            self._cached_text = self._text
            self._cached_width = width
            self._cached_lines = result
            return result

        # Tab 规范化
        normalized = self._text.replace("\t", "   ")

        # 计算内容宽度
        content_width = max(1, width - self._padding_x * 2)

        # ANSI-aware 换行
        wrapped_lines = wrap_text_with_ansi(normalized, content_width)

        # 添加左右 margin 并填充到 width
        left_margin = " " * self._padding_x
        right_margin = " " * self._padding_x
        content_lines: list[str] = []

        for line in wrapped_lines:
            line_with_margins = left_margin + line + right_margin

            # TODO: 实现背景色和填充逻辑
            # 如果有 custom_bg_fn:
            #   调用 _apply_background(line_with_margins, width, self._custom_bg_fn)
            # 否则:
            #   计算可见宽度，用空格填充到 width
            vis_len = visible_width(line_with_margins)
            padding_needed = max(0, width - vis_len)
            content_lines.append(line_with_margins + " " * padding_needed)

        # TODO: 添加上下 padding (空行)
        # 生成 self._padding_y 行空行，放在 content 前后
        empty_line = " " * width
        empty_lines = [empty_line] * self._padding_y

        result = empty_lines + content_lines + empty_lines

        # 更新缓存
        self._cached_text = self._text
        self._cached_width = width
        self._cached_lines = result

        return result if result else [""]
```

---

## 练习题

### 练习 1: 实现 `strip_ansi` 函数

补全 `pi_tui/components/text.py` 中的 `strip_ansi()` 函数。要求：

1. 能正确剥离 CSI 序列（`\033[31m` 等）
2. 能正确剥离 OSC 序列（超链接等）
3. 能正确剥离 APC 序列（光标标记等）
4. 不影响普通文本

测试用例：

```python
def test_strip_ansi():
    assert strip_ansi("\033[31mred\033[0m") == "red"
    assert strip_ansi("\033[1;38;5;240mhello\033[0m") == "hello"
    assert strip_ansi("no ansi here") == "no ansi here"
    assert strip_ansi("\033]8;;https://example.com\007link\033]8;;\007") == "link"
    assert strip_ansi("\033_pi:c\007text") == "text"
    assert strip_ansi("") == ""
```

### 练习 2: 实现 ANSI-aware word wrapping

补全 `_wrap_single_line_simple()` 中的 TODO 部分。���求：

1. 正确拆分 ANSI 序列、空格、单词三种 token
2. ANSI 序列不计入宽度
3. 超出宽度时在单词边界换行
4. 新行不以空格开头

测试用例：

```python
def test_wrap_simple():
    assert wrap_text_with_ansi("hello world", 5) == ["hello", "world"]
    assert wrap_text_with_ansi("ab cd ef", 5) == ["ab cd", "ef"]
    assert wrap_text_with_ansi("\033[31mhello world\033[0m", 5) == [
        "\033[31mhello",
        "world\033[0m"
    ]
```

### 练习 3: 实现 `Container.render`

补全 `pi_tui/container.py` 中的 `render()`, `invalidate()`, `remove_child()` 方法。

测试用例：

```python
def test_container():
    t1 = Text("Hello", padding_x=0, padding_y=0)
    t2 = Text("World", padding_x=0, padding_y=0)

    c = Container()
    c.add_child(t1)
    c.add_child(t2)

    lines = c.render(20)
    assert len(lines) == 2
    # 每行应包含文本并填充到 width=20

    c.remove_child(t1)
    lines = c.render(20)
    assert len(lines) == 1
```

---

## 产出文件

完成本课后，你应该拥有以下文件：

```
pi_tui/
    __init__.py             # 包入口（下节创建）
    component.py            # Component / Focusable 协议
    container.py            # Container 组合容器
    components/
        __init__.py          # 组件子包入口（下节创建）
        text.py              # Text 组件 + ANSI 工具函数
```

下一课我们将实现 TUI 类本身 -- 差异化渲染引擎。
