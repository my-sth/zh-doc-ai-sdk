---
title: "AI_StreamProviderError"
slug: "docs/reference/ai-sdk-errors/ai-stream-provider-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-stream-provider-error"
sourceHash: "842857d3243d50f9f968240022a25d0ecf8a59b2ff43a589334298fe14c54f08"
---

此错误表示模型响应流开始后，供应商报告的格式正确的错误事件。AI SDK 在流式错误片段以及诸如 `streamText` 的 `onError` 回调中暴露它。

## 属性 {#properties}

- `message`：供应商的错误消息。
- `type`：供应商定义的错误类型（可选）。
- `code`：字符串或数字形式的供应商定义的错误代码（可选）。
- `statusCode`：供应商元数据提供或可据其推断的等效 HTTP 状态码（可选）。
- `isRetryable`：重试模型调用是否可能成功。
- `data`：原始供应商错误载荷（可选）。
- `cause`：导致失败的底层错误（可选）。

`isRetryable` 只是用于分类是否可重试，并不表示自动重试。流中可能已经包含部分输出，因此应用程序应在发起另一次模型调用前，决定是丢弃、替换还是保留这些输出。

## 检查此错误 {#checking-for-this-error}

使用 `StreamProviderError.isInstance` 检查，即使存在多个版本的 AI SDK 也能正确识别：

```typescript
import { StreamProviderError, streamText } from 'ai';

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Write a vegetarian lasagna recipe for 4 people.',
  onError: ({ error }) => {
    if (StreamProviderError.isInstance(error) && error.isRetryable) {
      // Schedule an application-managed retry.
    }
  },
});
```

供应商可能不包含足够的元数据来确定状态码。在这种情况下，`statusCode` 为 `undefined`，并且会采用保守的可重试性分类。特定供应商的状态码与重试映射由其适配器提供，而不是根据任意供应商错误类型或错误代码的子字符串推断。供应商的 `type` 和 `code` 值会分别保留，即使某个数字代码同时被用于确定 `statusCode`。已经是 `Error` 实例的错误，以及格式错误或未知的供应商值，均保持原样。

## 延伸阅读 {#ai-sdk-read-more}

- [AI_ToolCallNotFoundForApprovalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-call-not-found-for-approval-error/)：了解如何修复 AI_ToolCallNotFoundForApprovalError。
- [ToolCallRepairError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-call-repair-error/)：了解如何修复 AI SDK ToolCallRepairError。
- [ToolChoiceViolationError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-choice-violation-error/)：了解如何修复 AI SDK ToolChoiceViolationError。
- [AI_TypeValidationError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-type-validation-error/)：了解如何修复 AI_TypeValidationError。
