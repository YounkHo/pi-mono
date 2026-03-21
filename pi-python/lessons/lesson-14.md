# Lesson 14: TUI 类与差异化渲染

## 课程概述

上一课我们定义了组件协议和基础组件。本课我们实现 TUI 框架的核心 -- **TUI 类**，它继承自 Container，负责：

1. **差异化渲染** -- 对比新旧行输出，只重绘变化的行
2. **终端控制** -- raw mode 切换、光标移动、CSI 2026 同步输出
3. **输入分发** -- 将键盘输入转发给焦点组件
4. **渲染调度** -- 防抖的 `request_render()`，避免过多渲染

Pi 的 TUI 引擎采用三种渲染策略：首次渲染、终端尺寸变化时全量重绘、正常更新时差异化渲染。这种设计在保证正确性的同时最大化渲染性能。

你将掌握：
- 差异化渲染算法的工作原理
- CSI 2026 同步输出协议（防闪烁）
- 终端 raw mode 与 cooked mode 的区别
- Python 中的终端控制 (`sys.stdout`, `tty`, `termios`)

**前置知识**：Lesson 13 的 Component 和 Container。

---

## TS 源码导读

核心文件：`packages/tui/src/tui.ts` -- TUI 类（约 1200 行）。

### 1. TUI 类结构

```typescript
export class TUI extends Container {
    public terminal: Terminal;
    private previousLines: string[] = [];
    private previousWidth = 0;
    private previousHeight = 0;
    private focusedComponent: Component | null = null;
    private renderRequested = false;
    private cursorRow = 0;
    private hardwareCursorRow = 0;
    private maxLinesRendered = 0;
    private stopped = false;
    // ...
}
```

TUI 继承 Container，因此它自身也是一个组件。`previousLines` 存储上一次渲染的输出，用于 diff 比较。`cursorRow` 和 `hardwareCursorRow` 分别追踪逻辑光标位置和物理光标位置。

### 2. Terminal 接口

TUI 不直接操作 `process.stdin/stdout`，而是通过一个 `Terminal` 抽象接口：

```typescript
export interface Terminal {
    start(onInput: (data: string) => void, onResize: () => void): void;
    stop(): void;
    write(data: string): void;
    get columns(): number;
    get rows(): number;
    hideCursor(): void;
    showCursor(): void;
    clearScreen(): void;
    // ...
}
```

这种设计使 TUI 可以在不同终端后端上工作（ProcessTerminal 用 stdin/stdout，测试时可以用 mock）。Python 中我们会简化为直接使用 `sys.stdout`。

### 3. requestRender -- 渲染调度

```typescript
requestRender(force = false): void {
    if (force) {
        this.previousLines = [];
        this.previousWidth = -1;
        this.previousHeight = -1;
        this.cursorRow = 0;
        this.hardwareCursorRow = 0;
        this.maxLinesRendered = 0;
    }
    if (this.renderRequested) return;
    this.renderRequested = true;
    process.nextTick(() => {
        this.renderRequested = false;
        this.doRender();
    });
}
```

`requestRender` 使用 `process.nextTick` 实现防抖：多次调用 `requestRender()` 只会在当前事件循环结束后执行一次 `doRender()`。`force = true` 时清空所有状态，强制全量重绘。

Python 中没有 `nextTick`。在同步模型下，可以简化为直接调用 `do_render()`，或者使用一个 dirty flag 在事件循环中检查。

### 4. doRender -- 差异化渲染核心

这是 TUI 最核心的方法（约 200 行），使用三种渲染策略：

