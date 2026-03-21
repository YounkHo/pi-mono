# Lesson 02: EventStream - 异步流式传输

## 课程概述

在这节课中，我们将深入阅读 `packages/ai/src/utils/event-stream.ts`，理解 pi-mono 如何实现一个**推送式异步迭代器**（push-based async iterable）。这个 88 行的小文件是整个流式 LLM 交互的基础设施 -- 它将 SSE（Server-Sent Events）的推送流转化为可以用 `for await` 消费的异步序列。

学完本课，你将掌握：
- 推送式异步迭代的核心设计模式
- queue/waiting 双缓冲的工作原理
- Python 中 `__aiter__` / `__anext__` 协议的实现
- `asyncio.Future` 和 `asyncio.Queue` 的使用

**前置知识**：Lesson 01 的类型系统（`AssistantMessage`、`AssistantMessageEvent`）。

---

## TS 源码导读

源文件位于 `packages/ai/src/utils/event-stream.ts`，完整代码如下：

```typescript
import type { AssistantMessage, AssistantMessageEvent } from "../types.js";

// Generic event stream class for async iteration
export class EventStream<T, R = T> implements AsyncIterable<T> {
	private queue: T[] = [];
	private waiting: ((value: IteratorResult<T>) => void)[] = [];
	private done = false;
	private finalResultPromise: Promise<R>;
	private resolveFinalResult!: (result: R) => void;

	constructor(
		private isComplete: (event: T) => boolean,
		private extractResult: (event: T) => R,
	) {
		this.finalResultPromise = new Promise((resolve) => {
			this.resolveFinalResult = resolve;
		});
	}

	push(event: T): void {
		if (this.done) return;

		if (this.isComplete(event)) {
			this.done = true;
			this.resolveFinalResult(this.extractResult(event));
		}

		// Deliver to waiting consumer or queue it
		const waiter = this.waiting.shift();
		if (waiter) {
			waiter({ value: event, done: false });
		} else {
			this.queue.push(event);
		}
	}

	end(result?: R): void {
		this.done = true;
		if (result !== undefined) {
			this.resolveFinalResult(result);
		}
		// Notify all waiting consumers that we're done
		while (this.waiting.length > 0) {
			const waiter = this.waiting.shift()!;
			waiter({ value: undefined as any, done: true });
		}
	}

	async *[Symbol.asyncIterator](): AsyncIterator<T> {
		while (true) {
			if (this.queue.length > 0) {
				yield this.queue.shift()!;
			} else if (this.done) {
				return;
			} else {
				const result = await new Promise<IteratorResult<T>>((resolve) => this.waiting.push(resolve));
				if (result.done) return;
				yield result.value;
			}
		}
	}

	result(): Promise<R> {
		return this.finalResultPromise;
	}
}

export class AssistantMessageEventStream extends EventStream<AssistantMessageEvent, AssistantMessage> {
	constructor() {
		super(
			(event) => event.type === "done" || event.type === "error",
			(event) => {
				if (event.type === "done") {
					return event.message;
				} else if (event.type === "error") {
					return event.error;
				}
				throw new Error("Unexpected event type for final result");
			},
		);
	}
}
```

### 逐段分析

#### 1. 类声明和状态

```typescript
export class EventStream<T, R = T> implements AsyncIterable<T> {
	private queue: T[] = [];
	private waiting: ((value: IteratorResult<T>) => void)[] = [];
	private done = false;
	private finalResultPromise: Promise<R>;
	private resolveFinalResult!: (result: R) => void;
```

四个核心状态变量：
- **`queue`**：事件缓冲区。当事件到达时如果没有消费者在等待，事件就存在这里。
- **`waiting`**：消费者等待队列。当消费者调用 `next()` 但没有事件可读时，它的 resolve 回调存在这里。
- **`done`**：流是否已结束的标志。
- **`finalResultPromise`**：一个 Promise，在流结束时 resolve 为最终结果 `R`。

