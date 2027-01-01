---
title: "消息元数据"
slug: "docs/ai-sdk-ui/message-metadata"
original: "https://ai-sdk.dev/docs/ai-sdk-ui/message-metadata"
sourceHash: "98f0f69ac066a1009c6f352e1e60678887e77a60c2aa96f1972d7b36f81a729a"
---

消息元数据允许你在消息级别附加自定义信息。这有助于追踪时间戳、模型信息、Token 用量、用户上下文及其他消息级数据。

## 概览 {#overview}

消息元数据与[数据 part](/zh-doc-ai-sdk/docs/ai-sdk-ui/streaming-data/) 不同，它附加在消息层级，而不是消息内容的一部分。数据 part 非常适合构成消息一部分的动态内容，而元数据非常适合描述消息本身的信息。

## 快速开始 {#getting-started}

以下是一个使用消息元数据追踪时间戳和模型信息的简单示例：

### 定义元数据类型 {#defining-metadata-types}

首先定义元数据类型，以确保类型安全：

```tsx title="app/types.ts"
import { UIMessage } from 'ai';
import { z } from 'zod';

// Define your metadata schema
export const messageMetadataSchema = z.object({
  createdAt: z.number().optional(),
  model: z.string().optional(),
  totalTokens: z.number().optional(),
});

export type MessageMetadata = z.infer<typeof messageMetadataSchema>;

// Create a typed UIMessage
export type MyUIMessage = UIMessage<MessageMetadata>;
```

### 从服务端发送元数据 {#sending-metadata-from-the-server}

使用 `toUIMessageStream` 中的 `messageMetadata` 回调，在流式传输的不同阶段发送元数据：

```ts title="app/api/chat/route.ts" {21-29,31-37}
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
} from 'ai';
import type { MyUIMessage } from '@/types';

export async function POST(req: Request) {
  const { messages }: { messages: MyUIMessage[] } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({
      stream: result.stream,
      originalMessages: messages, // pass this in for type-safe return objects
      messageMetadata: ({ part }) => {
        // Send metadata when streaming starts
        if (part.type === 'start') {
          return {
            createdAt: Date.now(),
            model: 'your-model-id',
          };
        }

        // Send additional metadata when streaming completes
        if (part.type === 'finish') {
          return {
            totalTokens: part.totalUsage.totalTokens,
          };
        }
      },
    }),
  });
}
```

为使 `messageMetadata` 返回的对象具有类型安全性，请传入使用自定义 UIMessage 类型标注过的 `originalMessages` 参数。

### 在客户端访问元数据 {#accessing-metadata-on-the-client}

通过 `message.metadata` 属性访问元数据：

```tsx title="app/page.tsx" {8,20-23,33-36}
'use client';

import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';
import type { MyUIMessage } from '@/types';

export default function Chat() {
  const { messages } = useChat<MyUIMessage>({
    transport: new DefaultChatTransport({
      api: '/api/chat',
    }),
  });

  return (
    <div>
      {messages.map(message => (
        <div key={message.id}>
          <div>
            {message.role === 'user' ? 'User: ' : 'AI: '}
            {message.metadata?.createdAt && (
              <span className="text-sm text-gray-500">
                {new Date(message.metadata.createdAt).toLocaleTimeString()}
              </span>
            )}
          </div>

          {/* Render message content */}
          {message.parts.map((part, index) =>
            part.type === 'text' ? <div key={index}>{part.text}</div> : null,
          )}

          {/* Display additional metadata */}
          {message.metadata?.totalTokens && (
            <div className="text-xs text-gray-400">
              {message.metadata.totalTokens} tokens
            </div>
          )}
        </div>
      ))}
    </div>
  );
}
```

对于在生成期间不断变化的任意流式数据，请考虑改用[数据 part](/zh-doc-ai-sdk/docs/ai-sdk-ui/streaming-data/)。

## 常见使用场景 {#common-use-cases}

消息元数据非常适合以下用途：

- **时间戳**：消息创建或完成的时间。
- **模型信息**：使用了哪个 AI 模型。
- **Token 用量**：追踪成本和用量限制。
- **用户上下文**：用户 ID、会话信息。
- **性能指标**：生成时间、首个 Token 耗时。
- **质量指标**：结束原因、置信度评分。

## 另请参阅 {#see-also}

- [聊天机器人指南](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot/#message-metadata) —— 在构建聊天机器人的场景中使用消息元数据。
- [流式传输数据](/zh-doc-ai-sdk/docs/ai-sdk-ui/streaming-data/#message-metadata-vs-data-parts) —— 与数据 part 的比较。
- [UIMessage 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/ui-message/) —— 完整的 UIMessage 类型参考。
