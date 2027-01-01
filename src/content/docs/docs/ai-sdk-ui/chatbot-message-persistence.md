---
title: "聊天消息持久化"
slug: "docs/ai-sdk-ui/chatbot-message-persistence"
original: "https://ai-sdk.dev/docs/ai-sdk-ui/chatbot-message-persistence"
sourceHash: "093cbdfee52b1440a3b97768a1a54c484bb085b2cb1e01bacbc11122ba3c00c9"
---

对大多数 AI 聊天机器人而言，能够保存和加载聊天消息至关重要。
本指南展示如何使用 `useChat` 和 `streamText` 实现消息持久化。

本指南不涵盖授权、错误处理或其他实际应用中的注意事项。它旨在提供一个实现消息持久化的简单示例。

## 开始新的聊天 {#starting-a-new-chat}

当用户导航至聊天页面时，如果没有提供聊天 ID，我们就需要创建一个新的聊天，并重定向到携带新聊天 ID 的聊天页面。

```tsx title="app/chat/page.tsx"
import { redirect } from 'next/navigation';
import { createChat } from '@util/chat-store';

export default async function Page() {
  const id = await createChat(); // create a new chat
  redirect(`/chat/${id}`); // redirect to chat page, see below
}
```

示例中的聊天存储实现采用文件保存聊天消息。
在实际应用中，你会使用数据库或云存储服务，并从数据库获取聊天 ID。
不过，这些函数接口的设计使它们很容易替换为其他实现。

```tsx title="util/chat-store.ts"
import { generateId } from 'ai';
import { existsSync, mkdirSync } from 'fs';
import { writeFile } from 'fs/promises';
import path from 'path';

// Treat chat IDs as opaque tokens before using them in file paths.
const chatIdRegex = /^[A-Za-z0-9_-]+$/;

export async function createChat(): Promise<string> {
  const id = generateId(); // generate a unique chat ID
  await writeFile(getChatFile(id), '[]'); // create an empty chat file
  return id;
}

function getChatFile(id: string): string {
  if (!chatIdRegex.test(id)) {
    throw new Error('Invalid chat ID');
  }

  const chatDir = path.resolve(process.cwd(), '.chats');
  const chatFile = path.resolve(chatDir, `${id}.json`);

  // Defense in depth: keep the resolved file inside the chat directory.
  if (!chatFile.startsWith(`${chatDir}${path.sep}`)) {
    throw new Error('Invalid chat ID');
  }

  if (!existsSync(chatDir)) mkdirSync(chatDir, { recursive: true });
  return chatFile;
}
```

聊天 ID 可能来自 URL 或请求体，因此在将其用于文件路径之前，请将它作为不透明的标识符进行校验。检查解析后的路径能确保该文件始终位于预期的 `.chats` 目录内。

## 加载现有聊天 {#loading-an-existing-chat}

当用户导航至携带聊天 ID 的聊天页面时，需要从存储中加载聊天消息。

我们的基于文件的聊天存储中，`loadChat` 函数实现如下：

```tsx title="util/chat-store.ts"
import { UIMessage } from 'ai';
import { readFile } from 'fs/promises';

export async function loadChat(id: string): Promise<UIMessage[]> {
  return JSON.parse(await readFile(getChatFile(id), 'utf8'));
}

// ... rest of the file
```

## 在服务端校验消息 {#validating-messages-on-the-server}

当在服务端处理包含工具调用、自定义元数据或数据片段的消息时，在将它们发送给模型之前，应使用 `validateUIMessages` 进行校验。

### 持久化流式工具输入 {#persisting-streaming-tool-input}

处于 `input-streaming` 状态的工具片段在工具参数仍在陆续到达时包含 `rawInput`。请持久化完整的 UI 消息，包括该字段，这样恢复后的流就能够将后续工具输入的增量内容追加到中断前实际接收到的文本之后。AI SDK 会在每个增量到达时更新 `rawInput`，并在工具输入就绪后移除它。

