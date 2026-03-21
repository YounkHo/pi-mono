# Lesson 15: Markdown 与 Input 组件

## 课程概述

本课实现两个关键组件，它们构成 Pi 交互界面的核心：

- **Markdown 组件** -- 将 LLM 输出的 Markdown 文本渲染为带 ANSI 样式的终端输出（标题、代码块、列表、表格、引用）
- **Input 组件** -- 单行文本输入框，支持水平滚动、Emacs 风格快捷键、kill ring、undo/redo

TS 版本手动实现了 Markdown AST 遍历和 Input 的所有编辑操作。Python 版本我们采用更实用的策略：用 `rich` 库处理 Markdown 渲染，用 `prompt_toolkit` 处理输入。这是 Python 生态的优势 -- 站在成熟库的肩膀上。

完成本课后，TUI 层的第三阶段告一段落，你将拥有一个可以显示 Markdown 并接收用户输入的完整终端 UI 框架。

你将掌握：
- Markdown AST 到终端 ANSI 输出的渲染流程
- 终端文本输入的核心挑战（光标管理、水平滚动、kill ring）
- `rich` 和 `prompt_toolkit` 的基本用法
- 如何将第三方库封装为自己的组件协议

**前置知识**：Lesson 13-14 的 Component 协议和 TUI 引擎。

---

## TS 源码导读

涉及两个组件文件：
- `packages/tui/src/components/markdown.ts` -- Markdown 渲染（约 800 行）
- `packages/tui/src/components/input.ts` -- 单行文本输入（约 500 行）

### 1. Markdown 组件 -- AST 渲染架构

#### 主题系统

```typescript
export interface MarkdownTheme {
    heading: (text: string) => string;
    link: (text: string) => string;
    linkUrl: (text: string) => string;
    code: (text: string) => string;
    codeBlock: (text: string) => string;
    codeBlockBorder: (text: string) => string;
    quote: (text: string) => string;
    quoteBorder: (text: string) => string;
    hr: (text: string) => string;
    listBullet: (text: string) => string;
    bold: (text: string) => string;
    italic: (text: string) => string;
    strikethrough: (text: string) => string;
    underline: (text: string) => string;
    highlightCode?: (code: string, lang?: string) => string[];
    codeBlockIndent?: string;
}
```

Markdown 的样式完全由 `MarkdownTheme` 定义。每个成员是一个 `(text: string) => string` 函数，接收纯文本，返回带 ANSI 转义码的文本。这种设计使得主题可以在不修改渲染逻辑的情况下完全替换。

#### 渲染流程

```typescript
render(width: number): string[] {
    // 1. 用 marked 解析 Markdown 为 token 数组
    const tokens = marked.lexer(normalizedText);

    // 2. 逐 token 渲染
    const renderedLines: string[] = [];
    for (let i = 0; i < tokens.length; i++) {
        const token = tokens[i];
        const tokenLines = this.renderToken(token, contentWidth, nextToken?.type);
        renderedLines.push(...tokenLines);
    }

    // 3. ANSI-aware 换行
    const wrappedLines: string[] = [];
    for (const line of renderedLines) {
        wrappedLines.push(...wrapTextWithAnsi(line, contentWidth));
    }

    // 4. 添加 padding 和背景
    // ... 与 Text 组件类似 ...
}
```

渲染分为四步：**解析 -> token 渲染 -> 换行 -> padding**。`marked.lexer()` 把 Markdown 解析成 AST token 数组，然后 `renderToken()` 根据 token 类型（heading, paragraph, code, list, table, blockquote 等）分别处理。

#### renderToken -- 分类渲染

