---
title: "AI_MessageConversionError"
slug: "docs/reference/ai-sdk-errors/ai-message-conversion-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-message-conversion-error"
sourceHash: "bb24742f6426345a570904faebf82eb194a79d68fa52863d9774ca28e004f832"
---

消息转换失败时会发生此错误。

## 属性 {#properties}

- `originalMessage`：转换失败的原始消息。
- `message`：错误消息。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_MessageConversionError` 的实例：

```typescript
import { MessageConversionError } from 'ai';

if (MessageConversionError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_NoImageGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-image-generated-error/)：了解如何修复 AI_NoImageGeneratedError。
- [AI_NoObjectGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-object-generated-error/)：了解如何修复 AI_NoObjectGeneratedError。
- [AI_NoOutputGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-output-generated-error/)：了解如何修复 AI_NoOutputGeneratedError。
- [AI_NoSpeechGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-speech-generated-error/)：了解如何修复 AI_NoSpeechGeneratedError。