```typescript
private doRender(): void {
    if (this.stopped) return;
    const width = this.terminal.columns;
    const height = this.terminal.rows;

    // 1. 渲染所有组件
    let newLines = this.render(width);

    // 2. 检测变化类型
    const widthChanged = this.previousWidth !== 0 && this.previousWidth !== width;
    const heightChanged = this.previousHeight !== 0 && this.previousHeight !== height;

    // === 策略 1: 首次渲染 ===
    if (this.previousLines.length === 0 && !widthChanged && !heightChanged) {
        fullRender(false);  // 直接输出，不清屏
        return;
    }

    // === 策略 2: 终端尺寸变化 ===
    if (widthChanged || heightChanged) {
        fullRender(true);   // 清屏后全量输出
        return;
    }

    // === 策略 3: 差异化渲染 ===
    // 找到第一个和最后一个变化的行
    let firstChanged = -1;
    let lastChanged = -1;
    const maxLines = Math.max(newLines.length, this.previousLines.length);
    for (let i = 0; i < maxLines; i++) {
        const oldLine = i < this.previousLines.length ? this.previousLines[i] : "";
        const newLine = i < newLines.length ? newLines[i] : "";
        if (oldLine !== newLine) {
            if (firstChanged === -1) firstChanged = i;
            lastChanged = i;
        }
    }

    if (firstChanged === -1) {
        // 没有变化，什么都不做
        return;
    }

    // 移动光标到 firstChanged 行，逐行重绘到 lastChanged
    let buffer = "\x1b[?2026h";  // 开始同步输出
    // ... 移动光标 ...
    for (let i = firstChanged; i <= lastChanged; i++) {
        buffer += "\x1b[2K";     // 清除当前行
        buffer += newLines[i];    // 写入新内容
        if (i < lastChanged) buffer += "\r\n";
    }
    buffer += "\x1b[?2026l";     // 结束同步输出
    this.terminal.write(buffer);

    this.previousLines = newLines;
}
```

差异化渲染的关键步骤：

1. **调用 `render(width)`** 获取新的行数组
2. **逐行对比** 新旧行，找出变化范围 `[firstChanged, lastChanged]`
3. **移动光标** 到 `firstChanged` 行
4. **逐行重绘** 从 `firstChanged` 到 `lastChanged`
5. **更新 `previousLines`**

整个过程被 `\x1b[?2026h` ... `\x1b[?2026l` 包裹 -- 这是 **CSI 2026 同步输出**，告诉终端模拟器「在收到结束标记前不要刷新屏幕」，从而消除闪烁。

### 5. fullRender -- 全量渲染

```typescript
const fullRender = (clear: boolean): void => {
    let buffer = "\x1b[?2026h";             // 开始同步输出
    if (clear) buffer += "\x1b[3J\x1b[2J\x1b[H"; // 清除滚动缓冲 + 清屏 + 光标归位
    for (let i = 0; i < newLines.length; i++) {
        if (i > 0) buffer += "\r\n";
        buffer += newLines[i];
    }
    buffer += "\x1b[?2026l";                // 结束同步输出
    this.terminal.write(buffer);
};
```

全量渲染把所有行拼成一个大字符串，一次性写入终端。`clear = true` 时先清屏（用于终端尺寸变化时）。

### 6. 输入处理

```typescript
private handleInput(data: string): void {
    // 1. 通过 inputListeners 链式过滤
    if (this.inputListeners.size > 0) {
        let current = data;
        for (const listener of this.inputListeners) {
            const result = listener(current);
            if (result?.consume) return;      // 监听器消费了输入
            if (result?.data !== undefined) current = result.data;
        }
        data = current;
    }

    // 2. 转发给焦点组件
    if (this.focusedComponent?.handleInput) {
        this.focusedComponent.handleInput(data);
        this.requestRender();  // 输入后重新渲染
    }
}
```

输入处理采用责任链模式：先过 `inputListeners`（全局快捷键等），再转发给焦点组件。每次输入后触发渲染。

---

## 终端基础知识

### Raw Mode vs Cooked Mode

终端默认工作在 **cooked mode**（也叫 canonical mode）：
- 输入按行缓冲（按回车才发送）
- 支持退格键编辑
- `Ctrl+C` 发送 SIGINT

TUI 需要切换到 **raw mode**：
- 输入按字符发送（每按一个键立即可读）
- 不做行编辑
- `Ctrl+C` 作为普通数据接收（由应用处理）

TS 中通过 `process.stdin.setRawMode(true)` 切换。Python 中使用 `tty.setraw()` 或 `termios` 模块。

### ANSI 光标控制序列

TUI 的差异化渲染依赖精确的光标移动：

| 序列 | 含义 |
|---|---|
| `\033[nA` | 光标上移 n 行 |
| `\033[nB` | 光标下移 n 行 |
| `\033[nG` | 光标移动到第 n 列（1-indexed） |
| `\033[H` | 光标移到左上角 (1,1) |
| `\033[2K` | 清除当前行全部内容 |
| `\033[2J` | 清除整个屏幕 |
| `\033[3J` | 清除滚动缓冲区 |
| `\r` | 回车，光标移到行首 |
| `\r\n` | 回车换行 |

### CSI 2026 同步输出

现代终端支持同步输出协议，防止渲染过程中的闪烁：