`queue` 和 `waiting` 构成了**双缓冲**机制：在任何时刻，最多只有一个是非空的。要么有事件在等待消费者（`queue` 非空），要么有消费者在等待事件（`waiting` 非空）。

泛型参数 `<T, R = T>` 表示：`T` 是事件类型，`R` 是最终结果类型。默认情况下 `R = T`（最终结果就是最后一个事件本身）。在 `AssistantMessageEventStream` 中，`T = AssistantMessageEvent`，`R = AssistantMessage`，因为我们关心的最终结果不是事件本身，而是从 `done` 事件中提取出的完整助手消息。

#### 2. 构造函数

```typescript
constructor(
	private isComplete: (event: T) => boolean,
	private extractResult: (event: T) => R,
) {
	this.finalResultPromise = new Promise((resolve) => {
		this.resolveFinalResult = resolve;
	});
}
```

构造函数接收两个回调：
- **`isComplete`**：判断一个事件是否标志着流的���束。
- **`extractResult`**：从结束事件中提取最终结果。

`finalResultPromise` 在构造时创建，其 `resolve` 函数被保存为 `resolveFinalResult`。这是一种常见的 Promise 外化模式 -- 允许外部代码在稍后的时机 resolve 这个 Promise。

#### 3. push() -- 生产者端

```typescript
push(event: T): void {
	if (this.done) return;

	if (this.isComplete(event)) {
		this.done = true;
		this.resolveFinalResult(this.extractResult(event));
	}

	const waiter = this.waiting.shift();
	if (waiter) {
		waiter({ value: event, done: false });
	} else {
		this.queue.push(event);
	}
}
```

`push` 是生产者调用的方法。核心逻辑：

1. 如果流已结束，静默丢弃事件。
2. 检查是否是结束事件。如果是，标记 `done = true` 并 resolve 最终结果。
3. **关键分发逻辑**：检查 `waiting` 队列中是否有等待的消费者。如果有，直接将事件传递给它（零延迟）；如果没有，将事件放入 `queue` 缓冲区等待消费者来取。

注意：即使是结束事件，也会被分发给消费者（不会被吞掉）。这让消费者能够观察到 `done` 事件本身。

#### 4. end() -- 强制结束

```typescript
end(result?: R): void {
	this.done = true;
	if (result !== undefined) {
		this.resolveFinalResult(result);
	}
	while (this.waiting.length > 0) {
		const waiter = this.waiting.shift()!;
		waiter({ value: undefined as any, done: true });
	}
}
```

`end` 用于外部强制结束流（例如取消请求）。它将所有等待的消费者标记为 `done: true`，让它们的 `for await` 循环退出。

#### 5. async iterator -- 消费者端

```typescript
async *[Symbol.asyncIterator](): AsyncIterator<T> {
	while (true) {
		if (this.queue.length > 0) {
			yield this.queue.shift()!;
		} else if (this.done) {
			return;
		} else {
			const result = await new Promise<IteratorResult<T>>((resolve) => this.waiting.push(resolve));
			if (result.done) return;
			yield result.value;
		}
	}
}
```

这是消费者端的核心。它是一个异步生成器，循环逻辑如下：

1. **有缓冲事件**：从 `queue` 头部取出并 yield。
2. **流已结束 + 队列为空**：return（退出迭代）。
3. **无事件、流未结束**：创建一个 Promise，将其 resolve 回调推入 `waiting` 队列，然后 await。当 `push()` 被调用时，这个 Promise 会被 resolve，循环继续。

这三个分支覆盖了所有可能的状态，保证不会死锁也不会丢事件。

#### 6. result() -- 获取最终结果

```typescript
result(): Promise<R> {
	return this.finalResultPromise;
}
```

调用者可以不遍历所有事件，直接 `await stream.result()` 获取最终结果（如完整的 `AssistantMessage`）。

#### 7. AssistantMessageEventStream 子类