```typescript
private renderToken(token: Token, width: number, nextTokenType?: string): string[] {
    const lines: string[] = [];

    switch (token.type) {
        case "heading": {
            const headingText = this.renderInlineTokens(token.tokens || []);
            if (headingLevel === 1) {
                styledHeading = this.theme.heading(this.theme.bold(this.theme.underline(headingText)));
            } else if (headingLevel === 2) {
                styledHeading = this.theme.heading(this.theme.bold(headingText));
            }
            lines.push(styledHeading);
            break;
        }

        case "code": {
            lines.push(this.theme.codeBlockBorder(`\`\`\`${token.lang || ""}`));
            if (this.theme.highlightCode) {
                const highlightedLines = this.theme.highlightCode(token.text, token.lang);
                for (const hlLine of highlightedLines) {
                    lines.push(`${indent}${hlLine}`);
                }
            }
            lines.push(this.theme.codeBlockBorder("```"));
            break;
        }

        case "list": {
            const listLines = this.renderList(token, 0);
            lines.push(...listLines);
            break;
        }

        case "blockquote": {
            // 递归渲染引用内的 block-level tokens
            for (const quoteToken of token.tokens) {
                renderedQuoteLines.push(
                    ...this.renderToken(quoteToken, quoteContentWidth, nextQuoteToken?.type)
                );
            }
            for (const quoteLine of renderedQuoteLines) {
                lines.push(this.theme.quoteBorder("│ ") + wrappedLine);
            }
            break;
        }

        case "table": {
            // 计算列宽、渲染边框、header、分隔线、数据行
            // 支持自动换行的单元格
            break;
        }
        // ... hr, space, html, etc.
    }
    return lines;
}
```

几个值得注意的设计：

1. **heading 分级样式** -- h1 用粗体+下划线，h2 用粗体，h3+ 带 `#` 前缀
2. **code block 支持语法高亮** -- 通过可选的 `highlightCode` 回调
3. **blockquote 递归** -- 引用块内可以嵌套任何 block 元素，用递归 `renderToken()` 处理
4. **table 自适应列宽** -- 计算每列的自然宽度和最小宽度，按比例分配可用空间

#### renderInlineTokens -- 行内格式化

```typescript
private renderInlineTokens(tokens: Token[]): string {
    let result = "";
    for (const token of tokens) {
        switch (token.type) {
            case "text":
                result += applyText(token.text);
                break;
            case "strong":
                result += this.theme.bold(content) + stylePrefix;
                break;
            case "em":
                result += this.theme.italic(content) + stylePrefix;
                break;
            case "codespan":
                result += this.theme.code(token.text) + stylePrefix;
                break;
            case "link":
                result += this.theme.link(this.theme.underline(linkText));
                if (token.text !== token.href) {
                    result += this.theme.linkUrl(` (${token.href})`);
                }
                break;
            case "del":
                result += this.theme.strikethrough(content) + stylePrefix;
                break;
        }
    }
    return result;
}
```

行内 token 渲染把粗体、斜体、代码、链接、删除线等格式化为 ANSI 样式文本。注意每个样式后面追加 `stylePrefix` -- 这是为了在嵌套样式中正确恢复外层的 ANSI 状态。

### 2. Input 组件 -- 文本编辑

#### 核心状态

```typescript
export class Input implements Component, Focusable {
    private value: string = "";
    private cursor: number = 0;       // 光标在 value 中的位置
    public onSubmit?: (value: string) => void;
    public onEscape?: () => void;
    focused: boolean = false;

    // Emacs kill ring
    private killRing = new KillRing();
    private lastAction: "kill" | "yank" | "type-word" | null = null;

    // Undo 支持
    private undoStack = new UndoStack<InputState>();
}
```

Input 的状态很简单：一个 `value` 字符串和一个 `cursor` 位置索引。复杂性在于键盘处理和水平滚动。

#### 键盘处理

```typescript
handleInput(data: string): void {
    const kb = getEditorKeybindings();

    // Escape/Cancel
    if (kb.matches(data, "selectCancel")) { this.onEscape?.(); return; }

    // Undo
    if (kb.matches(data, "undo")) { this.undo(); return; }

    // Submit (Enter)
    if (kb.matches(data, "submit") || data === "\n") { this.onSubmit?.(this.value); return; }

    // Deletion
    if (kb.matches(data, "deleteCharBackward")) { this.handleBackspace(); return; }
    if (kb.matches(data, "deleteCharForward")) { this.handleForwardDelete(); return; }
    if (kb.matches(data, "deleteWordBackward")) { this.deleteWordBackwards(); return; }
    if (kb.matches(data, "deleteToLineStart")) { this.deleteToLineStart(); return; }
    if (kb.matches(data, "deleteToLineEnd")) { this.deleteToLineEnd(); return; }

    // Kill ring
    if (kb.matches(data, "yank")) { this.yank(); return; }           // Ctrl-Y
    if (kb.matches(data, "yankPop")) { this.yankPop(); return; }     // Alt-Y

    // Cursor movement
    if (kb.matches(data, "cursorLeft")) { /* move left by grapheme */ }
    if (kb.matches(data, "cursorRight")) { /* move right by grapheme */ }
    if (kb.matches(data, "cursorLineStart")) { this.cursor = 0; }    // Ctrl-A / Home
    if (kb.matches(data, "cursorLineEnd")) { this.cursor = this.value.length; }  // Ctrl-E / End
    if (kb.matches(data, "cursorWordLeft")) { this.moveWordBackwards(); }   // Alt-B
    if (kb.matches(data, "cursorWordRight")) { this.moveWordForwards(); }   // Alt-F

    // Regular character input
    if (!hasControlChars) { this.insertCharacter(data); }
}
```

