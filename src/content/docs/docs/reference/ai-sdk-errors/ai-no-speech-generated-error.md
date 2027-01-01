---
title: "AI_NoSpeechGeneratedError"
slug: "docs/reference/ai-sdk-errors/ai-no-speech-generated-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-no-speech-generated-error"
sourceHash: "a21d96ed1599a0ff14916daa00072a6833e01829dceeddaab3d9d7cad6c0c200"
---

无法根据输入生成音频时会发生此错误。

## 属性 {#properties}

- `responses`：语音模型响应元数据数组（构造函数中必填）。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_NoSpeechGeneratedError` 的实例：

```typescript
import { NoSpeechGeneratedError } from 'ai';

if (NoSpeechGeneratedError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_NoSuchProviderError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-provider-error/)：了解如何修复 AI_NoSuchProviderError。
- [AI_NoSuchProviderReferenceError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-provider-reference-error/)：了解如何修复 AI_NoSuchProviderReferenceError。
- [AI_NoSuchToolError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-tool-error/)：了解如何修复 AI_NoSuchToolError。
- [AI_NoTranscriptGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-transcript-generated-error/)：了解如何修复 AI_NoTranscriptGeneratedError。
