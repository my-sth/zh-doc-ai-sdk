---
title: "流中止时未调用 onEnd"
slug: "docs/troubleshooting/stream-abort-handling"
original: "https://ai-sdk.dev/docs/troubleshooting/stream-abort-handling"
sourceHash: "7b1f5921337359466033bb020f2d56472886813284f2dba02ceb5d28dd5a2572"
---

## 问题 {#issue}

使用 `toUIMessageStream` 并提供 `onEnd` 回调时，如果流被中止，该回调可能不会执行。原因是中止处理程序会立即终止响应，导致 `onEnd` 无法触发。

```tsx
// Server-side code where onEnd isn't called on abort
export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
    abortSignal: req.signal,
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({
      stream: result.stream,
      onEnd: async ({ isAborted }) => {
        // This isn't called when the stream is aborted!
        if (isAborted) {
          console.log('Stream was aborted');
          // Handle abort-specific cleanup
        } else {
          console.log('Stream completed normally');
          // Handle normal completion
        }
      },
    }),
  });
}
```

## 背景 {#background}

流被中止时，响应会立即终止。如果没有妥善处理，`onEnd` 回调就没有机会执行，保存部分结果或记录中止事件等重要的清理操作也无法完成。

## 解决方案 {#solution}

在 `createUIMessageStreamResponse` 配置中添加 `consumeSseStream: consumeStream`。这样可以确保中止事件被正确捕获并转发给 `onEnd` 回调，即使流被中止也能执行该回调。

```tsx
// other imports...
import {
  consumeStream,
  createUIMessageStreamResponse,
  toUIMessageStream,
} from 'ai';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
    abortSignal: req.signal,
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({
      stream: result.stream,
      onEnd: async ({ isAborted }) => {
        // Now this WILL be called even when aborted!
        if (isAborted) {
          console.log('Stream was aborted');
          // Handle abort-specific cleanup
        } else {
          console.log('Stream completed normally');
          // Handle normal completion
        }
      },
    }),
    consumeSseStream: consumeStream, // This enables onEnd to be called on abort
  });
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [中止和可恢复流](/zh-doc-ai-sdk/docs/troubleshooting/abort-breaks-resumable-streams/)：排查可恢复流的中止与停止行为。
- [streamText 静默失败](/zh-doc-ai-sdk/docs/troubleshooting/stream-text-not-working/)：排查 streamText 函数无法正常工作的问题。
- [显示流式传输状态但没有文本](/zh-doc-ai-sdk/docs/troubleshooting/streaming-status-delay/)：了解 useChat 为什么显示 streaming 状态却没有可见内容。
- [useChat 中的 body 值过期](/zh-doc-ai-sdk/docs/troubleshooting/use-chat-stale-body-data/)：排查通过 useChat 的 body 参数传递信息时值过期的问题。
