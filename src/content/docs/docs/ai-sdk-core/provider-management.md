---
title: "供应商与模型管理"
slug: "docs/ai-sdk-core/provider-management"
original: "https://ai-sdk.dev/docs/ai-sdk-core/provider-management"
sourceHash: "c8da56d654078e07842ee676b6b518cba029050a1ec2e17a891dffec6eb95f2a"
---

当你需要使用多个供应商和模型时，通常希望在一个中心位置对它们进行管理，并通过简单的字符串 ID 访问模型。

为此，AI SDK 提供了[自定义供应商](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/custom-provider/)和[供应商注册表](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/provider-registry/)：

- 使用**自定义供应商**，可以预先配置模型设置、提供模型名称别名，并限制可用模型。
- **供应商注册表**允许你组合多个供应商，并通过简单的字符串 ID 访问它们。

可以在应用中灵活组合自定义供应商、供应商注册表和[中间件](/zh-doc-ai-sdk/docs/ai-sdk-core/middleware/)。

## 自定义供应商 {#custom-providers}

可以使用 `customProvider` 创建[自定义供应商](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/custom-provider/)。

### 示例：自定义模型设置 {#example-custom-model-settings}

你可能希望覆盖某个供应商的默认模型设置，或者创建具有预设配置的模型名称别名。

```ts
import {
  gateway,
  customProvider,
  defaultSettingsMiddleware,
  wrapLanguageModel,
} from 'ai';

// custom provider with different provider options:
export const openai = customProvider({
  languageModels: {
    // replacement model with custom provider options:
    'gpt-6-astra': wrapLanguageModel({
      model: gateway('openai/gpt-6-astra'),
      middleware: defaultSettingsMiddleware({
        settings: {
          providerOptions: {
            openai: {
              reasoningEffort: 'high',
            },
          },
        },
      }),
    }),
    // alias model with custom provider options:
    'gpt-6-astra-high-reasoning': wrapLanguageModel({
      model: gateway('openai/gpt-6-astra'),
      middleware: defaultSettingsMiddleware({
        settings: {
          providerOptions: {
            openai: {
              reasoningEffort: 'high',
            },
          },
        },
      }),
    }),
  },
  fallbackProvider: gateway,
});
```

### 示例：模型名称别名 {#example-model-name-alias}

你也可以为模型提供名称别名，以便将来在一个地方更新模型版本：

```ts
import { customProvider, gateway } from 'ai';

// custom provider with alias names:
export const anthropic = customProvider({
  languageModels: {
    opus: gateway('anthropic/claude-opus-5.5'),
    sonnet: gateway('anthropic/claude-sonnet-5.5'),
    haiku: gateway('anthropic/claude-haiku-5.5'),
  },
  fallbackProvider: gateway,
});
```

### 示例：限制可用模型 {#example-limit-available-models}

即使系统接入了多个供应商，也可以限制可用的模型。

```ts
import {
  customProvider,
  defaultSettingsMiddleware,
  wrapLanguageModel,
  gateway,
} from 'ai';

export const myProvider = customProvider({
  languageModels: {
    'text-medium': gateway('anthropic/claude-sonnet-5.5'),
    'text-small': gateway('openai/gpt-6-luna'),
    'reasoning-medium': wrapLanguageModel({
      model: gateway('openai/gpt-6-astra'),
      middleware: defaultSettingsMiddleware({
        settings: {
          providerOptions: {
            openai: {
              reasoningEffort: 'high',
            },
          },
        },
      }),
    }),
    'reasoning-fast': wrapLanguageModel({
      model: gateway('openai/gpt-6-astra'),
      middleware: defaultSettingsMiddleware({
        settings: {
          providerOptions: {
            openai: {
              reasoningEffort: 'low',
            },
          },
        },
      }),
    }),
  },
  embeddingModels: {
    embedding: gateway.embeddingModel('openai/text-embedding-3-small'),
  },
  // no fallback provider
});
```

### 示例：文件与技能接口 {#example-files-and-skills-interfaces}

