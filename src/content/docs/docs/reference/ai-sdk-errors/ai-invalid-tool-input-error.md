---
title: "AI_InvalidToolInputError"
slug: "docs/reference/ai-sdk-errors/ai-invalid-tool-input-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-invalid-tool-input-error"
sourceHash: "d016fc092c3d0b147ef48f992c4fecb8ce19edbb8913065a55ee03e79cdb5b94"
---

提供无效的工具输入时会发生此错误。

## 属性 {#properties}

- `toolName`：输入无效的工具名称。
- `toolInput`：无效的工具输入。
- `message`：错误消息。
- `cause`：错误原因。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_InvalidToolInputError` 的实例：

```typescript
import { InvalidToolInputError } from 'ai';

if (InvalidToolInputError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_LoadAPIKeyError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-load-api-key-error/)：了解如何修复 AI_LoadAPIKeyError。
- [AI_LoadSettingError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-load-setting-error/)：了解如何修复 AI_LoadSettingError。
- [AI_MessageConversionError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-message-conversion-error/)：了解如何修复 AI_MessageConversionError。
- [AI_NoContentGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-content-generated-error/)：了解如何修复 AI_NoContentGeneratedError。
