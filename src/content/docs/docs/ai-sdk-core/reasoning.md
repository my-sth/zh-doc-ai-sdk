---
title: "推理"
slug: "docs/ai-sdk-core/reasoning"
original: "https://ai-sdk.dev/docs/ai-sdk-core/reasoning"
sourceHash: "573ed40851fcbdeb6bb93284f5e0409cc1444fc879ac0e98ef96a6d1bc247ec5"
---

很多语言模型在产生响应前支持一个内部的“推理”（reasoning）阶段（有时也称为“思考”）。AI SDK 在 [`generateText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/) 和 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 上提供顶层 `reasoning` 参数，以单一的、可移植的设置控制不同供应商的这一行为。

## 基本用法 {#basic-usage}

```ts
import { generateText } from 'ai';

const { text, reasoning, reasoningText } = await generateText({
  model: 'anthropic/claude-sonnet-5.5',
  reasoning: 'medium',
  prompt: 'How many people will live in the world in 2040?',
});
```

`reasoning` 参数接受以下值：

| 值 | 行为 |
| --- | --- |
| `'provider-default'` | 使用供应商默认的推理行为（省略时的默认值） |
| `'none'` | 禁用推理（如果无法禁用，则使用最低推理级别） |
| `'minimal'` | 最低限度的推理 |
| `'low'` | 快速、简洁的推理 |
| `'medium'` | 均衡推理 |
| `'high'` | 深入推理 |
| `'xhigh'` | 超高强度推理 |
| `'max'` | 最大推理强度 |

## 流式处理 {#streaming}

`reasoning` 参数在 `streamText` 中的工作方式相同：

```ts
import { streamText } from 'ai';

const result = streamText({
  model: 'google/gemini-4-hydrogen',
  reasoning: 'high',
  prompt: 'Explain the Riemann hypothesis in simple terms.',
});

for await (const part of result.stream) {
  if (part.type === 'reasoning') {
    process.stdout.write(part.textDelta);
  } else if (part.type === 'text-delta') {
    process.stdout.write(part.textDelta);
  }
}
```

## 优先级规则 {#precedence-rules}

供应商特定的设置优先于由 `reasoning` 派生的相应字段。部分配置仍可使用可移植的 reasoning 来补齐缺失字段；摘要和显示设置也可与之搭配使用。

```ts
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

const { text } = await generateText({
  model: openai.responses('gpt-6-astra'),
  reasoning: 'low', // ignored because providerOptions.openai.reasoningEffort is set
  providerOptions: {
    openai: {
      reasoningEffort: 'high', // this wins
    },
  },
  prompt: 'Explain quantum entanglement.',
});
```

这一设计允许你默认使用可移植的 `reasoning` 参数，仅在需要供应商特有功能（例如精确的 Token 预算）时才退回到 `providerOptions`。

## 供应商支持 {#provider-support}

`reasoning` 参数受到包括 OpenAI、Anthropic、Google、xAI、Groq、DeepSeek、Moonshot AI、Fireworks、Amazon Bedrock、Mistral、Cohere、Alibaba、Open Responses、OpenAI Compatible 和 Perplexity 在内的供应商支持。各供应商将该值转换到自己的原生推理 API。

### 值的映射方式 {#how-values-are-mapped}

当模型不支持请求的值时，供应商会使用最接近的受支持值，向下取整。值的顺序为 `none` &lt; `minimal` &lt; `low` &lt; `medium` &lt; `high` &lt; `xhigh` &lt; `max`，因此对不具有 `xhigh` 级别的模型，`'xhigh'` 会变为 `'high'`。如果没有更低的值，则使用下一个更高的值。

取整永远不会关闭推理：其他值绝不会映射到 `'none'`，而当模型无法禁用推理时，`'none'` 映射到模型的最低级别。每当供应商发送的值与请求的值不同时，便会发出 `compatibility` 警告。在 `providerOptions` 中设置的值将原样发送（参见[优先级规则](#precedence-rules)）。

供应商只会对它们通过模型 ID 识别的模型和模型家族执行取整，因此已知家族的新版本会使用该家族的级别。未识别的模型 ID（例如微调或自定义模型），以及 OpenAI-compatible 和 Open Responses 端点直接接收该值，由 API 决定是否支持。

对于使用 Token 预算的供应商，该值映射为模型最大输出 Token 数的一个百分比（`'max'` 默认映射到 95%），且在供应商的预算限制范围内。

最大强度推理可能显著增加 Token 使用量、延迟、费用，以及触及请求或输出限制的可能性。只有当模型额外的推理深度值得这些取舍时才使用它。

不支持推理配置的供应商或模型会发出 `unsupported` 警告并忽略该参数。

## 从 `providerOptions` 迁移 {#migrating-from-provideroptions}

如果目前通过 `providerOptions` 控制推理，可以迁移到顶层 `reasoning` 参数，以获得跨供应商的可移植性。

### 迁移前（Anthropic） {#before-anthropic}

```ts
const { text } = await generateText({
  model: anthropic('claude-opus-5-5'),
  providerOptions: {
    anthropic: {
      thinking: { type: 'adaptive' },
      effort: 'high',
    },
  },
  prompt: 'How many people will live in the world in 2040?',
});
```

### 迁移后（Anthropic） {#after-anthropic}

```ts
const { text } = await generateText({
  model: anthropic('claude-opus-5-5'),
  reasoning: 'high',
  prompt: 'How many people will live in the world in 2040?',
});
```

### 迁移前（Anthropic 较旧模型） {#before-anthropic-with-older-model}

```ts
const { text } = await generateText({
  model: anthropic('claude-sonnet-4-20250514'),
  providerOptions: {
    anthropic: {
      thinking: { type: 'enabled', budgetTokens: 12000 },
    },
  },
  prompt: 'How many people will live in the world in 2040?',
});
```

### 迁移后（Anthropic 较旧模型） {#after-anthropic-with-older-model}

```ts
const { text } = await generateText({
  model: anthropic('claude-sonnet-4-20250514'),
  reasoning: 'medium',
  prompt: 'How many people will live in the world in 2040?',
});
```

如果需要强制使用精确的 Token 预算（例如恰好 12000 Token），请继续使用 `providerOptions`，而不是顶层 `reasoning` 参数。

### 迁移前（Google，带 `includeThoughts`） {#before-google-with-includethoughts}

```ts
const { text } = await generateText({
  model: google('gemini-4-hydrogen'),
  providerOptions: {
    google: {
      thinkingConfig: { thinkingLevel: 'high', includeThoughts: true },
    },
  },
  prompt: 'Explain the Riemann hypothesis in simple terms.',
});
```

### 迁移后（Google，带 `includeThoughts`） {#after-google-with-includethoughts}

```ts
const { text } = await generateText({
  model: google('gemini-4-hydrogen'),
  reasoning: 'high',
  providerOptions: {
    google: { thinkingConfig: { includeThoughts: true } },
  },
  prompt: 'Explain the Riemann hypothesis in simple terms.',
});
```

### 迁移前（OpenAI，带 `reasoningSummary`） {#before-openai-with-reasoningsummary}

```ts
const { text } = await generateText({
  model: openai.responses('gpt-6-astra'),
  providerOptions: {
    openai: { reasoningEffort: 'high', reasoningSummary: 'auto' },
  },
  prompt: 'Explain quantum entanglement.',
});
```

### 迁移后（OpenAI，带 `reasoningSummary`） {#after-openai-with-reasoningsummary}

```ts
const { text } = await generateText({
  model: openai.responses('gpt-6-astra'),
  reasoning: 'high',
  providerOptions: {
    openai: { reasoningSummary: 'auto' },
  },
  prompt: 'Explain quantum entanglement.',
});
```

你可以将 `providerOptions` 与 `reasoning` 结合，用于推理摘要或显示设置等供应商特有功能。显式的强度或预算值会覆盖映射后的相应字段；部分配置仍可使用可移植的 reasoning 来补齐缺失字段。详细信息参见[优先级规则](#precedence-rules)。

## 延伸阅读 {#ai-sdk-read-more}

- [重排序](/zh-doc-ai-sdk/docs/ai-sdk-core/reranking/)：了解如何使用 AI SDK 对文档进行重排序。
- [决策](/zh-doc-ai-sdk/docs/ai-sdk-core/decisions/)：根据共享 state 决定 Choice、Score 和 Boolean 问题的答案。
- [提取](/zh-doc-ai-sdk/docs/ai-sdk-core/extractions/)：从共享 state 提取具有类型的字段值。
- [图像生成](/zh-doc-ai-sdk/docs/ai-sdk-core/image-generation/)：了解如何使用 AI SDK 生成图像。