你可以将供应商的 `files` 或 `skills` 接口附加到自定义供应商上。这样就能通过同一供应商抽象使用 `uploadFile` 和 `uploadSkill`。

```ts
import { anthropic } from '@ai-sdk/anthropic';
import { openai } from '@ai-sdk/openai';
import { customProvider, uploadFile, uploadSkill } from 'ai';

// custom provider with files interface:
const myOpenAI = customProvider({
  languageModels: {
    'gpt-6-luna': openai.responses('gpt-6-luna'),
  },
  files: openai.files(),
});

// custom provider with skills interface:
const myAnthropic = customProvider({
  languageModels: {
    sonnet: anthropic('claude-sonnet-5-5'),
  },
  skills: anthropic.skills(),
});

// usage:
await uploadFile({
  api: myOpenAI.files!(),
  data: fileData,
  filename: 'image.png',
});
await uploadSkill({
  api: myAnthropic.skills!(),
  files: skillFiles,
  displayTitle: 'My Skill',
});
```

如果未设置 `files` 或 `skills` 选项，但配置了 `fallbackProvider`，自定义供应商会继承备用供应商的这些接口。

## 供应商注册表 {#provider-registry}

可以使用 `createProviderRegistry` 创建包含多个供应商和模型的[供应商注册表](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/provider-registry/)。

### 设置 {#setup}

```ts title="registry.ts"
import { anthropic } from '@ai-sdk/anthropic';
import { openai } from '@ai-sdk/openai';
import { createProviderRegistry, gateway } from 'ai';

export const registry = createProviderRegistry({
  // register provider with prefix and default setup using gateway:
  gateway,

  // register provider with prefix and direct provider import:
  anthropic,
  openai,
});
```

### 设置自定义分隔符 {#setup-with-custom-separator}

默认情况下，注册表使用 `:` 作为供应商 ID 和模型 ID 的分隔符，你可以自定义这个分隔符：

```ts title="registry.ts"
import { anthropic } from '@ai-sdk/anthropic';
import { openai } from '@ai-sdk/openai';
import { createProviderRegistry, gateway } from 'ai';

export const customSeparatorRegistry = createProviderRegistry(
  {
    gateway,
    anthropic,
    openai,
  },
  { separator: ' > ' },
);
```

### 示例：使用语言模型 {#example-use-language-models}

使用注册表的 `languageModel` 方法即可访问语言模型。供应商 ID 会成为模型 ID 的前缀：`providerId:modelId`。

```ts {5}
import { generateText } from 'ai';
import { registry } from './registry';

const { text } = await generateText({
  model: registry.languageModel('openai:gpt-6-astra'), // default separator
  // or with custom separator:
  // model: customSeparatorRegistry.languageModel('openai > gpt-6-astra'),
  prompt: 'Invent a new holiday and describe its traditions.',
});
```

### 示例：使用文本嵌入模型 {#example-use-text-embedding-models}

使用注册表的 `.embeddingModel` 方法即可访问文本嵌入模型。供应商 ID 会成为模型 ID 的前缀：`providerId:modelId`。

```ts {5}
import { embed } from 'ai';
import { registry } from './registry';

const { embedding } = await embed({
  model: registry.embeddingModel('openai:text-embedding-3-small'),
  value: 'sunny day at the beach',
});
```

### 示例：使用图像模型 {#example-use-image-models}

使用注册表的 `imageModel` 方法即可访问图像模型。供应商 ID 会成为模型 ID 的前缀：`providerId:modelId`。

```ts {5}
import { generateImage } from 'ai';
import { registry } from './registry';

const { image } = await generateImage({
  model: registry.imageModel('openai:dall-e-3'),
  prompt: 'A beautiful sunset over a calm ocean',
});
```

### 示例：使用视频模型 {#example-use-video-models}

使用注册表的 `videoModel` 方法即可访问视频模型。供应商 ID 会成为模型 ID 的前缀：`providerId:modelId`。

