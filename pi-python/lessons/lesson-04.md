# Lesson 04: 供应商注册表模式

## 课程概述

到目前为止，我们有了统一类型系统（Lesson 01）、事件流（Lesson 02）、模型注册表（Lesson 03）。但关键问题还没解决：**当用户选择一个模型发起对话时，系统如何知道该调用哪个供应商的 API？**

答案是**供应商注册表（API Provider Registry）**。这是一个经典的插件架构：每个供应商注册自己的 `stream` 和 `streamSimple` 函数，调用方只需要知道模型的 `api` 字段，注册表负责分发到正确的实现。

学完本课，你将掌握：
- 注册表模式（Registry Pattern）的设计动机和实现
- `registerApiProvider` 的包装逻辑（类型安全守卫）
- `stream.ts` 的分发逻辑：从模型到供应商函数的路由
- `stream()` / `complete()` / `streamSimple()` / `completeSimple()` 四个入口函数的关系

**前置知识**：Lesson 01（`Model`、`Api`、`StreamOptions`）、Lesson 02（`AssistantMessageEventStream`）。

---

## TS 源码导读

涉及两个源文件：
- `packages/ai/src/api-registry.ts` -- 供应商注册表
- `packages/ai/src/stream.ts` -- 流式调用分发

### 1. 供应商注册表 (api-registry.ts)

#### 核心类型定义

```typescript
export interface ApiProvider<TApi extends Api = Api, TOptions extends StreamOptions = StreamOptions> {
    api: TApi;
    stream: StreamFunction<TApi, TOptions>;
    streamSimple: StreamFunction<TApi, SimpleStreamOptions>;
}

interface ApiProviderInternal {
    api: Api;
    stream: ApiStreamFunction;
    streamSimple: ApiStreamSimpleFunction;
}

type RegisteredApiProvider = {
    provider: ApiProviderInternal;
    sourceId?: string;
};
```

`ApiProvider` 是外部注册用的泛型接口，它携带了具体的 API 类型（如 `"anthropic-messages"`）和选项类型（如 `AnthropicOptions`）。`ApiProviderInternal` 是内部存储用的类型，擦除了泛型参数以便统一存储在 Map 中。

注意 `sourceId` 字段 -- 它标记供应商的来源，用于批量卸载（例如用户插件安装的供应商可以通过 `unregisterApiProviders(sourceId)` 一次性移除）。

#### 注册表存储

```typescript
const apiProviderRegistry = new Map<string, RegisteredApiProvider>();
```

与 Lesson 03 的模型注册表不同，这里用的是**单级 Map**，key 是 API 标识符（如 `"anthropic-messages"`）。为什么不用供应商名做 key？因为多个供应商可能共用同一个 API 协议。例如 Anthropic、GitHub Copilot 都使用 `"anthropic-messages"` 协议，但它们共享同一个 stream 函数实现（只是客户端配置不同）。所以注册表的粒度是 **API 协议**，不是供应商。

#### wrapStream -- 类型安全守卫

```typescript
function wrapStream<TApi extends Api, TOptions extends StreamOptions>(
    api: TApi,
    stream: StreamFunction<TApi, TOptions>,
): ApiStreamFunction {
    return (model, context, options) => {
        if (model.api !== api) {
            throw new Error(`Mismatched api: ${model.api} expected ${api}`);
        }
        return stream(model as Model<TApi>, context, options as TOptions);
    };
}
```

这个包装函数做了两件事：
1. **运行时校验**：确保传入的 model 的 api 字段与注册的 api 一致，防止误调用。
2. **类型转换**：将通用的 `Model<Api>` 强转为具体的 `Model<TApi>`，使内部实现能享受类型安全。

在 Python 中，这种"类型擦除 + 运行时校验"的模式更简单 -- 因为 Python 本身就是动态类型的，不需要 `as` 强转。但运行时校验仍然有价值，可以用 `assert` 或显式 `raise` 实现。

#### registerApiProvider -- 注册入口

```typescript
export function registerApiProvider<TApi extends Api, TOptions extends StreamOptions>(
    provider: ApiProvider<TApi, TOptions>,
    sourceId?: string,
): void {
    apiProviderRegistry.set(provider.api, {
        provider: {
            api: provider.api,
            stream: wrapStream(provider.api, provider.stream),
            streamSimple: wrapStreamSimple(provider.api, provider.streamSimple),
        },
        sourceId,
    });
}
```

