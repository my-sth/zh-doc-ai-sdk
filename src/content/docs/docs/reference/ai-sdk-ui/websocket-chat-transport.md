---
title: "WebSocketChatTransport"
slug: "docs/reference/ai-sdk-ui/websocket-chat-transport"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-ui/websocket-chat-transport"
sourceHash: "816a1a422348d226d35b8ffd2d35fa26aa3f0a2334a5c520b79117450e2a38d8"
---

一种 [`ChatTransport`](/zh-doc-ai-sdk/docs/ai-sdk-ui/transport/) 实现，通过同一持久 WebSocket 连接发送聊天请求并接收 `UIMessageChunk` 流。

```tsx
import { useChat } from '@ai-sdk/react';
import { WebSocketChatTransport } from 'ai';
import { useMemo } from 'react';

export default function Chat() {
  const transport = useMemo(
    () => new WebSocketChatTransport({ url: '/api/chat' }),
    [],
  );

  const { messages, sendMessage, stop } = useChat({ transport });

  // ... render the chat
}
```

## 导入 {#import}

```
import { WebSocketChatTransport } from "ai"
```

## 构造函数 {#constructor}

- `url` (`string`): WebSocket 端点。相对 URL 根据浏览器当前地址解析。HTTP 和 HTTPS URL 分别转换为 WS 和 WSS。
- `protocols?` (`string | string[]`): 握手期间发送的 WebSocket 子协议。
- `params?` (`Resolvable<Record<string, string>>`): 每次打开新连接时解析并追加的查询参数。
- `headers?` (`Resolvable<Record<string, string> | Headers>`): 包含在各个应用层 send 或 resume 帧中的标头。它们不是 WebSocket 握手标头。
- `body?` (`Resolvable<object>`): 附加的应用数据，与每次请求的 body 数据合并并包含在 send 和 resume 帧中。
- `webSocket?` (`WebSocketConstructor`): 自定义 WebSocket 构造函数。用于 Node.js WebSocket 实现或测试。默认为 globalThis.WebSocket。
- `prepareSendMessagesRequest?` (`PrepareWebSocketChatTransportSendMessagesRequest`): 在传输 send 帧之前转换消息、标头或 body。
- `prepareReconnectToStreamRequest?` (`PrepareWebSocketChatTransportReconnectToStreamRequest`): 在传输 resume 帧之前转换标头或 body。

传递给 `sendMessage`、`regenerate` 或自动工具后续请求的 `headers` 会覆盖名称转为小写后相同的传输层标头。每次请求的 `body` 属性会覆盖传输层 body 属性。准备阶段的回调接收合并值；它们返回的值会替换对应的合并值。

## 方法 {#methods}

### `sendMessages()` {#sendmessages}

在必要时打开 socket，发送 `send` 帧，并返回与请求关联的 `ReadableStream<UIMessageChunk>`。多个请求可共享同一个连接，并通过 `requestId` 路由。

### `reconnectToStream()` {#reconnecttostream}

发送 `resume` 帧。Promise 的解析规则如下：

- `start`、第一个 `chunk` 或 `end` 会解析为可读流。
- `no-active` 解析为 `null`。
- 如果尚未返回流，`error`、取消或连接失败会使 Promise reject。

服务器确认有活动的可恢复流后，应立即发送 `start`，然后从序号零开始重放保留的响应。传输会省略 `lastSequence`，因为 Chat 在恢复时会启动新的消息解析器：文本、推理和工具增量需要依赖此前的数据块。保留并重放具有稳定 `messageId` 的原始 UI `start` 数据块，这样 Chat 就会替换不完整的助手消息，而不是追加另一条消息。传输会拒绝序号缺口，并忽略各响应流中的重复序号，包括重放过程。

### `close()` {#close}

关闭当前 socket，并使活动流出错。后续 send 或 resume 请求会打开新连接。

创建传输的代码负责其生命周期。React 和 Vue 的 `useChat` 不会在替换或清理时关闭调用方提供的传输，因为同一传输可以由多个聊天共享。当最后一个使用者离开后，调用 `close()`。

如果直接管理的 `Chat` 实例独占传输，则调用 `dispose()`：

```ts
await chat.dispose();
```

