---
title: "AI_InvalidPromptError"
slug: "docs/reference/ai-sdk-errors/ai-invalid-prompt-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-invalid-prompt-error"
sourceHash: "30abecc44c6fa2910bd91bf98ee155a3f114166c9c44fe98be3d66a0704e3303"
---

提供的提示词无效时会发生此错误。

## 可能的原因 {#potential-causes}

### `prompt` 或 `messages` 中的系统消息 {#system-messages-in-prompt-or-messages}

为降低提示词注入风险，AI SDK 函数会拒绝 `prompt` 或 `messages` 字段中的系统消息。应通过 `instructions` 选项传入系统指令：

```typescript
import { generateText } from 'ai';

const result = await generateText({
  // ...
  instructions: 'You are a helpful assistant.',
  messages,
});
```

如果系统消息来自可信来源，可以设置 `allowSystemInMessages: true` 来允许它们。

### 空消息 {#empty-messages}

`messages` 数组（或以数组形式提供的 `prompt`）必须至少包含一条消息。

### 供应商特有的提示词要求 {#provider-specific-prompt-requirements}

某些供应商会在提示词无法用其 API 表达时抛出此错误，例如助手前缀消息不是最后一条消息，或某个消息片段组合使用了供应商不支持的选项。错误消息会描述未满足的供应商要求。

AI SDK 函数在运行时不会校验 `ModelMessage` 对象的结构。如果消息来自不可信来源，请先对其进行校验，再传给 AI SDK 函数。参见 [`ModelMessage`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/model-message/)。

## 属性 {#properties}

- `prompt`：无效的提示词值。
- `message`：错误消息（构造函数中必填）。
- `cause`：错误原因（可选）。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_InvalidPromptError` 的实例：

```typescript
import { InvalidPromptError } from 'ai';

if (InvalidPromptError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_InvalidToolApprovalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-approval-error/)：了解如何修复 AI_InvalidToolApprovalError。
- [AI_InvalidToolApprovalSignatureError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-approval-signature-error/)：了解如何修复 AI_InvalidToolApprovalSignatureError。
- [AI_InvalidToolInputError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-input-error/)：了解如何修复 AI_InvalidToolInputError。
- [AI_JSONParseError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-json-parse-error/)：了解如何修复 AI_JSONParseError。
