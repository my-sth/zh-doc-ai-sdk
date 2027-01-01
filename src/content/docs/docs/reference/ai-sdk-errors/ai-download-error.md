---
title: "AI_DownloadError"
slug: "docs/reference/ai-sdk-errors/ai-download-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-download-error"
sourceHash: "ebc9a8ef6365aa87de15d0dfd309e7c621c1bd5ee88e42e58b0da579d8a8cf14"
---

下载失败时会发生此错误。

## 属性 {#properties}

- `url`：下载失败的 URL。
- `statusCode`：服务器返回的 HTTP 状态码（可选）。
- `statusText`：服务器返回的 HTTP 状态文本（可选）。
- `cause`：导致下载失败的底层错误（可选）。
- `message`：包含下载失败详情的错误消息（可选，自动生成）。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_DownloadError` 的实例：

```typescript
import { DownloadError } from 'ai';

if (DownloadError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_ExtractionRefusalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-extraction-refusal-error/)：识别模型拒绝提取的字段。
- [AI_ExtractionUnsupportedFieldTypeError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-extraction-unsupported-field-type-error/)：识别模型不支持的提取字段类型。
- [AI_InvalidArgumentError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-argument-error/)：了解如何修复 AI_InvalidArgumentError。
- [AI_InvalidDataContentError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-data-content-error/)：如何修复 AI_InvalidDataContentError。
