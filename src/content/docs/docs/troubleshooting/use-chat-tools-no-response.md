---
title: "useChat 无响应"
slug: "docs/troubleshooting/use-chat-tools-no-response"
original: "https://ai-sdk.dev/docs/troubleshooting/use-chat-tools-no-response"
sourceHash: "4a44a4ff31721fc7e3eef25fd6c0e6d8cb5c780e5ad8b62dd98832c2d220f083"
---

## 问题 {#issue}

我正在使用 [`useChat`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/)。
在服务端记录收到的消息时，可以看到工具调用与工具结果，但模型没有返回任何响应。

## 解决方案 {#solution}

要解决此问题，请使用 [`convertToModelMessages`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/convert-to-model-messages/) 函数将收到的消息转换为 `ModelMessage` 格式。

```tsx {15}
import { openai } from '@ai-sdk/openai';
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
} from 'ai';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [Zod 与 AI SDK 5 的 TypeScript 性能问题](/zh-doc-ai-sdk/docs/troubleshooting/typescript-performance-zod/)：排查 Zod 与 AI SDK 5 配合使用时 TypeScript 服务器崩溃和性能缓慢的问题。
- [useChat 提示 An error occurred](/zh-doc-ai-sdk/docs/troubleshooting/use-chat-an-error-occurred/)：排查 useChat 中 "An error occurred" 错误。
- [useChat 中重复的 assistant 消息](/zh-doc-ai-sdk/docs/troubleshooting/repeated-assistant-messages/)：排查 useChat 与 streamText 配合使用时重复的 assistant 消息。
- [流中止时未调用 onEnd](/zh-doc-ai-sdk/docs/troubleshooting/stream-abort-handling/)：排查使用 toUIMessageStream 的流中止时 onEnd 回调未执行的问题。