```typescript
export class AssistantMessageEventStream extends EventStream<AssistantMessageEvent, AssistantMessage> {
	constructor() {
		super(
			(event) => event.type === "done" || event.type === "error",
			(event) => {
				if (event.type === "done") return event.message;
				else if (event.type === "error") return event.error;
				throw new Error("Unexpected event type for final result");
			},
		);
	}
}
```

这是一个预配置的 EventStream：流在收到 `done` 或 `error` 事件时结束，最终结果是从这些事件中提取出的 `AssistantMessage` 对象。

---

## TS -> Python 映射

| TypeScript 概念 | Python 对应 | 说明 |
|---|---|---|
| `AsyncIterable<T>` | `__aiter__` + `__anext__` | Python 的异步迭代协议 |
| `async *[Symbol.asyncIterator]()` | `async def __anext__(self)` | 或用 `async def __aiter__(self)` 返回 async generator |
| `Promise<R>` | `asyncio.Future` | 可以被外部 resolve 的异步占位符 |
| `new Promise(resolve => ...)` | `loop.create_future()` | Python 用 event loop 创建 Future |
| `resolve(value)` | `future.set_result(value)` | resolve 一个 Future |
| `waiting: ((resolve) => void)[]` | `asyncio.Queue` 或 `list[asyncio.Future]` | 等待队列的两种实现方式 |
| `queue.shift()` | `collections.deque.popleft()` | Python 中 deque 的头部弹出更高效 |
| `yield value` | `return value` in `__anext__` | 异步迭代器的值返回 |

**关键映射决策**：TypeScript 版本用了 `resolve 回调数组` 来实现等待。在 Python 中，我们有两种选择：

1. **方案 A**：用 `list[asyncio.Future]`，与 TS 原版逻辑一一对应。
2. **方案 B**：用 `asyncio.Queue`，更 Pythonic，内部已实现了 put/get 的同步。

骨架代码使用**方案 A**（Future 列表），因为它更贴近原始设计，有助于理解底层机制。

---

## 设计解析

### 为什么用推送模式？

传统的异步迭代器是**拉取式**的：消费者调用 `next()` 时才去获取数据。但 LLM 的 SSE 流是推送式的 -- 服务器主动发送数据块，我们必须立刻处理，否则数据会丢失。

`EventStream` 通过双缓冲将推送式的数据源适配为拉取式的 `async for` 接口：

```
生产者（SSE 解析器）             EventStream               消费者（UI 渲染器）
        │                            │                           │
        │ ──push(text_delta)──>      │                           │
        │                     [如果有 waiter]──> 直接交付 ──>     │
        │                     [如果没有]──> 放入 queue             │
        │                            │                           │
        │                            │      <──__anext__()──     │
        │                            │  [如果 queue 有]──> 返回   │
        │                            │  [如果 queue 空]──> 挂起   │
```

### 生产者和消费者解耦

这种设计的核心价值是**解耦**：
- 生产者（HTTP 响应解析器）不需要知道消费者是谁、有多快。
- 消费者（TUI 渲染器）不需要知道数据来自 HTTP 还是 WebSocket。
- 两者各自按自己的节奏运行，EventStream 自动协调。

---

## Python 骨架代码

将以下代码保存为 `pi_ai/event_stream.py`：

