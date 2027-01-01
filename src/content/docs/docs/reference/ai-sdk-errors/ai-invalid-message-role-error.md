---
title: "AI_InvalidMessageRoleError"
slug: "docs/reference/ai-sdk-errors/ai-invalid-message-role-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-invalid-message-role-error"
sourceHash: "e9b6ac70e0533a560a8c14c99e0868c6374e349e21dc15691c48d0d09f059024"
---

提供无效的消息角色时会发生此错误。

## 属性 {#properties}

- `role`：无效的角色值。
- `message`：错误消息（可选，根据 `role` 自动生成）。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_InvalidMessageRoleError` 的实例：

```typescript
import { InvalidMessageRoleError } from 'ai';

if (InvalidMessageRoleError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_InvalidResponseDataError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-response-data-error/)：了解如何修复 AI_InvalidResponseDataError。
- [AI_InvalidToolApprovalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-approval-error/)：了解如何修复 AI_InvalidToolApprovalError。
- [AI_InvalidToolApprovalSignatureError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-approval-signature-error/)：了解如何修复 AI_InvalidToolApprovalSignatureError。
- [AI_InvalidToolInputError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-input-error/)：了解如何修复 AI_InvalidToolInputError。
