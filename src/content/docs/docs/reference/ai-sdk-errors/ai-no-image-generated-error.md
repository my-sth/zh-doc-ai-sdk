---
title: "AI_NoImageGeneratedError"
slug: "docs/reference/ai-sdk-errors/ai-no-image-generated-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-no-image-generated-error"
sourceHash: "05339bd95f9cb82afd6794aa42135f7e55d3cc1526d0c370b5d42fd192ad4676"
---

AI 供应商未能生成图像时会发生此错误。可能有以下原因：

- 模型未能生成响应。
- 模型生成了无效响应。

## 属性 {#properties}

- `message`：错误消息（可选，默认为 `'No image generated.'`）。
- `calls`：底层图像模型调用的结果，包括生成的图像、供应商元数据、响应元数据、警告和用量（可选）。
- `responses`：图像模型的响应元数据，包括时间戳、模型和响应头（可选）。
- `cause`：错误原因。可以利用它进行更详细的错误处理（可选）。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_NoImageGeneratedError` 的实例：

```typescript
import { generateImage, NoImageGeneratedError } from 'ai';

try {
  await generateImage({ model, prompt });
} catch (error) {
  if (NoImageGeneratedError.isInstance(error)) {
    console.log('NoImageGeneratedError');
    console.log('Cause:', error.cause);
    console.log('Responses:', error.responses);

    for (const call of error.calls ?? []) {
      console.log('Provider metadata:', call.providerMetadata);
      console.log('Warnings:', call.warnings);
      console.log('Usage:', call.usage);
    }
  }
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_NoOutputGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-output-generated-error/)：了解如何修复 AI_NoOutputGeneratedError。
- [AI_NoSpeechGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-speech-generated-error/)：了解如何修复 AI_NoSpeechGeneratedError。
- [AI_NoSuchModelError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-model-error/)：了解如何修复 AI_NoSuchModelError。
- [AI_NoSuchProviderError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-provider-error/)：了解如何修复 AI_NoSuchProviderError。
