---
title: "AI_NoSuchModelError"
slug: "docs/reference/ai-sdk-errors/ai-no-such-model-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-no-such-model-error"
sourceHash: "f7a8752b441fbbb06de4b80b9beef72b17b366e0d6256d215e0efc03bf3e3939"
---

未找到模型 ID 时会发生此错误。

## 属性 {#properties}

- `modelId`：未找到的模型的 ID。
- `modelType`：模型类型（`'languageModel'`、`'embeddingModel'`、`'imageModel'`、`'transcriptionModel'`、`'speechModel'` 或 `'rerankingModel'`）。
- `message`：错误消息（可选，根据 `modelId` 和 `modelType` 自动生成）。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_NoSuchModelError` 的实例：

```typescript
import { NoSuchModelError } from 'ai';

if (NoSuchModelError.isInstance(error)) {
  // Handle the error
}
```

实验性决策模型解析使用 `modelType: 'decisionModel'`。这包括决策能力不可用，以及决策模型或供应商 ID 未知的情况。参见[决策](/zh-doc-ai-sdk/docs/ai-sdk-core/decisions/#default-provider-strings)。

实验性提取模型解析使用 `modelType: 'extractionModel'`。参见[提取](/zh-doc-ai-sdk/docs/ai-sdk-core/extractions/#model-aliases-and-registries)。

## 延伸阅读 {#ai-sdk-read-more}

- [AI_NoSuchProviderReferenceError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-provider-reference-error/)：了解如何修复 AI_NoSuchProviderReferenceError。
- [AI_NoSuchToolError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-tool-error/)：了解如何修复 AI_NoSuchToolError。
- [AI_NoTranscriptGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-transcript-generated-error/)：了解如何修复 AI_NoTranscriptGeneratedError。
- [AI_NoTranslationGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-translation-generated-error/)：了解如何修复 AI_NoTranslationGeneratedError。
