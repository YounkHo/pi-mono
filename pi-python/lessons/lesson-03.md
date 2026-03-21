# Lesson 03: 模型注册表与费用计算

## 课程概述

模型（Model）是 AI 层的核心概念。每个模型关联一个 API 通信协议（如 `anthropic-messages`、`openai-completions`）和一个供应商（如 `anthropic`、`openai`）。本课将学习 pi-mono 如何管理模型注册表、计算费用、以及从环境变量中发现 API 密钥。

学完本课，你将掌握：
- 二级 Map 模型注册表的设计：`provider -> modelId -> Model`
- 为什么多个供应商可以共享同一个 API 协议
- 费用计算的公式和实现
- 环境变量到供应商的映射模式

**前置知识**：Lesson 01 的类型系统（`Model`、`Usage`、`ModelCost`）。

---

## TS 源码导读

涉及两个源文件：
- `packages/ai/src/models.ts` -- 模型注册表和费用计算
- `packages/ai/src/env-api-keys.ts` -- API 密钥环境变量映射

### 1. 模型注册表 (models.ts)

```typescript
import { MODELS } from "./models.generated.js";
import type { Api, KnownProvider, Model, Usage } from "./types.js";

const modelRegistry: Map<string, Map<string, Model<Api>>> = new Map();

// Initialize registry from MODELS on module load
for (const [provider, models] of Object.entries(MODELS)) {
	const providerModels = new Map<string, Model<Api>>();
	for (const [id, model] of Object.entries(models)) {
		providerModels.set(id, model as Model<Api>);
	}
	modelRegistry.set(provider, providerModels);
}
```

**设计解析**：注册表是一个**二级 Map** 结构。第一级是供应商名称（如 `"anthropic"`），第二级是模型 ID（如 `"claude-sonnet-4-20250514"`）。为什么不用单一的 Map（直接用模型 ID 做 key）？因为不同供应商可能使用相同的模型 ID（比如 OpenRouter 和原始供应商可能都有 `claude-sonnet-4-20250514`），二级结构避免了命名冲突。

`MODELS` 是从 `models.generated.ts` 导入的常量，由脚本自动生成。模块加载时遍历它来填充注册表。

#### getModel -- 查询模型

```typescript
export function getModel<TProvider extends ModelProvider, TModelId extends keyof (typeof MODELS)[TProvider]>(
	provider: TProvider,
	modelId: TModelId,
): Model<ModelApi<TProvider, TModelId>> {
	const providerModels = modelRegistry.get(provider);
	return providerModels?.get(modelId as string) as Model<ModelApi<TProvider, TModelId>>;
}
```

TypeScript 的泛型在这里做了复杂的类型推导，但运行时逻辑非常简单：先查供应商的子 Map，再查模型 ID。Python 中不需要泛型，直接 `dict[str, dict[str, Model]]` 即可。

#### getProviders 和 getModels

```typescript
export function getProviders(): KnownProvider[] {
	return Array.from(modelRegistry.keys()) as KnownProvider[];
}

export function getModels<TProvider extends ModelProvider>(
	provider: TProvider,
): Model<...>[] {
	const models = modelRegistry.get(provider);
	return models ? Array.from(models.values()) : [];
}
```

这两个函数提供了遍历能力：列出所有供应商、列出某个供应商的所有模型。

#### calculateCost -- 费用计算

```typescript
export function calculateCost<TApi extends Api>(model: Model<TApi>, usage: Usage): Usage["cost"] {
	usage.cost.input = (model.cost.input / 1000000) * usage.input;
	usage.cost.output = (model.cost.output / 1000000) * usage.output;
	usage.cost.cacheRead = (model.cost.cacheRead / 1000000) * usage.cacheRead;
	usage.cost.cacheWrite = (model.cost.cacheWrite / 1000000) * usage.cacheWrite;
	usage.cost.total = usage.cost.input + usage.cost.output + usage.cost.cacheRead + usage.cost.cacheWrite;
	return usage.cost;
}
```

**公式解析**：模型的 `cost` 字段单位是"每百万 token 的美元数"。例如 `model.cost.input = 3.0` 表示每百万输入 token 收费 3 美元。计算某次调用的费用就是：

