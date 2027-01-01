---
title: "AI_TypeValidationError"
slug: "docs/reference/ai-sdk-errors/ai-type-validation-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-type-validation-error"
sourceHash: "07bdf7b8e5fab1f72a0224fa95c7de6c37193494bc0dafb92120051e187e3d45"
---

类型校验失败时会发生此错误。

## 属性 {#properties}

- `value`：未通过校验的值。
- `cause`：底层校验错误（构造函数中必填）。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_TypeValidationError` 的实例：

```typescript
import { TypeValidationError } from 'ai';

if (TypeValidationError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_UnsupportedFunctionalityError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-unsupported-functionality-error/)：了解如何修复 AI_UnsupportedFunctionalityError。
- [AI SDK 错误](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/)：AI SDK 错误类和类型化错误处理的参考文档。
- [AI_APICallError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-api-call-error/)：了解如何修复 AI_APICallError。
- [AI_DecisionRefusalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-decision-refusal-error/)：识别模型拒绝回答的决策问题。
