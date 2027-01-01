---
title: "AI_NoTranscriptGeneratedError"
slug: "docs/reference/ai-sdk-errors/ai-no-transcript-generated-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-no-transcript-generated-error"
sourceHash: "286f7dd76e67ec4153bcc0b520a86a82cd9e3f97f6b45fc825449a1c19c7546f"
---

无法根据输入生成转录文本时会发生此错误。

## 属性 {#properties}

- `responses`：转录模型响应元数据的数组（构造函数中必填）。
- `cause`：流式转录在未生成转录文本的情况下结束前，流中报告的供应商错误（如果有，可选）。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_NoTranscriptGeneratedError` 的实例：

```typescript
import { NoTranscriptGeneratedError } from 'ai';

if (NoTranscriptGeneratedError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_NoVideoGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-video-generated-error/)：了解如何修复 AI_NoVideoGeneratedError。
- [AI_RetryError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-retry-error/)：了解如何修复 AI_RetryError。
- [AI_StreamProviderError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-stream-provider-error/)：了解如何处理 AI_StreamProviderError。
- [AI_TooManyEmbeddingValuesForCallError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-too-many-embedding-values-for-call-error/)：了解如何修复 AI_TooManyEmbeddingValuesForCallError。