完整的 Emacs 风格快捷键：`Ctrl-A/E`（行首行尾）、`Ctrl-K`（删到行尾，存入 kill ring）、`Ctrl-Y`（yank 粘贴）、`Alt-Y`（yank-pop 循环）、`Ctrl-W`（删词）、`Ctrl-Z`（undo）。

#### Kill Ring

```typescript
private deleteToLineEnd(): void {
    const deletedText = this.value.slice(this.cursor);
    this.killRing.push(deletedText, { prepend: false, accumulate: this.lastAction === "kill" });
    this.lastAction = "kill";
    this.value = this.value.slice(0, this.cursor);
}

private yank(): void {
    const text = this.killRing.peek();
    if (!text) return;
    this.value = this.value.slice(0, this.cursor) + text + this.value.slice(this.cursor);
    this.cursor += text.length;
    this.lastAction = "yank";
}
```

Kill ring 是 Emacs 的核心概念：连续的 kill 操作（`Ctrl-K`、`Ctrl-W` 等）会把删除的文本累积到 kill ring 中。`Ctrl-Y` 粘贴最近一次 kill 的文本，`Alt-Y` 在之前的 kill 记录中循环。`accumulate: this.lastAction === "kill"` 确保连续 kill 操作合并为一个 kill ring 条目。

#### 水平滚动渲染

