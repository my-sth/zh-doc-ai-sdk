---
title: "WorkflowChatTransport"
slug: "docs/reference/ai-sdk-workflow/workflow-chat-transport"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-workflow/workflow-chat-transport"
sourceHash: "6e2e4aa131eaa951c65714a9beed69383080ec371028d06b03b8c5373946a630"
---

一种用于 [`useChat`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/) 的 [`ChatTransport`](/zh-doc-ai-sdk/docs/ai-sdk-ui/transport/) 实现，为基于工作流的聊天应用提供自动流重连。它将消息 POST 到聊天端点，提取 `x-workflow-run-id` 响应标头，并在中断（网络故障、页面刷新、函数超时）时重新连接到 `/{runId}/stream` 端点。

[`DefaultChatTransport`](/zh-doc-ai-sdk/docs/ai-sdk-ui/transport/) 假定完整响应在单次 HTTP 请求中到达，而 `WorkflowChatTransport` 专为 [Workflow SDK](https://vercel.com/docs/workflow) 设计，其中初始响应流可能因函数超时而中断。该传输自动检测缺失的 `finish` 事件，并重连以从流中断处继续。

```tsx
'use client';

import { useChat } from '@ai-sdk/react';
import { WorkflowChatTransport } from '@ai-sdk/workflow/client';

export default function Chat() {
  const { messages, sendMessage } = useChat({
    transport: new WorkflowChatTransport({
      api: '/api/chat',
      maxConsecutiveErrors: 5,
    }),
  });

  // ... render chat UI
}
```

## 导入 {#import}

```
import { WorkflowChatTransport } from "@ai-sdk/workflow/client"
```

## 构造函数 {#constructor}

### 参数 {#parameters}

- `api?` (`string`): 聊天请求的 API 端点。重连端点由此派生为 `{api}/{runId}/stream`。默认值：'/api/chat'。
- `fetch?` (`typeof fetch`): HTTP 请求所使用的自定义 fetch 实现。默认为全局 fetch。
- `maxConsecutiveErrors?` (`number`): 放弃重连之前允许的最大连续错误数。未收到任何 UI 消息块就结束的流计为错误，除非流结束前一直收到 SSE keep-alive 注释（参见[静默运行](#silent-runs)）。默认值：3。
- `initialStartIndex?` (`number`): 重连时默认开始的数据块索引。负值从持久的 UIMessageChunk 流末尾读取（例如 -50 获取最后 50 个数据块），适合页面刷新后恢复且无需重放整段对话的场景。原始 ModelCallStreamPart 流不支持负数的 UI 数据块索引。可以通过 reconnectToStream 选项逐次调用覆盖。默认值：0。
- `onChatSendMessage?` (`(response: Response, options: SendMessagesOptions) => void | Promise<void>`): 初始 POST 请求成功后调用的回调。可用于检查响应标头（例如提取工作流运行 ID）或在客户端跟踪聊天历史。
- `onChatEnd?` (`({ chatId, chunkIndex }) => void | Promise<void>`): 流结束时（收到 finish 数据块）调用的回调。接收聊天 ID 和数据块总数。适用于清理或更新状态。
- `prepareSendMessagesRequest?` (`PrepareSendMessagesRequest`): 发送前自定义 POST 请求的函数。可以覆盖 API 端点、标头、凭据和 body。
- `prepareReconnectToStreamRequest?` (`PrepareReconnectToStreamRequest`): 自定义重连 GET 请求的函数。可以覆盖 API 端点、标头和凭据。

## 方法 {#methods}

### `sendMessages()` {#sendmessages}

通过 POST 向聊天端点发送消息并返回流式响应。如果流中断（未收到 `finish` 事件），传输会通过 GET 自动重连至 `{api}/{runId}/stream?startIndex={chunkIndex}`，从中断处继续。

POST 请求将消息作为 JSON 传递，并期望响应包含标识工作流运行的 `x-workflow-run-id` 标头。

```ts
const stream = await transport.sendMessages({
  chatId: 'chat-123',
  trigger: 'submit-message',
  messages: [...],
  abortSignal: controller.signal,
});
```

- `chatId` (`string`): 聊天会话的唯一标识符。
- `trigger` (`'submit-message' | 'regenerate-message'`): 消息提交的类型。
- `messageId` (`string | undefined`): 要重新生成的消息 ID；对于新消息为 undefined。
- `messages` (`UIMessage[]`): 表示对话历史的 UI 消息数组。
- `abortSignal` (`AbortSignal | undefined`): 中止请求的信号。传播至初始 POST 以及所有重连 GET 请求。

#### 返回值 {#returns}

返回 `Promise<ReadableStream<UIMessageChunk>>`，其中包含来自初始 POST 响应和自动重连的数据块。

### `reconnectToStream()` {#reconnecttostream}

重新连接到之前中断的现有聊天流。适用于页面刷新后恢复，或客户端需要重新建立连接的场景。

```ts
const stream = await transport.reconnectToStream({
  chatId: 'chat-123',
  startIndex: -50, // Optional: fetch last 50 chunks
});
```

- `chatId` (`string`): 要重连的聊天 ID。用于构造重连 URL。
- `abortSignal` (`AbortSignal | undefined`): 中止重连请求的信号。
- `startIndex?` (`number`): 覆盖此次重连的起始索引。当服务器持久流和尾部索引标头使用同一个 UIMessageChunk 索引空间时，负值会从末尾读取。省略时回退到构造函数的 initialStartIndex。

#### 返回值 {#returns-1}

返回 `Promise<ReadableStream<UIMessageChunk> | null>`。

## 重连的工作原理 {#how-reconnection-works}

传输遵循以下过程：

1. 向 `{api}` **POST** 消息。响应必须包含 `x-workflow-run-id` 标头。
2. **流式读取** SSE 响应，在数据块到达时计数。
3. **检测中断**：如果流未收到 `finish` 事件就关闭（例如函数超时、网络错误），传输会知道响应尚未完成。
4. **重连**：通过 GET 到 `{api}/{runId}/stream?startIndex={chunkIndex}`，从最后收到的数据块处继续。
5. **重试**：如果重连流也中断，则从更新后的数据块索引继续。未收到任何 UI 消息块就结束的流以及流解析错误，都会计入 `maxConsecutiveErrors`。成功解析且收到数据块的流，或保持打开并收到 keep-alive 注释的流，会重置连续错误计数。
6. **完成**：收到 `finish` 事件后，调用 `onChatEnd` 并关闭流。

### 静默运行 {#silent-runs}

运行过程中可能长时间保持静默，例如某次工具调用持续数分钟且未向流写入任何内容。在此期间，提供响应的函数可能达到最大执行时间，或代理关闭空闲连接，导致重连响应没有任何数据块就结束。

在重连端点的 `createUIMessageStreamResponse` 中设置 `keepAliveMs`（参见[下面的示例](#server-side-endpoints-nextjs)）。SSE keep-alive 注释既能防止代理关闭空闲连接，也能告诉传输流仍处于打开状态：重连响应结束时虽然没有数据块，但如果打开至少一秒后仍收到 keep-alive 注释，则不会被计入 `maxConsecutiveErrors`，传输从相同的数据块索引重新连接。

没有 keep-alive 注释时，每次静默响应均计为一次错误，达到 `maxConsecutiveErrors` 后传输放弃重连，而运行仍继续。刚打开就结束的响应无论有无 keep-alive 注释都计为错误，因此永远不会产生数据块的流不会导致无限重连循环。

如果运行的流始终打开，而运行未向其写入内容，发送 keep-alive 注释的重连端点会在每次响应被切断时使传输继续重连。使用 `abortSignal`（或 `useChat` 中的 `stop()`）在客户端结束它。

### 负数起始索引 {#negative-start-index}

当 `initialStartIndex` 为负数（例如 `-50`）时，传输在首次重连请求中原样发送它。服务器应将其解析为绝对位置，并返回 `x-workflow-stream-tail-index` 响应标头，使传输能够计算后续重试的正确位置。

如果该标头缺失或无效，传输会回退到从头重放（`startIndex=0`）。

负数索引要求服务器持久流中存储的对象已经是 `UIMessageChunk` 对象。下方展示的原始 `WorkflowAgent` 转换仅支持非负索引。

## 服务器要求 {#server-requirements}

为使 `WorkflowChatTransport` 正常工作，服务器必须提供两个端点：

### POST `{api}`（例如 `/api/chat`） {#post-api-eg-apichat}

- 接受 JSON 请求体形式的消息。
- 返回 `UIMessageChunk` 事件的 SSE 流。
- 包含 `x-workflow-run-id` 响应标头。

### GET `{api}/{runId}/stream`（例如 `/api/chat/{runId}/stream`） {#get-apirunidstream-eg-apichatrunidstream}

- 接受 `startIndex` 查询参数。
- 返回从给定数据块索引开始的 SSE 流。
- 对于负数 `startIndex`，解析至尾部并包含 `x-workflow-stream-tail-index` 响应标头。
- 在响应中设置 `keepAliveMs`，以免静默时长超出函数最大执行时间或代理空闲超时的运行耗尽 `maxConsecutiveErrors`（参见[静默运行](#silent-runs)）。

完整端点示例见 [WorkflowAgent 指南](/zh-doc-ai-sdk/docs/agents/workflow-agent/)。

## 示例 {#examples}

### 与 useChat 一起使用的基础示例 {#basic-usage-with-usechat}

```tsx
'use client';

import { useChat } from '@ai-sdk/react';
import { WorkflowChatTransport } from '@ai-sdk/workflow/client';
import { useMemo } from 'react';

export default function Chat() {
  const transport = useMemo(
    () => new WorkflowChatTransport({ api: '/api/chat' }),
    [],
  );

  const { messages, sendMessage, status } = useChat({ transport });

  return (
    <div>
      {messages.map(message => (
        <div key={message.id}>
          {message.role === 'user' ? 'User: ' : 'AI: '}
          {message.parts.map((part, index) =>
            part.type === 'text' ? <span key={index}>{part.text}</span> : null,
          )}
        </div>
      ))}
      <button onClick={() => sendMessage({ text: 'Hello!' })}>Send</button>
    </div>
  );
}
```

### 使用回调 {#with-callbacks}

```tsx
'use client';

import { useChat } from '@ai-sdk/react';
import { WorkflowChatTransport } from '@ai-sdk/workflow/client';
import { useMemo } from 'react';

export default function Chat() {
  const transport = useMemo(
    () =>
      new WorkflowChatTransport({
        api: '/api/chat',
        maxConsecutiveErrors: 5,
        onChatSendMessage: response => {
          const runId = response.headers.get('x-workflow-run-id');
          console.log('Workflow run started:', runId);
        },
        onChatEnd: ({ chatId, chunkIndex }) => {
          console.log(`Chat ${chatId} complete, ${chunkIndex} chunks`);
        },
      }),
    [],
  );

  const { messages, sendMessage } = useChat({ transport });

  // ... render chat UI
}
```

### 服务器端端点（Next.js） {#server-side-endpoints-nextjs}

```ts title="app/api/chat/route.ts"
import { createModelCallToUIChunkTransform } from '@ai-sdk/workflow';
import { createUIMessageStreamResponse, type UIMessage } from 'ai';
import { start } from 'workflow/api';
import { chat } from '@/workflow/agent-chat';

export async function POST(request: Request) {
  const { messages }: { messages: UIMessage[] } = await request.json();
  const run = await start(chat, [messages]);

  return createUIMessageStreamResponse({
    stream: run.readable.pipeThrough(createModelCallToUIChunkTransform()),
    headers: {
      'x-workflow-run-id': run.runId,
    },
  });
}
```

```ts title="app/api/chat/[runId]/stream/route.ts"
import { createModelCallToUIChunkTransform } from '@ai-sdk/workflow';
import { createUIMessageStreamResponse } from 'ai';
import type { NextRequest } from 'next/server';
import { getRun } from 'workflow/api';

export async function GET(
  request: NextRequest,
  { params }: { params: Promise<{ runId: string }> },
) {
  const { runId } = await params;
  const startIndex = Number(
    new URL(request.url).searchParams.get('startIndex') ?? '0',
  );
  if (!Number.isSafeInteger(startIndex) || startIndex < 0) {
    return Response.json(
      { error: 'startIndex must be a non-negative safe integer' },
      { status: 400 },
    );
  }

  const run = await getRun(runId);
  const readable = run
    .getReadable({ startIndex: 0 })
    .pipeThrough(
      createModelCallToUIChunkTransform({ uiStartIndex: startIndex }),
    );

  return createUIMessageStreamResponse({
    stream: readable,
    // Keep-alive comments keep idle connections open and tell the transport
    // that a silent run's stream is still open.
    keepAliveMs: 15_000,
    headers: {
      'x-workflow-run-id': runId,
    },
  });
}
```

该 `WorkflowAgent` 端点从索引 `0` 开始重放原始 `ModelCallStreamPart` 对象，转换为 `UIMessageChunk` 对象后，再应用传输的非负游标。负数起始索引要求持久流中存储的对象已经是 `UIMessageChunk` 对象。

## 延伸阅读 {#ai-sdk-read-more}

- [AI SDK Workflow](/zh-doc-ai-sdk/docs/reference/ai-sdk-workflow/)：@ai-sdk/workflow 的参考文档。
- [AI SDK Errors](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/)：AI SDK 错误类和类型化错误处理的参考。
- [AI_APICallError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-api-call-error/)：了解如何修复 AI_APICallError。
- [AI_DecisionRefusalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-decision-refusal-error/)：识别模型拒绝回答的决策问题。
