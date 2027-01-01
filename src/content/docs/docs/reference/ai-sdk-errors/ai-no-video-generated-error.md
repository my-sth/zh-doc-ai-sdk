---
title: "AI_NoVideoGeneratedError"
slug: "docs/reference/ai-sdk-errors/ai-no-video-generated-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-no-video-generated-error"
sourceHash: "30d095e6401f3bb96eb97aaed1d280b5e88aa199b70e3d16ba597c9b49fba1af"
---

AI 供应商未能生成视频时会发生此错误。可能有以下原因：

- 模型未能生成响应。
- 模型生成了无效响应。

## 属性 {#properties}

- `message`：错误消息（可选，默认为 `'No video generated.'`）。
- `responses`：视频模型的响应元数据，包括时间戳、模型和响应头（可选）。
- `cause`：错误原因。可以利用它进行更详细的错误处理（可选）。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_NoVideoGeneratedError` 的实例：

```typescript
import {
  experimental_generateVideo as generateVideo,
  NoVideoGeneratedError,
} from 'ai';

try {
  await generateVideo({ model, prompt });
} catch (error) {
  if (NoVideoGeneratedError.isInstance(error)) {
    console.log('NoVideoGeneratedError');
    console.log('Cause:', error.cause);
    console.log('Responses:', error.responses);
  }
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_StreamProviderError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-stream-provider-error/)：了解如何处理 AI_StreamProviderError。
- [AI_TooManyEmbeddingValuesForCallError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-too-many-embedding-values-for-call-error/)：了解如何修复 AI_TooManyEmbeddingValuesForCallError。
- [AI_ToolCallNotFoundForApprovalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-call-not-found-for-approval-error/)：了解如何修复 AI_ToolCallNotFoundForApprovalError。
- [ToolCallRepairError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-call-repair-error/)：了解如何修复 AI SDK ToolCallRepairError。
