---
title: "AI_ExtractionUnsupportedFieldTypeError"
slug: "docs/reference/ai-sdk-errors/ai-extraction-unsupported-field-type-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-extraction-unsupported-field-type-error"
sourceHash: "a9f159df4cf0630563a48f870c5ace2521aded4810b5858fc72e10de0ff631f6"
---

此实验性错误用于识别提取模型不支持其类型的字段。它由 `ai` 和 `@ai-sdk/provider` 以 `Experimental_ExtractionUnsupportedFieldTypeError` 导出。

如果字段类型不在模型的 `supportedFieldTypes` 中，`experimental_extract` 在向供应商发出任何请求之前就会抛出该错误。AI Gateway 上的提取模型因模型不同而支持不同的字段类型，因此当网关拒绝该字段时，会在请求之后抛出此错误。

## 属性 {#properties}

- `fieldId`：不受支持的字段 ID。
- `fieldType`：请求的字段类型。
- `provider`：提取模型的供应商。
- `modelId`：提取模型的 ID。
- `message`：关于不受支持的字段及模型的描述。供应商可提供自定义消息。

## 检查此错误 {#checking-for-this-error}

使用基于标记的 `isInstance` 检查，即使加载了多个同一包的副本也能正常工作：

```typescript
import { Experimental_ExtractionUnsupportedFieldTypeError as ExtractionUnsupportedFieldTypeError } from 'ai';

if (ExtractionUnsupportedFieldTypeError.isInstance(error)) {
  console.log(error.fieldId, error.fieldType, error.modelId);
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_InvalidDataContentError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-data-content-error/)：如何修复 AI_InvalidDataContentError。
- [AI_InvalidMessageRoleError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-message-role-error/)：了解如何修复 AI_InvalidMessageRoleError。
- [AI_InvalidPromptError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-prompt-error/)：了解如何修复 AI_InvalidPromptError。
- [AI_InvalidResponseDataError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-response-data-error/)：了解如何修复 AI_InvalidResponseDataError。