```python
"""
pi_ai/event_stream.py - 推送式异步事件流

对应 TS 源文件: packages/ai/src/utils/event-stream.ts
"""

from __future__ import annotations

import asyncio
from collections import deque
from typing import Any, Callable, Generic, Optional, TypeVar

# 泛型类型变量
T = TypeVar("T")  # 事件类型
R = TypeVar("R")  # 最终结果类型


class EventStream(Generic[T, R]):
    """
    推送式异步迭代器。

    生产者调用 push() 推入事件，消费者通过 async for 消费事件。
    内部使用 queue/waiting 双缓冲实现零延迟分发。

    用法:
        stream = EventStream(is_complete=..., extract_result=...)

        # 生产者端
        stream.push(event1)
        stream.push(event2)
        stream.push(done_event)

        # 消费者端
        async for event in stream:
            handle(event)

        # 或者直接获取最终结果
        result = await stream.result()
    """

    def __init__(
        self,
        is_complete: Callable[[T], bool],
        extract_result: Callable[[T], R],
    ) -> None:
        self._is_complete = is_complete
        self._extract_result = extract_result

        # 双缓冲
        self._queue: deque[T] = deque()
        self._waiting: deque[asyncio.Future[_IterResult[T]]] = deque()
        self._done = False

        # 最终结果 Future
        loop = asyncio.get_event_loop()
        self._final_result: asyncio.Future[R] = loop.create_future()

    def push(self, event: T) -> None:
        """推入一个事件。如果有消费者在等待，直接交付；否则放入缓冲区。"""
        # TODO: 实现 push 方法
        # 步骤:
        # 1. 如果 self._done 为 True，直接 return
        # 2. 调用 self._is_complete(event) 检查是否是结束事件
        #    如果是: 设置 self._done = True，
        #    调用 self._final_result.set_result(self._extract_result(event))
        #    (注意: 需要检查 _final_result 是否已经被 set 过)
        # 3. 检查 self._waiting 是否有等待的 Future
        #    如果有: popleft() 取出，调用 future.set_result(_IterResult(value=event, done=False))
        #    如果没有: 将 event 追加到 self._queue
        pass

    def end(self, result: Optional[R] = None) -> None:
        """强制结束流，通知所有等待的消费者。"""
        self._done = True

        if result is not None and not self._final_result.done():
            self._final_result.set_result(result)

        # TODO: 通知所有等待中的消费者流已结束
        # 提示: 遍历 self._waiting，对每个 Future 调用
        # future.set_result(_IterResult(value=None, done=True))
        pass

    def __aiter__(self) -> EventStream[T, R]:
        """返回自身作为异步迭代器。"""
        return self

    async def __anext__(self) -> T:
        """
        异步迭代器的 next 方法。

        三种情况:
        1. queue 中有事件 -> 直接返回
        2. 流已结束 + queue 空 -> raise StopAsyncIteration
        3. 无事件、流未结束 -> 创建 Future 并等待
        """
        # TODO: 实现 __anext__ 方法
        # 步骤:
        # 1. 如果 self._queue 非空: return self._queue.popleft()
        # 2. 如果 self._done: raise StopAsyncIteration
        # 3. 否则:
        #    - 获取 event loop: loop = asyncio.get_event_loop()
        #    - 创建 Future: future = loop.create_future()
        #    - 将 future 追加到 self._waiting
        #    - iter_result = await future
        #    - 如果 iter_result.done: raise StopAsyncIteration
        #    - 否则: return iter_result.value
        raise StopAsyncIteration  # 占位，实现后删除

    async def result(self) -> R:
        """等待并返回最终结果。"""
        # TODO: 实现 result 方法
        # 提示: 直接 return await self._final_result
        pass


class _IterResult(Generic[T]):
    """模拟 TS 的 IteratorResult<T>，携带 value 和 done 标志。"""

    __slots__ = ("value", "done")

    def __init__(self, value: Any, done: bool) -> None:
        self.value = value
        self.done = done


# ============================================================
# AssistantMessageEventStream
# ============================================================

# 导入类型（假设 lesson-01 的 types.py 已完成）
# from pi_ai.types import AssistantMessage, AssistantMessageEvent

class AssistantMessageEventStream(EventStream):
    """
    预配置的事件流：
    - 事件类型: AssistantMessageEvent
    - 最终结果: AssistantMessage
    - 在 done 或 error 事件时结束
    """

    def __init__(self) -> None:
        # TODO: 调用 super().__init__() 并传入两个回调
        # is_complete: 检查 event["type"] == "done" or event["type"] == "error"
        # extract_result: 从 done 事件提取 message，从 error 事件提取 error
        #
        # 注意: 如果你使用了 lesson-01 的 dataclass 事件类型，
        # 判断方式是 event.type == "done"
        # 如果使用 dict 表示事件，判断方式是 event["type"] == "done"
        super().__init__(
            is_complete=lambda event: False,  # TODO: 替换
            extract_result=lambda event: event,  # TODO: 替换
        )
```