注册时不是直接存储原始函数，而是通过 `wrapStream` 包了一层。这确保了任何调用都会经过类型校验。

#### 查询和管理函数

```typescript
export function getApiProvider(api: Api): ApiProviderInternal | undefined {
    return apiProviderRegistry.get(api)?.provider;
}

export function getApiProviders(): ApiProviderInternal[] {
    return Array.from(apiProviderRegistry.values(), (entry) => entry.provider);
}

export function unregisterApiProviders(sourceId: string): void {
    for (const [api, entry] of apiProviderRegistry.entries()) {
        if (entry.sourceId === sourceId) {
            apiProviderRegistry.delete(api);
        }
    }
}

export function clearApiProviders(): void {
    apiProviderRegistry.clear();
}
```

`unregisterApiProviders` 按 sourceId 批量删除，支持插件的安装/卸载生命周期。`clearApiProviders` 用于测试环境重置。

#### 内置供应商注�� (register-builtins.ts)

内置供应商在 `register-builtins.ts` 中统一注册：

```typescript
export function registerBuiltInApiProviders(): void {
    registerApiProvider({
        api: "anthropic-messages",
        stream: streamAnthropic,
        streamSimple: streamSimpleAnthropic,
    });

    registerApiProvider({
        api: "openai-completions",
        stream: streamOpenAICompletions,
        streamSimple: streamSimpleOpenAICompletions,
    });

    // ... google, mistral, bedrock 等
}

// 模块加载时自动注册
registerBuiltInApiProviders();
```

模块顶层调用 `registerBuiltInApiProviders()` 确保 import 即注册。`stream.ts` 文件的第一行 `import "./providers/register-builtins.js"` 触发了这个副作用导入。

### 2. 分发逻辑 (stream.ts)

```typescript
import "./providers/register-builtins.js";  // 副作用导入，触发注册

import { getApiProvider } from "./api-registry.js";

function resolveApiProvider(api: Api) {
    const provider = getApiProvider(api);
    if (!provider) {
        throw new Error(`No API provider registered for api: ${api}`);
    }
    return provider;
}

export function stream<TApi extends Api>(
    model: Model<TApi>,
    context: Context,
    options?: ProviderStreamOptions,
): AssistantMessageEventStream {
    const provider = resolveApiProvider(model.api);
    return provider.stream(model, context, options as StreamOptions);
}

export async function complete<TApi extends Api>(
    model: Model<TApi>,
    context: Context,
    options?: ProviderStreamOptions,
): Promise<AssistantMessage> {
    const s = stream(model, context, options);
    return s.result();
}

export function streamSimple<TApi extends Api>(
    model: Model<TApi>,
    context: Context,
    options?: SimpleStreamOptions,
): AssistantMessageEventStream {
    const provider = resolveApiProvider(model.api);
    return provider.streamSimple(model, context, options);
}

export async function completeSimple<TApi extends Api>(
    model: Model<TApi>,
    context: Context,
    options?: SimpleStreamOptions,
): Promise<AssistantMessage> {
    const s = streamSimple(model, context, options);
    return s.result();
}
```

四个函数形成一个 2x2 矩阵：

| | 流式返回 | 等待完整结果 |
|---|---|---|
| **完整选项** | `stream()` | `complete()` |
| **简化选项** | `streamSimple()` | `completeSimple()` |

`complete()` 只是 `stream()` + `.result()` 的快捷方式 -- 启动流，等待最终的 `AssistantMessage`。`streamSimple` 使用 `SimpleStreamOptions`（只需要 apiKey 和 reasoning level），适合快速调用场景。

---

## 设计解析

### 为什么用注册表而不是 if/switch？

一个简单的替代方案是在 `stream()` 中写：

```python
if model.api == "anthropic-messages":
    return stream_anthropic(model, context, options)
elif model.api == "openai-completions":
    return stream_openai_completions(model, context, options)
# ...
```

这种方案有三个问题：

1. **不可扩展**：每新增一个供应商，都要修改 `stream()` 函数。注册表模式下，新供应商只需调用 `register_api_provider()` 即可。
2. **不可插拔**：用户无法在运行时添加自定义供应商。注册表支持第三方插件注册自己的供应商实现。
3. **不可替换**：注册表允许覆盖已有供应商的实现（例如在测试中用 mock 替换真实供应商）。

注册表模式是**开放-封闭原则**的典型应用：对扩展开放（新供应商直接注册），对修改封闭（核心分发代码不变）。

