---
title: "参数设置"
slug: "docs/ai-sdk-core/settings"
original: "https://ai-sdk.dev/docs/ai-sdk-core/settings"
sourceHash: "73d25b462ceec5e1316923d2851a15685d77d3cb39aab2a284afaf076e334472"
---

大语言模型（LLM）通常提供一系列参数，以调节其输出效果。

除了模型、[提示词](/zh-doc-ai-sdk/docs/foundations/prompts/)以及供应商专属的附加设置，AI SDK 的所有函数均支持以下通用参数：

```ts {3-6}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  maxOutputTokens: 512,
  temperature: 0.3,
  maxRetries: 5,
  timeout: 10000,
  prompt: 'Invent a new holiday and describe its traditions.',
});
```

部分供应商可能不支持全部通用参数。使用不受某个供应商支持的参数时，SDK 会产生警告。 可以通过结果对象的 `warnings` 属性检查是否存在警告。

## 语言模型调用参数 {#language-model-call-options}

语言模型调用参数（`LanguageModelCallOptions`）会影响模型生成响应的方式，例如 token 限额、采样行为、惩罚因子、停止序列、随机种子和推理设置。这些参数将传递给底层模型。

### `maxOutputTokens` {#maxoutputtokens}

允许生成的最大 token 数。

### `temperature` {#temperature}

温度参数。

该值直接传递给供应商，其取值范围因供应商和模型而异。对于大多数供应商，`0` 表示结果近乎确定，数值越高则随机性越强。

推荐只设置 `temperature` 或 `topP` 其中之一，而不是同时设置。

:::info[版本变化]
从 AI SDK 5.0 开始，temperature 不再默认设置为 `0`。
:::

### `topP` {#topp}

核采样（Nucleus Sampling）。

该值直接传递给供应商，其取值范围因供应商和模型而异。对于大多数供应商，核采样取值在 0 到 1 之间。例如，0.1 表示只考虑累计概率质量最高的 10% 所对应的候选 token。

推荐只设置 `temperature` 或 `topP` 其中之一，而不是同时设置。

### `topK` {#topk}

在生成之后的每个 token 时，仅从概率最高的 K 个候选项中采样。

用于去除概率较低的“长尾”输出。仅推荐在进阶场景使用。通常只需要使用 `temperature`。

### `presencePenalty` {#presencepenalty}

存在惩罚（Presence Penalty）影响模型重复提示词中已有信息的可能性。

该值直接传递给供应商，其取值范围因供应商和模型而异。对于大多数供应商，`0` 表示不施加惩罚。

### `frequencyPenalty` {#frequencypenalty}

频率惩罚（Frequency Penalty）影响模型反复使用相同词语或短语的可能性。

该值直接传递给供应商，其取值范围因供应商和模型而异。对于大多数供应商，`0` 表示不施加惩罚。

### `stopSequences` {#stopsequences}

用于停止文本生成的序列。

设置该参数后，当模型生成任意一个停止序列时，就会停止生成文本。供应商可能对停止序列的数量设有限制。

### `seed` {#seed}

随机采样使用的种子（整数）。

如果设置了该参数且模型支持，调用将产生确定性的结果。

### `reasoning` {#reasoning}

控制模型在生成响应前执行多少推理。

| 值 | 行为 |
| --- | --- |
| `'provider-default'` | 使用供应商默认推理行为（省略时的默认值） |
| `'none'` | 关闭推理 |
| `'minimal'` | 最低限度的推理 |
| `'low'` | 快速、简短的推理 |
| `'medium'` | 均衡推理 |
| `'high'` | 充分推理 |
| `'xhigh'` | 超高强度推理 |
| `'max'` | 最大强度推理 |

供应商专属设置优先于由 `reasoning` 推导出的对应字段。对于部分配置，仍可利用通用推理配置补充缺失字段；摘要和展示选项也可与其配合使用。例如，Bedrock 会保留显式指定的思考预算，并根据通用推理配置推导缺失的启用类型。

有关各供应商的映射关系以及从 `providerOptions` 迁移的方法，请参阅[推理指南](/zh-doc-ai-sdk/docs/ai-sdk-core/reasoning/)。

## 请求参数 {#request-options}

请求参数（`RequestOptions`）会影响传输、重试、取消和超时，而不是模型生成行为。它们控制 SDK 如何与供应商 API 进行通信。

### `maxRetries` {#maxretries}

最大重试次数。设为 0 可禁用重试。默认值：`2`。

### `abortSignal` {#abortsignal}

一个可选的取消信号，用于取消调用。

例如，可以从用户界面传递取消信号以取消调用，也可以使用 `AbortSignal.timeout` 设置超时。

#### 示例：AbortSignal.timeout {#example-abortsignaltimeout}

```ts
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Invent a new holiday and describe its traditions.',
  abortSignal: AbortSignal.timeout(5000), // 5 seconds
});
```

