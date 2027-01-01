---
title: "AI_NoSuchProviderError"
slug: "docs/reference/ai-sdk-errors/ai-no-such-provider-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-no-such-provider-error"
sourceHash: "23075b4d55e022ff89a06a5d8eaaec6777b60ce2f54e50c8a8a987d05acc5bf1"
---

未找到供应商 ID 时会发生此错误。

## 属性 {#properties}

- `providerId`：未找到的供应商的 ID。
- `availableProviders`：可用供应商 ID 的数组。
- `modelId`：模型的 ID。
- `modelType`：模型类型。
- `message`：错误消息。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_NoSuchProviderError` 的实例：

```typescript
import { NoSuchProviderError } from 'ai';

if (NoSuchProviderError.isInstance(error)) {
  // Handle the error
}
```

实验性决策模型解析使用 `modelType: 'decisionModel'`。这包括决策能力不可用，以及决策模型或供应商 ID 未知的情况。参见[决策](/zh-doc-ai-sdk/docs/ai-sdk-core/decisions/#default-provider-strings)。

实验性提取模型解析使用 `modelType: 'extractionModel'`。参见[提取](/zh-doc-ai-sdk/docs/ai-sdk-core/extractions/#model-aliases-and-registries)。

## 延伸阅读 {#ai-sdk-read-more}

- [AI_NoSuchToolError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-tool-error/)：了解如何修复 AI_NoSuchToolError。
- [AI_NoTranscriptGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-transcript-generated-error/)：了解如何修复 AI_NoTranscriptGeneratedError。
- [AI_NoTranslationGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-translation-generated-error/)：了解如何修复 AI_NoTranslationGeneratedError。
- [AI_NoVideoGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-video-generated-error/)：了解如何修复 AI_NoVideoGeneratedError。
