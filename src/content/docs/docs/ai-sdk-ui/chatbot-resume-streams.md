---
title: "恢复聊天流"
slug: "docs/ai-sdk-ui/chatbot-resume-streams"
original: "https://ai-sdk.dev/docs/ai-sdk-ui/chatbot-resume-streams"
sourceHash: "dc80c153f06c35a81307fc10b80e4c39d8f92d676ed98f20ae600a8834a85de7"
---

`useChat` 支持在页面重新加载后恢复正在进行的流。利用此功能可以构建包含长时间生成任务的应用。

在可恢复流的配置中，客户端的中止会被视为断开连接。关闭标签页、刷新页面或调用 `stop()` 只会关闭当前 HTTP 连接，不应该取消底层的生成任务。要允许用户停止生成，请提供一个专用的停止接口，用来持久化部分响应、取消正在进行的工作，并清除活动流。更多详情请参阅[停止活动的可恢复流](#stop-an-active-resumable-stream)与[故障排查](/zh-doc-ai-sdk/docs/troubleshooting/abort-breaks-resumable-streams/)。

## 流恢复的工作原理 {#how-stream-resumption-works}

流恢复要求应用持久化消息和活动流。AI SDK 提供连接存储的工具，但你需要自行建立存储方案。

**AI SDK 提供：**

- `useChat` 中的 `resume` 选项，可自动重新连接到活动流。
- 通过 `consumeSseStream` 回调访问输出流。
- 自动向你的恢复接口发送 HTTP 请求。

**你需要构建：**

- 用于跟踪每个聊天所属的流的存储方案。
- 用于存储 UIMessage 流的 Redis。
- 两个 API 接口：POST 用于创建流，GET 用于恢复流。
- 与 [`resumable-stream`](https://www.npmjs.com/package/resumable-stream) 集成，以管理 Redis 存储。

## 前置条件 {#prerequisites}

要在聊天应用中实现可恢复流，需要：

1. **`resumable-stream` 包**：处理流的发布者/订阅者机制。
2. **Redis 实例**：存储流数据（例如[通过 Vercel 使用 Redis](https://vercel.com/marketplace/redis)）。
3. **持久化层**：跟踪每个聊天当前处于活动状态的流 ID（例如数据库）。

## 实现 {#implementation}

### 1. 客户端：启用流恢复 {#client-side-enable-stream-resumption}

使用 `useChat` Hook 的 `resume` 选项启用流恢复。当 `resume` 为 true 时，Hook 会在挂载时自动尝试重新连接该聊天的任何活动流：

```tsx title="app/chat/[chatId]/chat.tsx"
'use client';

import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport, type UIMessage } from 'ai';

export function Chat({
  chatData,
  resume = false,
}: {
  chatData: { id: string; messages: UIMessage[] };
  resume?: boolean;
}) {
  const { messages, sendMessage, status } = useChat({
    id: chatData.id,
    messages: chatData.messages,
    resume, // Enable automatic stream resumption
    transport: new DefaultChatTransport({
      // You must send the id of the chat
      prepareSendMessagesRequest: ({ id, messages }) => {
        return {
          body: {
            id,
            message: messages[messages.length - 1],
          },
        };
      },
    }),
  });

  return <div>{/* Your chat UI */}</div>;
}
```

每次请求都必须携带聊天 ID（参见 `prepareSendMessagesRequest`）。

启用 `resume` 后，`useChat` Hook 会在挂载时发送 `GET` 请求到 `/api/chat/[id]/stream`，检查并恢复任何活动流。

当页面处于后台后重新可见（例如切换浏览器标签页或返回移动应用）时，Hook 也会重新连接。这只发生在流因网络断开而中断的情况下。正常的流和其他错误不会受到影响。

`DefaultChatTransport` 默认将恢复的流视为完整重放，与下文 `resumable-stream` 配置返回的内容一致。收到第一个 `start` 块时，客户端会重置中断的响应并从重放数据重建响应。这可以避免网络断开后出现重复的文本、思考过程和步骤 parts。

如果恢复接口仅发送剩余的数据块，请设置 `resumeStreamIsReplay: false`。即使续传包含与原消息 ID 相同的 `start` 块，该设置也会保留中断时的响应：

```ts
const transport = new DefaultChatTransport({
  resumeStreamIsReplay: false,
});
```

如果续传省略 `start` 块，无论哪种设置，客户端都会保留中断前的流式状态。继续处理活动的文本或思考 parts 要求使用同一个 Chat 实例；重新加载页面不会保留该流式状态，因此页面重载应使用完整重放。

默认 transport 会将聊天 ID 进行 URL 编码，使其成为单个路径段。如果 ID 是 `.` 或 `..`，将抛出 `InvalidArgumentError`，因为 URL 解析器会将它们解释为路径遍历段。

首先创建用于生成可恢复流的 POST 处理函数。

### 2. 创建 POST 处理函数 {#create-the-post-handler}

POST 处理函数通过 `consumeSseStream` 回调创建可恢复流：

```ts title="app/api/chat/route.ts"
import { openai } from '@ai-sdk/openai';
import { readChat, saveChat } from '@util/chat-store';
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  generateId,
  streamText,
  toUIMessageStream,
  type UIMessage,
} from 'ai';
import { after } from 'next/server';
import { createResumableStreamContext } from 'resumable-stream';

export async function POST(req: Request) {
  const {
    message,
    id,
  }: {
    message: UIMessage | undefined;
    id: string;
  } = await req.json();

  const chat = await readChat(id);
  let messages = chat.messages;

  messages = [...messages, message!];

  // Clear any previous active stream and save the user message
  saveChat({ id, messages, activeStreamId: null });

  const result = streamText({
    model: 'openai/gpt-6-luna',
    messages: await convertToModelMessages(messages),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({
      stream: result.stream,
      originalMessages: messages,
      generateMessageId: generateId,
      onEnd: ({ messages }) => {
        // Clear the active stream when finished
        saveChat({ id, messages, activeStreamId: null });
      },
    }),
    async consumeSseStream({ stream }) {
      const streamId = generateId();

      // Create a resumable stream from the SSE stream
      const streamContext = createResumableStreamContext({ waitUntil: after });
      await streamContext.createNewResumableStream(streamId, () => stream);

      // Update the chat with the active stream ID
      saveChat({ id, activeStreamId: streamId });
    },
  });
}
```

### 3. 实现 GET 处理函数 {#implement-the-get-handler}

在 `/api/chat/[id]/stream` 创建一个 GET 处理函数，该函数：

1. 从路由参数读取聊天 ID。
2. 加载聊天数据，检查是否存在活动流。
3. 如果没有活动流，返回 204（No Content）。
4. 如果找到现有流，就恢复该流。

```ts title="app/api/chat/[id]/stream/route.ts"
import { readChat } from '@util/chat-store';
import { UI_MESSAGE_STREAM_HEADERS } from 'ai';
import { after } from 'next/server';
import { createResumableStreamContext } from 'resumable-stream';

export async function GET(
  _: Request,
  { params }: { params: Promise<{ id: string }> },
) {
  const { id } = await params;

  const chat = await readChat(id);

  if (chat.activeStreamId == null) {
    // no content response when there is no active stream
    return new Response(null, { status: 204 });
  }

  const streamContext = createResumableStreamContext({
    waitUntil: after,
  });

  return new Response(
    await streamContext.resumeExistingStream(chat.activeStreamId),
    { headers: UI_MESSAGE_STREAM_HEADERS },
  );
}
```

Next.js 的 `after` 函数允许工作在响应发送后继续进行。这确保即使初始响应已返回客户端，可恢复流仍会保存在 Redis 中，从而能够在以后重新连接。

## 工作原理 {#how-it-works}

### 请求生命周期 {#request-lifecycle}

:::info[原文图例]
展示可恢复流请求的架构及生命周期的图示：[查看官网原图](https://ai-sdk.dev/docs/ai-sdk-ui/chatbot-resume-streams#request-lifecycle)。
:::

上图展示了可恢复流的完整生命周期：

1. **创建流**：发送新消息时，POST 处理函数使用 `streamText` 生成响应。`consumeSseStream` 回调创建具有唯一 ID 的可恢复流，并通过 `resumable-stream` 包将其存储在 Redis 中。
2. **跟踪流**：持久化层在聊天数据中保存 `activeStreamId`。
3. **客户端重新连接**：当客户端重新连接（重新加载页面，或网络断开后返回处于后台的页面）时，`resume` 选项触发向 `/api/chat/[id]/stream` 发送 GET 请求。
4. **恢复流**：GET 处理函数检查 `activeStreamId`，并使用 `resumeExistingStream` 重新连接。如果不存在活动流，返回 204（No Content）响应。
5. **结束时清理**：流结束时，`onEnd` 回调通过将 `activeStreamId` 设为 `null` 来清除该字段。

## 自定义恢复接口 {#customize-the-resume-endpoint}

默认情况下，`useChat` Hook 会在恢复时向 `/api/chat/[id]/stream` 发送 GET 请求。使用 `DefaultChatTransport` 的 `prepareReconnectToStreamRequest` 选项，可以自定义此接口、凭据及请求头：

该回调接收原始的、未编码的 ID。其返回的 `api` URL 会被原样使用，因此如果自定义 URL 中包含 ID，需要自行编码并校验。

```tsx title="app/chat/[chatId]/chat.tsx"
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';

export function Chat({ chatData, resume }) {
  const { messages, sendMessage } = useChat({
    id: chatData.id,
    messages: chatData.messages,
    resume,
    transport: new DefaultChatTransport({
      // Customize reconnect settings (optional)
      prepareReconnectToStreamRequest: ({ id }) => {
        return {
          api: `/api/chat/${encodeURIComponent(id)}/stream`,
          // Or use a different pattern:
          // api: `/api/streams/${encodeURIComponent(id)}/resume`,
          // api: `/api/resume-chat?id=${encodeURIComponent(id)}`,
          credentials: 'include', // Include cookies/auth
          headers: {
            Authorization: 'Bearer token',
            'X-Custom-Header': 'value',
          },
        };
      },
    }),
  });

  return <div>{/* Your chat UI */}</div>;
}
```

这样就可以：

- 匹配已有 API 路由结构。
- 添加查询参数或自定义路径。
- 集成不同的后端架构。

## 停止活动的可恢复流 {#stop-an-active-resumable-stream}

`useChat` 提供 `stop()` 函数来中止当前客户端请求。在可恢复流的配置中，这种中止是断开连接的信号，而不是停止生成的请求。

流恢复允许客户端在原始连接关闭后重新连接到活动流。为使其成为可能，即使没有客户端正在消费流，服务端也会保持流运行。如果用户刷新页面、关闭标签页、丢失连接或导航离开，客户端之后仍可通过 `resumeStream()` 重新连接。

因此，客户端中止（例如关闭或刷新页面）仅会关闭当前 HTTP 连接。这并不是取消底层工作的请求。如果停止按钮只调用 `stop()`，模型请求、后台任务、工作流或流写入器仍可能继续运行，客户端也可以重新连接同一个活动流。

为支持明确的停止按钮，请创建专用的停止接口。该接口应接收客户端当前的助手消息、持久化该部分响应、取消产生该流的工作，并清除该聊天的活动流记录。

流恢复还需要应用存储从聊天指向可恢复流的引用。本指南将该引用称为 `activeStreamId`。恢复接口使用它寻找要重新连接的流；停止接口使用同一个值寻找要取消的工作，并避免清除在停止请求尚未完成时可能已启动的较新流。

### 客户端：发送当前助手消息 {#client-side-send-the-current-assistant-message}

聊天配置与上面的可恢复流配置相同。要添加停止行为，请先将最新的部分助手消息发送到停止接口，再停止本地聊天流。

当客户端知道活动流 ID 时，将其包含在请求中。这使服务端能够忽略在较新流已经启动之后才到达的过时停止请求。

```tsx title="app/chat/[chatId]/chat.tsx"
'use client';

import { useChat } from '@ai-sdk/react';
import { type UIMessage } from 'ai';

export function Chat({
  chatData,
  resume = false,
}: {
  chatData: {
    id: string;
    messages: UIMessage[];
    activeStreamId?: string | null;
  };
  resume?: boolean;
}) {
  const chat = useChat({
    id: chatData.id,
    messages: chatData.messages,
    resume,
  });

  const stop = () => {
    const lastMessage = chat.messages[chat.messages.length - 1];
    const assistantMessage =
      lastMessage?.role === 'assistant' ? lastMessage : undefined;

    void fetch(`/api/chat/${encodeURIComponent(chatData.id)}/stop`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(
        assistantMessage || chatData.activeStreamId
          ? {
              assistantMessage,
              activeStreamId: chatData.activeStreamId,
            }
          : {},
      ),
    });

    void chat.stop();
  };

  return <button onClick={stop}>Stop</button>;
}
```

停止请求告诉服务端取消正在进行的工作。`chat.stop()` 则停止本地客户端继续读取数据块。

### 服务端：停止活动工作并清除流 {#server-side-stop-the-active-work-and-clear-the-stream}

停止接口应当：

1. 加载聊天并读取 `activeStreamId`。
2. 如果发送了助手消息快照，则持久化该快照。
3. 取消产生流的工作。
4. 仅当 `activeStreamId` 仍指向同一个流时清除它。

```ts title="app/api/chat/[id]/stop/route.ts"
import { readChat, saveChat } from '@util/chat-store';
import { type UIMessage } from 'ai';

type StopRequest = {
  activeStreamId?: string | null;
  assistantMessage?: UIMessage;
};

export async function POST(
  req: Request,
  { params }: { params: Promise<{ id: string }> },
) {
  const { id } = await params;
  const chat = await readChat(id);

  if (chat.activeStreamId == null) {
    return Response.json({ success: true });
  }

  const activeStreamId = chat.activeStreamId;
  const body = (await req.json().catch(() => ({}))) as StopRequest;

  if (body.activeStreamId != null && body.activeStreamId !== activeStreamId) {
    return Response.json({ success: true });
  }

  if (body.assistantMessage) {
    await saveAssistantSnapshot({
      chatId: id,
      message: body.assistantMessage,
    });
  }

  await markStreamAsStopped(activeStreamId);
  await cancelActiveWork(activeStreamId);

  const latestChat = await readChat(id);
  if (latestChat.activeStreamId === activeStreamId) {
    await saveChat({ id, activeStreamId: null });
  }

  return Response.json({ success: true });
}
```

`markStreamAsStopped` 和 `cancelActiveWork` 取决于你的后端。在基于 Redis 的可恢复流配置中，可以关闭已存储的流并中止正在写入该流的模型请求。在工作流配置中，可以取消拥有该流的工作流运行。在任务队列配置中，可以取消任务或写入任务会检查的取消标记。

`activeStreamId` 可以标识重放状态、生产者状态，或两者兼有。如果在你的系统中两者是分开的，就需要随聊天存储足够的信息，以便取消向流写入数据的生产者。

通过插入或合并方式持久化助手消息快照。避免用较旧的客户端快照覆盖较新的服务端写入消息。

### 将导航与停止分开处理 {#keep-navigation-separate-from-stop}

不要在路由清理代码中调用停止接口。路由清理是断开连接，而不是明确停止。用户刷新页面或导航离开时，活动流应保持可恢复。

仅在用户明确执行操作（如按下停止按钮）时调用停止接口。

用户停止流之后，应避免自动尝试重新连接该聊天，直到用户发送另一条消息或明确重试。否则，客户端可能在取消尚未完成时重新连接。

## 重要注意事项 {#important-considerations}

- **流过期**：Redis 中的流在设定的时间后过期（可在 `resumable-stream` 包中配置）。
- **多个客户端**：多个客户端可以同时连接同一个流。
- **错误处理**：如果没有活动流，GET 处理函数返回 204（No Content）状态码。
- **安全性**：确保创建与恢复流时均具有适当的身份认证与授权。
- **竞态条件**：启动新流时清除 `activeStreamId`，防止恢复过时的流。

[在 GitHub 上查看示例](https://github.com/vercel/ai/blob/main/examples/next)

---

## 延伸阅读 {#ai-sdk-read-more}

- [生成式用户界面](/zh-doc-ai-sdk/docs/ai-sdk-ui/generative-user-interfaces/)：了解如何使用 AI SDK UI 构建生成式 UI。
- [文本补全](/zh-doc-ai-sdk/docs/ai-sdk-ui/completion/)：了解如何使用 `useCompletion` Hook。
- [对象生成](/zh-doc-ai-sdk/docs/ai-sdk-ui/object-generation/)：了解如何使用 `useObject` Hook。
- [流式传输自定义数据](/zh-doc-ai-sdk/docs/ai-sdk-ui/streaming-data/)：了解如何将自定义数据从服务端流式传输到客户端。
