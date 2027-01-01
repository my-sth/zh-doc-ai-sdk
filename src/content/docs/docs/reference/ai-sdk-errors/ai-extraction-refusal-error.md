---
title: "AI_ExtractionRefusalError"
slug: "docs/reference/ai-sdk-errors/ai-extraction-refusal-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-extraction-refusal-error"
sourceHash: "b302149de61335593b257c09e239e95fdf2de30ef8197e636a267d0623fc164e"
---

此实验性错误用于识别提取模型拒绝提取的字段，例如因供应商安全政策而被拒绝的字段。它由 `ai` 和 `@ai-sdk/provider` 以 `Experimental_ExtractionRefusalError` 导出。

提取模型将拒绝报告为 `type: 'refusal'` 的答案。如果任何答案为拒绝，`experimental_extract` 会在供应商调用结束后抛出此错误，且不会重试该调用。

## 属性 {#properties}

- `fieldIds`：被拒绝字段的 ID。
- `provider`：提取模型的供应商。
- `modelId`：提取模型的 ID。
- `message`：关于被拒绝字段及模型的描述。

## 检查此错误 {#checking-for-this-error}

使用基于标记的 `isInstance` 检查，即使加载了多个同一包的副本也能正常工作：

```typescript
import { Experimental_ExtractionRefusalError as ExtractionRefusalError } from 'ai';

if (ExtractionRefusalError.isInstance(error)) {
  console.log(error.fieldIds, error.modelId);
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_InvalidArgumentError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-argument-error/)：了解如何修复 AI_InvalidArgumentError。
- [AI_InvalidDataContentError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-data-content-error/)：如何修复 AI_InvalidDataContentError。
- [AI_InvalidMessageRoleError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-message-role-error/)：了解如何修复 AI_InvalidMessageRoleError。
- [AI_InvalidPromptError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-prompt-error/)：了解如何修复 AI_InvalidPromptError。
