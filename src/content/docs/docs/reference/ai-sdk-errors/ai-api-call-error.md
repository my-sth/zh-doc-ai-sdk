---
title: "AI_APICallError"
slug: "docs/reference/ai-sdk-errors/ai-api-call-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-api-call-error"
sourceHash: "9ea0be617a42161832d2cb6e39dfe275ab205f60e0a4d093a0fcd73be4a00515"
---

API 调用失败时会发生此错误。

## 属性 {#properties}

- `url`：失败的 API 请求 URL。
- `requestBodyValues`：发送给 API 的请求体中的值。
- `statusCode`：API 返回的 HTTP 状态码（可选）。
- `responseHeaders`：API 返回的响应头（可选）。
- `responseBody`：API 返回的响应体（可选）。
- `isRetryable`：根据状态码判断请求能否重试。
- `data`：与该错误相关的任何附加数据（可选）。
- `cause`：导致 API 调用失败的底层错误（可选）。

为 AI SDK UI 的聊天传输或补全请求创建此错误时，`requestBodyValues` 为 `undefined`，因此提示词和消息不会被复制到面向客户端的错误对象中。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否是 `AI_APICallError` 的实例：

```typescript
import { APICallError } from 'ai';

if (APICallError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_DecisionUnsupportedQuestionTypeError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-decision-unsupported-question-type-error/)：识别模型不支持的决策问题类型。
- [AI_DownloadError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-download-error/)：了解如何修复 AI_DownloadError。
- [AI_EmptyResponseBodyError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-empty-response-body-error/)：了解如何修复 AI_EmptyResponseBodyError。
- [AI_ExtractionRefusalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-extraction-refusal-error/)：识别模型拒绝提取的字段。
