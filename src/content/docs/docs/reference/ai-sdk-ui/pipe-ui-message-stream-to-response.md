---
title: "pipeUIMessageStreamToResponse"
slug: "docs/reference/ai-sdk-ui/pipe-ui-message-stream-to-response"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-ui/pipe-ui-message-stream-to-response"
sourceHash: "6cfb10837f26d1b429f0b6a19310c600ec5b6d590ca6ed61f454b28df8b1c70e"
---

`pipeUIMessageStreamToResponse` 函数将流式数据通过管道传输到 Node.js ServerResponse 对象（参见[流式传输数据](/zh-doc-ai-sdk/docs/ai-sdk-ui/streaming-data/)）。

## 导入 {#import}

```
import { pipeUIMessageStreamToResponse } from "ai"
```

## 示例 {#example}

```tsx
await pipeUIMessageStreamToResponse({
  response: serverResponse,
  status: 200,
  statusText: 'OK',
  headers: {
    'Custom-Header': 'value',
  },
  stream: myUIMessageStream,
  consumeSseStream: ({ stream }) => {
    // Optional: consume the SSE stream independently
    console.log('Consuming SSE stream:', stream);
  },
});
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `response` (`ServerResponse`): 要将数据通过管道传输到的 Node.js ServerResponse 对象。
- `stream` (`ReadableStream<UIMessageChunk>`): 要通过管道传输到响应的 UI 消息流。
- `status?` (`number`): 响应的状态码。
- `statusText?` (`string`): 响应的状态文本。
- `headers?` (`Headers | Record<string, string>`): 响应的附加响应头。
- `keepAliveMs?` (`number`): 发送 SSE 保活注释的间隔（毫秒）。设置时，会立即发送初始注释，并在流空闲达到配置的间隔后发送后续注释。
- `consumeSseStream?` (`({ stream }: { stream: ReadableStream<string> }) => PromiseLike<void> | void`): 用于独立消费 SSE 流的可选函数。该流会被拆分成两个分支，此函数接收其中一份副本。

### 返回值 {#returns}

一个 `Promise<void>`，流写入响应后兑现，读取或写入流失败时拒绝。

## 延伸阅读 {#ai-sdk-read-more}

- [InferUITools](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/infer-ui-tools/)：InferUITools 的 API 参考。
- [InferUITool](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/infer-ui-tool/)：InferUITool 的 API 参考。
- [MCPAppRenderer](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/mcp-app-renderer/)：使用 @ai-sdk/react 渲染 MCP Apps 的 API 参考。
- [DirectChatTransport](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/direct-chat-transport/)：DirectChatTransport 类的 API 参考。
