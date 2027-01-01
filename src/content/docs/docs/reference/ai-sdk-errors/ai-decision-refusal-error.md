---
title: "AI_DecisionRefusalError"
slug: "docs/reference/ai-sdk-errors/ai-decision-refusal-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-decision-refusal-error"
sourceHash: "256568b7a1191b4e8aaf66b343b7de6b828b095257ed703ca6836067f5d634a9"
---

此实验性错误用于识别决策模型拒绝回答的问题，例如因供应商安全政策而被拒绝的问题。它由 `ai` 和 `@ai-sdk/provider` 以 `Experimental_DecisionRefusalError` 导出。

决策模型将拒绝报告为 `type: 'refusal'` 的答案。如果任何答案为拒绝，`experimental_decide` 会在供应商调用结束后抛出此错误，且不会重试该调用。

## 属性 {#properties}

- `questionIds`：被拒绝问题的 ID。
- `provider`：决策模型的供应商。
- `modelId`：决策模型的 ID。
- `message`：关于被拒绝问题及模型的描述。

## 检查此错误 {#checking-for-this-error}

使用基于标记的 `isInstance` 检查，即使加载了多个同一包的副本也能正常工作：

```typescript
import { Experimental_DecisionRefusalError as DecisionRefusalError } from 'ai';

if (DecisionRefusalError.isInstance(error)) {
  console.log(error.questionIds, error.modelId);
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_DownloadError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-download-error/)：了解如何修复 AI_DownloadError。
- [AI_EmptyResponseBodyError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-empty-response-body-error/)：了解如何修复 AI_EmptyResponseBodyError。
- [AI_ExtractionRefusalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-extraction-refusal-error/)：识别模型拒绝提取的字段。
- [AI_ExtractionUnsupportedFieldTypeError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-extraction-unsupported-field-type-error/)：识别模型不支持的提取字段类型。
