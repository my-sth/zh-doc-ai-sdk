---
title: "流式传输自定义数据"
slug: "docs/ai-sdk-ui/streaming-data"
original: "https://ai-sdk.dev/docs/ai-sdk-ui/streaming-data"
sourceHash: "30665811f0adda62bae338931fa73e44c4050db3706bc69f994e6a13f0c514a9"
---

通常，除了模型响应之外，还需要发送额外数据。例如，你可能希望发送状态信息、存储消息之后获得的消息 ID，或语言模型所引用内容的参考资料。

AI SDK 提供了一些辅助函数，可将额外数据流式传输到客户端，并将它们附加到 `UIMessage` 的 parts 数组中：

- `createUIMessageStream`：创建数据流。
- `createUIMessageStreamResponse`：创建流式传输数据的响应对象。
- `pipeUIMessageStreamToResponse`：将数据流通过管道写入服务端响应对象。

这些数据使用服务端发送事件（Server-Sent Events，SSE）作为响应流的一部分进行流式传输。

## 设置类型安全的数据流式传输 {#setting-up-type-safe-data-streaming}

首先，为自定义消息类型定义数据 part 的 Schema，确保类型安全：

```tsx title="ai/types.ts"
import { UIMessage } from 'ai';

// Define your custom message type with data part schemas
export type MyUIMessage = UIMessage<
  never, // metadata type
  {
    weather: {
      city: string;
      weather?: string;
      status: 'loading' | 'success';
    };
    notification: {
      message: string;
      level: 'info' | 'warning' | 'error';
    };
  } // data parts type
>;
```

## 从服务端流式传输数据 {#streaming-data-from-the-server}

在服务端路由处理函数中，可以创建 `UIMessageStream`，然后将它传入 `createUIMessageStreamResponse`：

```tsx title="route.ts"
import { openai } from '@ai-sdk/openai';
import {
  convertToModelMessages,
  createUIMessageStream,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
} from 'ai';
import type { MyUIMessage } from '@/ai/types';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const stream = createUIMessageStream<MyUIMessage>({
    execute: ({ writer }) => {
      // 1. Start the assistant message before writing any message parts.
      writer.write({ type: 'start' });

      // 2. Send initial status (transient - won't be added to message history)
      writer.write({
        type: 'data-notification',
        data: { message: 'Processing your request...', level: 'info' },
        transient: true, // This part won't be added to message history
      });

      // 3. Send sources (useful for RAG use cases)
      writer.write({
        type: 'source',
        value: {
          type: 'source',
          sourceType: 'url',
          id: 'source-1',
          url: 'https://weather.com',
          title: 'Weather Data Source',
        },
      });

      // 4. Send data parts with loading state
      writer.write({
        type: 'data-weather',
        id: 'weather-1',
        data: { city: 'San Francisco', status: 'loading' },
      });

      const result = streamText({
        model: "anthropic/claude-sonnet-5.5",
        messages: await convertToModelMessages(messages),
        onEnd() {
          // 5. Update the same data part (reconciliation)
          writer.write({
            type: 'data-weather',
            id: 'weather-1', // Same ID = update existing part
            data: {
              city: 'San Francisco',
              weather: 'sunny',
              status: 'success',
            },
          });

          // 6. Send completion notification (transient)
          writer.write({
            type: 'data-notification',
            data: { message: 'Request completed', level: 'info' },
            transient: true, // Won't be added to message history
          });
        },
      });

      writer.merge(
        toUIMessageStream({ stream: result.stream, sendStart: false }),
      );
    },
  });

  return createUIMessageStreamResponse({ stream });
}
```

