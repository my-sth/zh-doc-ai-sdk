---
title: "customProvider"
slug: "docs/reference/ai-sdk-core/custom-provider"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/custom-provider"
sourceHash: "099ce90ec070463ff325475b098476eafea5ff7494e161a005e9eb5300aecaf9"
---

借助自定义供应商，你可以将 ID 映射到任意模型。这使你能够配置自定义模型设置、别名等。自定义供应商还支持备用供应商，对包装现有供应商并添加额外功能很有帮助。自定义供应商可以提供语言、嵌入、图像、转录、语音、重排序、视频、文件和 Skills 能力。

### 示例：自定义模型设置 {#example-custom-model-settings}

你可以使用 `customProvider` 创建自定义供应商。

```ts
import { openai } from '@ai-sdk/openai';
import { customProvider } from 'ai';

// custom provider with different model settings:
export const myOpenAI = customProvider({
  languageModels: {
    // replacement model with custom settings:
    'gpt-6-astra': wrapLanguageModel({
      model: openai('gpt-6-astra'),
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
    // alias model with custom settings:
    'gpt-6-astra-reasoning-high': wrapLanguageModel({
      model: openai('gpt-6-astra'),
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
  fallbackProvider: openai,
});
```

## 导入 {#import}

```
import { customProvider } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `languageModels?`（`Record<string, LanguageModel>`）：语言模型的 Record，键为模型 ID，值为 LanguageModel 实例。
- `embeddingModels?`（`Record<string, EmbeddingModel<string>>`）：文本嵌入模型的 Record，键为模型 ID，值为 EmbeddingModel&lt;string&gt; 实例。
- `imageModels?`（`Record<string, ImageModel>`）：图像模型的 Record，键为模型 ID，值为图像模型实例。
- `transcriptionModels?`（`Record<string, TranscriptionModel>`）：转录模型的 Record，键为模型 ID，值为 TranscriptionModel 实例。
- `speechModels?`（`Record<string, SpeechModel>`）：语音模型的 Record，键为模型 ID，值为 SpeechModel 实例。
- `rerankingModels?`（`Record<string, RerankingModel>`）：重排序模型的 Record，键为模型 ID，值为 RerankingModel 实例。
- `videoModels?`（`Record<string, VideoModel>`）：视频模型的 Record，键为模型 ID，值为 VideoModel 实例。
- `files?`（`FilesV4`）：通过自定义供应商公开的文件 API 接口。
- `skills?`（`SkillsV4`）：通过自定义供应商公开的 Skills API 接口。
- `fallbackProvider?`（`Provider`）：可选的备用供应商，在自定义供应商中找不到请求的模型或能力时使用。

### 返回值 {#returns}

`customProvider` 函数返回一个 `Provider` 实例，具有下列方法：

- `languageModel`（`(id: string) => LanguageModel`）：通过自定义供应商的模型 ID 返回语言模型的函数。
- `embeddingModel`（`(id: string) => EmbeddingModel<string>`）：通过自定义供应商的模型 ID 返回文本嵌入模型的函数。
- `imageModel`（`(id: string) => ImageModel`）：通过自定义供应商的模型 ID 返回图像模型的函数。
- `transcriptionModel`（`(id: string) => TranscriptionModel`）：通过自定义供应商的模型 ID 返回转录模型的函数。
- `speechModel`（`(id: string) => SpeechModel`）：通过自定义供应商的模型 ID 返回语音模型的函数。
- `rerankingModel`（`(id: string) => RerankingModel`）：通过自定义供应商的模型 ID 返回重排序模型的函数。
- `videoModel`（`(id: string) => VideoModelV4`）：通过自定义供应商的模型 ID 返回视频模型的函数。
- `files?`（`() => FilesV4`）：当直接配置或从备用供应商继承此能力时，返回自定义供应商的文件 API 接口的函数。
- `skills?`（`() => SkillsV4`）：当直接配置或从备用供应商继承此能力时，返回自定义供应商的 Skills API 接口的函数。

## 实验性决策模型 {#experimental-decision-models}

传入 `decisionModels: Record<string, Experimental_DecisionModel>`，为决策模型实例或字符串 ID 定义别名。返回的供应商会添加 `decisionModel(alias): Experimental_DecisionModelV4`。字符串别名默认通过 Gateway 解析，也可以通过显式配置的、具有 `decisionModel` 方法的默认供应商解析。未知别名会使用备用供应商的决策模型工厂（如果可用）；模型故障和不受支持的问题不会触发替换。

不可用的决策能力或模型会抛出带有 `modelType: 'decisionModel'` 的 `NoSuchModelError`；未知的注册表供应商会抛出 `NoSuchProviderError`。这些能力是结构性扩展，尚未加入稳定的 `ProviderV4` 契约。没有配置默认供应商时，直接使用决策模型的字符串 ID 默认会通过 Gateway 解析。可运行的使用模式参见[决策（Decisions）](/zh-doc-ai-sdk/docs/ai-sdk-core/decisions/#model-aliases-and-registries)。

## 实验性提取模型 {#experimental-extraction-models}

传入 `extractionModels: Record<string, Experimental_ExtractionModel>`，为提取模型实例或字符串 ID 定义别名。返回的供应商会添加 `extractionModel(alias): Experimental_ExtractionModelV4`。字符串别名通过显式配置的、具有 `extractionModel` 方法的默认供应商解析。未知别名会使用备用供应商的提取模型工厂（如果可用）。

不可用的提取能力或模型会抛出带有 `modelType: 'extractionModel'` 的 `NoSuchModelError`。参见[提取（Extractions）](/zh-doc-ai-sdk/docs/ai-sdk-core/extractions/#model-aliases-and-registries)。

## 延伸阅读 {#ai-sdk-read-more}

- [wrapLanguageModel](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/wrap-language-model/)：用于使用中间件包装语言模型的函数（API 参考）。
- [wrapImageModel](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/wrap-image-model/)：用于使用中间件包装图像模型的函数（API 参考）。
- [LanguageModelV4Middleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/language-model-v2-middleware/)：增强语言模型行为的中间件（API 参考）。
- [extractReasoningMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/extract-reasoning-middleware/)：使用可配置分隔符从生成文本中提取推理部分的中间件。
