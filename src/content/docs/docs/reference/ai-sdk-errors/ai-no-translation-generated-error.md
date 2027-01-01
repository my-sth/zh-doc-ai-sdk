---
title: "AI_NoTranslationGeneratedError"
slug: "docs/reference/ai-sdk-errors/ai-no-translation-generated-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-no-translation-generated-error"
sourceHash: "f6c7dd2659b9455840a4b1c2cf7a29ed14a2fdf20b70589b571e3724e9970151"
---

无法根据输入音频生成翻译时会发生此错误：未发出任何 `audio` 片段且最终输出文本为空，或者流结束时没有 finish 事件。

## 属性 {#properties}

- `response`：语音翻译模型的响应元数据（构造函数中必填）。
- `cause`：流式翻译在未生成翻译的情况下结束前，流中报告的供应商错误（如果有，可选）。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_NoTranslationGeneratedError` 的实例：

```typescript
import { NoTranslationGeneratedError } from 'ai';

if (NoTranslationGeneratedError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_RetryError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-retry-error/)：了解如何修复 AI_RetryError。
- [AI_StreamProviderError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-stream-provider-error/)：了解如何处理 AI_StreamProviderError。
- [AI_TooManyEmbeddingValuesForCallError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-too-many-embedding-values-for-call-error/)：了解如何修复 AI_TooManyEmbeddingValuesForCallError。
- [AI_ToolCallNotFoundForApprovalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-call-not-found-for-approval-error/)：了解如何修复 AI_ToolCallNotFoundForApprovalError。
