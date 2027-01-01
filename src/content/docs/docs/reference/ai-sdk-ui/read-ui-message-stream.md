---
title: "readUIMessageStream"
slug: "docs/reference/ai-sdk-ui/read-ui-message-stream"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-ui/read-ui-message-stream"
sourceHash: "216831800cb71d7b23f61297937c715e4fc652d4cb0892b7e55ae6b4d804b4a4"
---

将 `UIMessageChunk` 的流转换为由 `UIMessage` 组成的 `AsyncIterableStream`。

UI 消息流不仅适用于聊天，还适用于终端 UI、客户端的自定义流消费或 RSC（React 服务端组件）等场景。

## 导入 {#import}

```tsx
import { readUIMessageStream } from 'ai';
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `message?` (`UIMessage`): 恢复会话时，作为起始点使用的最后一条助手消息。其他情况下为 undefined。
- `stream` (`ReadableStream<UIMessageChunk>`): 要读取的 UIMessageChunk 对象的流。
- `onError?` (`(error: unknown) => void`): 流处理期间发生错误时调用的函数。
- `terminateOnError?` (`boolean`): 发生错误时是否终止流。默认为 false。

### 返回值 {#returns}

由 `UIMessage` 组成的 `AsyncIterableStream`。流的每个片段表示同一条消息在逐步完成过程中的不同状态。

有关完整示例和使用场景，参见[读取 UI 消息流](/zh-doc-ai-sdk/docs/ai-sdk-ui/reading-ui-message-streams/)。

## 延伸阅读 {#ai-sdk-read-more}

- [InferUITool](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/infer-ui-tool/)：InferUITool 的 API 参考。
- [MCPAppRenderer](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/mcp-app-renderer/)：使用 @ai-sdk/react 渲染 MCP Apps 的 API 参考。
- [DirectChatTransport](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/direct-chat-transport/)：DirectChatTransport 类的 API 参考。
- [WebSocketChatTransport](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/websocket-chat-transport/)：WebSocketChatTransport 类的 API 参考。
