---
title: "供应商选项"
slug: "docs/foundations/provider-options"
original: "https://ai-sdk.dev/docs/foundations/provider-options"
sourceHash: "0f6cc2b122eb0ca1f7fb71223e10724a621e22ba8a26c544b3d6a7aedd97a773"
---

供应商选项允许传递特定供应商专有的配置，以补充所有供应商共有的[标准设置](/zh-doc-ai-sdk/docs/ai-sdk-core/settings/)。可以通过 `generateText` 和 `streamText` 等函数的 `providerOptions` 属性设置这些选项。

```ts
const result = await generateText({
  model: openai('gpt-6-astra'),
  prompt: 'Explain quantum entanglement.',
  providerOptions: {
    openai: {
      reasoningEffort: 'low',
    },
  },
});
```

供应商选项以供应商名称（例如 `openai`、`anthropic`）作为命名空间，因此甚至可以在同一次调用中包含多个供应商的选项，只有与当前正在使用的供应商匹配的选项才会生效。有关如何在消息和消息内容部分层级应用这些选项，请参阅[提示词：供应商选项](/zh-doc-ai-sdk/docs/foundations/prompts/#provider-options)。

如果需要控制推理强度，建议优先使用顶层的 [`reasoning` 参数](/zh-doc-ai-sdk/docs/ai-sdk-core/reasoning/)，而不是供应商专属选项。它提供了一项可移植的设置，适用于所有支持推理的供应商。仅在需要精确设置 Token 预算等功能时，才使用供应商专属选项。

## 常用供应商选项 {#common-provider-options}

接下来的各节介绍最常用的供应商选项，重点关注 OpenAI 和 Anthropic 的推理与输出控制。如需完整的参考资料，请查阅对应的供应商文档：

- [OpenAI 供应商选项](https://ai-sdk.dev/providers/ai-sdk-providers/openai)
- [Anthropic 供应商选项](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic)

***

## OpenAI {#openai}

### 推理强度 {#reasoning-effort}

对于推理模型（例如 `gpt-6-astra`、`gpt-6-sol`、`gpt-6-luna`），`reasoningEffort` 控制模型在作出响应之前进行多少内部推理。取值越低，速度越快且成本越低；取值越高，生成的答案越详尽。

```ts
import {
  openai,
  type OpenAILanguageModelResponsesOptions,
} from '@ai-sdk/openai';
import { generateText } from 'ai';

const result = await generateText({
  model: openai('gpt-6-astra'),
  prompt: 'Invent a new holiday and describe its traditions.',
  providerOptions: {
    openai: {
      reasoningEffort: 'low', // 'low' | 'medium' | 'high' | 'xhigh' | 'max'
    } satisfies OpenAILanguageModelResponsesOptions,
  },
});

console.log('Text:', result.text);
console.log('Usage:', result.usage);
console.log(
  'Reasoning tokens:',
  result.finalStep.providerMetadata?.openai?.reasoningTokens,
);
```

| 取值 | 行为 |
| --- | --- |
| `'none'` | 不进行推理（仅限 GPT-5.1 模型） |
| `'minimal'` | 进行最低限度的推理 |
| `'low'` | 快速、简洁的推理 |
| `'medium'` | 均衡的推理（默认） |
| `'high'` | 充分的推理 |
| `'xhigh'` | 超高强度推理（适用于支持该选项的模型） |
| `'max'` | 最高强度推理（适用于支持该选项的模型） |

各个模型支持的推理强度不同。如果使用模型不支持的推理强度，将导致错误。

### 推理摘要 {#reasoning-summary}

使用推理模型时，你可能希望了解模型是*如何*得到答案的。`reasoningSummary` 选项可以呈现模型推理过程的摘要。

当 `reasoningEffort` 设置为非 `'none'` 的值时，OpenAI Responses 供应商默认将 `reasoningSummary` 设为 `'detailed'`。设置 `reasoningSummary: null` 可以省略推理摘要。

#### 流式调用 {#streaming}

```ts
import {
  openai,
  type OpenAILanguageModelResponsesOptions,
} from '@ai-sdk/openai';
import { streamText } from 'ai';

const result = streamText({
  model: openai('gpt-6-astra'),
  prompt: 'Tell me about the Mission burrito debate in San Francisco.',
  providerOptions: {
    openai: {
      reasoningSummary: 'detailed', // 'auto' | 'detailed'
    } satisfies OpenAILanguageModelResponsesOptions,
  },
});

for await (const part of result.stream) {
  if (part.type === 'reasoning') {
    console.log(`Reasoning: ${part.textDelta}`);
  } else if (part.type === 'text-delta') {
    process.stdout.write(part.textDelta);
  }
}
```

#### 非流式调用 {#non-streaming}

```ts
import {
  openai,
  type OpenAILanguageModelResponsesOptions,
} from '@ai-sdk/openai';
import { generateText } from 'ai';

const result = await generateText({
  model: openai('gpt-6-astra'),
  prompt: 'Tell me about the Mission burrito debate in San Francisco.',
  providerOptions: {
    openai: {
      reasoningSummary: 'auto',
    } satisfies OpenAILanguageModelResponsesOptions,
  },
});

console.log('Reasoning:', result.finalStep.reasoning);
```

| 取值 | 行为 |
| --- | --- |
| `'auto'` | 精简的推理摘要 |
| `'detailed'` | 详尽的推理输出 |

### 文本详略程度 {#text-verbosity}

可以独立于推理设置来控制模型文本响应的长度与详细程度：

```ts
import {
  openai,
  type OpenAILanguageModelResponsesOptions,
} from '@ai-sdk/openai';
import { generateText } from 'ai';

const result = await generateText({
  model: openai('gpt-6-luna'),
  prompt: 'Write a poem about a boy and his first pet dog.',
  providerOptions: {
    openai: {
      textVerbosity: 'low', // 'low' | 'medium' | 'high'
    } satisfies OpenAILanguageModelResponsesOptions,
  },
});
```

| 取值 | 行为 |
| --- | --- |
| `'low'` | 简明、精简的响应 |
| `'medium'` | 详略适中的响应（默认） |
| `'high'` | 详尽、全面的响应 |

***

## Anthropic {#anthropic}

### 思考（扩展推理） {#thinking-extended-reasoning}

Anthropic 的思考功能让 Claude 模型在作出响应之前拥有一个专门的“思考”阶段。通过提供一个带有 Token 预算的 `thinking` 对象来启用这一功能。

```ts
import { anthropic, AnthropicLanguageModelOptions } from '@ai-sdk/anthropic';
import { generateText } from 'ai';

const { text, reasoning, reasoningText } = await generateText({
  model: anthropic('claude-opus-4-20250514'),
  prompt: 'How many people will live in the world in 2040?',
  providerOptions: {
    anthropic: {
      thinking: { type: 'enabled', budgetTokens: 12000 },
    } satisfies AnthropicLanguageModelOptions,
  },
});

console.log('Reasoning:', reasoningText);
console.log('Answer:', text);
```

`budgetTokens` 设置模型内部推理可使用的 Token 数量上限。更高的预算允许模型进行更深入的推理，但也会增加延迟和成本。

`claude-opus-4-20250514`、`claude-sonnet-4-20250514` 和 `claude-sonnet-4-5-20250929` 模型支持此思考功能。

### 推理强度 {#effort}

`effort` 选项提供了一种更简单的方式来控制推理深度，无须指定 Token 预算。它会影响思考过程、文本响应和函数调用。

```ts
import { anthropic, AnthropicLanguageModelOptions } from '@ai-sdk/anthropic';
import { generateText } from 'ai';

const { text, usage } = await generateText({
  model: anthropic('claude-opus-5-5'),
  prompt: 'How many people will live in the world in 2040?',
  providerOptions: {
    anthropic: {
      effort: 'low', // 'low' | 'medium' | 'high'
    } satisfies AnthropicLanguageModelOptions,
  },
});
```

| 取值 | 行为 |
| --- | --- |
| `'low'` | 最低限度的推理，响应最快 |
| `'medium'` | 均衡的推理 |
| `'high'` | 充分的推理（默认） |

### 快速模式 {#fast-mode}

对于 `claude-opus-4-6`，`speed` 选项可以将输出 Token 的速度提升至约 2.5 倍：

```ts
import { anthropic, AnthropicLanguageModelOptions } from '@ai-sdk/anthropic';
import { generateText } from 'ai';

const { text } = await generateText({
  model: anthropic('claude-opus-4-6'),
  prompt: 'Write a short poem about the sea.',
  providerOptions: {
    anthropic: {
      speed: 'fast', // 'fast' | 'standard'
    } satisfies AnthropicLanguageModelOptions,
  },
});
```

***

## 组合使用选项 {#combining-options}

可以在一次调用中组合使用多个供应商选项。例如，同时为 OpenAI 设置推理强度和推理摘要：

```ts
import {
  openai,
  type OpenAILanguageModelResponsesOptions,
} from '@ai-sdk/openai';
import { generateText } from 'ai';

const result = await generateText({
  model: openai('gpt-6-astra'),
  prompt: 'What are the implications of quantum computing for cryptography?',
  providerOptions: {
    openai: {
      reasoningEffort: 'high',
      reasoningSummary: 'detailed',
    } satisfies OpenAILanguageModelResponsesOptions,
  },
});
```

或者为 Anthropic 启用思考功能，同时设置较低的推理强度：

```ts
import { anthropic, AnthropicLanguageModelOptions } from '@ai-sdk/anthropic';
import { generateText } from 'ai';

const result = await generateText({
  model: anthropic('claude-opus-4-20250514'),
  prompt: 'Explain the Riemann hypothesis in simple terms.',
  providerOptions: {
    anthropic: {
      thinking: { type: 'enabled', budgetTokens: 8000 },
      effort: 'medium',
    } satisfies AnthropicLanguageModelOptions,
  },
});
```

## 在 AI Gateway 中使用供应商选项 {#using-provider-options-with-the-ai-gateway}

使用 [Vercel AI Gateway](https://ai-sdk.dev/providers/ai-sdk-providers/ai-gateway) 时，供应商选项的使用方式不变。请使用底层供应商的名称（例如 `openai`、`anthropic`）作为键，而不是 `gateway`。AI Gateway 会自动将这些选项转发给目标供应商。

```ts
import type { OpenAILanguageModelResponsesOptions } from '@ai-sdk/openai';
import { generateText } from 'ai';

const result = await generateText({
  model: 'openai/gpt-6-astra', // AI Gateway model string
  prompt: 'What are the implications of quantum computing for cryptography?',
  providerOptions: {
    openai: {
      reasoningEffort: 'high',
      reasoningSummary: 'detailed',
    } satisfies OpenAILanguageModelResponsesOptions,
  },
});
```

也可以在同一次调用中，将 Gateway 专属选项（例如路由和回退策略）与供应商专属选项组合使用：

```ts
import type { AnthropicLanguageModelOptions } from '@ai-sdk/anthropic';
import type { GatewayProviderOptions } from '@ai-sdk/gateway';
import { generateText } from 'ai';

const result = await generateText({
  model: 'anthropic/claude-sonnet-4',
  prompt: 'Explain quantum computing',
  providerOptions: {
    // Gateway-specific: control routing
    gateway: {
      order: ['vertex', 'anthropic'],
    } satisfies GatewayProviderOptions,
    // Provider-specific: enable reasoning
    anthropic: {
      thinking: { type: 'enabled', budgetTokens: 12000 },
    } satisfies AnthropicLanguageModelOptions,
  },
});
```

有关 Gateway 路由、回退策略及其他专属选项的详细信息，请参阅 [AI Gateway 供应商文档](https://ai-sdk.dev/providers/ai-sdk-providers/ai-gateway#provider-options)。

## 类型安全 {#type-safety}

默认情况下，TypeScript 会根据传递给 `generateText`、`streamText` 或 `ToolLoopAgent` 的模型来推断 `providerOptions` 的类型。对于受支持的供应商，已知选项会具有自动补全和类型检查功能，无须导入单独的类型，也不需要使用 `satisfies`。

```ts
import { anthropic } from '@ai-sdk/anthropic';
import { generateText } from 'ai';

const { text } = await generateText({
  model: anthropic('claude-opus-5-5'),
  prompt: 'Why is the sky blue?',
  providerOptions: {
    anthropic: {
      speed: 'fast',
    },
  },
});
```

对于 `claude-opus-5-5`，编辑器会提示 `speed` 的取值为 `'fast'` 和 `'standard'`。TypeScript 会将 `speed: 'slow'` 标记为类型错误。如果切换到 `claude-sonnet-4-6`，因为此模型不支持 `speed`，编辑器也将不再提示该选项。

### 使用导出的选项类型 {#using-exported-option-types}

AI SDK 接受自定义选项名称，因此拼写错误的键也有可能通过类型检查。为了捕获拼写错误，或验证在模型调用外部定义的选项，可以将 `satisfies` 与供应商导出的类型结合使用。

```ts
import type { OpenAILanguageModelResponsesOptions } from '@ai-sdk/openai';
import type { AnthropicLanguageModelOptions } from '@ai-sdk/anthropic';

const openaiOptions = {
  store: false,
} satisfies OpenAILanguageModelResponsesOptions;

const anthropicOptions = {
  speed: 'fast',
} satisfies AnthropicLanguageModelOptions;
```

如需查看所有可用选项，请参阅相应供应商的文档：

- [OpenAI 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/openai)
- [Anthropic 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic)
