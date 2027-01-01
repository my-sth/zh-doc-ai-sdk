---
title: "wrapLanguageModel"
slug: "docs/reference/ai-sdk-core/wrap-language-model"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/wrap-language-model"
sourceHash: "55034c7b52d3ffbbfbb0f545291db56658b42212d5ecabd5ab820fe3564c8abd"
---

`wrapLanguageModel` 函数通过中间件包装语言模型，从而增强模型的行为。有关中间件的更多信息，请参阅[语言模型中间件](/zh-doc-ai-sdk/docs/ai-sdk-core/middleware/)。

```ts
import { wrapLanguageModel, gateway } from 'ai';

const wrappedLanguageModel = wrapLanguageModel({
  model: gateway('openai/gpt-6-astra'),
  middleware: yourLanguageModelMiddleware,
});
```

## 导入 {#import}

```
import { wrapLanguageModel } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `model` (`LanguageModelV4`): 待包装的原始 LanguageModelV4 实例。
- `middleware` (`LanguageModelV4Middleware | LanguageModelV4Middleware[]`): 应用于语言模型的中间件。提供多个中间件时，第一个中间件最先转换输入，最后一个中间件则直接包装模型。
- `modelId` (`string`): 可选的自定义模型 ID，用于覆盖原模型的 ID。
- `providerId` (`string`): 可选的自定义供应商 ID，用于覆盖原模型的供应商。

### 返回值 {#returns}

应用了中间件的新 `LanguageModelV4` 实例。

## 延伸阅读 {#ai-sdk-read-more}

- [LanguageModelV4Middleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/language-model-v2-middleware/)：用于增强语言模型行为的中间件（API 参考）。
- [extractReasoningMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/extract-reasoning-middleware/)：使用可配置的分隔符从生成文本中提取推理部分的中间件。
- [simulateStreamingMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/simulate-streaming-middleware/)：为不支持流式输出的语言模型模拟流式输出的中间件。
- [defaultInstructionsMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/default-instructions-middleware/)：为语言模型调用应用默认指令的中间件。
