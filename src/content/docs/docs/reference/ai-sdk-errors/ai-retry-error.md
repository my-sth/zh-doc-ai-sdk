---
title: "AI_RetryError"
slug: "docs/reference/ai-sdk-errors/ai-retry-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-retry-error"
sourceHash: "6b527664d20239689d40cc16eb5e3b9bcafb07ffd93120eefb8eefc8148af8c1"
---

重试操作失败时会发生此错误。

## 属性 {#properties}

- `reason`：重试失败的原因。
- `lastError`：重试期间最近发生的错误。
- `errors`：所有重试尝试中发生的错误的数组。
- `message`：错误消息。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_RetryError` 的实例：

```typescript
import { RetryError } from 'ai';

if (RetryError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_TooManyEmbeddingValuesForCallError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-too-many-embedding-values-for-call-error/)：了解如何修复 AI_TooManyEmbeddingValuesForCallError。
- [AI_ToolCallNotFoundForApprovalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-call-not-found-for-approval-error/)：了解如何修复 AI_ToolCallNotFoundForApprovalError。
- [ToolCallRepairError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-call-repair-error/)：了解如何修复 AI SDK ToolCallRepairError。
- [ToolChoiceViolationError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-choice-violation-error/)：了解如何修复 AI SDK ToolChoiceViolationError。