```typescript
render(width: number): string[] {
    const prompt = "> ";
    const availableWidth = width - prompt.length;

    if (totalWidth < availableWidth) {
        // 全部可见
        visibleText = this.value;
    } else {
        // 需要水平滚动
        const cursorCol = visibleWidth(this.value.slice(0, this.cursor));
        const halfWidth = Math.floor(scrollWidth / 2);

        if (cursorCol < halfWidth) {
            startCol = 0;                              // 光标靠近开头
        } else if (cursorCol > totalWidth - halfWidth) {
            startCol = totalWidth - scrollWidth;        // 光标靠近末尾
        } else {
            startCol = cursorCol - halfWidth;           // 光标居中
        }

        visibleText = sliceByColumn(this.value, startCol, scrollWidth, true);
    }

    // 在光标位置显示反色字符
    const cursorChar = `\x1b[7m${atCursor}\x1b[27m`;
    return [prompt + textWithCursor + padding];
}
```

水平滚动的策略是保持光标在可见区域的中间位置。当输入文本超出可用宽度时，根据光标位置计算滚动偏移 `startCol`，然后用 `sliceByColumn()` 截取可见部分。光标处的字符用反色 (inverse video) 显示。

---

## Python 策略

### Markdown: 用 `rich` 替代手写渲染

TS 版本手写了 800 行的 Markdown AST 渲染器。Python 中我们用 `rich` 库的 `Markdown` 类，它已经实现了完整的终端 Markdown 渲染，包括语法高亮、表格、引用等。

核心思路：调用 `rich` 渲染 Markdown，捕获其 ANSI 输出，拆分成行数组返回。

```python
from rich.console import Console
from rich.markdown import Markdown as RichMarkdown

console = Console(width=80, force_terminal=True)
md = RichMarkdown("# Hello\n**bold** text")
# 捕获渲染输出
with console.capture() as capture:
    console.print(md)
output = capture.get()  # 包含 ANSI 码的字符串
lines = output.split("\n")
```

### Input: 用 `prompt_toolkit` 替代手写输入

TS 版本手写了所有的键盘处理、kill ring、undo 逻辑。Python 中 `prompt_toolkit` 已经提供了完整的行编辑能力（Emacs/Vi 风格、kill ring、undo、补全等）。

但要注意：`prompt_toolkit` 是一个完整的 TUI 框架，有自己的事件循环。我们需要把它的输入处理能力嫁接到我们的 Component 协议中，这需要一些适配工作。简化方案是自己实现一个轻量版的 Input 组件，参考 TS 源码的结构。

---

## Python 骨架代码

### pi_tui/components/markdown.py

```python
"""
Markdown 组件 -- 将 Markdown 文本渲染为 ANSI 终端输出。

基于 rich 库实现，而非手写 AST 渲染。
"""

from __future__ import annotations

from typing import Callable

from pi_tui.component import Component


class MarkdownRenderer:
    """Markdown 渲染组件。

    实现 Component 协议。使用 rich 库渲染 Markdown。
    """

    def __init__(
        self,
        text: str = "",
        padding_x: int = 1,
        padding_y: int = 1,
        theme: dict[str, Callable[[str], str]] | None = None,
    ) -> None:
        self._text = text
        self._padding_x = padding_x
        self._padding_y = padding_y
        self._theme = theme or {}

        # 渲染缓存
        self._cached_text: str | None = None
        self._cached_width: int | None = None
        self._cached_lines: list[str] | None = None

    def set_text(self, text: str) -> None:
        """更新 Markdown 文本。"""
        self._text = text
        self.invalidate()

    def invalidate(self) -> None:
        """清除渲染缓存。"""
        self._cached_text = None
        self._cached_width = None
        self._cached_lines = None

    def render(self, width: int) -> list[str]:
        """将 Markdown 渲染为终端行。

        Args:
            width: 终端视口宽度

        Returns:
            带 ANSI 样式的行列表
        """
        # 检查缓存
        if (
            self._cached_lines is not None
            and self._cached_text == self._text
            and self._cached_width == width
        ):
            return self._cached_lines

        content_width = max(1, width - self._padding_x * 2)

        if not self._text or not self._text.strip():
            result: list[str] = []
            self._cached_text = self._text
            self._cached_width = width
            self._cached_lines = result
            return result

        # TODO: 使用 rich 渲染 Markdown
        # 步骤:
        #   1. 创建 Console(width=content_width, force_terminal=True, no_color=False)
        #   2. 创建 RichMarkdown(self._text, code_theme="monokai")
        #   3. 用 console.capture() 捕获输出
        #   4. 拆分为行
        #   5. 添加 padding
        #
        # 骨架代码:
        rendered_lines = self._render_with_rich(content_width)

        # 添加 padding
        from pi_tui.components.text import visible_width

        left_margin = " " * self._padding_x
        content_lines: list[str] = []

        for line in rendered_lines:
            line_with_margins = left_margin + line
            vis_len = visible_width(line_with_margins)
            padding_needed = max(0, width - vis_len)
            content_lines.append(line_with_margins + " " * padding_needed)

        empty_line = " " * width
        empty_lines = [empty_line] * self._padding_y
        result = empty_lines + content_lines + empty_lines

        # 更新缓存
        self._cached_text = self._text
        self._cached_width = width
        self._cached_lines = result

        return result if result else [""]

    def _render_with_rich(self, width: int) -> list[str]:
        """使用 rich 库渲染 Markdown。

        Args:
            width: 内容宽度

        Returns:
            渲染后的行列表（包含 ANSI 码）
        """
        # TODO: 实现 rich 渲染
        # 提示:
        #   from rich.console import Console
        #   from rich.markdown import Markdown as RichMarkdown
        #
        #   console = Console(
        #       width=width,
        #       force_terminal=True,
        #       no_color=False,
        #       highlight=True,
        #   )
        #   md = RichMarkdown(self._text, code_theme="monokai")
        #   with console.capture() as capture:
        #       console.print(md, width=width)
        #   output = capture.get()
        #   lines = output.rstrip("\n").split("\n")
        #   return lines

        # 临时 fallback: 返回纯文本行
        return self._text.split("\n")
```

### pi_tui/components/input.py

```python
"""
Input 组件 -- 单行文本输入框。

支持:
- 水平滚动（文本超出宽度时）
- Emacs 风格快捷键
- Kill ring (Ctrl-K / Ctrl-Y / Alt-Y)
- Undo (Ctrl-Z)
"""

from __future__ import annotations

from typing import Callable

from pi_tui.component import CURSOR_MARKER, Component


class Input:
    """单行文本输入组件。

    实现 Component 和 Focusable 协议。
    """

    def __init__(self) -> None:
        self._value: str = ""
        self._cursor: int = 0

        # Focusable 协议
        self.focused: bool = False

        # 回调
        self.on_submit: Callable[[str], None] | None = None
        self.on_escape: Callable[[], None] | None = None

        # Kill ring (简化版: 只保留最近一次 kill)
        self._kill_buffer: str = ""

        # Undo 栈
        self._undo_stack: list[tuple[str, int]] = []  # (value, cursor)

    @property
    def value(self) -> str:
        """当前输入值。"""
        return self._value

    def set_value(self, value: str) -> None:
        """设置输入值。"""
        self._value = value
        self._cursor = min(self._cursor, len(value))

    def invalidate(self) -> None:
        """清除缓存（Input 当前无缓存）。"""
        pass

    def _push_undo(self) -> None:
        """保存当前状态到 undo 栈。"""
        self._undo_stack.append((self._value, self._cursor))
        # 限制栈深度
        if len(self._undo_stack) > 100:
            self._undo_stack.pop(0)

    def _undo(self) -> None:
        """恢复上一个 undo 状态。"""
        if not self._undo_stack:
            return
        self._value, self._cursor = self._undo_stack.pop()

    def handle_input(self, data: str) -> None:
        """处理键盘输入。

        支持的快捷键:
        - Enter: 提交
        - Escape: 取消
        - Backspace: 删除前一字符
        - Delete / Ctrl-D: 删除后一字符
        - Ctrl-A / Home: 光标移到行首
        - Ctrl-E / End: 光标移到行尾
        - Left / Right: 光标左移/右移
        - Ctrl-K: 删除到行尾 (kill)
        - Ctrl-U: 删除到行首 (kill)
        - Ctrl-Y: Yank (粘贴 kill buffer)
        - Ctrl-Z: Undo

        Args:
            data: 原始键盘输入数据
        """
        # TODO: 实现键盘处理
        # 以下是框架代码，需要补全每个分支的具体实现

        # Enter -- 提交
        if data in ("\r", "\n"):
            if self.on_submit:
                self.on_submit(self._value)
            return

        # Escape -- 取消
        if data == "\x1b":
            if self.on_escape:
                self.on_escape()
            return

        # Ctrl-Z -- undo
        if data == "\x1a":
            self._undo()
            return

        # Backspace (0x7f) 或 Ctrl-H (0x08)
        if data in ("\x7f", "\x08"):
            # TODO: 实现退格删除
            # 1. 保存 undo 状态
            # 2. 删除光标前一个字符
            # 3. 光标左移
            if self._cursor > 0:
                self._push_undo()
                self._value = self._value[:self._cursor - 1] + self._value[self._cursor:]
                self._cursor -= 1
            return

        # Ctrl-D -- 删除光标后一个字符
        if data == "\x04":
            # TODO: 实现前向删除
            if self._cursor < len(self._value):
                self._push_undo()
                self._value = self._value[:self._cursor] + self._value[self._cursor + 1:]
            return

        # Ctrl-A -- 行首
        if data == "\x01":
            self._cursor = 0
            return

        # Ctrl-E -- 行尾
        if data == "\x05":
            self._cursor = len(self._value)
            return

        # Ctrl-K -- 删除到行尾
        if data == "\x0b":
            # TODO: 实现 kill-to-end-of-line
            # 1. 保存 undo 状态
            # 2. 将删除的文本存入 kill buffer
            # 3. 截断 value
            if self._cursor < len(self._value):
                self._push_undo()
                self._kill_buffer = self._value[self._cursor:]
                self._value = self._value[:self._cursor]
            return

        # Ctrl-U -- 删除到行首
        if data == "\x15":
            # TODO: 实现 kill-to-start-of-line
            if self._cursor > 0:
                self._push_undo()
                self._kill_buffer = self._value[:self._cursor]
                self._value = self._value[self._cursor:]
                self._cursor = 0
            return

        # Ctrl-Y -- yank
        if data == "\x19":
            # TODO: 实现 yank (粘贴 kill buffer)
            if self._kill_buffer:
                self._push_undo()
                self._value = (
                    self._value[:self._cursor]
                    + self._kill_buffer
                    + self._value[self._cursor:]
                )
                self._cursor += len(self._kill_buffer)
            return

        # 方向键 -- ESC [ A/B/C/D
        if data == "\x1b[D":  # Left
            if self._cursor > 0:
                self._cursor -= 1
            return
        if data == "\x1b[C":  # Right
            if self._cursor < len(self._value):
                self._cursor += 1
            return

        # Home / End 键
        if data == "\x1b[H":  # Home
            self._cursor = 0
            return
        if data == "\x1b[F":  # End
            self._cursor = len(self._value)
            return

        # Delete 键 -- ESC [ 3 ~
        if data == "\x1b[3~":
            if self._cursor < len(self._value):
                self._push_undo()
                self._value = self._value[:self._cursor] + self._value[self._cursor + 1:]
            return

        # 普通字符输入 -- 排除控制字符
        if len(data) > 0 and not _is_control(data):
            self._push_undo()
            self._value = self._value[:self._cursor] + data + self._value[self._cursor:]
            self._cursor += len(data)

    def render(self, width: int) -> list[str]:
        """渲染输入行。

        显示 "> " 提示符，光标处字符用反色显示。
        当文本超出可用宽度时，自动水平滚动保持光标可见。

        Args:
            width: 终端视口宽度

        Returns:
            单行列表 ["> <text_with_cursor>"]
        """
        prompt = "> "
        available_width = width - len(prompt)

        if available_width <= 0:
            return [prompt]

        from pi_tui.components.text import visible_width

        total_width = visible_width(self._value)

        if total_width < available_width:
            # 全部可见
            visible_text = self._value
            cursor_display = self._cursor
        else:
            # TODO: 实现水平滚动
            # 策略: 保持光标在可见区域中间
            #
            # 1. 计算光标的可见列位置
            # 2. 计算滚动偏移 start_col
            # 3. 截取可见部分
            #
            # 简化版: 保证光标可见
            half_width = available_width // 2
            cursor_col = len(self._value[:self._cursor])

            if cursor_col < half_width:
                start = 0
            elif cursor_col > total_width - half_width:
                start = max(0, total_width - available_width)
            else:
                start = max(0, cursor_col - half_width)

            visible_text = self._value[start:start + available_width]
            cursor_display = self._cursor - start

        # 构建带光标的显示行
        before_cursor = visible_text[:cursor_display]
        at_cursor = visible_text[cursor_display:cursor_display + 1] if cursor_display < len(visible_text) else " "
        after_cursor = visible_text[cursor_display + 1:] if cursor_display < len(visible_text) else ""

        # 光标标记（IME 定位用）
        marker = CURSOR_MARKER if self.focused else ""

        # 反色显示光标处字符
        cursor_char = f"\033[7m{at_cursor}\033[27m"
        text_with_cursor = before_cursor + marker + cursor_char + after_cursor

        # 填充到可用宽度
        visual_length = visible_width(text_with_cursor)
        padding = " " * max(0, available_width - visual_length)
        line = prompt + text_with_cursor + padding

        return [line]


def _is_control(data: str) -> bool:
    """检查数据是否包含控制字符。"""
    return any(
        (ord(ch) < 32 or ord(ch) == 0x7F or 0x80 <= ord(ch) <= 0x9F)
        for ch in data
    )
```

### pi_tui/\_\_init\_\_.py

```python
"""
pi_tui -- 终端 UI 框架。

基于差异化渲染的组件式 TUI，用于构建交互式终端应用。
"""

from pi_tui.component import CURSOR_MARKER, Component, Focusable, is_focusable
from pi_tui.container import Container
from pi_tui.tui import TUI

__all__ = [
    "Component",
    "Focusable",
    "CURSOR_MARKER",
    "is_focusable",
    "Container",
    "TUI",
]
```

### pi_tui/components/\_\_init\_\_.py

```python
"""
pi_tui.components -- TUI 组件库。
"""

from pi_tui.components.input import Input
from pi_tui.components.markdown import MarkdownRenderer
from pi_tui.components.text import Text

__all__ = [
    "Text",
    "MarkdownRenderer",
    "Input",
]
```

---

## 练习题

### 练习 1: 实现 Markdown 组件的 render 方法

补全 `MarkdownRenderer._render_with_rich()` 方法。要求：

1. 安装 `rich` 库: `pip install rich`
2. 使用 `Console(width=width, force_terminal=True)` 创建控制台
3. 使用 `console.capture()` 捕获渲染输出
4. 正确拆分为行并返回

测试用例：

```python
def test_markdown_render():
    md = MarkdownRenderer(
        text="# Hello\n\n**bold** and *italic*\n\n```python\nprint('hi')\n```",
        padding_x=0,
        padding_y=0,
    )
    lines = md.render(60)
    assert len(lines) > 0
    # 行中应包含 ANSI 转义码（颜色等）
    assert any("\033[" in line for line in lines)
```

### 练习 2: 实现 Input 组件的键盘处理

补全 `Input.handle_input()` 中剩余的 TODO。要求：

1. Ctrl-K 删除到行尾并存入 kill buffer
2. Ctrl-U 删除到行首并存入 kill buffer
3. Ctrl-Y 粘贴 kill buffer 内容
4. 所有修改操作前保存 undo 状态

测试用例：

```python
def test_input_kill_yank():
    inp = Input()
    inp.set_value("hello world")
    inp._cursor = 5  # 在 "hello" 和 " world" 之间

    # Ctrl-K 删除到行尾
    inp.handle_input("\x0b")
    assert inp.value == "hello"
    assert inp._kill_buffer == " world"

    # Ctrl-Y yank
    inp.handle_input("\x19")
    assert inp.value == "hello world"

    # Ctrl-Z undo
    inp.handle_input("\x1a")
    assert inp.value == "hello"
```

### 练习 3: 交互式测试

把所有组件组装起来，实现一个可交互的 TUI：

```python
def main():
    from pi_tui import TUI
    from pi_tui.components import Text, Input, MarkdownRenderer

    tui = TUI()

    header = Text("Pi TUI Demo", padding_x=1, padding_y=0)
    md = MarkdownRenderer(
        text="# Welcome\n\nType something below and press **Enter**.",
        padding_x=1,
        padding_y=0,
    )
    inp = Input()

    def on_submit(value: str):
        md.set_text(f"You typed: **{value}**")
        inp.set_value("")
        tui.do_render()

    inp.on_submit = on_submit

    tui.add_child(header)
    tui.add_child(md)
    tui.add_child(inp)
    tui.set_focus(inp)

    tui.run()

if __name__ == "__main__":
    main()
```

---

## 阶段验证 -- 第三阶段完成检查

完成 Lesson 13-15 后，你应该拥有一个完整的 TUI 框架：

```
pi_tui/
    __init__.py              # 包入口，导出核心类
    component.py             # Component / Focusable 协议
    container.py             # Container 组合容器
    tui.py                   # TUI 差异化渲染引擎
    components/
        __init__.py          # 组件子包入口
        text.py              # Text + ANSI 工具函数
        markdown.py          # Markdown 渲染（基于 rich）
        input.py             # 单行文本输入
```

验证清单：

- [ ] `strip_ansi()` 正确剥离所有 ANSI 转义码
- [ ] `visible_width()` 正确计算包含 ANSI 码的字符串宽度
- [ ] `wrap_text_with_ansi()` 正确处理 ANSI 码的换行
- [ ] `Container.render()` 正确拼接子组件输出
- [ ] `Text.render()` 正确应用 padding 和换行
- [ ] `TUI.do_render()` 的三种渲染策略都能工作
- [ ] `MarkdownRenderer.render()` 能渲染基本 Markdown 元素
- [ ] `Input.handle_input()` 能处理基本编辑操作
- [ ] 交互式测试能正常运行

---

## 产出文件

```
pi_tui/
    __init__.py
    component.py
    container.py
    tui.py
    components/
        __init__.py
        text.py
        markdown.py
        input.py
```

下一阶段我们将进入 Coding Agent 层，把 AI、Agent、TUI 三层组装成一个完整的编程助手。