```
实际费用 = (每百万token价格 / 1,000,000) * token数量
```

等价于 `单价 * token数 / 1,000,000`。这个函数直接修改并返回 `usage.cost`（原地修改而非创建新对象）。

注意这个函数对 `usage` 对象是**原地修改**的 -- 它直接写入 `usage.cost` 的各个字段。这在 Python 中同样适用于 dataclass（因为它们默认是可变的）。

### 2. 环境变量密钥映射 (env-api-keys.ts)

```typescript
export function getEnvApiKey(provider: any): string | undefined {
	// 特殊处理: GitHub Copilot
	if (provider === "github-copilot") {
		return process.env.COPILOT_GITHUB_TOKEN || process.env.GH_TOKEN || process.env.GITHUB_TOKEN;
	}

	// 特殊处理: Anthropic (OAuth token 优先)
	if (provider === "anthropic") {
		return process.env.ANTHROPIC_OAUTH_TOKEN || process.env.ANTHROPIC_API_KEY;
	}

	// 特殊处理: Google Vertex AI (支持 ADC 认证)
	if (provider === "google-vertex") { ... }

	// 特殊处理: Amazon Bedrock (支持多种 AWS 凭证)
	if (provider === "amazon-bedrock") { ... }

	// 通用映射表
	const envMap: Record<string, string> = {
		openai: "OPENAI_API_KEY",
		"azure-openai-responses": "AZURE_OPENAI_API_KEY",
		google: "GEMINI_API_KEY",
		groq: "GROQ_API_KEY",
		cerebras: "CEREBRAS_API_KEY",
		xai: "XAI_API_KEY",
		openrouter: "OPENROUTER_API_KEY",
		"vercel-ai-gateway": "AI_GATEWAY_API_KEY",
		zai: "ZAI_API_KEY",
		mistral: "MISTRAL_API_KEY",
		minimax: "MINIMAX_API_KEY",
		"minimax-cn": "MINIMAX_CN_API_KEY",
		huggingface: "HF_TOKEN",
		opencode: "OPENCODE_API_KEY",
		"opencode-go": "OPENCODE_API_KEY",
		"kimi-coding": "KIMI_API_KEY",
	};

	const envVar = envMap[provider];
	return envVar ? process.env[envVar] : undefined;
}
```

**设计解析**：大多数供应商只需要一个环境变量，用 `envMap` 字典映射即可。但有些供应商比较特殊：
- **Anthropic** 支持 OAuth token 和 API key 两种认证方式，OAuth 优先。
- **GitHub Copilot** 有三个可能的 token 变量名。
- **Google Vertex** 和 **Amazon Bedrock** 支持云平台原生认证（ADC、IAM），不一定需要 API key。

在 Python 中，`process.env` 对应 `os.environ.get()`。

---

## 设计解析

### 为什么是"供应商 -> API"映射？

pi-mono 的一个核心设计洞察是：**很多供应商共享相同的 API 格式**。

例如：
- **xAI**、**Groq**、**Cerebras**、**OpenRouter** 都使用 OpenAI 兼容的 completions API（`openai-completions`）
- **Azure OpenAI** 使用 OpenAI 的 responses API（`openai-responses` / `azure-openai-responses`）
- 每个供应商只是 base URL 和 API key 不同，通信协议完全一样

如果每个供应商都单独实现一个 stream 函数，会有大量重复代码。通过"供应商 -> API"映射，只需要实现几个 API 协议的 stream 函数（`streamOpenAICompletions`、`streamAnthropicMessages` 等），每个供应商只需要提供自己的 base URL 和认证信息即可。

这体现在 `Model` 接口中：`api` 字段决定使用哪个流处理函数，`provider` 字段决定从哪里获取 API key，`baseUrl` 字段决定请求发往哪个服务器。

---

## Python 骨架代码

将以下代码保存为 `pi_ai/models.py`：

