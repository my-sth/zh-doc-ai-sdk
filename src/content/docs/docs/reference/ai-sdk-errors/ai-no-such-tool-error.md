---
title: "AI_NoSuchToolError"
slug: "docs/reference/ai-sdk-errors/ai-no-such-tool-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-no-such-tool-error"
sourceHash: "e62ffa9a2a3d04aa95b808fd8afd0a4d02e55bf32fc400c0f3691d66b3047849"
---

模型尝试调用不可用的工具时会发生此错误。

## 属性 {#properties}

- `toolName`：未找到的工具的名称。
- `availableTools`：可用工具名称的数组（可选）。
- `message`：错误消息（可选，根据 `toolName` 和 `availableTools` 自动生成）。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_NoSuchToolError` 的实例：

```typescript
import { NoSuchToolError } from 'ai';

if (NoSuchToolError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_NoTranslationGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-translation-generated-error/)：了解如何修复 AI_NoTranslationGeneratedError。
- [AI_NoVideoGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-video-generated-error/)：了解如何修复 AI_NoVideoGeneratedError。
- [AI_RetryError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-retry-error/)：了解如何修复 AI_RetryError。
- [AI_StreamProviderError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-stream-provider-error/)：了解如何处理 AI_StreamProviderError。