### `timeout` {#timeout}

可选的超时设置，单位为毫秒。如果调用耗时超过指定时长，将被取消。

这是一个便捷参数，会在内部创建取消信号。它可以与 `abortSignal` 同时使用；如果两者都已提供，满足任意一个取消条件时，调用都会被取消。

可以使用数字（毫秒）指定超时，也可以传入包含下列属性的对象：

- `totalMs`：整次调用的总超时时间，包括所有步骤。
- `stepMs`：每个完整步骤的超时时间，包括模型生成、重试和本地工具执行。该预算在此步骤中的多次供应商请求尝试之间累计使用。
- `firstChunkMs`：等待每个步骤首次收到实际内容的超时时间（仅流式调用）。文本增量、推理增量、工具输入增量、生成的文件以及工具调用均可满足此条件。响应元数据、流开始事件、空增量、原始数据块和传输层活动不会满足此条件，也不会重置计时。
- `chunkMs`：开始输出后，相邻两次有效模型输出之间的超时时间（仅流式调用）。计时从收到第一个有效输出开始；它不限制等待第一个输出的时间。非内容数据块不会重置计时。此设置适合检测生成开始后发生的流式输出停滞。
- `toolMs`：所有工具执行的默认超时时间。如果工具执行超时，将被取消并返回 tool-error，让模型可以响应错误或重试。
- `tools`：按工具覆盖超时，使用 `{toolName}Ms` 形式的键（例如 `weatherMs`、`slowApiMs`），优先于 `toolMs`。工具名称经过类型检查，可获得自动补全。

当模型响应完成、发生错误、关闭或被取消时，`firstChunkMs` 和 `chunkMs` 计时器停止。每次供应商重试或后续模型调用都会获得新的输出超时预算。重试退避及本地工具执行不计入这两项预算。供应商执行的工具仍属于模型响应的一部分。`stepMs` 和 `totalMs` 预算则会在重试和本地工具执行期间持续计时。

#### 示例：5 秒超时（数字形式） {#example-5-second-timeout-number-format}

```ts
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Invent a new holiday and describe its traditions.',
  timeout: 5000, // 5 seconds
});
```

#### 示例：5 秒总超时（对象形式） {#example-5-second-total-timeout-object-format}

```ts
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Invent a new holiday and describe its traditions.',
  timeout: { totalMs: 5000 }, // 5 seconds
});
```

#### 示例：每个步骤 10 秒超时 {#example-10-second-step-timeout}

```ts
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Invent a new holiday and describe its traditions.',
  timeout: { stepMs: 10000 }, // 10 seconds per step
});
```

#### 示例：同时限制总时长和步骤时长 {#example-combined-total-and-step-timeout}

```ts
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Invent a new holiday and describe its traditions.',
  timeout: {
    totalMs: 60000, // 60 seconds total
    stepMs: 10000, // 10 seconds per step
  },
});
```

#### 示例：流式输出的相邻数据块超时（仅 streamText） {#example-per-chunk-timeout-for-streaming-streamtext-only}

```ts
const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Invent a new holiday and describe its traditions.',
  timeout: { chunkMs: 5000 }, // abort if content stalls for 5 seconds
});
```

#### 示例：流式输出的首次内容超时（仅 streamText） {#example-first-content-timeout-for-streaming-streamtext-only}

```ts
const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Invent a new holiday and describe its traditions.',
  timeout: {
    firstChunkMs: 10000, // 10 seconds for first content in each step
  },
});
```

#### 示例：工具执行超时 {#example-tool-execution-timeout}

```ts
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: { weather: weatherTool, slowApi: slowApiTool },
  timeout: {
    toolMs: 5000, // 5 seconds default for all tools
  },
  prompt: 'What is the weather in San Francisco?',
});
```

#### 示例：按工具覆盖超时 {#example-per-tool-timeout-overrides}

```ts
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: { weather: weatherTool, slowApi: slowApiTool },
  timeout: {
    toolMs: 5000, // default for all tools
    tools: {
      weatherMs: 3000, // 3 seconds for weather tool
      slowApiMs: 10000, // 10 seconds for slow API tool
    },
  },
  prompt: 'What is the weather in San Francisco?',
});
```

### `headers` {#headers}

请求附带的额外 HTTP 请求头，仅适用于基于 HTTP 的供应商。

根据供应商支持的能力，可以使用请求头向其传递附加信息。例如，部分可观测性服务供应商支持 `Prompt-Id` 等请求头。

```ts
import { generateText } from 'ai';

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Invent a new holiday and describe its traditions.',
  headers: {
    'Prompt-Id': 'my-prompt-id',
  },
});
```

`headers` 设置用于指定本次请求专属的请求头。也可以在供应商配置中设置 `headers`，这样由该供应商发起的所有请求都会携带这些请求头。