你还可以使用 [UIMessage 流协议](/zh-doc-ai-sdk/docs/ai-sdk-ui/stream-protocol/#data-stream-protocol)，从 Python / FastAPI 等自定义后端发送流式数据。

## 可流式传输的数据类型 {#types-of-streamable-data}

### 数据 part（持久化） {#data-parts-persistent}

普通数据 part 会被添加到消息历史中，并出现在 `message.parts` 中：

```tsx
writer.write({
  type: 'data-weather',
  id: 'weather-1', // Optional: enables reconciliation
  data: { city: 'San Francisco', status: 'loading' },
});
```

### 来源 {#sources}

来源适用于 RAG 实现，在这种场景下，你可能需要展示引用了哪些文档或 URL：

```tsx
writer.write({
  type: 'source',
  value: {
    type: 'source',
    sourceType: 'url',
    id: 'source-1',
    url: 'https://example.com',
    title: 'Example Source',
  },
});
```

### 临时数据 part（非持久化） {#transient-data-parts-ephemeral}

临时 part 会被发送到客户端，但不会添加到消息历史中，只能通过 `useChat` 的 `onData` 处理函数访问：

```tsx
// server
writer.write({
  type: 'data-notification',
  data: { message: 'Processing...', level: 'info' },
  transient: true, // Won't be added to message history
});

// client
const [notification, setNotification] = useState();

const { messages } = useChat({
  onData: ({ data, type }) => {
    if (type === 'data-notification') {
      setNotification({ message: data.message, level: data.level });
    }
  },
});
```

## 数据 part 的协调更新 {#data-part-reconciliation}

当你写入具有相同 ID 的数据 part 时，客户端会自动协调并更新该 part。这使得以下动态体验成为可能：

- **协作产物**——实时更新代码、文档或设计。
- **渐进式数据加载**——展示加载状态，直至变成最终结果。
- **实时状态更新**——更新进度条、计数器或状态指示器。
- **交互式组件**——构建随用户交互而演变的 UI 元素。

协调更新会自动进行，只需在写入流时使用相同的 `id` 即可。

## 在客户端处理数据 {#processing-data-on-the-client}

### 使用 onData 回调 {#using-the-ondata-callback}

`onData` 回调对于处理流式数据尤其是临时 part 至关重要：

```tsx title="page.tsx"
import { useChat } from '@ai-sdk/react';
import type { MyUIMessage } from '@/ai/types';

const { messages } = useChat<MyUIMessage>({
  api: '/api/chat',
  onData: dataPart => {
    // Handle all data parts as they arrive (including transient parts)
    console.log('Received data part:', dataPart);

    // Handle different data part types
    if (dataPart.type === 'data-weather') {
      console.log('Weather update:', dataPart.data);
    }

    // Handle transient notifications (ONLY available here, not in message.parts)
    if (dataPart.type === 'data-notification') {
      showToast(dataPart.data.message, dataPart.data.level);
    }
  },
});
```

**重要：** 临时数据 part **只能**通过 `onData` 回调获得。由于它们不会被添加到消息历史中，因此不会出现在 `message.parts` 数组中。

### 渲染持久化数据 part {#rendering-persistent-data-parts}

你可以从消息的 parts 数组中筛选并渲染数据 part：

```tsx title="page.tsx"
const result = (
  <>
    {messages?.map(message => (
      <div key={message.id}>
        {/* Render weather data parts */}
        {message.parts
          .filter(part => part.type === 'data-weather')
          .map((part, index) => (
            <div key={index} className="weather-widget">
              {part.data.status === 'loading' ? (
                <>Getting weather for {part.data.city}...</>
              ) : (
                <>
                  Weather in {part.data.city}: {part.data.weather}
                </>
              )}
            </div>
          ))}

        {/* Render text content */}
        {message.parts
          .filter(part => part.type === 'text')
          .map((part, index) => (
            <div key={index}>{part.text}</div>
          ))}

        {/* Render sources */}
        {message.parts
          .filter(part => part.type === 'source')
          .map((part, index) => (
            <div key={index} className="source">
              Source: <a href={part.url}>{part.title}</a>
            </div>
          ))}
      </div>
    ))}
  </>
);
```

### 完整示例 {#complete-example}

```tsx title="page.tsx"
'use client';

import { useChat } from '@ai-sdk/react';
import { useState } from 'react';
import type { MyUIMessage } from '@/ai/types';

export default function Chat() {
  const [input, setInput] = useState('');

  const { messages, sendMessage } = useChat<MyUIMessage>({
    api: '/api/chat',
    onData: dataPart => {
      // Handle transient notifications
      if (dataPart.type === 'data-notification') {
        console.log('Notification:', dataPart.data.message);
      }
    },
  });

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    sendMessage({ text: input });
    setInput('');
  };

  return (
    <>
      {messages?.map(message => (
        <div key={message.id}>
          {message.role === 'user' ? 'User: ' : 'AI: '}

          {/* Render weather data */}
          {message.parts
            .filter(part => part.type === 'data-weather')
            .map((part, index) => (
              <span key={index} className="weather-update">
                {part.data.status === 'loading' ? (
                  <>Getting weather for {part.data.city}...</>
                ) : (
                  <>
                    Weather in {part.data.city}: {part.data.weather}
                  </>
                )}
              </span>
            ))}

          {/* Render text content */}
          {message.parts
            .filter(part => part.type === 'text')
            .map((part, index) => (
              <div key={index}>{part.text}</div>
            ))}
        </div>
      ))}

      <form onSubmit={handleSubmit}>
        <input
          value={input}
          onChange={e => setInput(e.target.value)}
          placeholder="Ask about the weather..."
        />
        <button type="submit">Send</button>
      </form>
    </>
  );
}
```

## 使用场景 {#use-cases}

- **RAG 应用**——流式传输来源和检索到的文档。
- **实时状态**——展示加载状态与进度更新。
- **协作工具**——将共享产物的实时更新内容流式传输。
- **数据分析**——发送用量数据，而不让消息历史变得杂乱。
- **通知**——展示临时提醒与状态消息。

## 消息元数据与数据 part 的区别 {#message-metadata-vs-data-parts}

[消息元数据](/zh-doc-ai-sdk/docs/ai-sdk-ui/message-metadata/)和数据 part 都允许你在发送消息时附带额外信息，但它们各有不同的用途：

### 消息元数据 {#message-metadata}

消息元数据最适合用来描述整条消息的**消息级信息**：

- 通过 `message.metadata` 附加在消息层级。
- 使用 `toUIMessageStream` 中的 `messageMetadata` 回调发送。
- 适用于时间戳、模型信息、Token 用量和用户上下文。
- 通过自定义元数据类型提供类型安全。

```ts
// Server: Send metadata about the message
return createUIMessageStreamResponse({
  stream: toUIMessageStream({
    stream: result.stream,
    messageMetadata: ({ part }) => {
      if (part.type === 'finish') {
        return {
          model: part.response.modelId,
          totalTokens: part.totalUsage.totalTokens,
          createdAt: Date.now(),
        };
      }
    },
  }),
});
```

### 数据 part {#data-parts}

数据 part 最适合流式传输**动态的任意数据**：

- 通过 `message.parts` 添加到消息的 parts 数组。
- 使用 `createUIMessageStream` 和 `writer.write()` 进行流式传输。
- 可以通过相同 ID 协调和更新。
- 支持不进行持久化的临时 part。
- 适用于动态内容、加载状态和交互式组件。

```ts
// Server: Stream data as part of message content
writer.write({
  type: 'data-weather',
  id: 'weather-1',
  data: { city: 'San Francisco', status: 'loading' },
});
```

有关消息元数据的更多详情，请参阅[消息元数据文档](/zh-doc-ai-sdk/docs/ai-sdk-ui/message-metadata/)。

## 延伸阅读 {#ai-sdk-read-more}

- [传输层](/zh-doc-ai-sdk/docs/ai-sdk-ui/transport/) — 学习如何在 useChat 中使用自定义传输层。
- [读取 UIMessage 流](/zh-doc-ai-sdk/docs/ai-sdk-ui/reading-ui-message-streams/) — 学习如何读取 UIMessage 流。
- [消息元数据](/zh-doc-ai-sdk/docs/ai-sdk-ui/message-metadata/) — 学习如何在 AI SDK UI 中为消息附加和使用元数据。
- [流协议](/zh-doc-ai-sdk/docs/ai-sdk-ui/stream-protocol/) — 进一步了解 AI SDK 支持的流协议。