```
\033[?2026h   -- 开始同步更新（终端暂停刷新屏幕）
... 输出内容 ...
\033[?2026l   -- 结束同步更新（终端一次性刷新）
```

这确保用户看到的永远是完整的帧，不会看到渲染过程中的中间状态。大部分现代终端模拟器（iTerm2, Alacritty, WezTerm, Kitty 等）都支持此协议。

### 终端大小检测

- **TS**: `process.stdout.columns` / `process.stdout.rows`，监听 `process.stdout.on('resize')`
- **Python**: `os.get_terminal_size()` 或 `shutil.get_terminal_size()`，监听 `signal.SIGWINCH`

---

## Python 骨架代码

### pi_tui/tui.py

```python
"""
TUI -- 基于差异化渲染的终端 UI 引擎。

核心思想：
1. 组件树的 render(width) 返回 list[str]
2. 与上次渲染结果逐行对比
3. 只重绘变化的行
4. 用 CSI 2026 同步输出防闪烁
"""

from __future__ import annotations

import os
import signal
import sys
import termios
import tty
from typing import Callable

from pi_tui.component import Component, is_focusable
from pi_tui.container import Container


class TUI(Container):
    """终端 UI 引擎，继承 Container。

    使用差异化渲染：
    - 首次渲染: 直接输出所有行
    - 终端尺寸变化: 清屏后全量重绘
    - 正常更新: 只重绘变化的行
    """

    def __init__(self) -> None:
        super().__init__()

        # 上次渲染的状态
        self._previous_lines: list[str] = []
        self._previous_width: int = 0
        self._previous_height: int = 0

        # 光标追踪
        self._cursor_row: int = 0           # 逻辑光标行（内容末尾）
        self._hardware_cursor_row: int = 0  # 物理光标行（实际终端位置）

        # 焦点管理
        self._focused_component: Component | None = None

        # 终端状态
        self._original_termios: list | None = None  # 保存原始 termios 设置
        self._stopped: bool = True
        self._max_lines_rendered: int = 0

    # ---- 终端尺寸 ----

    @property
    def terminal_width(self) -> int:
        """当前终端宽度（列数）。"""
        try:
            size = os.get_terminal_size()
            return size.columns
        except OSError:
            return 80

    @property
    def terminal_height(self) -> int:
        """当前终端高度（行数）。"""
        try:
            size = os.get_terminal_size()
            return size.lines
        except OSError:
            return 24

    # ---- 终端输出 ----

    def _write(self, data: str) -> None:
        """向终端写入数据。"""
        sys.stdout.write(data)
        sys.stdout.flush()

    def _hide_cursor(self) -> None:
        """隐藏终端光标。"""
        self._write("\033[?25l")

    def _show_cursor(self) -> None:
        """显示终端光标。"""
        self._write("\033[?25h")

    # ---- CSI 2026 同步输出 ----

    def _begin_sync(self) -> str:
        """返回开始同步输出的转义序列。"""
        # TODO: 返回 CSI 2026 同步输出开始序列
        # 提示: "\033[?2026h"
        pass

    def _end_sync(self) -> str:
        """返回结束同步输出的转义序列。"""
        # TODO: 返回 CSI 2026 同步输出结束序列
        # 提示: "\033[?2026l"
        pass

    # ---- Raw Mode ----

    def _enable_raw_mode(self) -> None:
        """启用终端 raw mode。

        保存当前 termios 设置，然后切换到 raw mode。
        """
        fd = sys.stdin.fileno()

        # TODO: 实现 raw mode 切换
        # 步骤:
        #   1. 保存当前 termios 设置: self._original_termios = termios.tcgetattr(fd)
        #   2. 切换到 raw mode: tty.setraw(fd)
        #   3. 可选: 设置 VMIN=1, VTIME=0（每次读 1 字节，不超时）
        pass

    def _disable_raw_mode(self) -> None:
        """恢复终端原始模式。"""
        if self._original_termios is not None:
            fd = sys.stdin.fileno()
            # TODO: 恢复 termios 设置
            # 提示: termios.tcsetattr(fd, termios.TCSADRAIN, self._original_termios)
            pass

    # ---- 焦点管理 ----

    def set_focus(self, component: Component | None) -> None:
        """设置焦点组件。

        清除旧组件的 focused 标志，设置新组件的 focused 标志。
        """
        # 清除旧焦点
        if is_focusable(self._focused_component):
            self._focused_component.focused = False  # type: ignore

        self._focused_component = component

        # 设置新焦点
        if is_focusable(component):
            component.focused = True  # type: ignore

    # ---- 生命周期 ----

    def start(self) -> None:
        """启动 TUI。

        启用 raw mode，隐藏光标，注册 SIGWINCH 信号，
        执行首次渲染。
        """
        self._stopped = False
        self._enable_raw_mode()
        self._hide_cursor()

        # 注册终端大小变化信号
        signal.signal(signal.SIGWINCH, self._handle_resize)

        # 首次渲染
        self.do_render()

    def stop(self) -> None:
        """停止 TUI。

        移动光标到内容末尾，恢复终端状态。
        """
        self._stopped = True

        # 移动光标到内容末尾
        if self._previous_lines:
            target_row = len(self._previous_lines)
            line_diff = target_row - self._hardware_cursor_row
            if line_diff > 0:
                self._write(f"\033[{line_diff}B")
            elif line_diff < 0:
                self._write(f"\033[{-line_diff}A")
            self._write("\r\n")

        self._show_cursor()
        self._disable_raw_mode()

    def _handle_resize(self, signum: int, frame: object) -> None:
        """终端大小变化时的信号处理器。"""
        self.do_render()

    # ---- 渲染引擎 ----

    def do_render(self) -> None:
        """执行一次渲染循环。

        三种策略:
        1. 首次渲染: 直接输出所有行
        2. 尺寸变化: 清屏后全量重绘
        3. 正常更新: 只重绘变化的行（差异化渲染）
        """
        if self._stopped:
            return

        width = self.terminal_width
        height = self.terminal_height

        # 渲染组件树
        new_lines = self.render(width)

        # 检测变化类型
        width_changed = self._previous_width != 0 and self._previous_width != width
        height_changed = self._previous_height != 0 and self._previous_height != height

        # === 策略 1: 首次渲染 ===
        if not self._previous_lines and not width_changed and not height_changed:
            self._full_render(new_lines, clear=False)
            self._previous_lines = new_lines
            self._previous_width = width
            self._previous_height = height
            return

        # === 策略 2: 终端尺寸变化 ===
        if width_changed or height_changed:
            self._full_render(new_lines, clear=True)
            self._previous_lines = new_lines
            self._previous_width = width
            self._previous_height = height
            return

        # === 策略 3: 差异化渲染 ===
        self._diff_render(new_lines)
        self._previous_lines = new_lines
        self._previous_width = width
        self._previous_height = height

    def _full_render(self, lines: list[str], *, clear: bool) -> None:
        """全量渲染所有行。

        Args:
            lines: 要渲染的行列表
            clear: 是否先清屏
        """
        buffer = self._begin_sync()

        if clear:
            # 清除滚动缓冲 + 清屏 + 光标归位
            buffer += "\033[3J\033[2J\033[H"

        for i, line in enumerate(lines):
            if i > 0:
                buffer += "\r\n"
            buffer += line

        buffer += self._end_sync()
        self._write(buffer)

        self._cursor_row = max(0, len(lines) - 1)
        self._hardware_cursor_row = self._cursor_row
        if clear:
            self._max_lines_rendered = len(lines)
        else:
            self._max_lines_rendered = max(self._max_lines_rendered, len(lines))

    def _diff_render(self, new_lines: list[str]) -> None:
        """差异化渲染 -- 只重绘变化的行。

        算法:
        1. 逐行对比 new_lines 和 _previous_lines
        2. 找到第一个和最后一个变化的行
        3. 移动光标到第一个变化行
        4. 逐行重绘变化范围

        Args:
            new_lines: 新的渲染输出
        """
        # TODO: 实现差异化渲染
        #
        # 步骤 1: 找到变化范围
        first_changed = -1
        last_changed = -1
        max_lines = max(len(new_lines), len(self._previous_lines))

        for i in range(max_lines):
            old_line = self._previous_lines[i] if i < len(self._previous_lines) else ""
            new_line = new_lines[i] if i < len(new_lines) else ""

            if old_line != new_line:
                if first_changed == -1:
                    first_changed = i
                last_changed = i

        # 没有变化
        if first_changed == -1:
            return

        # 步骤 2: 构建输出缓冲区
        buffer = self._begin_sync()

        # 步骤 3: 移动光标到 first_changed 行
        # TODO: 计算从 hardware_cursor_row 到 first_changed 的行差
        # 使用 \033[nA (上移) 或 \033[nB (下移)
        line_diff = first_changed - self._hardware_cursor_row
        if line_diff > 0:
            buffer += f"\033[{line_diff}B"
        elif line_diff < 0:
            buffer += f"\033[{-line_diff}A"
        buffer += "\r"  # 移到行首

        # 步骤 4: 逐行重绘
        render_end = min(last_changed, len(new_lines) - 1)
        for i in range(first_changed, render_end + 1):
            if i > first_changed:
                buffer += "\r\n"
            buffer += "\033[2K"  # 清除当前行
            buffer += new_lines[i]

        buffer += self._end_sync()
        self._write(buffer)

        # 步骤 5: 更新光标位置
        self._cursor_row = max(0, len(new_lines) - 1)
        self._hardware_cursor_row = render_end
        self._max_lines_rendered = max(self._max_lines_rendered, len(new_lines))

    # ---- 输入处理 ----

    def handle_input(self, data: str) -> None:
        """处理键盘输入，转发给焦点组件。

        Args:
            data: 从终端读取的原始输入数据
        """
        # TODO: 实现输入转发
        # 1. 如果有焦点组件且它有 handle_input 方法，调用它
        # 2. 调用 do_render() 重新渲染
        if self._focused_component is not None:
            handle = getattr(self._focused_component, "handle_input", None)
            if callable(handle):
                handle(data)
                self.do_render()

    def read_input(self) -> str:
        """从终端读取一个按键输入。

        在 raw mode 下，每次按键会立即返回。
        对于多字节序列（如方向键 \\033[A），需要读取完整序列。

        Returns:
            按键数据（可能是单字符或转义序列）
        """
        # TODO: 实现输入读取
        # 提示:
        #   1. 用 sys.stdin.read(1) 读取第一个字符
        #   2. 如果是 \033 (ESC)，继续读取后续字节组成完整转义序列
        #   3. 设置 stdin 为非阻塞模式读取后续字节
        #
        # 简化版: 直接 sys.stdin.read(1)
        return sys.stdin.read(1)

    # ---- 主循环 ----

    def run(self) -> None:
        """运行 TUI 主循环。

        启动后不断读取输入并处理，直到 stop() 被调用。
        """
        self.start()
        try:
            while not self._stopped:
                data = self.read_input()
                if data:
                    self.handle_input(data)
        except KeyboardInterrupt:
            pass
        finally:
            self.stop()
```

