---
title: "useChat 中重复的助手消息"
slug: "docs/troubleshooting/repeated-assistant-messages"
original: "https://ai-sdk.dev/docs/troubleshooting/repeated-assistant-messages"
sourceHash: "d2568a74f758efcf51c42e95bb6830cb7a9f2bedf545f5b840b4c439eabdde46"
---

## 问题 {#issue}

客户端使用 `useChat`、服务端使用 `streamText` 时，UI 中助手消息出现重复：同时显示上一条消息和新消息，或多次显示同一条消息。在使用工具调用或复杂消息流程时可能发生此问题。

```tsx
// Server-side code that may experience assistant message duplication on the client
export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: 'openai/gpt-6-luna',
    messages: await convertToModelMessages(messages),
    tools: {
      weather: {
        description: 'Get the weather for a location',
        inputSchema: z.object({
          location: z.string(),
        }),
        execute: async ({ location }) => {
          return { temperature: 72, condition: 'sunny' };
        },
      },
    },
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

## 背景 {#background}

出现重复是因为 UI 消息流为每条新消息生成新的消息 ID。

## 解决方案 {#solution}

通过 `originalMessages` 选项，将原始消息数组传入 `toUIMessageStream`。传入 `originalMessages` 后，辅助函数可以复用已有的消息 ID，而不是生成新 ID，确保客户端正确更新已有消息，而不是创建重复消息。

```tsx
export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: 'openai/gpt-6-luna',
    messages: await convertToModelMessages(messages),
    tools: {
      weather: {
        description: 'Get the weather for a location',
        inputSchema: z.object({
          location: z.string(),
        }),
        execute: async ({ location }) => {
          return { temperature: 72, condition: 'sunny' };
        },
      },
    },
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({
      stream: result.stream,
      originalMessages: messages, // Pass the original messages here
      generateMessageId: generateId,
      onEnd: ({ messages }) => {
        saveChat({ id, messages });
      },
    }),
  });
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [结合结构化输出的工具调用](/zh-doc-ai-sdk/docs/troubleshooting/tool-calling-with-structured-outputs/)：排查工具调用与结构化输出生成相结合时的问题。
- [中止与可恢复流](/zh-doc-ai-sdk/docs/troubleshooting/abort-breaks-resumable-streams/)：排查可恢复流的中止及停止行为。
- [streamText 静默失败](/zh-doc-ai-sdk/docs/troubleshooting/stream-text-not-working/)：排查 streamText 函数不工作相关的错误。
- [显示流式传输状态但未出现文本](/zh-doc-ai-sdk/docs/troubleshooting/streaming-status-delay/)：为什么 useChat 显示 “streaming” 状态却没有可见内容。