### 迁移已弃用的工具 `rawInput` {#migrating-deprecated-tool-rawinput}

早期持久化的处于 `output-error` 状态的工具片段可能包含 `rawInput`。
该字段已弃用，将在下一个主版本移除。请改用 `input` 保存工具参数。当 `validateUIMessages`、`safeValidateUIMessages` 或 `convertToModelMessages` 遇到已经定义的 `rawInput` 值时，AI SDK 会发出弃用警告。当 UI 流处理过程根据 `rawInput` 重建静态的 `output-error` 片段时，也会发出警告。

对于每个旧版片段，在 `input` 为 `null` 或 `undefined` 时将 `rawInput` 复制至 `input`，然后移除 `rawInput`，完成迁移。这样可以保留现有向后兼容的转换行为：

```ts
import { isToolUIPart } from 'ai';

const migratedParts = message.parts.map(part => {
  if (
    !isToolUIPart(part) ||
    part.state !== 'output-error' ||
    !('rawInput' in part) ||
    part.rawInput === undefined
  ) {
    return part;
  }

  const { rawInput, ...partWithoutRawInput } = part;

  return {
    ...partWithoutRawInput,
    input: part.input ?? rawInput,
  };
});
```

### 根据工具进行校验 {#validation-with-tools}

当消息中包含工具调用时，请根据你的工具定义对其进行校验：

```tsx title="app/api/chat/route.ts" {7-8,14-27,35-45}
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
  UIMessage,
  validateUIMessages,
  tool,
} from 'ai';
import { z } from 'zod';
import { loadChat, saveChat } from '@util/chat-store';
import { dataSchemas, metadataSchema } from '@util/schemas';

// Define your tools
const tools = {
  weather: tool({
    description: 'Get weather information',
    inputSchema: z.object({
      location: z.string(),
      units: z.enum(['celsius', 'fahrenheit']),
    }),
    execute: async ({ location, units }) => {
      /* tool implementation */
    },
  }),
  // other tools
};

export async function POST(req: Request) {
  const { message, id } = await req.json();

  // Load previous messages from database
  const previousMessages = await loadChat(id);

  // Append new message to previousMessages messages
  const messages = [...previousMessages, message];

  // Validate loaded messages against
  // tools, data parts schema, and metadata schema
  const validatedMessages = await validateUIMessages({
    messages,
    tools, // Ensures tool calls in messages match current schemas
    dataSchemas,
    metadataSchema,
  });

  const result = streamText({
    model: 'openai/gpt-6-luna',
    messages: await convertToModelMessages(validatedMessages),
    tools,
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({
      stream: result.stream,
      originalMessages: messages,
      onEnd: ({ messages }) => {
        saveChat({ chatId: id, messages });
      },
    }),
  });
}
```

### 处理校验错误 {#handling-validation-errors}

当数据库中的消息与当前 Schema 不匹配时，请妥善处理校验错误：

```tsx title="app/api/chat/route.ts" {3,10-24}
import {
  convertToModelMessages,
  streamText,
  validateUIMessages,
  TypeValidationError,
} from 'ai';
import { type MyUIMessage } from '@/types';

export async function POST(req: Request) {
  const { message, id } = await req.json();

  // Load and validate messages from database
  let validatedMessages: MyUIMessage[];

  try {
    const previousMessages = await loadMessagesFromDB(id);
    validatedMessages = await validateUIMessages({
      // append the new message to the previous messages:
      messages: [...previousMessages, message],
      tools,
      metadataSchema,
    });
  } catch (error) {
    if (error instanceof TypeValidationError) {
      // Log validation error for monitoring
      console.error('Database messages validation failed:', error);
      // Could implement message migration or filtering here
      // For now, start with empty history
      validatedMessages = [];
    } else {
      throw error;
    }
  }

  // Continue with validated messages...
}
```

## 显示聊天 {#displaying-the-chat}