```ts {8}
import { experimental_generateVideo } from 'ai';
import { fal } from '@ai-sdk/fal';
import { createProviderRegistry } from 'ai';

const registry = createProviderRegistry({ fal });

const { videos } = await experimental_generateVideo({
  model: registry.videoModel('fal:luma-dream-machine/ray-2'),
  prompt: 'A cat walking on a beach at sunset',
});
```

### 示例：使用文件接口 {#example-use-files-interface}

调用 `registry.files(providerId)` 即可访问指定供应商的文件接口。当需要先通过注册表中的供应商上传文件，再在模型请求中引用这些文件时，这很有用。

```ts {12,17}
import { openai } from '@ai-sdk/openai';
import {
  createProviderRegistry,
  customProvider,
  generateText,
  uploadFile,
} from 'ai';

const registry = createProviderRegistry({
  openai: customProvider({
    languageModels: { 'gpt-6-luna': openai.responses('gpt-6-luna') },
    files: openai.files(),
  }),
});

const { providerReference } = await uploadFile({
  api: registry.files('openai'),
  data: fileData,
  filename: 'image.png',
});

const { text } = await generateText({
  model: registry.languageModel('openai:gpt-6-luna'),
  messages: [
    {
      role: 'user',
      content: [
        { type: 'text', text: 'Describe what you see in this image.' },
        { type: 'file', mediaType: 'image', data: providerReference },
      ],
    },
  ],
});
```

### 示例：使用技能接口 {#example-use-skills-interface}

调用 `registry.skills(providerId)` 即可访问供应商的技能接口。

```ts {7,12}
import { anthropic } from '@ai-sdk/anthropic';
import { createProviderRegistry, customProvider, uploadSkill } from 'ai';

const registry = createProviderRegistry({
  anthropic: customProvider({
    languageModels: { sonnet: anthropic('claude-sonnet-5-5') },
    skills: anthropic.skills(),
  }),
});

await uploadSkill({
  api: registry.skills('anthropic'),
  files: skillFiles,
  displayTitle: 'My Skill',
});
```

## 组合自定义供应商、供应商注册表与中间件 {#combining-custom-providers-provider-registry-and-middleware}

供应商管理的核心思路是创建一个文件，集中包含你想使用的所有供应商和模型。你可能希望预先配置模型设置、设置模型名称别名、限制可用模型等。

下面的示例实现了这些概念：

- 通过命名空间前缀直接访问 Gateway（此处为 `gateway > *`）。
- 通过命名空间前缀直接访问某个完整供应商（此处为 `xai > *`）。
- 设置具有自定义 API 密钥和 Base URL 的 OpenAI 兼容供应商（此处为 `custom > *`）。
- 设置模型名称别名（此处为 `anthropic > fast`、`anthropic > writing`、`anthropic > reasoning`）。
- 预先配置模型设置（此处为 `anthropic > reasoning`）。
- 校验供应商专属选项（此处为 `AnthropicLanguageModelOptions`）。
- 使用备用供应商（此处为 `anthropic > *`）。
- 将供应商限制在指定模型范围内，不设置备用供应商（此处为 `groq > llama-3.1-8b-instant`、`groq > qwen/qwen3.6-27b`）。
- 为供应商注册表定义自定义分隔符（此处为 `>`）。

