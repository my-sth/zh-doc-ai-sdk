---
title: "ToolChoiceViolationError"
slug: "docs/reference/ai-sdk-errors/ai-tool-choice-violation-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-tool-choice-violation-error"
sourceHash: "cead88a7cbc3c212232923eb9980e538aa2dca1fcda6261dbf948df63be67763"
---

当 `generateText` 或 `streamText` 的响应不满足强制工具选择要求时，会发生此错误。当 `toolChoice` 设置为 `'none'` 但响应包含工具调用、设置为 `'required'` 却没有生成结构化工具调用，或明确选择的工具没有被调用时，都会抛出此错误。使用 `streamText` 时，错误会在流中发出。选择 `'none'` 时返回的工具调用不会被执行。

该错误不会自动将文本或推理解释为可执行的工具调用。允许工具调用时，可以检查 `content` 实现主动启用的恢复流程，包括在执行任何恢复得到的调用之前进行 Schema 校验。

## 属性 {#properties}

- `toolChoice`：响应未满足的实际生效的工具选择要求。
- `finishReason`：模型结束生成响应的原因。
- `provider`：返回响应的供应商。
- `modelId`：返回响应的模型。
- `content`：模型返回的规范化内容。
- `message`：错误消息。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `ToolChoiceViolationError` 的实例：

```typescript
import { ToolChoiceViolationError } from 'ai';

if (
  ToolChoiceViolationError.isInstance(error) &&
  error.toolChoice.type !== 'none'
) {
  const serializedCall = error.content.find(part => part.type === 'text')?.text;

  // Parse and validate serializedCall before treating it as a tool call.
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_UIMessageStreamError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-ui-message-stream-error/)：了解如何修复 AI_UIMessageStreamError。
- [AI_UnsupportedFunctionalityError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-unsupported-functionality-error/)：了解如何修复 AI_UnsupportedFunctionalityError。
- [AI SDK 错误](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/)：AI SDK 错误类和类型化错误处理的参考文档。
- [AI_APICallError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-api-call-error/)：了解如何修复 AI_APICallError。
