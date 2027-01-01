---
title: "createProviderRegistry"
slug: "docs/reference/ai-sdk-core/provider-registry"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/provider-registry"
sourceHash: "417e201e3dc909b05e95791ac1dcbaef012e9445e2924f2b523e8334acb986a6"
---

在使用多个供应商和模型时，通常希望能在一个集中位置管理它们，并通过简单的字符串 ID 访问模型。

`createProviderRegistry` 允许创建一个包含多个供应商的注册表，并通过 `providerId:modelId` 格式的 ID 访问它们。

在 TypeScript 中，注册表的模型 ID 根据注册的供应商 ID 推断得出。当某个供应商公开字面量模型 ID 类型时，编辑器可以提示组合后的 `providerId:modelId` 值。

### 设置 {#setup}

可以使用 `createProviderRegistry` 创建一个包含多个供应商和模型的注册表。

```ts
import { anthropic } from '@ai-sdk/anthropic';
import { createOpenAI } from '@ai-sdk/openai';
import { createProviderRegistry } from 'ai';

export const registry = createProviderRegistry({
  // register provider with prefix and default setup:
  anthropic,

  // register provider with prefix and custom setup:
  openai: createOpenAI({
    apiKey: process.env.OPENAI_API_KEY,
  }),
});
```

### 自定义分隔符 {#custom-separator}

默认情况下，注册表使用 `:` 作为供应商 ID 与模型 ID 之间的分隔符。可以通过传递 `separator` 选项自定义分隔符：

```ts
const registry = createProviderRegistry(
  {
    anthropic,
    openai,
  },
  { separator: ' > ' },
);

// Now you can use the custom separator
const model = registry.languageModel('anthropic > claude-3-opus-20240229');
```

### 语言模型 {#language-models}

可以使用注册表上的 `languageModel` 方法访问语言模型。供应商 ID 会成为模型 ID 的前缀：`providerId:modelId`。

```ts {5}
import { generateText } from 'ai';
import { registry } from './registry';

const { text } = await generateText({
  model: registry.languageModel('openai:gpt-6-astra'),
  prompt: 'Invent a new holiday and describe its traditions.',
});
```

### 文本嵌入模型 {#text-embedding-models}

可以使用注册表上的 `.embeddingModel` 方法访问文本嵌入模型。供应商 ID 会成为模型 ID 的前缀：`providerId:modelId`。

```ts {5}
import { embed } from 'ai';
import { registry } from './registry';

const { embedding } = await embed({
  model: registry.embeddingModel('openai:text-embedding-3-small'),
  value: 'sunny day at the beach',
});
```

### 图像模型 {#image-models}

可以使用注册表上的 `imageModel` 方法访问图像模型。供应商 ID 会成为模型 ID 的前缀：`providerId:modelId`。

```ts {5}
import { generateImage } from 'ai';
import { registry } from './registry';

const { image } = await generateImage({
  model: registry.imageModel('openai:dall-e-3'),
  prompt: 'A beautiful sunset over a calm ocean',
});
```

### 视频模型 {#video-models}

可以使用注册表上的 `videoModel` 方法访问视频模型。供应商 ID 会成为模型 ID 的前缀：`providerId:modelId`。

```ts {7}
import { fal } from '@ai-sdk/fal';
import { createProviderRegistry, experimental_generateVideo } from 'ai';

const registry = createProviderRegistry({ fal });

const { videos } = await experimental_generateVideo({
  model: registry.videoModel('fal:luma-dream-machine/ray-2'),
  prompt: 'A cat walking on a beach at sunset',
});
```

### 文件和技能 {#files-and-skills}

可以通过调用 `registry.files(providerId)` 和 `registry.skills(providerId)` 访问某个供应商的文件和技能接口。

## 导入 {#import}

