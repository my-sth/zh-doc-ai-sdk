---
title: "AI_NoObjectGeneratedError"
slug: "docs/reference/ai-sdk-errors/ai-no-object-generated-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-no-object-generated-error"
sourceHash: "f0bf4966311c1d13a31d4876e9beceb6c7f66cef04aec2b7edc5df01188cab63"
---

AI 供应商未能生成可以解析且符合 Schema 的对象时，会发生此错误。可能有以下原因：

- 模型未能生成响应。
- 模型生成的响应无法解析。
- 模型生成的响应无法通过 Schema 校验。

## 属性 {#properties}

- `message`：错误消息（可选，默认为 `'No object generated.'`）。
- `text`：模型生成的文本。根据对象生成模式，它可以是原始文本或工具调用文本（可选）。
- `response`：语言模型的响应元数据，包括响应 ID、时间戳和模型（构造函数中必填）。
- `usage`：请求的 token 用量（构造函数中必填）。
- `finishReason`：请求结束的原因。例如模型生成 token 数达到上限时，结束原因为 `'length'`，这可能导致 JSON 解析错误（构造函数中必填）。
- `cause`：错误原因（例如 JSON 解析错误）。可以利用它进行更详细的错误处理（可选）。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_NoObjectGeneratedError` 的实例：

```typescript
import { generateText, NoObjectGeneratedError, Output } from 'ai';

try {
  await generateText({ model, output: Output.object({ schema }), prompt });
} catch (error) {
  if (NoObjectGeneratedError.isInstance(error)) {
    console.log('NoObjectGeneratedError');
    console.log('Cause:', error.cause);
    console.log('Text:', error.text);
    console.log('Response:', error.response);
    console.log('Usage:', error.usage);
    console.log('Finish Reason:', error.finishReason);
  }
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_NoSpeechGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-speech-generated-error/)：了解如何修复 AI_NoSpeechGeneratedError。
- [AI_NoSuchModelError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-model-error/)：了解如何修复 AI_NoSuchModelError。
- [AI_NoSuchProviderError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-provider-error/)：了解如何修复 AI_NoSuchProviderError。
- [AI_NoSuchProviderReferenceError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-provider-reference-error/)：了解如何修复 AI_NoSuchProviderReferenceError。
