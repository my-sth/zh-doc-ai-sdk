---
title: "AI_TooManyEmbeddingValuesForCallError"
slug: "docs/reference/ai-sdk-errors/ai-too-many-embedding-values-for-call-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-too-many-embedding-values-for-call-error"
sourceHash: "85009aafe518ddc897a187f78562606ce68b194a71679e27ed28dda237d26334"
---

单次嵌入调用中提供的值过多时会发生此错误。

## 属性 {#properties}

- `provider`：AI 供应商名称。
- `modelId`：嵌入模型的 ID。
- `maxEmbeddingsPerCall`：每次调用允许的最大嵌入数量。
- `values`：传入的值的数组。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_TooManyEmbeddingValuesForCallError` 的实例：

```typescript
import { TooManyEmbeddingValuesForCallError } from 'ai';

if (TooManyEmbeddingValuesForCallError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [ToolCallRepairError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-call-repair-error/)：了解如何修复 AI SDK ToolCallRepairError。
- [ToolChoiceViolationError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-choice-violation-error/)：了解如何修复 AI SDK ToolChoiceViolationError。
- [AI_TypeValidationError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-type-validation-error/)：了解如何修复 AI_TypeValidationError。
- [AI_UIMessageStreamError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-ui-message-stream-error/)：了解如何修复 AI_UIMessageStreamError。
