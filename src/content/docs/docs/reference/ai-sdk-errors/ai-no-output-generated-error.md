---
title: "AI_NoOutputGeneratedError"
slug: "docs/reference/ai-sdk-errors/ai-no-output-generated-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-no-output-generated-error"
sourceHash: "f4cc8a530affb1859ca59b784fb1ac6ddc66994a5f701a238f81700d50d82720"
---

当没有生成 LLM 输出时（例如由于错误），会抛出此错误。

对于 `generateText`，如果结果不包含输出，访问 `result.output` 时就会抛出此错误。例如，最后一步不是以 `stop` 原因结束，而是以 `tool-calls` 结束时，就可能发生此情况。`output` 属性是 getter，因此对它进行解构也会触发此访问。

## 属性 {#properties}

- `message`：错误消息（可选，默认为 `'No output generated.'`）。
- `cause`：导致未生成输出的底层错误（可选）。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_NoOutputGeneratedError` 的实例：

```typescript
import { NoOutputGeneratedError } from 'ai';

if (NoOutputGeneratedError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_NoSuchModelError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-model-error/)：了解如何修复 AI_NoSuchModelError。
- [AI_NoSuchProviderError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-provider-error/)：了解如何修复 AI_NoSuchProviderError。
- [AI_NoSuchProviderReferenceError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-provider-reference-error/)：了解如何修复 AI_NoSuchProviderReferenceError。
- [AI_NoSuchToolError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-tool-error/)：了解如何修复 AI_NoSuchToolError。
