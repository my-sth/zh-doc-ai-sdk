---
title: "AI_NoContentGeneratedError"
slug: "docs/reference/ai-sdk-errors/ai-no-content-generated-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-no-content-generated-error"
sourceHash: "6e9b122282730de959f8478d961d2f87c3b18300d0bd6174db037cd1828a8e80"
---

AI 供应商未能生成内容时会发生此错误。

## 属性 {#properties}

- `message`：错误消息（可选，默认为 `'No content generated.'`）。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_NoContentGeneratedError` 的实例：

```typescript
import { NoContentGeneratedError } from 'ai';

if (NoContentGeneratedError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_NoObjectGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-object-generated-error/)：了解如何修复 AI_NoObjectGeneratedError。
- [AI_NoOutputGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-output-generated-error/)：了解如何修复 AI_NoOutputGeneratedError。
- [AI_NoSpeechGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-speech-generated-error/)：了解如何修复 AI_NoSpeechGeneratedError。
- [AI_NoSuchModelError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-model-error/)：了解如何修复 AI_NoSuchModelError。
