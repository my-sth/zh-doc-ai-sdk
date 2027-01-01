---
title: "AI_InvalidToolApprovalSignatureError"
slug: "docs/reference/ai-sdk-errors/ai-invalid-tool-approval-signature-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-invalid-tool-approval-signature-error"
sourceHash: "0eb1be8e3eec3bb9debe3fb027863bf975c73650ecd8bdf772d5438e7178136f"
---

当配置了 `experimental_toolApprovalSecret`，而从消息历史重放的工具审批缺少 HMAC 签名或其签名无效时，会发生此错误。服务器会在工具执行之前拒绝该审批。

常见原因：

- 审批由客户端伪造（没有签名）。
- 客户端批准了服务器自动拒绝的工具调用（自动拒绝不会进行签名）。
- 工具参数在审批签名后被修改。
- 从签发到验证期间，服务器密钥发生了变化（例如密钥轮换时没有设置新旧密钥的重叠使用期）。

## 属性 {#properties}

- `approvalId`：未通过验证的审批 ID。
- `toolCallId`：该审批所针对的工具调用 ID。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_InvalidToolApprovalSignatureError` 的实例：

```typescript
import { InvalidToolApprovalSignatureError } from 'ai';

if (InvalidToolApprovalSignatureError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_JSONParseError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-json-parse-error/)：了解如何修复 AI_JSONParseError。
- [AI_LoadAPIKeyError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-load-api-key-error/)：了解如何修复 AI_LoadAPIKeyError。
- [AI_LoadSettingError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-load-setting-error/)：了解如何修复 AI_LoadSettingError。
- [AI_MessageConversionError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-message-conversion-error/)：了解如何修复 AI_MessageConversionError。
