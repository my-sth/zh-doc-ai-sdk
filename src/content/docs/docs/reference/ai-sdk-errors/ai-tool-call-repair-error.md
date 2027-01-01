---
title: "ToolCallRepairError"
slug: "docs/reference/ai-sdk-errors/ai-tool-call-repair-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-tool-call-repair-error"
sourceHash: "149b1d9fa5ef9c5942212e5425d60b2c08d6d7a0d6d978eeb3fad59d36f25791"
---

尝试修复无效工具调用的过程中发生失败时，会出现此错误。这通常发生在 AI 尝试修复 `NoSuchToolError` 或 `InvalidToolInputError` 时。

## 属性 {#properties}

- `originalError`：触发修复尝试的原始错误（`NoSuchToolError` 或 `InvalidToolInputError`）。
- `message`：错误消息。
- `cause`：导致修复失败的底层错误。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `ToolCallRepairError` 的实例：

```typescript
import { ToolCallRepairError } from 'ai';

if (ToolCallRepairError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_TypeValidationError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-type-validation-error/)：了解如何修复 AI_TypeValidationError。
- [AI_UIMessageStreamError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-ui-message-stream-error/)：了解如何修复 AI_UIMessageStreamError。
- [AI_UnsupportedFunctionalityError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-unsupported-functionality-error/)：了解如何修复 AI_UnsupportedFunctionalityError。
- [AI SDK 错误](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/)：AI SDK 错误类和类型化错误处理的参考文档。
