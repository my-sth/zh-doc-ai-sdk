---
title: "AI_InvalidResponseDataError"
slug: "docs/reference/ai-sdk-errors/ai-invalid-response-data-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-invalid-response-data-error"
sourceHash: "e124d0973fc6cd187f9d0e550bd6d2ed1271d08edfcdea732563e2178982715c"
---

服务器返回包含无效数据内容的响应时会发生此错误。

## 属性 {#properties}

- `data`：无效的响应数据值。
- `message`：错误消息。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_InvalidResponseDataError` 的实例：

```typescript
import { InvalidResponseDataError } from 'ai';

if (InvalidResponseDataError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_InvalidToolApprovalSignatureError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-approval-signature-error/)：了解如何修复 AI_InvalidToolApprovalSignatureError。
- [AI_InvalidToolInputError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-input-error/)：了解如何修复 AI_InvalidToolInputError。
- [AI_JSONParseError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-json-parse-error/)：了解如何修复 AI_JSONParseError。
- [AI_LoadAPIKeyError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-load-api-key-error/)：了解如何修复 AI_LoadAPIKeyError。
