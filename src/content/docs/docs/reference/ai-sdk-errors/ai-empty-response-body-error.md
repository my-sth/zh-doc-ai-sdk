---
title: "AI_EmptyResponseBodyError"
slug: "docs/reference/ai-sdk-errors/ai-empty-response-body-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-empty-response-body-error"
sourceHash: "d76cd458006fda8ea156b8932c714ebe5004c7eb7ad276bd268f1a1a016a0f13"
---

服务器返回空响应体时会发生此错误。

## 属性 {#properties}

- `message`：错误消息。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_EmptyResponseBodyError` 的实例：

```typescript
import { EmptyResponseBodyError } from 'ai';

if (EmptyResponseBodyError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_ExtractionUnsupportedFieldTypeError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-extraction-unsupported-field-type-error/)：识别模型不支持的提取字段类型。
- [AI_InvalidArgumentError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-argument-error/)：了解如何修复 AI_InvalidArgumentError。
- [AI_InvalidDataContentError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-data-content-error/)：如何修复 AI_InvalidDataContentError。
- [AI_InvalidMessageRoleError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-message-role-error/)：了解如何修复 AI_InvalidMessageRoleError。
