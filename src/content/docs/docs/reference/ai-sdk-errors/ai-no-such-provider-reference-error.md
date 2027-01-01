---
title: "AI_NoSuchProviderReferenceError"
slug: "docs/reference/ai-sdk-errors/ai-no-such-provider-reference-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-no-such-provider-reference-error"
sourceHash: "a4e8e8db816012e183b57bb2c37e476972b7127ddd6ebce87f857790edf96e81"
---

由于在供应商引用映射中未找到指定的供应商，导致无法解析供应商引用时，会发生此错误。

## 属性 {#properties}

- `provider`：未找到的供应商。
- `reference`：执行查找时使用的完整供应商引用映射。
- `message`：错误消息。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_NoSuchProviderReferenceError` 的实例：

```typescript
import { NoSuchProviderReferenceError } from 'ai';

if (NoSuchProviderReferenceError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_NoTranscriptGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-transcript-generated-error/)：了解如何修复 AI_NoTranscriptGeneratedError。
- [AI_NoTranslationGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-translation-generated-error/)：了解如何修复 AI_NoTranslationGeneratedError。
- [AI_NoVideoGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-video-generated-error/)：了解如何修复 AI_NoVideoGeneratedError。
- [AI_RetryError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-retry-error/)：了解如何修复 AI_RetryError。