对于共享传输，请停止或丢弃各个聊天，但不要处置共享传输；所有使用者完成后再调用 `transport.close()`。

## 传输协议 {#wire-protocol}

每个帧都是一个包含 `type` 和关联 `requestId` 的 JSON 对象。

### 客户端到服务器的帧 {#client-to-server-frames}

| 类型 | 用途 |
| --- | --- |
| `send` | 启动新的轮次或重新生成的轮次，包含 `id`、`messages`、`trigger`、`messageId`、请求 `headers`、`body` 和 `metadata`。 |
| `resume` | 请求聊天 `id` 对应的保留响应，带有请求 `headers`、`body` 和 `metadata`。省略 `lastSequence` 以请求完整重放。 |
| `abort` | 取消 `requestId` 标识的操作。 |

使用 `WebSocketChatTransportRequest<UI_MESSAGE>`、`WebSocketChatTransportSendRequest`、`WebSocketChatTransportResumeRequest` 和 `WebSocketChatTransportAbortRequest` 为这些帧标注类型。

### 服务器到客户端的帧 {#server-to-client-frames}

| 类型 | 用途 |
| --- | --- |
| `start` | 确认 resume 请求存在活动流。 |
| `chunk` | 携带单调递增的 `sequence`，以及 `chunk` 中的一个有效 `UIMessageChunk`。 |
| `end` | 关闭关联的响应流。 |
| `error` | 使用可选的 `errorText` 使关联流出错。 |
| `no-active` | 将 resume 请求解析为 `null`；对于 send 请求则关闭流。 |

使用 `WebSocketChatTransportResponse` 为服务器帧标注类型。

未知或已完成请求 ID 的响应会被忽略。格式错误的帧、未知响应类型和无效 UI 消息数据块被视为协议错误：连接关闭，所有活动流均出错。

在使用任何不可信客户端帧的字段之前，对该帧进行验证：

```ts
const validated = await safeValidateWebSocketChatTransportRequest({
  value: parsed.value,
});

if (!validated.success) {
  socket.close(1008, 'Invalid frame');
  return;
}

const frame = validated.data;
```

## 服务器示例 {#server-example}

服务器负责身份验证、授权、消息验证、模型执行、可恢复流的存储和取消。以下 Node.js 示例框架转发 `streamText` UI 消息流：

