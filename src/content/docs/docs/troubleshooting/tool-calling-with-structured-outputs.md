---
title: "工具调用与结构化输出"
slug: "docs/troubleshooting/tool-calling-with-structured-outputs"
original: "https://ai-sdk.dev/docs/troubleshooting/tool-calling-with-structured-outputs"
sourceHash: "ce3dce10820527921e8a39365df65771b0a91a12185d196a631fef57f45313e6"
---

## 问题 {#issue}

你可能希望将工具调用与结构化输出生成结合使用。

## 背景 {#background}

要将工具调用与结构化输出结合使用，请使用带有 `output` 选项的 `generateText` 或 `streamText`。

**重要：** 将 `output` 与工具调用结合使用时，生成结构化输出会被计为执行流程中的额外一个步骤。

## 解决方案 {#solution}

将 `output` 与工具调用结合使用时，请调整 `stopWhen` 条件，将生成结构化输出所需的额外步骤考虑在内：

```tsx
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  output: Output.object({
    schema: z.object({
      summary: z.string(),
      sentiment: z.enum(['positive', 'neutral', 'negative']),
    }),
  }),
  tools: {
    analyze: tool({
      description: 'Analyze data',
      inputSchema: z.object({
        data: z.string(),
      }),
      execute: async ({ data }) => {
        return { result: 'analyzed' };
      }),
    },
  },
  // Add at least 1 to your intended step count to account for structured output
  stopWhen: isStepCount(3), // Now accounts for: tool call + tool result + structured output
  prompt: 'Analyze the data and provide a summary',
});
```

有关在 `generateText` 和 `streamText` 中使用结构化输出的更多信息，请参阅[生成结构化数据](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-structured-data/#generating-structured-outputs)。

## 延伸阅读 {#ai-sdk-read-more}

- [streamText 静默失败](/zh-doc-ai-sdk/docs/troubleshooting/stream-text-not-working/)：排查 streamText 函数无法正常工作的问题。
- [显示流式传输状态但没有文本](/zh-doc-ai-sdk/docs/troubleshooting/streaming-status-delay/)：了解 useChat 为什么显示 streaming 状态却没有可见内容。
- [useChat 中的 body 值过期](/zh-doc-ai-sdk/docs/troubleshooting/use-chat-stale-body-data/)：排查通过 useChat 的 body 参数传递信息时值过期的问题。
- [onToolCall 类型错误](/zh-doc-ai-sdk/docs/troubleshooting/ontoolcall-type-narrowing/)：如何处理使用 onToolCall 回调时的 TypeScript 类型错误。