```python
"""
pi_ai/models.py - 模型注册表与费用计算

对应 TS 源文件:
  - packages/ai/src/models.ts
  - packages/ai/src/env-api-keys.ts
"""

from __future__ import annotations

import os
from typing import Optional

from pi_ai.types import Cost, Model, ModelCost, Usage


# ============================================================
# 模型注册表
# ============================================================

# 二级字典: provider -> model_id -> Model
_model_registry: dict[str, dict[str, Model]] = {}


def _register(model: Model) -> None:
    """将模型注册到注册表中。"""
    if model.provider not in _model_registry:
        _model_registry[model.provider] = {}
    _model_registry[model.provider][model.id] = model


# ---- Anthropic 模型 ----

_register(Model(
    id="claude-sonnet-4-20250514",
    name="Claude Sonnet 4",
    api="anthropic-messages",
    provider="anthropic",
    base_url="https://api.anthropic.com",
    reasoning=True,
    input=["text", "image"],
    cost=ModelCost(input=3.0, output=15.0, cache_read=0.3, cache_write=3.75),
    context_window=200000,
    max_tokens=16384,
))

_register(Model(
    id="claude-haiku-3.5",
    name="Claude 3.5 Haiku",
    api="anthropic-messages",
    provider="anthropic",
    base_url="https://api.anthropic.com",
    reasoning=False,
    input=["text", "image"],
    cost=ModelCost(input=0.8, output=4.0, cache_read=0.08, cache_write=1.0),
    context_window=200000,
    max_tokens=8192,
))

# ---- OpenAI 模型 ----

_register(Model(
    id="gpt-4.1",
    name="GPT-4.1",
    api="openai-responses",
    provider="openai",
    base_url="https://api.openai.com",
    reasoning=False,
    input=["text", "image"],
    cost=ModelCost(input=2.0, output=8.0, cache_read=0.5, cache_write=0.0),
    context_window=1047576,
    max_tokens=32768,
))

# TODO: 注册 gpt-4.1-mini 模型
# 提示: api="openai-responses", provider="openai"
# 价格: input=0.4, output=1.6, cache_read=0.1, cache_write=0.0
# context_window=1047576, max_tokens=32768


# ---- Google 模型 ----

# TODO: 注册 gemini-2.5-flash 模型
# 提示:
#   id="gemini-2.5-flash",
#   name="Gemini 2.5 Flash",
#   api="google-generative-ai",
#   provider="google",
#   base_url="https://generativelanguage.googleapis.com",
#   reasoning=True,
#   input=["text", "image"],
#   cost=ModelCost(input=0.15, output=0.6, cache_read=0.0375, cache_write=0.0),
#   context_window=1048576,
#   max_tokens=65536


# ============================================================
# 查询函数
# ============================================================

def get_model(provider: str, model_id: str) -> Optional[Model]:
    """根据供应商和模型 ID 查询模型。"""
    provider_models = _model_registry.get(provider)
    if provider_models is None:
        return None
    return provider_models.get(model_id)


def get_providers() -> list[str]:
    """返回所有已注册的供应商列表。"""
    return list(_model_registry.keys())


def get_models(provider: str) -> list[Model]:
    """返回指定供应商的所有模型。"""
    # TODO: 实现
    # 提示: 从 _model_registry 中获取 provider 对应的子字典，返回其 values 列表
    # 如果 provider 不存在，返回空列表
    return []


# ============================================================
# 费用计算
# ============================================================

def calculate_cost(model: Model, usage: Usage) -> Cost:
    """
    根据模型定价和 token 用量计算费用。

    公式: 实际费用 = (每百万token价格 / 1,000,000) * token数量

    直接修改并返回 usage.cost。
    """
    # TODO: 实现费用计算
    # 提示: 参照 TS 源码的公式
    # usage.cost.input = (model.cost.input / 1_000_000) * usage.input
    # usage.cost.output = ...
    # usage.cost.cache_read = ...
    # usage.cost.cache_write = ...
    # usage.cost.total = 四项之和
    return usage.cost


# ============================================================
# 环境变量 API Key 映射
# ============================================================

# 通用供应商 -> 环境变量名映射
_ENV_MAP: dict[str, str] = {
    "openai": "OPENAI_API_KEY",
    "google": "GEMINI_API_KEY",
    "groq": "GROQ_API_KEY",
    "cerebras": "CEREBRAS_API_KEY",
    "xai": "XAI_API_KEY",
    # TODO: 补充更多供应商映射
    # 提示: 参照 TS 源码中的 envMap 对象
    # openrouter, mistral, huggingface 等
}


def get_env_api_key(provider: str) -> Optional[str]:
    """
    从环境变量中获取指定供应商的 API Key。

    某些供应商有特殊的认证逻辑（如 Anthropic 支持 OAuth token 优先于 API key）。
    """
    # 特殊处理: Anthropic
    if provider == "anthropic":
        return os.environ.get("ANTHROPIC_OAUTH_TOKEN") or os.environ.get("ANTHROPIC_API_KEY")

    # TODO: 特殊处理 github-copilot
    # 提示: 依次检查 COPILOT_GITHUB_TOKEN, GH_TOKEN, GITHUB_TOKEN

    # 通用映射
    env_var = _ENV_MAP.get(provider)
    if env_var is None:
        return None
    return os.environ.get(env_var)


# ============================================================
# 辅助函数
# ============================================================

def register_custom_model(model: Model) -> None:
    """注册一个自定义模型（供扩展使用）。"""
    _register(model)
```

