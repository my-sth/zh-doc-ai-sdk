---
title: "读取 UIMessage 流"
slug: "docs/ai-sdk-ui/reading-ui-message-streams"
original: "https://ai-sdk.dev/docs/ai-sdk-ui/reading-ui-message-streams"
sourceHash: "8c47fc09a35057cd4748392dfa8f941fd91fcb03cc7cba825112ef0eb8388228"
---

`UIMessage` 流不仅适用于传统聊天场景。你还可以使用它们构建终端 UI、进行客户端自定义流式处理，或者用于 React Server Components（RSC）。

`readUIMessageStream` 辅助函数将由 `UIMessageChunk` 对象组成的流转换为由 `UIMessage` 对象组成的 `AsyncIterableStream`，从而让你可以在消息构建过程中处理消息。

## 基本用法 {#basic-usage}

```tsx
import { readUIMessageStream, streamText, toUIMessageStream } from 'ai';

async function main() {
  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    prompt: 'Write a short story about a robot.',
  });

  for await (const uiMessage of readUIMessageStream({
    stream: toUIMessageStream({ stream: result.stream }),
  })) {
    console.log('Current message state:', uiMessage);
  }
}
```

## 集成工具调用 {#tool-calls-integration}

处理包含工具调用的流式响应：

```tsx
import { readUIMessageStream, streamText, toUIMessageStream, tool } from 'ai';
import { z } from 'zod';

async function handleToolCalls() {
  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    tools: {
      weather: tool({
        description: 'Get the weather in a location',
        inputSchema: z.object({
          location: z.string().describe('The location to get the weather for'),
        }),
        execute: ({ location }) => ({
          location,
          temperature: 72 + Math.floor(Math.random() * 21) - 10,
        }),
      }),
    },
    prompt: 'What is the weather in Tokyo?',
  });

  for await (const uiMessage of readUIMessageStream({
    stream: toUIMessageStream({ stream: result.stream }),
  })) {
    // Handle different part types
    uiMessage.parts.forEach(part => {
      switch (part.type) {
        case 'text':
          console.log('Text:', part.text);
          break;
        case 'tool-call':
          console.log('Tool called:', part.toolName, 'with args:', part.args);
          break;
        case 'tool-result':
          console.log('Tool result:', part.result);
          break;
      }
    });
  }
}
```

## 恢复会话 {#resuming-conversations}

从之前的消息状态恢复流式传输：

```tsx
import { readUIMessageStream, streamText, toUIMessageStream } from 'ai';

async function resumeConversation(lastMessage: UIMessage) {
  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: [
      { role: 'user', content: 'Continue our previous conversation.' },
    ],
  });

  // Resume from the last message
  for await (const uiMessage of readUIMessageStream({
    stream: toUIMessageStream({ stream: result.stream }),
    message: lastMessage, // Resume from this message
  })) {
    console.log('Resumed message:', uiMessage);
  }
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [流协议](/zh-doc-ai-sdk/docs/ai-sdk-ui/stream-protocol/) —— 进一步了解 AI SDK 支持的流协议。
- [概览](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/) —— AI SDK UI 概览。
- [聊天机器人](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot/) —— 学习如何使用 useChat Hook。
- [聊天消息持久化](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-message-persistence/) —— 学习如何在聊天机器人中存储和加载聊天消息。
