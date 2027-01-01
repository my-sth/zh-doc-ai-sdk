---
title: "传输层"
slug: "docs/ai-sdk-ui/transport"
original: "https://ai-sdk.dev/docs/ai-sdk-ui/transport"
sourceHash: "9dac93aae1f0ed0a0467255c952cb1a1e0eadce59d78a6545dfdffc135fb3009"
---

`useChat` 的传输系统允许你细粒度控制消息如何发送到 API 端点，以及如何处理响应。对于 WebSocket 等其他通信协议、自定义身份认证方式或者专门的后端集成，这尤为有用。

## 默认传输层 {#default-transport}

默认情况下，`useChat` 使用 HTTP POST 请求将消息发送到 `/api/chat`：

```tsx
import { useChat } from '@ai-sdk/react';

// Uses default HTTP transport
const { messages, sendMessage } = useChat();
```

这等同于：

```tsx
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai/ui';

const { messages, sendMessage } = useChat({
  transport: new DefaultChatTransport({
    api: '/api/chat',
  }),
});
```

在浏览器代码中，可以从 `ai/ui` 导入客户端传输层，使客户端 bundle 保持较小体积，并排除仅用于服务端的生成和网关代码。`DirectChatTransport` 等服务端传输层仍从 `ai` 导入。

## 自定义传输配置 {#custom-transport-configuration}

使用自定义选项配置默认传输层：

```tsx
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai/ui';

const { messages, sendMessage } = useChat({
  transport: new DefaultChatTransport({
    api: '/api/custom-chat',
    headers: {
      Authorization: 'Bearer your-token',
      'X-API-Version': '2024-01',
    },
    credentials: 'include',
  }),
});
```

### 动态配置 {#dynamic-configuration}

你还可以提供返回配置值的函数。这适用于需要刷新的认证令牌，或依赖运行时条件的配置：

```tsx
const { messages, sendMessage } = useChat({
  transport: new DefaultChatTransport({
    api: '/api/chat',
    headers: () => ({
      Authorization: `Bearer ${getAuthToken()}`,
      'X-User-ID': getCurrentUserId(),
    }),
    body: () => ({
      sessionId: getCurrentSessionId(),
      preferences: getUserPreferences(),
    }),
    credentials: () => 'include',
  }),
});
```

### 请求转换 {#request-transformation}

在将请求发送到 API 之前对其进行转换：

```tsx
const { messages, sendMessage } = useChat({
  transport: new DefaultChatTransport({
    api: '/api/chat',
    prepareSendMessagesRequest: ({ id, messages, trigger, messageId }) => {
      return {
        headers: {
          'X-Session-ID': id,
        },
        body: {
          messages: messages.slice(-10), // Only send last 10 messages
          trigger,
          messageId,
        },
      };
    },
  }),
});
```

## WebSocket 传输层 {#websocket-transport}

如果希望多个聊天轮次共享一个持久的 WebSocket 连接，而不是每轮都打开一个 HTTP 请求，可以使用 `WebSocketChatTransport`。这适用于频繁产生客户端工具结果或具有其他多步骤交互的聊天场景。

```tsx
import { useChat } from '@ai-sdk/react';
import { WebSocketChatTransport } from 'ai/ui';
import { useMemo } from 'react';

export default function Chat() {
  const transport = useMemo(
    () =>
      new WebSocketChatTransport({
        url: '/api/chat',
        params: () => ({ token: getShortLivedToken() }),
      }),
    [],
  );

  const { messages, sendMessage } = useChat({ transport });

  // ... render the chat
}
```

传输层通过 `requestId` 对请求进行多路复用，校验传入的 `UIMessageChunk` 值，将中止信号转发至服务端，并为后续轮次复用已经打开的 socket 连接。HTTP 和 HTTPS URL 会自动转换成 WS 和 WSS URL。

创建传输层的代码负责管理它的生命周期。React 和 Vue 的聊天 Hook 不会在选项变化或组件销毁时关闭调用方提供的传输层，因为同一个传输层可以由多个聊天共享。当最后一个使用者不再使用时，调用 `transport.close()`。若某个直接管理的 `Chat` 实例独占传输层，则调用 `chat.dispose()`；对于共享传输层，应分别停止各个聊天，并且只在所有使用者完成后关闭传输层。

