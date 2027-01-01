---
title: "AI_InvalidToolApprovalError"
slug: "docs/reference/ai-sdk-errors/ai-invalid-tool-approval-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-invalid-tool-approval-error"
sourceHash: "181991f227c1636be4ce8cdfd3b48f4ae9e5a5554b9003b54913ac434340a752"
---

当工具审批响应引用未知的 `approvalId` 时会发生此错误。消息历史中未找到匹配的 `tool-approval-request`。

## 属性 {#properties}

- `approvalId`：未找到的审批 ID。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_InvalidToolApprovalError` 的实例：

```typescript
import { InvalidToolApprovalError } from 'ai';

if (InvalidToolApprovalError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_InvalidToolInputError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-input-error/)：了解如何修复 AI_InvalidToolInputError。
- [AI_JSONParseError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-json-parse-error/)：了解如何修复 AI_JSONParseError。
- [AI_LoadAPIKeyError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-load-api-key-error/)：了解如何修复 AI_LoadAPIKeyError。
- [AI_LoadSettingError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-load-setting-error/)：了解如何修复 AI_LoadSettingError。
