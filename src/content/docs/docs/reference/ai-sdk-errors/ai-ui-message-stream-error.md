---
title: "AI_UIMessageStreamError"
slug: "docs/reference/ai-sdk-errors/ai-ui-message-stream-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-ui-message-stream-error"
sourceHash: "843642d288ca176461fa4920a900aec756e1a6f8e2d6a680b4f2998831060ded"
---

UI 消息流报告错误，或包含无效或顺序错误的 chunk 时，会发生此错误。

常见原因：

- 在补全数据流中收到 `error` chunk。
- 在未先收到 `text-start` chunk 的情况下收到 `text-delta` chunk。
- 在未先收到 `text-start` chunk 的情况下收到 `text-end` chunk。
- 在未先收到 `reasoning-start` chunk 的情况下收到 `reasoning-delta` chunk。
- 在未先收到 `reasoning-start` chunk 的情况下收到 `reasoning-end` chunk。
- 在未先收到 `tool-input-start` chunk 的情况下收到 `tool-input-delta` chunk。
- 尝试访问不存在的工具调用。

当上游请求在**尚未流式传输任何 token 之前**失败，而自定义传输尝试在没有正确 start chunk 的情况下向 UI 流写入一条内联错误消息时，通常会出现此错误。

## 属性 {#properties}

- `chunkType`：导致错误的 chunk 类型（例如 `text-delta`、`reasoning-end`、`tool-input-delta`）。
- `chunkId`：与失败 chunk 关联的 ID（片段 ID 或 toolCallId）。对于没有 ID 的 chunk，例如补全流的 `error` chunk，此值为空字符串。
- `message`：包含问题详情的错误消息。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_UIMessageStreamError` 的实例：

```typescript
import { UIMessageStreamError } from 'ai';

if (UIMessageStreamError.isInstance(error)) {
  console.log('Chunk type:', error.chunkType);
  console.log('Chunk ID:', error.chunkId);
  // Handle the error
}
```

## 常见解决方案 {#common-solutions}

1. **确保 chunk 顺序正确**：对于同一个 ID，在发送任何 `*-delta` 或 `*-end` chunk 之前，务必先发送一个 `*-start` chunk：

   ```typescript
   // Correct order
   writer.write({ type: 'text-start', id: 'my-text' });
   writer.write({ type: 'text-delta', id: 'my-text', delta: 'Hello' });
   writer.write({ type: 'text-end', id: 'my-text' });
   ```

2. **验证 ID 匹配**：确保 `*-delta` 和 `*-end` chunk 中使用的 `id` 与对应 `*-start` chunk 中使用的 `id` 一致。

3. **正确处理错误路径**：在自定义传输中写入错误消息时，务必发出完整的 start/delta/end 序列：

   ```typescript
   // When handling errors in custom transports
   writer.write({ type: 'text-start', id: errorId });
   writer.write({
     type: 'text-delta',
     id: errorId,
     delta: 'Request failed...',
   });
   writer.write({ type: 'text-end', id: errorId });
   ```

4. **检查流生产者逻辑**：检查流式传输实现，确保 chunk 按正确顺序发送，尤其是在处理并发操作或合并流时。

## 延伸阅读 {#ai-sdk-read-more}

- [AI SDK 错误](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/)：AI SDK 错误类和类型化错误处理的参考文档。
- [AI_APICallError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-api-call-error/)：了解如何修复 AI_APICallError。
- [AI_DecisionRefusalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-decision-refusal-error/)：识别模型拒绝回答的决策问题。
- [AI_DecisionUnsupportedQuestionTypeError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-decision-unsupported-question-type-error/)：识别模型不支持的决策问题类型。