WebSocket 服务端必须实现 [`WebSocketChatTransport` 协议](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/websocket-chat-transport/#wire-protocol)。导出的 `WebSocketChatTransportRequest` 和 `WebSocketChatTransportResponse` 类型可用于为服务端帧定义类型。处理不可信的客户端帧前，请使用 `safeValidateWebSocketChatTransportRequest` 进行校验。

浏览器 WebSocket API 无法设置任意握手请求头。`headers` 选项包含在每个应用层请求帧内。使用安全的 Cookie、短期有效的查询参数或子协议对握手进行身份认证，并在服务端验证连接的来源（origin）和每一个帧。

`sendAutomaticallyWhen` 仍然会在前一条 UIMessage 流结束之后开始新的聊天轮次。`WebSocketChatTransport` 避免为这一轮重新打开 HTTP 连接，但不会把工具结果发送到一个正在进行的模型生成中。

如果 socket 在响应期间关闭，当前流会报错。后续发送会打开新连接。传输层不会自动重放请求，因为重放生成可能造成模型输出或工具副作用的重复。`reconnectToStream` 会请求从序列零开始完整重放已保留的响应。Chat 使用一个新的解析器重建消息，因此重放必须包含之前的全部数据块，以及原始 `start` 数据块中的 `messageId`。这个稳定的消息 ID 使 Chat 能够替换不完整的助手消息。在每条响应流内，重复的序号会被忽略。

关于完整的选项、协议细节、取消行为和服务端示例，请参阅 [`WebSocketChatTransport` 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/websocket-chat-transport/)。

## 直接 Agent 传输层 {#direct-agent-transport}

如果你希望直接与 [Agent](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/agent/) 通信，而无需经过 HTTP，可以使用 `DirectChatTransport`。这个传输层直接在同一进程中调用 Agent 的 `stream()` 方法。

它适用于：

- **服务端渲染**：在服务端运行 Agent，无需 API 端点。
- **测试**：无需网络请求即可测试聊天功能。
- **单进程应用**：客户端和 Agent 一同运行的桌面应用或 CLI 应用。

```tsx
import { useChat } from '@ai-sdk/react';
import { DirectChatTransport, ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: 'You are a helpful assistant.',
  tools: {
    weather: weatherTool,
  },
});

const { messages, sendMessage } = useChat({
  transport: new DirectChatTransport({ agent }),
});
```

### 工作原理 {#how-it-works}

与发送 HTTP 请求的 `DefaultChatTransport` 不同：

1. `DirectChatTransport` 校验传入的 UIMessage。
2. 使用 `convertToModelMessages` 将其转换为模型消息。
3. 直接调用 Agent 的 `stream()` 方法。
4. 通过 `toUIMessageStream()` 将结果作为 UIMessage 流返回。

### 配置选项 {#configuration-options}

可以传入额外选项以自定义流式输出：

```tsx
const transport = new DirectChatTransport({
  agent,
  // Pass options to the agent
  options: { customOption: 'value' },
  // Configure what's sent to the client
  sendReasoning: true,
  sendSources: true,
});
```

`DirectChatTransport` 不支持流重连，因为不存在持久化的服务端流。`reconnectToStream()` 方法始终返回 `null`。

关于完整的 API 详情，请参阅 [DirectChatTransport 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/direct-chat-transport/)。

## Workflow 传输层 {#workflow-transport}

对于基于 [Workflow SDK](/zh-doc-ai-sdk/docs/agents/workflow-agent/) 构建的聊天应用，`@ai-sdk/workflow` 中的 `WorkflowChatTransport` 提供自动流重连能力。它处理一种常见场景：Workflow 函数在流式传输中途超时——传输层检测到缺失的 `finish` 事件后进行重连，从中断的位置继续。

```tsx
import { useChat } from '@ai-sdk/react';
import { WorkflowChatTransport } from '@ai-sdk/workflow/client';
import { useMemo } from 'react';

export default function Chat() {
  const transport = useMemo(
    () =>
      new WorkflowChatTransport({
        api: '/api/chat',
        maxConsecutiveErrors: 5,
        onChatEnd: ({ chatId, chunkIndex }) => {
          console.log(`Chat complete: ${chunkIndex} chunks`);
        },
      }),
    [],
  );

  const { messages, sendMessage } = useChat({ transport });

  // ... render chat UI
}
```

主要特性：

- **自动重连**：检测中断的流（没有 `finish` 事件），通过 GET 请求 `{api}/{runId}/stream` 进行重连。
- **页面刷新后恢复**：`initialStartIndex` 控制首次重连从何处开始。
- **可配置重试**：`maxConsecutiveErrors` 控制可容忍的连续重连失败次数。
- **生命周期回调**：`onChatSendMessage` 和 `onChatEnd` 用于跟踪聊天状态。

当持久化的服务端流已存储 `UIMessageChunk` 对象时，负数 `initialStartIndex` 值可以仅获取流的尾部。对于原始 `WorkflowAgent` 流，请使用非负游标，并遵循 WorkflowAgent 指南中的服务端转换方式。

完整 API 请参阅 [`WorkflowChatTransport`](/zh-doc-ai-sdk/docs/reference/ai-sdk-workflow/workflow-chat-transport/)。有关服务端端点设置，请参阅 [WorkflowAgent 指南](/zh-doc-ai-sdk/docs/agents/workflow-agent/#resumable-streaming-with-workflowchattransport)。

## Chat SDK Web 适配器 {#chat-sdk-web-adapter}

[Chat SDK](https://chat-sdk.dev) Web 适配器（`@chat-adapter/web`）从 Chat SDK 机器人提供一个 `useChat` 端点。它使用 [UIMessage 流协议](/zh-doc-ai-sdk/docs/ai-sdk-ui/stream-protocol/)，因此默认传输层无需修改就可使用。当同一个机器人还运行在 Slack、Microsoft Teams、Discord 或其他[聊天平台](/zh-doc-ai-sdk/docs/agents/chat-platforms/)上，而且希望所有平台共用一套处理器时，可以使用它。

```bash
pnpm add ai @ai-sdk/react chat @chat-adapter/web @chat-adapter/state-redis
```

在服务端注册 Web 适配器，并使用 `onDirectMessage` 处理消息。每个浏览器会话都是一个私信线程：

```ts title="lib/bot.ts"
import { Chat } from 'chat';
import { toAiMessages } from 'chat/ai';
import { createWebAdapter } from '@chat-adapter/web';
import { createRedisState } from '@chat-adapter/state-redis';
import { ToolLoopAgent } from 'ai';
import { getSession } from './session'; // your app's auth

const agent = new ToolLoopAgent({
  model: 'anthropic/claude-sonnet-5.5',
  instructions: 'You are a helpful assistant.',
});

export const bot = new Chat({
  userName: 'mybot',
  adapters: {
    web: createWebAdapter({
      userName: 'mybot',
      // Identify the caller from your app's session. Returning null responds with 401.
      getUser: async () => {
        const session = await getSession();
        return session ? { id: session.userId } : null;
      },
    }),
  },
  state: createRedisState(),
});

bot.onDirectMessage(async thread => {
  const { messages } = await bot.history.thread.list(thread.id, {
    limit: 20,
  });

  const result = await agent.stream({
    messages: await toAiMessages(messages),
    abortSignal: thread.signal,
  });

  await thread.post(result.fullStream);
});
```

```ts title="app/api/chat/route.ts"
import { after } from 'next/server';
import { bot } from '@/lib/bot';

export async function POST(request: Request): Promise<Response> {
  return bot.webhooks.web(request, {
    waitUntil: task => after(() => task),
  });
}
```

在客户端，将默认传输层指向对应路由：

```tsx title="app/page.tsx"
'use client';

import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai/ui';

export default function Chat() {
  const { messages, sendMessage } = useChat({
    transport: new DefaultChatTransport({ api: '/api/chat' }),
  });

  // ... render chat UI
}
```

需要了解：

- **身份认证**：浏览器请求没有平台签名，所以 `getUser` 是安全边界。根据应用的会话识别用户，并返回 `null` 拒绝请求。
- **会话历史**：适配器忽略请求体中的消息历史。它将各个会话的消息存储在状态适配器中，`bot.history.thread.list()` 会将其读回。`useChat` 的聊天 `id` 用来标识会话。
- **停止**：适配器遵循请求的中止信号，因此在 `useChat` 中调用 `stop()` 会停止处理器的流。

所有选项（包括 `ag-ui` 协议和适用于 React、Vue、Svelte 的 `useChat` 封装）请参阅 [Web 适配器文档](https://chat-sdk.dev/adapters/official/web)。

## 构建自定义传输层 {#building-custom-transports}

要了解如何构建自己的传输层，请参阅默认实现的源码：

- **[DefaultChatTransport](https://github.com/vercel/ai/blob/main/packages/ai/src/ui/default-chat-transport.ts)** —— 完整的默认 HTTP 传输层实现。
- **[HttpChatTransport](https://github.com/vercel/ai/blob/main/packages/ai/src/ui/http-chat-transport.ts)** —— 带有请求处理功能的 HTTP 传输层基类。
- **[ChatTransport 接口](https://github.com/vercel/ai/blob/main/packages/ai/src/ui/chat-transport.ts)** —— 需要实现的传输接口。

这些实现具体演示了如何：

- 处理 `sendMessages` 方法。
- 处理 UIMessage 流。
- 转换请求和响应。
- 处理错误并管理连接。

传输系统让你全面掌控聊天应用的通信方式，从而能与任何后端协议或服务集成。

## 延伸阅读 {#ai-sdk-read-more}

- [消息元数据](/zh-doc-ai-sdk/docs/ai-sdk-ui/message-metadata/) —— 学习如何在 AI SDK UI 中为消息附加和使用元数据。
- [流协议](/zh-doc-ai-sdk/docs/ai-sdk-ui/stream-protocol/) —— 进一步了解 AI SDK 支持的流协议。
- [概览](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/) —— AI SDK UI 概览。
- [聊天机器人](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot/) —— 学习如何使用 useChat Hook。