### TS -> Python 映射

| TypeScript | Python |
|---|---|
| `interface ApiProvider<TApi, TOptions>` | `Protocol` 类（或 `TypedDict`） |
| `Map<string, RegisteredApiProvider>` | `dict[str, RegisteredApiProvider]` |
| `StreamFunction<TApi, TOptions>` | `Callable[[Model, Context, StreamOptions], AsyncIterator]` |
| `wrapStream` 泛型包装 | 简单的 api 字段断言 |
| 副作用导入 `import "./register-builtins.js"` | 模块级函数调用 `register_builtins()` |

---

## Python 骨架代码

### `pi_ai/api_registry.py`

```python
"""
供应商注册表 -- 可插拔的 API Provider 架构。

对应 TS 源码: packages/ai/src/api-registry.ts + packages/ai/src/stream.ts
"""

from __future__ import annotations

from dataclasses import dataclass, field
from typing import Any, AsyncIterator, Callable, Protocol, runtime_checkable

from pi_ai.types import (
    Api,
    AssistantMessage,
    AssistantMessageEvent,
    Context,
    Model,
    SimpleStreamOptions,
    StreamOptions,
)
from pi_ai.event_stream import AssistantMessageEventStream


# ---------------------------------------------------------------------------
# 类型定义
# ---------------------------------------------------------------------------

# 流式函数签名：接收 model, context, options，返回异步事件流
StreamFunction = Callable[
    [Model, Context, StreamOptions | None],
    AssistantMessageEventStream,
]

SimpleStreamFunction = Callable[
    [Model, Context, SimpleStreamOptions | None],
    AssistantMessageEventStream,
]


@runtime_checkable
class ApiProvider(Protocol):
    """供应商必须实现的协议。

    对应 TS 的 ApiProvider<TApi, TOptions> 接口。
    """
    api: Api
    stream: StreamFunction
    stream_simple: SimpleStreamFunction


@dataclass
class RegisteredApiProvider:
    """注册表中的条目，包含供应商实现和来源标识。"""
    api: Api
    stream: StreamFunction
    stream_simple: SimpleStreamFunction
    source_id: str | None = None


# ---------------------------------------------------------------------------
# 注册表（模块级单例）
# ---------------------------------------------------------------------------

_registry: dict[str, RegisteredApiProvider] = {}


# ---------------------------------------------------------------------------
# 注册 / 查询 / 管理
# ---------------------------------------------------------------------------

def register_api_provider(
    provider: ApiProvider,
    source_id: str | None = None,
) -> None:
    """注册一个 API 供应商。

    对应 TS 的 registerApiProvider()。
    将 provider 的 stream/stream_simple 包装一层运行时校验后存入注册表。

    TODO: 学生实现
    - 从 provider 中提取 api, stream, stream_simple
    - 用 _wrap_stream() 包装 stream 函数（添加 api 字段校验）
    - 用 _wrap_stream() 包装 stream_simple 函数
    - 创建 RegisteredApiProvider 实例并存入 _registry
    """
    # TODO: 实现注册逻辑
    raise NotImplementedError("请实现 register_api_provider")


def _wrap_stream(api: Api, fn: StreamFunction) -> StreamFunction:
    """包装流式函数，添加运行时 api 字段校验。

    对应 TS 的 wrapStream()。
    """
    def wrapped(model: Model, context: Context, options: StreamOptions | None = None) -> AssistantMessageEventStream:
        if model.api != api:
            raise ValueError(f"Mismatched api: {model.api}, expected {api}")
        return fn(model, context, options)
    return wrapped


def get_api_provider(api: Api) -> RegisteredApiProvider | None:
    """按 API 标识符查询已注册的供应商。"""
    return _registry.get(api)


def get_api_providers() -> list[RegisteredApiProvider]:
    """返回所有已注册供应商的列表。"""
    return list(_registry.values())


def unregister_api_providers(source_id: str) -> None:
    """按来源标识符批量卸载供应商。用于插件卸载场景。"""
    to_remove = [api for api, entry in _registry.items() if entry.source_id == source_id]
    for api in to_remove:
        del _registry[api]


def clear_api_providers() -> None:
    """清空注册表。���于测试环境重置。"""
    _registry.clear()


# ---------------------------------------------------------------------------
# 分发函数（对应 stream.ts）
# ---------------------------------------------------------------------------

def _resolve_api_provider(api: Api) -> RegisteredApiProvider:
    """解析供应商，未找到则抛异常。对应 TS 的 resolveApiProvider()。"""
    provider = get_api_provider(api)
    if provider is None:
        raise ValueError(f"No API provider registered for api: {api}")
    return provider


def stream(
    model: Model,
    context: Context,
    options: StreamOptions | None = None,
) -> AssistantMessageEventStream:
    """根据 model.api 分发到对应供应商的 stream 函数。

    这是主入口。调用方不需要知道具体供应商，只需要传入 model。

    TODO: 学生实现
    - 调用 _resolve_api_provider(model.api)
    - 调用 provider.stream(model, context, options)
    - 返回结果
    """
    # TODO: 实现分发逻辑
    raise NotImplementedError("请实现 stream")


async def complete(
    model: Model,
    context: Context,
    options: StreamOptions | None = None,
) -> AssistantMessage:
    """便捷函数：启动流并等待完整结果。

    等价于 stream(model, context, options).result()
    """
    s = stream(model, context, options)
    return await s.result()


def stream_simple(
    model: Model,
    context: Context,
    options: SimpleStreamOptions | None = None,
) -> AssistantMessageEventStream:
    """使用简化选项的流式调用。

    对应 TS 的 streamSimple()。
    """
    provider = _resolve_api_provider(model.api)
    return provider.stream_simple(model, context, options)


async def complete_simple(
    model: Model,
    context: Context,
    options: SimpleStreamOptions | None = None,
) -> AssistantMessage:
    """便捷函数：使用简化选项，启动流并等待完整结果。"""
    s = stream_simple(model, context, options)
    return await s.result()
```

