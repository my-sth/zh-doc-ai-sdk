---
title: "AI_LoadAPIKeyError"
slug: "docs/reference/ai-sdk-errors/ai-load-api-key-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-load-api-key-error"
sourceHash: "f36c78de6905f2dadc372d0524f9607d1658d63b1608b2782e553e40e469eaae"
---

未能成功加载 API 密钥时会发生此错误。

## 属性 {#properties}

- `message`：错误消息。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_LoadAPIKeyError` 的实例：

```typescript
import { LoadAPIKeyError } from 'ai';

if (LoadAPIKeyError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_MessageConversionError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-message-conversion-error/)：了解如何修复 AI_MessageConversionError。
- [AI_NoContentGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-content-generated-error/)：了解如何修复 AI_NoContentGeneratedError。
- [AI_NoImageGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-image-generated-error/)：了解如何修复 AI_NoImageGeneratedError。
- [AI_NoObjectGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-object-generated-error/)：了解如何修复 AI_NoObjectGeneratedError。
