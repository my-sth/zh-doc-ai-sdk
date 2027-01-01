---
title: "AI_ToolCallNotFoundForApprovalError"
slug: "docs/reference/ai-sdk-errors/ai-tool-call-not-found-for-approval-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-tool-call-not-found-for-approval-error"
sourceHash: "3ca3535aa0825aff0bd078e0329f17b0179683f187622b9edef9c17b26107eec"
---

当工具审批请求引用了未找到的工具调用时，会发生此错误。例如处理供应商发出的审批请求（如 MCP 流程）时，所引用的工具调用 ID 不存在，就可能出现这种情况。

## 属性 {#properties}

- `toolCallId`：未找到的工具调用 ID。
- `approvalId`：审批请求的 ID。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_ToolCallNotFoundForApprovalError` 的实例：

```typescript
import { ToolCallNotFoundForApprovalError } from 'ai';

if (ToolCallNotFoundForApprovalError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [ToolChoiceViolationError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-choice-violation-error/)：了解如何修复 AI SDK ToolChoiceViolationError。
- [AI_TypeValidationError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-type-validation-error/)：了解如何修复 AI_TypeValidationError。
- [AI_UIMessageStreamError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-ui-message-stream-error/)：了解如何修复 AI_UIMessageStreamError。
- [AI_UnsupportedFunctionalityError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-unsupported-functionality-error/)：了解如何修复 AI_UnsupportedFunctionalityError。