---

## 练习题

### 练习 1: 实现 `register_api_provider`

补全 `register_api_provider()` 函数。要求：

1. 从 `provider` 中提取 `api`、`stream`、`stream_simple` 三个属性
2. 使用 `_wrap_stream()` 分别包装 `stream` 和 `stream_simple`
3. 构造 `RegisteredApiProvider` 实例，存入 `_registry` 字典

验证方法：

```python
from dataclasses import dataclass

@dataclass
class MockProvider:
    api: str = "mock-api"
    stream = lambda self, m, c, o=None: None  # 占位
    stream_simple = lambda self, m, c, o=None: None

register_api_provider(MockProvider())
assert get_api_provider("mock-api") is not None
assert get_api_provider("nonexistent") is None
```

### 练习 2: 实现 `stream` 分发函数

补全 `stream()` 函数。逻辑非常简单，但它是整个系统的核心枢纽。

验证方法：

```python
from unittest.mock import MagicMock

# 创建 mock 事件流
mock_stream = MagicMock()
mock_provider = MagicMock()
mock_provider.api = "test-api"
mock_provider.stream = MagicMock(return_value=mock_stream)
mock_provider.stream_simple = MagicMock()

register_api_provider(mock_provider)

model = Model(api="test-api", id="test-model", provider="test")
context = Context(messages=[], system_prompt=None)

result = stream(model, context)
assert result == mock_stream
mock_provider.stream.assert_called_once()
```

### 练习 3: 写一个 mock provider 并注册测试

编写一个完整的 mock provider，模拟以下行为：
1. `stream()` 返回一个 `AssistantMessageEventStream`
2. 在异步任务中依次推送 `start` -> `text_start` -> `text_delta` -> `text_end` -> `done` 事件
3. 注册这个 mock provider，用 `stream()` 分发函数调用它
4. 异步迭代事件流，验证收到了预期的事件序列

这个练习综合了 Lesson 02 的 EventStream 知识和本课的注册表知识。

提示：

```python
import asyncio

async def test_mock_provider():
    # 1. 创建 mock provider
    # 2. 注册
    # 3. 调用 stream()
    # 4. async for event in stream: 收集事件类型
    # 5. assert event_types == ["start", "text_start", "text_delta", "text_end", "done"]
    pass

asyncio.run(test_mock_provider())
```

---

## 产出文件

完成练习后，你应该有一个可工作的 `pi_ai/api_registry.py`，它：
- 定义了 `ApiProvider` Protocol 和 `RegisteredApiProvider` 数据类
- 实现了 `register_api_provider()` 注册函数
- 实现了 `stream()` / `complete()` / `stream_simple()` / `complete_simple()` 四个分发函数
- 支持 `unregister_api_providers()` 和 `clear_api_providers()` 管理操作
