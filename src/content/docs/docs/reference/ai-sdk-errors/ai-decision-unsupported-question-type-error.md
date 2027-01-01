---
title: "AI_DecisionUnsupportedQuestionTypeError"
slug: "docs/reference/ai-sdk-errors/ai-decision-unsupported-question-type-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-decision-unsupported-question-type-error"
sourceHash: "3d80481853ace83526af61b3bf79045077cc9a3ab04278d18f959780a6e76b13"
---

此实验性错误用于识别决策模型不支持其类型的问题。它由 `ai` 和 `@ai-sdk/provider` 以 `Experimental_DecisionUnsupportedQuestionTypeError` 导出。

## 属性 {#properties}

- `questionId`：不受支持的问题 ID。
- `questionType`：请求的问题类型。
- `provider`：决策模型的供应商。
- `modelId`：决策模型的 ID。
- `message`：关于不受支持的问题及模型的描述。供应商可提供自定义消息。

## 检查此错误 {#checking-for-this-error}

使用基于标记的 `isInstance` 检查，即使加载了多个同一包的副本也能正常工作：

```typescript
import { Experimental_DecisionUnsupportedQuestionTypeError as DecisionUnsupportedQuestionTypeError } from 'ai';

if (DecisionUnsupportedQuestionTypeError.isInstance(error)) {
  console.log(error.questionId, error.questionType, error.modelId);
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_EmptyResponseBodyError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-empty-response-body-error/)：了解如何修复 AI_EmptyResponseBodyError。
- [AI_ExtractionRefusalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-extraction-refusal-error/)：识别模型拒绝提取的字段。
- [AI_ExtractionUnsupportedFieldTypeError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-extraction-unsupported-field-type-error/)：识别模型不支持的提取字段类型。
- [AI_InvalidArgumentError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-argument-error/)：了解如何修复 AI_InvalidArgumentError。
