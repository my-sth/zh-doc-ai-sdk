---
title: "AI_InvalidDataContentError"
slug: "docs/reference/ai-sdk-errors/ai-invalid-data-content-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-invalid-data-content-error"
sourceHash: "fa36c65fa910d1c6c9a884cc8f10591fc99af9787a69173d353984e83bb0fcff"
---

多模态消息片段中提供的数据内容无效时，会发生此错误。请参阅[多模态消息的提示词示例](/zh-doc-ai-sdk/docs/foundations/prompts/#message-prompts)。

## 属性 {#properties}

- `content`：无效的内容值。
- `cause`：导致此错误的底层错误（可选）。
- `message`：描述预期和实际接收的内容类型的错误消息（可选，自动生成）。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_InvalidDataContentError` 的实例：

```typescript
import { InvalidDataContentError } from 'ai';

if (InvalidDataContentError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_InvalidPromptError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-prompt-error/)：了解如何修复 AI_InvalidPromptError。
- [AI_InvalidResponseDataError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-response-data-error/)：了解如何修复 AI_InvalidResponseDataError。
- [AI_InvalidToolApprovalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-approval-error/)：了解如何修复 AI_InvalidToolApprovalError。
- [AI_InvalidToolApprovalSignatureError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-approval-signature-error/)：了解如何修复 AI_InvalidToolApprovalSignatureError。