---

## 练习题

### 练习 1: 实现 push 方法

参照 TS 源码中 `push` 的逻辑，实现 Python 版本。关键要点：
- 注意 `asyncio.Future` 只能被 `set_result` 一次，需要用 `future.done()` 检查。
- `deque.popleft()` 对应 JS 的 `Array.shift()`。

### 练习 2: 实现 `__anext__` 方法

实现三分支的异步 next 逻辑。在 Python 中，异步迭代器结束时抛出 `StopAsyncIteration`（不是 return）。

### 练习 3: 完成 end 方法和 result 方法

`end` 需要清空 `_waiting` 队列中所有的 Future。`result` 只需要 await 内部的 Future。

### 练习 4: 编写集成测试

写一个 asyncio 测试，验证以下场景：

**场景 A -- 生产者先于消费者**：先 push 3 个事件，再 async for 消费。

**场景 B -- 消费者先于生产者**：先启动一个 async for 循环（在一个 task 中），然后在另一个 task 中逐个 push 事件。

**场景 C -- result() 测试**：push 若干事件后 push 一个"完成"事件，验证 `await stream.result()` 返回正确的最终结果。

---

## 验证方法

完成所有 TODO 后，运行以下测试：

```python
"""test_event_stream.py - 验证事件流"""
import asyncio
from pi_ai.event_stream import EventStream, _IterResult


def make_stream():
    """创建一个简单的 int 事件流，以负数作为结束标志。"""
    return EventStream(
        is_complete=lambda x: x < 0,
        extract_result=lambda x: x,
    )


async def test_push_then_consume():
    """场景 A: 先推���事件，再消费。"""
    stream = make_stream()
    stream.push(1)
    stream.push(2)
    stream.push(3)
    stream.push(-1)  # 结束事件

    collected = []
    async for event in stream:
        collected.append(event)

    assert collected == [1, 2, 3, -1], f"Expected [1, 2, 3, -1], got {collected}"
    result = await stream.result()
    assert result == -1
    print("test_push_then_consume passed")


async def test_interleaved():
    """场景 B: 生产和消费交替进行。"""
    stream = make_stream()
    collected = []

    async def consumer():
        async for event in stream:
            collected.append(event)

    async def producer():
        await asyncio.sleep(0.01)
        stream.push(10)
        await asyncio.sleep(0.01)
        stream.push(20)
        await asyncio.sleep(0.01)
        stream.push(-99)  # 结束

    await asyncio.gather(consumer(), producer())

    assert collected == [10, 20, -99], f"Expected [10, 20, -99], got {collected}"
    result = await stream.result()
    assert result == -99
    print("test_interleaved passed")


async def test_end():
    """场景 C: 外部调用 end() 强制结束流。"""
    stream = make_stream()
    collected = []

    async def consumer():
        async for event in stream:
            collected.append(event)

    async def producer():
        await asyncio.sleep(0.01)
        stream.push(42)
        await asyncio.sleep(0.01)
        stream.end(result=0)  # 强制结束

    await asyncio.gather(consumer(), producer())

    assert collected == [42], f"Expected [42], got {collected}"
    result = await stream.result()
    assert result == 0
    print("test_end passed")


async def main():
    await test_push_then_consume()
    await test_interleaved()
    await test_end()
    print("\nAll EventStream tests passed!")


if __name__ == "__main__":
    asyncio.run(main())
```

运行方式：
```bash
cd pi-python
python test_event_stream.py
```

如果三个测试都通过，你的 EventStream 实现就是正确的。

---

## 产出文件

完成后你应该得到一个完整的 `pi_ai/event_stream.py`，包含：
- `_IterResult` 辅助类
- `EventStream` 泛型类，支持 `push()`、`end()`、`async for`、`result()`
- `AssistantMessageEventStream` 子类