```ts
import { anthropic, AnthropicLanguageModelOptions } from '@ai-sdk/anthropic';
import { createOpenAICompatible } from '@ai-sdk/openai-compatible';
import { xai } from '@ai-sdk/xai';
import { groq } from '@ai-sdk/groq';
import {
  createProviderRegistry,
  customProvider,
  defaultSettingsMiddleware,
  gateway,
  wrapLanguageModel,
} from 'ai';

export const registry = createProviderRegistry(
  {
    // pass through gateway with a namespace prefix
    gateway,

    // pass through full providers with namespace prefixes
    xai,

    // access an OpenAI-compatible provider with custom setup
    custom: createOpenAICompatible({
      name: 'provider-name',
      apiKey: process.env.CUSTOM_API_KEY,
      baseURL: 'https://api.custom.com/v1',
    }),

    // setup model name aliases
    anthropic: customProvider({
      languageModels: {
        fast: anthropic('claude-haiku-5-5'),

        // simple model
        writing: anthropic('claude-sonnet-4-5'),

        // extended reasoning model configuration:
        reasoning: wrapLanguageModel({
          model: anthropic('claude-sonnet-4-5'),
          middleware: defaultSettingsMiddleware({
            settings: {
              maxOutputTokens: 100000, // example default setting
              providerOptions: {
                anthropic: {
                  thinking: {
                    type: 'enabled',
                    budgetTokens: 32000,
                  },
                } satisfies AnthropicLanguageModelOptions,
              },
            },
          }),
        }),
      },
      fallbackProvider: anthropic,
    }),

    // limit a provider to certain models without a fallback
    groq: customProvider({
      languageModels: {
        'llama-3.1-8b-instant': groq('llama-3.1-8b-instant'),
        'qwen/qwen3.6-27b': groq('qwen/qwen3.6-27b'),
      },
    }),
  },
  { separator: ' > ' },
);

// usage:
const model = registry.languageModel('anthropic > reasoning');
```

## 全局供应商配置 {#global-provider-configuration}

AI SDK 5 包含全局供应商功能，使你可以仅使用普通的模型 ID 字符串指定模型：

```ts
import { streamText } from 'ai';

const result = await streamText({
  model: "anthropic/claude-sonnet-5.5", // Uses the global provider (defaults to gateway)
  prompt: 'Invent a new holiday and describe its traditions.',
});
```

默认的全局供应商为 Vercel AI Gateway。

### 自定义全局供应商 {#customizing-the-global-provider}

你可以设置自己偏好的全局供应商：

```ts title="setup.ts"
import { openai } from '@ai-sdk/openai';

// Initialize once during startup:
globalThis.AI_SDK_DEFAULT_PROVIDER = openai;
```

```ts title="app.ts"
import { streamText } from 'ai';

const result = await streamText({
  model: 'gpt-6-astra', // Uses OpenAI provider without prefix
  prompt: 'Invent a new holiday and describe its traditions.',
});
```

这样可以简化供应商的使用，让你切换供应商时无须修改整个代码库中的模型引用。

## 实验性决策模型 {#experimental-decision-models}

自定义供应商支持 `decisionModels` 别名，注册表提供 `decisionModel('provider:model')`。这些方法返回供 `experimental_decide` 使用的模型实例。直接使用字符串 ID 时，默认使用 Gateway，也可以使用显式配置且具有 `decisionModel` 方法的默认供应商。注册表针对语言模型与图像模型的中间件不适用于决策。有关别名、默认供应商配置及功能差异，参见[决策](/zh-doc-ai-sdk/docs/ai-sdk-core/decisions/#model-aliases-and-registries)。

## 实验性提取模型 {#experimental-extraction-models}

自定义供应商支持 `extractionModels` 别名，注册表提供 `extractionModel('provider:model')`。这些方法返回供 `experimental_extract` 使用的模型实例。直接使用字符串 ID 时，使用显式配置且具有 `extractionModel` 方法的默认供应商。参见[提取](/zh-doc-ai-sdk/docs/ai-sdk-core/extractions/#model-aliases-and-registries)。

## 延伸阅读 {#ai-sdk-read-more}

- [测试](/zh-doc-ai-sdk/docs/ai-sdk-core/testing/)：学习如何使用 AI SDK Core 的模拟供应商进行测试。
- [遥测](/zh-doc-ai-sdk/docs/ai-sdk-core/telemetry/)：在 AI SDK Core 中使用 OpenTelemetry。
- [DevTools](/zh-doc-ai-sdk/docs/ai-sdk-core/devtools/)：使用 DevTools 调试和检查 AI SDK 应用。
- [生命周期回调](/zh-doc-ai-sdk/docs/ai-sdk-core/lifecycle-callbacks/)：观察 generateText、streamText、embed、embedMany、rerank、experimental_decide 和 experimental_extract 调用中的 AI SDK 生命周期事件。