```ts
import { WebSocket, WebSocketServer } from 'ws';
import {
  convertToModelMessages,
  safeValidateWebSocketChatTransportRequest,
  streamText,
  toUIMessageStream,
  validateUIMessages,
  type UIMessage,
  type UIMessageChunk,
  type WebSocketChatTransportResponse,
} from 'ai';
import { generateId, safeParseJSON } from '@ai-sdk/provider-utils';

const server = new WebSocketServer({ port: 8080 });

type RetainedStream = {
  abortController: AbortController;
  chunks: Array<{ sequence: number; chunk: UIMessageChunk }>;
  subscribers: Map<WebSocket, string>;
  ended: boolean;
};

// Scope retained streams to an authenticated user. Use durable storage when
// reconnects can land in another process.
const streamsByUser = new Map<string, Map<string, RetainedStream>>();

server.on('connection', (socket, request) => {
  const userId = authenticateAndValidateOrigin(request);
  const streams =
    streamsByUser.get(userId) ?? new Map<string, RetainedStream>();
  streamsByUser.set(userId, streams);

  socket.on('message', async data => {
    const parsed = await safeParseJSON({ text: data.toString() });
    if (!parsed.success) {
      socket.close(1008, 'Invalid frame');
      return;
    }

    const validated =
      await safeValidateWebSocketChatTransportRequest<UIMessage>({
        value: parsed.value,
      });
    if (!validated.success) {
      socket.close(1008, 'Invalid frame');
      return;
    }
    const frame = validated.data;

    const send = (response: WebSocketChatTransportResponse) => {
      socket.send(JSON.stringify(response));
    };

    if (frame.type === 'abort') {
      for (const stream of streams.values()) {
        if (stream.subscribers.get(socket) === frame.requestId) {
          stream.subscribers.delete(socket);
          stream.abortController.abort();
        }
      }
      return;
    }

    if (frame.type === 'resume') {
      const stream = streams.get(frame.id);
      if (stream == null) {
        send({ type: 'no-active', requestId: frame.requestId });
        return;
      }

      send({ type: 'start', requestId: frame.requestId });
      if (!stream.ended) {
        stream.subscribers.set(socket, frame.requestId);
      }
      for (const stored of stream.chunks) {
        if (stored.sequence > (frame.lastSequence ?? -1)) {
          send({
            type: 'chunk',
            requestId: frame.requestId,
            ...stored,
          });
        }
      }
      if (stream.ended) {
        send({ type: 'end', requestId: frame.requestId });
      }
      return;
    }

    if (streams.get(frame.id)?.ended === false) {
      send({
        type: 'error',
        requestId: frame.requestId,
        errorText: 'A response is already active for this chat.',
      });
      return;
    }

    const abortController = new AbortController();
    const stream: RetainedStream = {
      abortController,
      chunks: [],
      subscribers: new Map([[socket, frame.requestId]]),
      ended: false,
    };
    streams.set(frame.id, stream);

    try {
      const messages = await validateUIMessages({
        messages: frame.messages,
      });
      const result = streamText({
        model: "anthropic/claude-sonnet-5.5",
        messages: await convertToModelMessages(messages),
        abortSignal: abortController.signal,
      });

      for await (const chunk of toUIMessageStream({
        stream: result.stream,
        originalMessages: messages,
        generateMessageId: generateId,
      })) {
        const stored = { sequence: stream.chunks.length, chunk };
        stream.chunks.push(stored);
        for (const [subscriber, requestId] of stream.subscribers) {
          subscriber.send(
            JSON.stringify({ type: 'chunk', requestId, ...stored }),
          );
        }
      }
      stream.ended = true;
      for (const [subscriber, requestId] of stream.subscribers) {
        subscriber.send(JSON.stringify({ type: 'end', requestId }));
      }
    } catch (error) {
      // Failed responses cannot resume. Remove the retained entry so a retry
      // can start a new response and resume requests receive no-active.
      streams.delete(frame.id);
      // Log the internal error server-side, but do not expose it to the client.
      console.error(error);
      for (const [subscriber, requestId] of stream.subscribers) {
        subscriber.send(
          JSON.stringify({
            type: 'error',
            requestId,
            errorText: 'Chat request failed.',
          }),
        );
      }
    } finally {
      stream.subscribers.clear();
    }
  });

  socket.on('close', () => {
    for (const stream of streams.values()) {
      stream.subscribers.delete(socket);
    }
  });
});
```

此示例框架将已完成的数据块保存在内存中，以清楚展示重放行为。生产服务器应使已完成的流过期；如果重连可能连接到另一进程，则应持久化存储可恢复状态。如果响应初始化或流式传输抛出错误，该示例会在报告错误前从保留状态中移除对应响应。之后的 resume 返回 `no-active`，新的 send 可以重试聊天。

## 身份验证和部署 {#authentication-and-deployment}

- 生产环境使用 WSS。
- 浏览器 WebSocket 无法设置任意握手标头。优先使用安全 Cookie、短期查询参数令牌或子协议。
- 验证握手 origin，对聊天 ID 授权，验证每个帧和 UI 消息，限制帧大小，并对连接进行限流。
- 当部署可能重启或将连接迁移到其他进程时，不要依赖进程内存来实现重新连接。
- 传输不会自动重放中断的 `send` 请求，因为重放可能导致模型输出或工具副作用重复。

`WebSocketChatTransport` 与实验性 Realtime API 相互独立。Realtime 传输实现供应商实时会话，而此传输承载的是 `useChat` 使用的、与供应商无关的 AI SDK UI 消息协议。

## 客户端工具后续请求 {#client-side-tool-follow-ups}

在添加客户端工具输出之后触发 `sendAutomaticallyWhen` 时，下一轮会复用同一 WebSocket。这避免了另一个 HTTP 连接，但当前 `ChatTransport` 契约仍基于轮次：工具输出不会被注入仍在进行的模型生成中。

## 延伸阅读 {#ai-sdk-read-more}

- [AI SDK UI](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/)：AI SDK UI 的参考文档。
- [useChat](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/)：useChat Hook 的 API 参考。
- [useCompletion](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-completion/)：useCompletion Hook 的 API 参考。
- [useObject](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-object/)：useObject Hook 的 API 参考。