从存储中加载消息后，可以在聊天 UI 中显示它们。下面展示如何设置页面组件及聊天显示：

```tsx title="app/chat/[id]/page.tsx"
import { loadChat } from '@util/chat-store';
import Chat from '@ui/chat';

export default async function Page(props: { params: Promise<{ id: string }> }) {
  const { id } = await props.params;
  const messages = await loadChat(id);
  return <Chat id={id} initialMessages={messages} />;
}
```

聊天组件使用 `useChat` Hook 管理会话：

```tsx title="ui/chat.tsx" {10-16}
'use client';

import { UIMessage, useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';
import { useState } from 'react';

export default function Chat({
  id,
  initialMessages,
}: { id?: string | undefined; initialMessages?: UIMessage[] } = {}) {
  const [input, setInput] = useState('');
  const { sendMessage, messages } = useChat({
    id, // use the provided chat ID
    messages: initialMessages, // load initial messages
    transport: new DefaultChatTransport({
      api: '/api/chat',
    }),
  });

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (input.trim()) {
      sendMessage({ text: input });
      setInput('');
    }
  };

  // simplified rendering code, extend as needed:
  return (
    <div>
      {messages.map(m => (
        <div key={m.id}>
          {m.role === 'user' ? 'User: ' : 'AI: '}
          {m.parts
            .map(part => (part.type === 'text' ? part.text : ''))
            .join('')}
        </div>
      ))}

      <form onSubmit={handleSubmit}>
        <input
          value={input}
          onChange={e => setInput(e.target.value)}
          placeholder="Type a message..."
        />
        <button type="submit">Send</button>
      </form>
    </div>
  );
}
```

## 存储消息 {#storing-messages}

`useChat` 会将聊天 ID 和消息发送至后端。

`useChat` 的消息格式不同于 `ModelMessage` 格式。`useChat` 消息格式专为前端显示设计，并包含 `id` 和 `createdAt` 等附加字段。我们建议以 `useChat` 的消息格式存储消息。

