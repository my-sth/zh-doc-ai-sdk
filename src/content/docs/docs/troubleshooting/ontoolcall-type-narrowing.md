---
title: "onToolCall 的类型错误"
slug: "docs/troubleshooting/ontoolcall-type-narrowing"
original: "https://ai-sdk.dev/docs/troubleshooting/ontoolcall-type-narrowing"
sourceHash: "d29df09670e310455643fe0d5283f3c2bd41c81ac3f0ae38631068fb4b89ba01"
---

在 TypeScript 中使用 `onToolCall` 回调时，如果尝试将工具属性直接传给 `addToolOutput`，可能遇到类型错误。

## 问题 {#problem}

同时使用静态工具和动态工具时，TypeScript 无法自动收窄 `toolCall.toolName` 的类型，导致类型错误：

```tsx
// ❌ This causes a TypeScript error
const { messages, sendMessage, addToolOutput } = useChat({
  async onToolCall({ toolCall }) {
    addToolOutput({
      tool: toolCall.toolName, // Type 'string' is not assignable to type '"yourTool" | "yourOtherTool"'
      toolCallId: toolCall.toolCallId,
      output: someOutput,
    });
  },
});
```

发生错误的原因是：

- 静态工具的名称具有特定的字面量类型（例如 `"getWeatherInformation"`）。
- 动态工具的 `toolName` 为通用 `string` 类型。
- TypeScript 无法保证 `toolCall.toolName` 与你的具体工具名称匹配。

## 解决方案 {#solution}

先检查工具是否为动态工具，以实现正确的类型收窄：

```tsx
// ✅ Correct approach with type narrowing
const { messages, sendMessage, addToolOutput } = useChat({
  async onToolCall({ toolCall }) {
    // Check if it's a dynamic tool first
    if (toolCall.dynamic) {
      return;
    }

    // Now TypeScript knows this is a static tool with the correct type
    addToolOutput({
      tool: toolCall.toolName, // No type error!
      toolCallId: toolCall.toolCallId,
      output: someOutput,
    });
  },
});
```

如果仍在使用已弃用的 `addToolResult` 方法，该方案同样适用。考虑迁移到 `addToolOutput` 以与最新 API 保持一致。

## 相关内容 {#related}

- [聊天机器人使用工具](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-tool-usage/)
- [动态工具](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/dynamic-tool/)
- [useChat 参考文档](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/)