```
import { createProviderRegistry } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `providers` (`Record<string, Provider>`)：供应商的唯一标识符。它在注册表内应当是唯一的。
  - `Provider`
    - `languageModel` (`(id: string) => LanguageModel`)：根据 ID 返回语言模型的函数。
    - `embeddingModel` (`(id: string) => EmbeddingModel<string>`)：根据 ID 返回文本嵌入模型的函数。
    - `imageModel` (`(id: string) => ImageModel`)：根据 ID 返回图像模型的函数。
    - `transcriptionModel?` (`(id: string) => TranscriptionModel`)：根据 ID 返回转录模型的函数。
    - `speechModel?` (`(id: string) => SpeechModel`)：根据 ID 返回语音模型的函数。
    - `rerankingModel?` (`(id: string) => RerankingModel`)：根据 ID 返回重排序模型的函数。
    - `videoModel?` (`(id: string) => VideoModelV4`)：根据 ID 返回视频模型的函数。
    - `files?` (`() => FilesV4`)：返回供应商文件 API 接口的函数。
    - `skills?` (`() => SkillsV4`)：返回供应商技能 API 接口的函数。
- `options?` (`object`)：注册表的可选配置。
  - `Options`
    - `separator?` (`string`)：供应商 ID 和模型 ID 之间的自定义分隔符。默认为 `":"`。
    - `languageModelMiddleware?` (`LanguageModelMiddleware | LanguageModelMiddleware[]`)：用于包装从注册表中获取的所有语言模型的中间件。
    - `imageModelMiddleware?` (`ImageModelMiddleware | ImageModelMiddleware[]`)：用于包装从注册表中获取的所有图像模型的中间件。

### 返回值 {#returns}

`createProviderRegistry` 函数返回一个 `Provider` 实例。它具有下列方法：

- `languageModel` (`(id: string) => LanguageModel`)：根据 ID 返回语言模型的函数（格式：`providerId:modelId`）。
- `embeddingModel` (`(id: string) => EmbeddingModel<string>`)：根据 ID 返回文本嵌入模型的函数（格式：`providerId:modelId`）。
- `imageModel` (`(id: string) => ImageModel`)：根据 ID 返回图像模型的函数（格式：`providerId:modelId`）。
- `transcriptionModel` (`(id: string) => TranscriptionModel`)：根据 ID 返回转录模型的函数（格式：`providerId:modelId`）。
- `speechModel` (`(id: string) => SpeechModel`)：根据 ID 返回语音模型的函数（格式：`providerId:modelId`）。
- `rerankingModel` (`(id: string) => RerankingModel`)：根据 ID 返回重排序模型的函数（格式：`providerId:modelId`）。
- `videoModel` (`(id: string) => VideoModelV4`)：根据 ID 返回视频模型的函数（格式：`providerId:modelId`）。
- `files` (`(providerId: string) => FilesV4`)：根据供应商 ID 返回其文件 API 接口的函数。
- `skills` (`(providerId: string) => SkillsV4`)：根据供应商 ID 返回其技能 API 接口的函数。

## 实验性决策模型 {#experimental-decision-models}

推断出的返回类型还公开了 `decisionModel('providerId:modelId')`，它返回 `Experimental_DecisionModelV4`。供应商必须公开 `decisionModel` 工厂函数。自定义分隔符和模型 ID 推断的工作方式与视频模型一致。语言模型和图像模型的中间件不会包装决策模型。`ProviderRegistryProvider` 仍然是一个稳定接口；请使用推断出的返回类型或 `Experimental_DecisionProviderRegistry`，以保留对实验性决策能力的访问。

如果决策能力或模型不可用，会抛出带有 `modelType: 'decisionModel'` 的 `NoSuchModelError`；对于未知的注册表供应商，则会抛出 `NoSuchProviderError`。这些能力属于结构性扩展，并未添加到稳定的 `ProviderV4` 契约中。未配置默认供应商时，直接使用决策模型字符串 ID 默认采用 Gateway。有关可以运行的使用模式，请参阅[决策](/zh-doc-ai-sdk/docs/ai-sdk-core/decisions/#model-aliases-and-registries)。

## 实验性提取模型 {#experimental-extraction-models}

推断出的返回类型还公开了 `extractionModel('providerId:modelId')`，它返回 `Experimental_ExtractionModelV4`。供应商必须公开 `extractionModel` 工厂函数。自定义分隔符和模型 ID 推断的工作方式与决策模型一致，并且中间件不会包装提取模型。若要保留对实验性提取能力的访问，请使用推断出的返回类型或 `Experimental_ExtractionProviderRegistry`（后者还包含对决策能力的访问）。

如果提取能力或模型不可用，会抛出带有 `modelType: 'extractionModel'` 的 `NoSuchModelError`；对于未知的注册表供应商，则会抛出 `NoSuchProviderError`。请参阅[提取](/zh-doc-ai-sdk/docs/ai-sdk-core/extractions/#model-aliases-and-registries)。

## 延伸阅读 {#ai-sdk-read-more}

- [cosineSimilarity](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/cosine-similarity/)：计算两个向量之间的余弦相似度（API 参考）。
- [wrapLanguageModel](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/wrap-language-model/)：用中间件包装语言模型的函数（API 参考）。
- [wrapImageModel](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/wrap-image-model/)：用中间件包装图像模型的函数（API 参考）。
- [LanguageModelV4Middleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/language-model-v2-middleware/)：用于增强语言模型行为的中间件（API 参考）。