从存储中加载包含工具、元数据或自定义数据片段的消息时，请在处理之前使用 `validateUIMessages` 对它们进行校验（参见上面的[校验一节](#validating-messages-on-the-server)）。

消息的存储在 `toUIMessageStream` 函数的 `onEnd` 回调中完成。
`onEnd` 接收到包含新 AI 响应的完整消息，以 `UIMessage[]` 的形式提供。

```tsx title="app/api/chat/route.ts" {12,17-25}
import { openai } from '@ai-sdk/openai';
import { saveChat } from '@util/chat-store';
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
  UIMessage,
} from 'ai';

export async function POST(req: Request) {
  const { messages, chatId }: { messages: UIMessage[]; chatId: string } =
    await req.json();

  const result = streamText({
    model: 'openai/gpt-6-luna',
    messages: await convertToModelMessages(messages),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({
      stream: result.stream,
      originalMessages: messages,
      onEnd: ({ messages }) => {
        saveChat({ chatId, messages });
      },
    }),
  });
}
```

消息的实际存储由 `saveChat` 函数完成。在我们基于文件的聊天存储中，实现如下：

```tsx title="util/chat-store.ts"
import { UIMessage } from 'ai';
import { writeFile } from 'fs/promises';

export async function saveChat({
  chatId,
  messages,
}: {
  chatId: string;
  messages: UIMessage[];
}): Promise<void> {
  const content = JSON.stringify(messages, null, 2);
  await writeFile(getChatFile(chatId), content);
}

// ... rest of the file
```

如果使用提示词缓存，请将消息存储为能够保留 JSON 对象键顺序的类型，例如 Postgres 的 `json` 或 `text` 列。会重新排列键的类型（例如 Postgres `jsonb` 或 DynamoDB map）会改变工具调用和工具结果在请求中的文本，造成缓存未命中。参见[已存储消息导致提示词缓存未命中](/zh-doc-ai-sdk/docs/troubleshooting/prompt-cache-misses-with-stored-messages/)。

## 消息 ID {#message-ids}

除聊天 ID 外，每条消息也有自己的 ID。
例如，可以利用该消息 ID 对单条消息进行操作。

### 客户端与服务端生成 ID {#client-side-vs-server-side-id-generation}

默认情况下，消息 ID 在客户端生成：

- 用户消息 ID 由客户端的 `useChat` Hook 生成。
- AI 响应消息 ID 也由客户端的 `useChat` 生成，除非服务端在流中发送了 ID（见下文）。

对于不需要持久化的应用，客户端生成 ID 完全适用。
不过，**对于持久化场景，应当使用存储前已经稳定的消息 ID**，以确保跨会话的一致性，并防止恢复消息时发生 ID 冲突。

下方的服务端选项控制所生成的助手响应消息的 ID。用户消息 ID 由 `useChat` 在向 API 路由发送请求之前创建，因此，保存传入的请求消息时，请保留这些客户端生成的 ID；或者在发送或存储用户消息前生成并持久化自己的用户消息 ID。

### 配置服务端 ID 生成 {#setting-up-server-side-id-generation}

实现持久化时，有两种方式为助手响应消息生成服务端 ID：

1. **在 `toUIMessageStream` 中使用 `generateMessageId`**
2. **通过 `createUIMessageStream` 在起始消息片段中设置 ID**

#### 方式 1：在 `toUIMessageStream` 中使用 `generateMessageId` {#option-1-using-generatemessageid-in-touimessagestream}

可以通过 [`createIdGenerator()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-id-generator/) 提供 ID 生成器，从而控制 ID 格式：

```tsx title="app/api/chat/route.ts" {18-22}
import {
  createIdGenerator,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
} from 'ai';

export async function POST(req: Request) {
  // ...
  const result = streamText({
    // ...
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({
      stream: result.stream,
      originalMessages: messages,
      // Generate consistent server-side IDs for persistence:
      generateMessageId: createIdGenerator({
        prefix: 'msg',
        size: 16,
      }),
      onEnd: ({ messages }) => {
        saveChat({ chatId, messages });
      },
    }),
  });
}
```

#### 方式 2：使用 `createUIMessageStream` 设置 ID {#option-2-setting-ids-with-createuimessagestream}

或者，可以使用 `createUIMessageStream`，通过写入起始消息片段来控制消息 ID：

```tsx title="app/api/chat/route.ts" {15-19,26-28}
import {
  convertToModelMessages,
  generateId,
  streamText,
  createUIMessageStream,
  createUIMessageStreamResponse,
  toUIMessageStream,
} from 'ai';

export async function POST(req: Request) {
  const { messages, chatId } = await req.json();

  const stream = createUIMessageStream({
    execute: async ({ writer }) => {
      // Write start message part with custom ID
      writer.write({
        type: 'start',
        messageId: generateId(), // Generate server-side ID for persistence
      });

      const result = streamText({
        model: 'openai/gpt-6-luna',
        messages: await convertToModelMessages(messages),
      });

      writer.merge(
        toUIMessageStream({ stream: result.stream, sendStart: false }),
      ); // omit start message part
    },
    originalMessages: messages,
    onEnd: ({ responseMessage }) => {
      // save your chat here
    },
  });

  return createUIMessageStreamResponse({ stream });
}
```

对于不需要持久化的客户端应用，仍然可以自定义客户端 ID 的生成：

```tsx title="ui/chat.tsx"
import { createIdGenerator } from 'ai';
import { useChat } from '@ai-sdk/react';

const { ... } = useChat({
  generateId: createIdGenerator({
    prefix: 'msgc',
    size: 16,
  }),
  // ...
});
```

## 仅发送最后一条消息 {#sending-only-the-last-message}

实现消息持久化之后，可能希望只将最后一条消息发送至服务端。
这样可以减少每次请求发送至服务端的数据量，从而改善性能。

要实现这一点，可以向传输层提供 `prepareSendMessagesRequest` 函数。
该函数接收消息和聊天 ID，并返回将发往服务端的请求体。

```tsx title="ui/chat.tsx" {7-12}
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';

const {
  // ...
} = useChat({
  // ...
  transport: new DefaultChatTransport({
    api: '/api/chat',
    // only send the last message to the server:
    prepareSendMessagesRequest({ messages, id }) {
      return { body: { message: messages[messages.length - 1], id } };
    },
  }),
});
```

随后在服务端加载此前的消息，并将新消息追加至此前的消息。如果消息包含工具、元数据或自定义数据片段，你应当对它们进行校验：

```tsx title="app/api/chat/route.ts" {18-24}
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  toUIMessageStream,
  UIMessage,
  validateUIMessages,
} from 'ai';
// import your tools and schemas

export async function POST(req: Request) {
  // get the last message from the client:
  const { message, id } = await req.json();

  // load the previous messages from the server:
  const previousMessages = await loadChat(id);

  // validate messages if they contain tools, metadata, or data parts:
  const validatedMessages = await validateUIMessages({
    // append the new message to the previous messages:
    messages: [...previousMessages, message],
    tools, // if using tools
    metadataSchema, // if using custom metadata
    dataSchemas, // if using custom data parts
  });

  const result = streamText({
    // ...
    messages: await convertToModelMessages(validatedMessages),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({
      stream: result.stream,
      originalMessages: validatedMessages,
      onEnd: ({ messages }) => {
        saveChat({ chatId: id, messages });
      },
    }),
  });
}
```

## 处理客户端断开连接 {#handling-client-disconnects}

默认情况下，AI SDK 的 `streamText` 函数会对语言模型供应商施加背压（backpressure），以避免消耗尚未被请求的 Token。

然而，这意味着当客户端断开连接（例如关闭浏览器标签页或出现网络问题）时，来自大语言模型的流会被中止，会话最终可能处于不完整状态。

假设已有[存储方案](#storing-messages)，可以使用 `consumeStream` 方法在后端消费流，然后照常保存结果。
`consumeStream` 实际上移除了背压，这意味着即使客户端已经断开连接，结果也会得到保存。

```tsx title="app/api/chat/route.ts" {19-21}
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
  UIMessage,
} from 'ai';
import { saveChat } from '@util/chat-store';