---

## 练习��

### 练习 1: 补全 calculate_cost

按照 TS 源码中的公式，实现 `calculate_cost` 函数。单价是"每百万 token 的美元数"，所以需要除以 1,000,000 再乘以 token 数。

验证数据：Anthropic Claude Sonnet 4 的输入单价是 $3.0/百万 token。如果输入了 1000 个 token，费用应该是 `3.0 / 1_000_000 * 1000 = 0.003` 美元。

### 练习 2: 补全 get_env_api_key 的环境变量映射

参照 TS 源码中的 `envMap`，补全 `_ENV_MAP` 字典。至少添加以下映射：
- `openrouter` -> `OPENROUTER_API_KEY`
- `mistral` -> `MISTRAL_API_KEY`
- `huggingface` -> `HF_TOKEN`

同时实现 `github-copilot` 的特殊处理分支。

### 练习 3: 添加一个自定义供应商

假设你有一个本地部署的 vLLM 服务，运行 Llama 3.3 70B 模型。使用 `register_custom_model` 注册它：
- `id`: `"llama-3.3-70b"`
- `api`: `"openai-completions"`（vLLM 兼容 OpenAI API）
- `provider`: `"local-vllm"`
- `base_url`: `"http://localhost:8000"`
- `cost`: 全部为 0（本地部署不收费）

然后验证 `get_model("local-vllm", "llama-3.3-70b")` 能正确返回。

### 练习 4: 思考题

1. 为什么 xAI、Groq、Cerebras 这些供应商可以共享 `openai-completions` API？这种设计给系统带来了什么好处？
2. `get_env_api_key` 中 Anthropic 的 OAuth token 为什么优先于 API key？在什么场景下用户会同时设置两个？
3. 如果想支持一个全新的 API 协议（比如假设的 `llama-native` 协议），除了注册模型外还需要做哪些工作？

---

## 验证方法

完成所有 TODO 后，运行以下测试：