---

## 练习题

### 练习 1: 实现 diff 渲染逻辑

补全 `_diff_render()` 方法中的 TODO 部分。要求：

1. 正确找到变化范围 `[first_changed, last_changed]`
2. 用 ANSI 光标控制序列移动到 `first_changed` 行
3. 逐行清除并重写变化的行
4. 处理行数增加和减少的情况

验证方法：

```python
def test_diff_render():
    tui = TUI()
    t = Text("Hello", padding_x=0, padding_y=0)
    tui.add_child(t)

    # 首次渲染
    tui.do_render()
    assert len(tui._previous_lines) > 0

    # 修改文本
    t.set_text("World")
    tui.do_render()
    # 检查 _previous_lines 已更新
```

### 练习 2: 实现 CSI 2026 同步输出

补全 `_begin_sync()` 和 `_end_sync()` 方法。

同步输出的意义：在差异化渲染时，TUI 可能需要多次移动光标和写入数据。没有同步输出，终端会在每次写入后刷新屏幕，导致用户看到闪烁的中间状态。同步输出告诉终端「等我写完再刷新」。

验证：在一个支持 CSI 2026 的终端中运行 TUI，观察渲染过程是否有闪烁。

### 练习 3: 实现终端大小变化检测

补全 `_handle_resize()` 和 raw mode 相关方法。要求：

1. 在 `start()` 中注册 `SIGWINCH` 信号处理
2. 信号触发时调用 `do_render()` 重新渲染
3. 正确保存和恢复 termios 设置

验证方法：

```python
# 手动测试：运行 TUI 后调整终端窗口大小
tui = TUI()
t = Text("Resize the terminal to test!", padding_x=0, padding_y=0)
tui.add_child(t)
tui.run()
```

---

## 产出文件

完成本课后，你应该拥有以下新文件：

```
pi_tui/
    tui.py                  # TUI 引擎（差异化渲染）
    component.py            # Component / Focusable 协议 (Lesson 13)
    container.py            # Container 组合容器 (Lesson 13)
    components/
        text.py              # Text 组件 (Lesson 13)
```

下一课我们将实现两个高级组件 -- Markdown 渲染和 Input 输入框。
