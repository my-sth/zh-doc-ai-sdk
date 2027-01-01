---
title: "wrapImageModel"
slug: "docs/reference/ai-sdk-core/wrap-image-model"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/wrap-image-model"
sourceHash: "1a1353e6d911d020fee176adcb1a13ffb19829a009379a774dea54f07bf5ebb7"
---

`wrapImageModel` 函数通过中间件包装图像模型，从而增强模型的行为。

```ts
import { generateImage, wrapImageModel } from 'ai';
import { openai } from '@ai-sdk/openai';

const model = wrapImageModel({
  model: openai.image('gpt-image-2.5-sunburst'),
  middleware: yourImageModelMiddleware,
});

const { image } = await generateImage({
  model,
  prompt: 'Santa Claus driving a Cadillac',
});
```

## 导入 {#import}

```
import { wrapImageModel } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `model` (`ImageModelV4`): 待包装的原始 ImageModelV4 实例。
- `middleware` (`ImageModelV4Middleware | ImageModelV4Middleware[]`): 应用于图像模型的中间件。提供多个中间件时，第一个中间件最先转换输入，最后一个中间件则直接包装模型。
- `modelId` (`string`): 可选的自定义模型 ID，用于覆盖原模型的 ID。
- `providerId` (`string`): 可选的自定义供应商 ID，用于覆盖原模型的供应商。

### 返回值 {#returns}

应用了中间件的新 `ImageModelV4` 实例。默认情况下，包装后的模型保留原模型的 `supportsFileInputs` 和 `supportsMaskInputs` 能力。中间件可通过 `overrideSupportsFileInputs` 和 `overrideSupportsMaskInputs` 覆盖这些能力。覆盖函数返回 `undefined` 表示有意将该能力标记为未知。

```ts
const model = wrapImageModel({
  model: originalModel,
  middleware: {
    specificationVersion: 'v4',
    overrideSupportsFileInputs: () => true,
    overrideSupportsMaskInputs: () => false,
  },
});
```

## 延伸阅读 {#ai-sdk-read-more}

- [extractReasoningMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/extract-reasoning-middleware/)：使用可配置的分隔符从生成文本中提取推理部分的中间件。
- [simulateStreamingMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/simulate-streaming-middleware/)：为不支持流式输出的语言模型模拟流式输出的中间件。
- [defaultInstructionsMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/default-instructions-middleware/)：为语言模型调用应用默认指令的中间件。
- [defaultSettingsMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/default-settings-middleware/)：为语言模型应用默认设置的中间件。