```python
"""test_models.py - 验证模型注册表和费用计算"""
import os
from pi_ai.types import Cost, Model, ModelCost, Usage
from pi_ai.models import (
    get_model,
    get_providers,
    get_models,
    calculate_cost,
    get_env_api_key,
    register_custom_model,
)


def test_get_model():
    model = get_model("anthropic", "claude-sonnet-4-20250514")
    assert model is not None
    assert model.name == "Claude Sonnet 4"
    assert model.api == "anthropic-messages"
    assert model.provider == "anthropic"
    assert model.reasoning is True
    print("test_get_model passed")


def test_get_model_not_found():
    model = get_model("anthropic", "nonexistent-model")
    assert model is None
    model = get_model("nonexistent-provider", "anything")
    assert model is None
    print("test_get_model_not_found passed")


def test_get_providers():
    providers = get_providers()
    assert "anthropic" in providers
    assert "openai" in providers
    print("test_get_providers passed")


def test_get_models():
    models = get_models("anthropic")
    assert len(models) >= 2  # 至少有 sonnet 和 haiku
    ids = [m.id for m in models]
    assert "claude-sonnet-4-20250514" in ids
    assert "claude-haiku-3.5" in ids
    print("test_get_models passed")


def test_calculate_cost():
    model = get_model("anthropic", "claude-sonnet-4-20250514")
    assert model is not None

    usage = Usage(
        input=1000,
        output=500,
        cache_read=200,
        cache_write=100,
        total_tokens=1800,
    )
    cost = calculate_cost(model, usage)

    # input: 3.0 / 1_000_000 * 1000 = 0.003
    assert abs(cost.input - 0.003) < 1e-9, f"input cost: {cost.input}"
    # output: 15.0 / 1_000_000 * 500 = 0.0075
    assert abs(cost.output - 0.0075) < 1e-9, f"output cost: {cost.output}"
    # cache_read: 0.3 / 1_000_000 * 200 = 0.00006
    assert abs(cost.cache_read - 0.00006) < 1e-9, f"cache_read cost: {cost.cache_read}"
    # cache_write: 3.75 / 1_000_000 * 100 = 0.000375
    assert abs(cost.cache_write - 0.000375) < 1e-9, f"cache_write cost: {cost.cache_write}"
    # total: 0.003 + 0.0075 + 0.00006 + 0.000375 = 0.010935
    assert abs(cost.total - 0.010935) < 1e-9, f"total cost: {cost.total}"
    print("test_calculate_cost passed")


def test_get_env_api_key():
    # 测试通用映射
    os.environ["OPENAI_API_KEY"] = "test-openai-key"
    assert get_env_api_key("openai") == "test-openai-key"
    del os.environ["OPENAI_API_KEY"]

    # 测试 Anthropic 特殊逻辑 (OAuth 优先)
    os.environ["ANTHROPIC_API_KEY"] = "api-key"
    os.environ["ANTHROPIC_OAUTH_TOKEN"] = "oauth-token"
    assert get_env_api_key("anthropic") == "oauth-token"
    del os.environ["ANTHROPIC_API_KEY"]
    del os.environ["ANTHROPIC_OAUTH_TOKEN"]

    # 测试未知供应商
    assert get_env_api_key("unknown-provider") is None
    print("test_get_env_api_key passed")


def test_register_custom_model():
    register_custom_model(Model(
        id="llama-3.3-70b",
        name="Llama 3.3 70B",
        api="openai-completions",
        provider="local-vllm",
        base_url="http://localhost:8000",
        reasoning=False,
        input=["text"],
        cost=ModelCost(input=0.0, output=0.0, cache_read=0.0, cache_write=0.0),
        context_window=128000,
        max_tokens=4096,
    ))
    model = get_model("local-vllm", "llama-3.3-70b")
    assert model is not None
    assert model.name == "Llama 3.3 70B"
    assert model.cost.input == 0.0
    print("test_register_custom_model passed")


def test_google_model():
    """验证你注册了 Gemini 2.5 Flash（练习题中的 TODO）。"""
    model = get_model("google", "gemini-2.5-flash")
    assert model is not None, "Did you register the gemini-2.5-flash model?"
    assert model.api == "google-generative-ai"
    assert model.reasoning is True
    print("test_google_model passed")


def test_openai_mini_model():
    """验证你注册了 GPT-4.1 Mini（练习题中的 TODO）。"""
    model = get_model("openai", "gpt-4.1-mini")
    assert model is not None, "Did you register the gpt-4.1-mini model?"
    assert model.api == "openai-responses"
    print("test_openai_mini_model passed")


if __name__ == "__main__":
    test_get_model()
    test_get_model_not_found()
    test_get_providers()
    test_get_models()
    test_calculate_cost()
    test_get_env_api_key()
    test_register_custom_model()
    test_google_model()
    test_openai_mini_model()
    print("\nAll model tests passed!")
```

运行方式：
```bash
cd pi-python
python test_models.py
```

---

## 产出文件

完成后你应该得到一个完整的 `pi_ai/models.py`，包含：
- 模型注册表（`_model_registry`）和注册函数（`_register`）
- 至少 5 个预注册模型（2 个 Anthropic、2 个 OpenAI、1 个 Google）
- 查询函数：`get_model()`、`get_providers()`、`get_models()`
- 费用计算：`calculate_cost()`
- 环境变量映射：`get_env_api_key()` 和 `_ENV_MAP`
- 扩展接口：`register_custom_model()`
