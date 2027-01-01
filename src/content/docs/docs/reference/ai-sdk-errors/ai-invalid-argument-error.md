---
title: "AI_InvalidArgumentError"
slug: "docs/reference/ai-sdk-errors/ai-invalid-argument-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-invalid-argument-error"
sourceHash: "2bcfee41c8abef3e41fbb812e60dfdf36d7088b68b6c4fe932126f8982905637"
---

提供无效参数时会发生此错误。

例如，当 `getTextFromDataUrl` 的 `dataUrl` 参数格式不正确或无法解码时，该函数会抛出此错误。高层 API 所使用的辅助校验函数也会使用该错误，因此你可以通过一个稳定的错误类型守卫处理无效参数。

## 属性 {#properties}

- `parameter`：无效参数的名称。
- `value`：无效的值。
- `message`：错误消息。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_InvalidArgumentError` 的实例：

```typescript
import { InvalidArgumentError } from 'ai';

if (InvalidArgumentError.isInstance(error)) {
  console.error(`Invalid ${error.parameter}:`, error.message);
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_InvalidMessageRoleError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-message-role-error/)：了解如何修复 AI_InvalidMessageRoleError。
- [AI_InvalidPromptError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-prompt-error/)：了解如何修复 AI_InvalidPromptError。
- [AI_InvalidResponseDataError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-response-data-error/)：了解如何修复 AI_InvalidResponseDataError。
- [AI_InvalidToolApprovalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-approval-error/)：了解如何修复 AI_InvalidToolApprovalError。
