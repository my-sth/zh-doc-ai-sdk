---
title: "停止流"
slug: "docs/advanced/stopping-streams"
original: "https://ai-sdk.dev/docs/advanced/stopping-streams"
sourceHash: "86dfd5999d3820b57d4e52fc8245a6b93b9e04cc49302856c81862d7e3d926e4"
---

我们经常需要取消进行中的流。例如，当用户意识到响应并不是自己想要的内容时，可能就希望停止流。

AI SDK 的不同部分以不同方式支持流的取消。

## AI SDK Core {#ai-sdk-core}

AI SDK 的函数具有 `abortSignal` 参数，可以用它取消流。如果你希望在服务端取消发往 LLM API 的流，例如转发来自请求的 `abortSignal`，就可以使用此参数。

```tsx {10,11,12-16}
import { createTextStreamResponse, streamText, toTextStream } from 'ai';

export async function POST(req: Request) {
  const { prompt } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    prompt,
    // forward the abort signal:
    abortSignal: req.signal,
    onAbort: ({ steps }) => {
      // Handle cleanup when stream is aborted
      console.log('Stream aborted after', steps.length, 'steps');
      // Persist partial results to database
    },
  });

  return createTextStreamResponse({
    stream: toTextStream({ stream: result.stream }),
  });
}
```

## AI SDK UI {#ai-sdk-ui}

`useChat` 或 `useCompletion` 等 Hook 提供了 `stop` 辅助函数，可用于取消流。这会中止客户端发出的 HTTP 请求。若要同时停止服务端的模型请求，服务端运行时必须将客户端断开连接的情况传递给请求的 `AbortSignal`，而路由也必须像上面所示那样，将该信号转发给 AI SDK Core 调用。

:::warning
流的中止功能与流的恢复功能不兼容。如果在 `useChat` 中使用 `resume: true`，中止功能会破坏恢复机制。请选择中止或恢复功能之一，不要同时使用。
:::

```tsx title="app/page.tsx" {6,11-14}
'use client';

import { useCompletion } from '@ai-sdk/react';

export default function Chat() {
  const { input, completion, stop, status, handleSubmit, handleInputChange } =
    useCompletion();

  return (
    <div>
      {(status === 'submitted' || status === 'streaming') && (
        <button type="button" onClick={() => stop()}>
          Stop
        </button>
      )}
      {completion}
      <form onSubmit={handleSubmit}>
        <input value={input} onChange={handleInputChange} />
      </form>
    </div>
  );
}
```

### Vercel {#vercel}

在 Vercel 上，[请求取消](https://vercel.com/docs/functions/functions-api-reference#cancel-requests)仅在 Node.js 运行时中受支持，而且需要为每个需要取消能力的函数单独启用。在 `vercel.json` 中，将 `supportsCancellation` 添加到函数的配置中：

```json title="vercel.json"
{
  "functions": {
    "app/api/chat/route.ts": {
      "supportsCancellation": true
    }
  }
}
```

启用取消功能后，调用 `stop()` 会中止客户端请求，Vercel 会中止 `req.signal`，再将 `req.signal` 作为 `abortSignal` 转发即可取消模型请求。

如果没有 `supportsCancellation`，`stop()` 仍会停止客户端的流，但服务端的生成可能继续进行。

## 处理中止流时的清理工作 {#handling-stream-abort-cleanup}

流被中止时，你可能需要进行一些清理操作，例如持久化部分结果或清理资源。`onAbort` 回调提供了一种在服务端处理这些情况的方式。

与流正常结束时调用的 `onEnd` 不同，`onAbort` 专门用于处理经由 `AbortSignal` 中止的流。这一区别让你可以分别处理正常结束与中止的流。

对于 UI 消息流（`toUIMessageStreamResponse`），`onEnd` 回调还会接收一个 `isAborted` 参数，用于表明流是否被中止。有了它，你可以在同一回调中同时处理正常结束和中止。

```tsx {8-12}
import { streamText } from 'ai';

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Write a long story...',
  abortSignal: controller.signal,
  onAbort: async ({ steps }) => {
    // Called when stream is aborted - persist partial results
    await savePartialResults(steps);
    await logAbortEvent(steps.length);
  },
  onEnd: async ({ steps, totalUsage }) => {
    // Called when stream completes normally
    await saveFinalResults(steps, totalUsage);
  },
});
```

`onAbort` 回调接收：

- `steps`：中止发生前已完成的所有步骤组成的数组。

这对于以下场景尤其有用：

- 将部分对话历史持久化到数据库
- 保存部分进度，以便之后继续
- 清理服务端资源或连接
- 记录中止事件，用于分析

也可以通过 `abort` 流片段直接在流中处理中止事件：

```tsx {6-9}
for await (const part of result.stream) {
  switch (part.type) {
    case 'text-delta':
      // Handle text delta content
      break;
    case 'abort':
      // Handle abort event directly in stream
      console.log('Stream was aborted');
      break;
    // ... other cases
  }
}
```

## UI 消息流 {#ui-message-streams}

使用 `toUIMessageStream` 时，需要采用略有不同的方式处理中止。`onEnd` 回调接收 `isAborted` 参数，同时应该向 `createUIMessageStreamResponse` 传递 `consumeStream`，以确保正确处理中止：

```tsx {3,21,24-30,34}
import { openai } from '@ai-sdk/openai';
import {
  consumeStream,
  convertToModelMessages,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
  UIMessage,
} from 'ai';

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
    abortSignal: req.signal,
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({
      stream: result.stream,
      onEnd: async ({ isAborted }) => {
        if (isAborted) {
          console.log('Stream was aborted');
          // Handle abort-specific cleanup
        } else {
          console.log('Stream completed normally');
          // Handle normal completion
        }
      },
    }),
    consumeSseStream: consumeStream,
  });
}
```

`consumeStream` 函数对于正确处理 UI 消息流的中止是必要的。它确保流即使被中止也能得到正确消费，防止潜在的内存泄漏或连接悬挂。

`onEnd` 回调会区分消费者取消与已观察到的中止。当消费者在结果状态确定之前取消 UI 消息流（例如客户端断开连接）时，`isCancelled` 为 `true`，`outcome.status` 仍然是 `'unknown'`，`isAborted` 仍然为 `false`。当流先观察到 `abort` 片段时，`outcome.status` 为 `'aborted'`，`isAborted` 为 `true`，而 `isCancelled` 不存在。如果两种情况都应该执行同样的清理操作，请检查这两个标志。

## AI SDK RSC {#ai-sdk-rsc}

AI SDK RSC 目前不支持停止流。

## 延伸阅读 {#ai-sdk-read-more}

- [缓存](/zh-doc-ai-sdk/docs/advanced/caching/)：了解使用 AI SDK 时如何处理缓存。
- [多个流式对象](/zh-doc-ai-sdk/docs/advanced/multiple-streamables/)：了解如何在应用中处理多个流式对象。
- [限流](/zh-doc-ai-sdk/docs/advanced/rate-limiting/)：了解如何对应用进行限流。
- [使用语言模型渲染 UI](/zh-doc-ai-sdk/docs/advanced/rendering-ui-with-language-models/)：使用语言模型渲染 UI。
