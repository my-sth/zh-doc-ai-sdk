---
title: "createUIMessageStreamResponse"
slug: "docs/reference/ai-sdk-ui/create-ui-message-stream-response"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-ui/create-ui-message-stream-response"
sourceHash: "a4db5a5866bc6abd4f422a14990599702b0b43c328ff8df051067fd6db871b67"
---

`createUIMessageStreamResponse` 函数创建向客户端流式传输 UI 消息的 Response 对象。

## 导入 {#import}

```
import { createUIMessageStreamResponse } from "ai"
```

## 示例 {#example}

```tsx
import {
  createUIMessageStream,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
} from 'ai';

const response = createUIMessageStreamResponse({
  status: 200,
  statusText: 'OK',
  headers: {
    'Custom-Header': 'value',
  },
  stream: createUIMessageStream({
    execute({ writer }) {
      // The outer stream owns the assistant message lifecycle.
      writer.write({ type: 'start' });

      // Write custom data (type must be 'data-<name>')
      writer.write({
        type: 'data-message',
        data: { content: 'Hello' },
      });

      // Write text content using start/delta/end pattern
      writer.write({
        type: 'text-start',
        id: 'greeting-text',
      });
      writer.write({
        type: 'text-delta',
        id: 'greeting-text',
        delta: 'Hello, world!',
      });
      writer.write({
        type: 'text-end',
        id: 'greeting-text',
      });

      // Write source information (flat properties, not nested)
      writer.write({
        type: 'source-url',
        sourceId: 'source-1',
        url: 'https://example.com',
        title: 'Example Source',
      });

      // Merge with LLM stream
      const result = streamText({
        model: "anthropic/claude-sonnet-5.5",
        prompt: 'Say hello',
      });

      writer.merge(
        toUIMessageStream({ stream: result.stream, sendStart: false }),
      );
    },
  }),
});
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `stream` (`ReadableStream<UIMessageChunk>`): 发送给客户端的 UI 消息流。
- `status?` (`number`): 响应的状态码。默认为 200。
- `statusText?` (`string`): 响应的状态文本。
- `headers?` (`Headers | Record<string, string>`): 响应的附加响应头。
- `keepAliveMs?` (`number`): 发送 SSE 保活注释的间隔（毫秒）。设置时，会立即发送初始注释，并在流空闲达到配置的间隔后发送后续注释。
- `consumeSseStream?` (`(options: { stream: ReadableStream<string> }) => PromiseLike<void> | void`): 用于消费服务器发送事件（SSE）流的可选回调。

### 返回值 {#returns}

`Response`

一个使用指定状态、响应头和内容流式传输 UI 消息 chunk 的 Response 对象。

## 延伸阅读 {#ai-sdk-read-more}

- [readUIMessageStream](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/read-ui-message-stream/)：readUIMessageStream 的 API 参考。
- [InferUITools](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/infer-ui-tools/)：InferUITools 的 API 参考。
- [InferUITool](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/infer-ui-tool/)：InferUITool 的 API 参考。
- [MCPAppRenderer](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/mcp-app-renderer/)：使用 @ai-sdk/react 渲染 MCP Apps 的 API 参考。