export async function POST(req: Request) {
  const { messages, chatId }: { messages: UIMessage[]; chatId: string } =
    await req.json();

  const result = streamText({
    model,
    messages: await convertToModelMessages(messages),
  });

  // consume the stream to ensure it runs to completion & triggers onEnd
  // even when the client response is aborted:
  result.consumeStream(); // no await

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({
      stream: result.stream,
      originalMessages: messages,
      onEnd: ({ messages }) => {
        saveChat({ chatId, messages });
      },
    }),
  });
}
```

断开连接后，当客户端重新加载页面时，将从存储方案中恢复聊天。

在生产应用中，还应在存储的消息中跟踪请求状态（进行中、已完成），并在客户端使用它，以处理客户端在断开连接后重新加载页面、而流式传输尚未完成的情况。

为了更可靠地处理断开连接的情况，可以在连接中断后支持恢复流。更多信息请参阅[恢复聊天流](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-resume-streams/)文档。

---

## 延伸阅读 {#ai-sdk-read-more}

- [聊天机器人工具用法](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-tool-usage/)：了解如何将工具与 `useChat` Hook 搭配使用。
- [生成式用户界面](/zh-doc-ai-sdk/docs/ai-sdk-ui/generative-user-interfaces/)：了解如何使用 AI SDK UI 构建生成式 UI。
- [文本补全](/zh-doc-ai-sdk/docs/ai-sdk-ui/completion/)：了解如何使用 `useCompletion` Hook。
- [对象生成](/zh-doc-ai-sdk/docs/ai-sdk-ui/object-generation/)：了解如何使用 `useObject` Hook。
