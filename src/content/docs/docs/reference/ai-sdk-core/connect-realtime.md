---
title: "experimental_connectRealtime"
slug: "docs/reference/ai-sdk-core/connect-realtime"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/connect-realtime"
sourceHash: "86a5882b010138f2cf9b5c7654a75654abd79a06d459da23014b387e67ce9f1d"
---

`experimental_connectRealtime` 是实验性实时 API 的一部分。

打开一个由[服务端持有](/zh-doc-ai-sdk/docs/ai-sdk-core/realtime/#server-owned-connections)的 WebSocket 连接，以连接实时模型。它负责发送标准化的客户端事件，并逐个产出标准化的服务端事件，因此你无需自行接入套接字、序列化器和事件解析器。供应商凭据保留在服务端。

```ts
import { google } from '@ai-sdk/google';
import { experimental_connectRealtime as connectRealtime } from 'ai';
import { WebSocket } from 'ws';

const session = await connectRealtime({
  model: google.experimental_realtime('gemini-live-duplex-1', {
    api: 'interactions',
    conversation: 'continuous',
  }),
  sessionConfig: { voice: 'Kore' },
  webSocket: WebSocket,
});

await session.send({
  type: 'input-video-append',
  frame: jpegBase64,
  mediaType: 'image/jpeg',
});

for await (const event of session.events) {
  if (event.type === 'audio-chunk') playAudio(event.delta);
}
```

## 导入 {#import}

```
import { experimental_connectRealtime } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `model`（`RealtimeModel`）：支持由服务端持有的 WebSocket 连接的实时模型（`model.capabilities.connections` 中包含 `server-websocket`）。
- `sessionConfig?`（`Experimental_RealtimeSessionConfig | false`）：套接字一打开，就将此配置作为模型的启动事件（`session-update` 或 `session-start`）发送。默认为 `{}`，即使用供应商的默认设置启动。设为 `false`，则由你自行发送启动事件。
- `intent?`（`'conversation' | 'transcription'`）：传递给模型的会话意图。默认为模型的默认设置。
- `webSocket?`（`Experimental_RealtimeWebSocketConstructor`）：WebSocket 实现。供应商凭据通过请求头发送，而浏览器和 Node.js 的全局 `WebSocket` 不支持这一点。请传入支持设置请求头的实现，例如 `ws` 包中的 `WebSocket`。
- `abortSignal?`（`AbortSignal`）：在连接建立期间，使连接 Promise 拒绝；连接打开后，关闭套接字，并让事件迭代器抛出中止原因。

### 返回值 {#returns}

一个 `Promise<Experimental_RealtimeConnection>`。套接字打开后，该 Promise 即会兑现；除非将 `sessionConfig` 设为 `false`，否则还会等待启动事件发送完毕。

- `events`（`AsyncIterable<Experimental_RealtimeServerEvent>`）：按到达顺序提供标准化的服务端事件。只能迭代一次。套接字关闭时迭代结束；若套接字异常关闭或无法解析某一帧，则抛出错误。提前停止迭代会关闭连接。
- `send`（`(event: Experimental_RealtimeClientEvent) => Promise<void>`）：使用模型对标准化的客户端事件进行序列化并发送。事件按调用顺序发送。若模型将某个事件序列化为 `null`，则跳过该事件。
- `close`（`(options?: { timeoutMs?: number }) => Promise<void>`）：首次调用确定截止时间，并停止接受新的发送请求。最多等待 `timeoutMs`（默认为 15 秒），其中包括排队的发送任务和可能存在的 `session-close` 事件。如果超时或收尾失败，则请求关闭套接字并立即兑现 Promise，不再等待传输层。迭代器会先产出缓冲中的事件，再抛出错误，因此若套接字一直保持打开状态，即使已经收到最终用量统计，之后仍可能发生超时。

## 注意事项 {#notes}

- 仅在可信的服务端使用：连接使用创建模型时对应供应商的长期凭据。
- 自动响应供应商的健康检查（例如 ping/pong）。
- 事件缓冲区没有大小限制。读取缓慢不会让供应商放慢发送速度，因此音频可能在内存中不断积累。连接建立后应立即开始读取 `events`。如果无法跟上，请关闭会话或中止连接。
- 不会自动重连。请在应用中处理供应商的重连通知（以 `custom` 事件的形式提供）。

## 延伸阅读 {#ai-sdk-read-more}

- [experimental_getRealtimeToolDefinitions](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/get-realtime-tool-definitions/)：experimental_getRealtimeToolDefinitions 的 API 参考。
- [toolSearch](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool-search/)：搜索延迟加载的工具并按需加载其定义，以便直接调用或在代码模式中使用。
- [experimental_listBatches](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/list-batches/)：experimental_listBatches 的 API 参考。
- [MCP Apps](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-apps/)：@ai-sdk/mcp 中 MCP Apps 辅助函数的 API 参考。
