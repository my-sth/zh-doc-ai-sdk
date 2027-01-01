---
title: "将 AI SDK 4.1 升级到 4.2"
slug: "docs/migration-guides/migration-guide-4-2"
original: "https://ai-sdk.dev/docs/migration-guides/migration-guide-4-2"
sourceHash: "74da21e999c175068520ed838abb13efad32ce44a4543705680c3048e8bb26e4"
---

查看 [AI SDK 4.2 发布博客](https://vercel.com/blog/ai-sdk-4-2)，了解此次发布的更多信息。

本指南将帮助你升级到 AI SDK 4.2。

## 稳定 API {#stable-apis}

以下 API 已进入稳定阶段，不再带有 `experimental_` 前缀：

- `customProvider`
- `providerOptions`（供应商特有输入，由 `providerMetadata` 重命名而来）
- `providerMetadata`（用于供应商特有输出）
- `streamText` 的 `toolCallStreaming` 选项

## 依赖版本 {#dependency-versions}

AI SDK 要求安装 `zod` 依赖，且该依赖不是可选的，版本为 `^3.23.8`。

## UI 消息片段 {#ui-message-parts}

在 AI SDK 4.2 中，我们重新设计了 `useChat` 处理模型输出的方式，引入了消息片段和多步骤机制。这是一项重要改进，可简化 UI 中复杂、多模态 AI 响应的渲染。

### 有哪些变化 {#whats-changed}

包含工具调用的助手消息现在会合并成一条包含多个片段的消息，而不是每个步骤创建一条独立消息。这项变更对应 AI 应用中的两个重要发展：

1. **多样的输出类型**：模型不再只生成文本，还会生成推理步骤、来源和工具调用。
2. **交错的输出**：在多步骤 Agent 场景中，这些不同类型的输出经常交错出现。

### 新方式的优势 {#benefits-of-the-new-approach}

此前，`useChat` 分开存储不同类型的输出。当这些元素在响应中交错出现时，UI 很难保持正确的顺序；有工具调用时，还会产生多条连续的助手消息。例如：

```javascript
message.content = "Final answer: 42";
message.reasoning = "First I'll calculate X, then Y...";
message.toolInvocations = [{toolName: "calculator", args: {...}}];
```

这种结构存在局限性。新的消息片段方案使用有序数组取代各自独立的属性，准确保留输出顺序：

```javascript
message.parts = [
  { type: "text", text: "Final answer: 42" },
  { type: "reasoning", reasoning: "First I'll calculate X, then Y..." },
  { type: "tool-invocation", toolInvocation: { toolName: "calculator", args: {...} } },
];
```

### 迁移 {#migration}

使用旧消息格式的现有应用需要更新 UI 组件，以处理新的 `parts` 数组。为保持向后兼容，旧格式中的字段仍然可用，但我们建议迁移到新格式，以便更好地支持多模态、多步骤交互。

可以按以下方式使用 `useChat` Hook 与新的消息片段：

```javascript
function Chat() {
  const { messages } = useChat();
  return (
    <div>
      {messages.map(message =>
        message.parts.map((part, i) => {
          switch (part.type) {
            case 'text':
              return <p key={i}>{part.text}</p>;
            case 'source':
              return <p key={i}>{part.source.url}</p>;
            case 'reasoning':
              return <div key={i}>{part.reasoning}</div>;
            case 'tool-invocation':
              return <div key={i}>{part.toolInvocation.toolName}</div>;
            case 'file':
              return (
                <img
                  key={i}
                  src={`data:${part.mediaType};base64,${part.data}`}
                />
              );
          }
        }),
      )}
    </div>
  );
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [将 AI SDK 3.4 升级到 4.0](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-4-0/)：了解如何从 AI SDK 3.4 升级到 4.0。
- [将 AI SDK 3.3 升级到 3.4](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-3-4/)：了解如何从 AI SDK 3.3 升级到 3.4。
- [将 AI SDK 3.2 升级到 3.3](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-3-3/)：了解如何从 AI SDK 3.2 升级到 3.3。
- [将 AI SDK 3.1 升级到 3.2](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-3-2/)：了解如何从 AI SDK 3.1 升级到 3.2。
