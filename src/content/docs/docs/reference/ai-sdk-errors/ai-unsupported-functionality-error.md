---
title: "AI_UnsupportedFunctionalityError"
slug: "docs/reference/ai-sdk-errors/ai-unsupported-functionality-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-unsupported-functionality-error"
sourceHash: "676b29c045b90e569acef46af9a7a5138268a3dc739d007466f9478a9855d9bb"
---

功能不受支持时会发生此错误。

## 属性 {#properties}

- `functionality`：不受支持的功能名称。
- `message`：错误消息（可选，根据 `functionality` 自动生成）。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_UnsupportedFunctionalityError` 的实例：

```typescript
import { UnsupportedFunctionalityError } from 'ai';

if (UnsupportedFunctionalityError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI SDK 错误](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/)：AI SDK 错误类和类型化错误处理的参考文档。
- [AI_APICallError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-api-call-error/)：了解如何修复 AI_APICallError。
- [AI_DecisionRefusalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-decision-refusal-error/)：识别模型拒绝回答的决策问题。
- [AI_DecisionUnsupportedQuestionTypeError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-decision-unsupported-question-type-error/)：识别模型不支持的决策问题类型。
