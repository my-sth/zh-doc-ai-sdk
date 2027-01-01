---
title: "聊天机器人"
slug: "docs/ai-sdk-ui/chatbot"
original: "https://ai-sdk.dev/docs/ai-sdk-ui/chatbot"
sourceHash: "402f394f3749f1eae9cc7bd1f7f25a137f89111a1969eec06d4db91df1ec1d27"
---

`useChat` Hook 使你能够轻松为聊天机器人应用创建对话式用户界面。它支持从 AI 供应商流式接收聊天消息，管理聊天状态，并在新消息到达时自动更新 UI。

概括而言，`useChat` Hook 提供以下功能：

- **消息流式传输**：将 AI 供应商发回的所有消息实时流式传输到聊天 UI。
- **状态管理**：由 Hook 为你管理输入、消息、状态、错误等。
- **无缝集成**：只需很少的工作，即可将聊天 AI 集成到任何设计或布局之中。

在本指南中，你将学习如何使用 `useChat` Hook 创建支持实时消息流式传输的聊天机器人应用。
参阅[带工具的聊天机器人指南](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-tool-usage/)，了解如何在聊天机器人中使用工具。
我们先从以下示例开始。

## 示例 {#example}

```tsx title='app/page.tsx'
'use client';

import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';
import { useState } from 'react';

export default function Page() {
  const { messages, sendMessage, status } = useChat({
    transport: new DefaultChatTransport({
      api: '/api/chat',
    }),
  });
  const [input, setInput] = useState('');

  return (
    <>
      {messages.map(message => (
        <div key={message.id}>
          {message.role === 'user' ? 'User: ' : 'AI: '}
          {message.parts.map((part, index) =>
            part.type === 'text' ? <span key={index}>{part.text}</span> : null,
          )}
        </div>
      ))}

      <form
        onSubmit={e => {
          e.preventDefault();
          if (input.trim()) {
            sendMessage({ text: input });
            setInput('');
          }
        }}
      >
        <input
          value={input}
          onChange={e => setInput(e.target.value)}
          disabled={status !== 'ready'}
          placeholder="Say something..."
        />
        <button type="submit" disabled={status !== 'ready'}>
          Submit
        </button>
      </form>
    </>
  );
}
```

```ts title='app/api/chat/route.ts'
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
  UIMessage,
} from 'ai';

// Allow streaming responses up to 30 seconds
export const maxDuration = 30;

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    instructions: 'You are a helpful assistant.',
    messages: await convertToModelMessages(messages),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

UI 消息具有新的 `parts` 属性，其中包含各个消息片段。
我们建议通过 `parts` 属性而不是 `content` 属性渲染消息。`parts` 属性支持不同类型的消息片段，包括文本、工具调用和工具结果，从而能够构建更加灵活、复杂的聊天 UI。

在 `Page` 组件中，每当用户通过 `sendMessage` 发送消息时，`useChat` Hook 就会向你的 AI 供应商端点发起请求。
随后消息会实时流式返回并显示在聊天 UI 中。

这带来流畅的聊天体验：AI 的响应一旦可用，用户就能立即看到，而不必等待整个响应接收完毕。

## 自定义 UI {#customized-ui}

`useChat` 还提供通过代码管理聊天消息状态、显示状态以及无须用户交互即可更新消息的方式。

### 状态 {#status}

`useChat` Hook 会返回 `status`，其可能的值如下：

- `submitted`：消息已发送至 API，正在等待响应流开始。
- `streaming`：API 的响应正在流式返回，正在接收数据块。
- `ready`：完整响应已接收并处理完毕，可以提交新的用户消息。
- `error`：API 请求期间出现错误，导致无法成功完成。

例如，可以将 `status` 用于以下目的：

- 在聊天机器人处理用户消息时显示加载指示器。
- 显示 “Stop”（停止）按钮，允许中止当前消息。
- 禁用提交按钮。

```tsx title='app/page.tsx' {8,26-33,47,50}
'use client';

import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';
import { useState } from 'react';

export default function Page() {
  const { messages, sendMessage, status, stop } = useChat({
    transport: new DefaultChatTransport({
      api: '/api/chat',
    }),
  });
  const [input, setInput] = useState('');

  return (
    <>
      {messages.map(message => (
        <div key={message.id}>
          {message.role === 'user' ? 'User: ' : 'AI: '}
          {message.parts.map((part, index) =>
            part.type === 'text' ? <span key={index}>{part.text}</span> : null,
          )}
        </div>
      ))}

      {(status === 'submitted' || status === 'streaming') && (
        <div>
          {status === 'submitted' && <Spinner />}
          <button type="button" onClick={() => stop()}>
            Stop
          </button>
        </div>
      )}

      <form
        onSubmit={e => {
          e.preventDefault();
          if (input.trim()) {
            sendMessage({ text: input });
            setInput('');
          }
        }}
      >
        <input
          value={input}
          onChange={e => setInput(e.target.value)}
          disabled={status !== 'ready'}
          placeholder="Say something..."
        />
        <button type="submit" disabled={status !== 'ready'}>
          Submit
        </button>
      </form>
    </>
  );
}
```

### 错误状态 {#error-state}

类似地，`error` 状态反映 fetch 请求期间抛出的错误对象。可以用它来显示错误消息、禁用提交按钮或显示重试按钮。

建议向用户显示通用的错误信息，例如 “Something went wrong.”（发生错误）。这是避免泄露服务端信息的良好实践。

```tsx title="app/page.tsx" {8,26-33,47}
'use client';

import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';
import { useState } from 'react';

export default function Chat() {
  const { messages, sendMessage, error, regenerate } = useChat({
    transport: new DefaultChatTransport({
      api: '/api/chat',
    }),
  });
  const [input, setInput] = useState('');

  return (
    <div>
      {messages.map(m => (
        <div key={m.id}>
          {m.role}:{' '}
          {m.parts.map((part, index) =>
            part.type === 'text' ? <span key={index}>{part.text}</span> : null,
          )}
        </div>
      ))}

      {error && (
        <>
          <div>An error occurred.</div>
          <button type="button" onClick={() => regenerate()}>
            Retry
          </button>
        </>
      )}

      <form
        onSubmit={e => {
          e.preventDefault();
          if (input.trim()) {
            sendMessage({ text: input });
            setInput('');
          }
        }}
      >
        <input
          value={input}
          onChange={e => setInput(e.target.value)}
          disabled={error != null}
        />
      </form>
    </div>
  );
}
```

更多信息请参阅[错误处理](/zh-doc-ai-sdk/docs/ai-sdk-ui/error-handling/)指南。

### 修改消息 {#modify-messages}

有时，你可能希望直接修改一些已有消息。例如，可以在每条消息旁添加删除按钮，使用户能够将其从聊天历史中移除。

`setMessages` 函数可以帮助实现这些任务：

```tsx
const { messages, setMessages } = useChat()

const handleDelete = (id) => {
  setMessages(messages.filter(message => message.id !== id))
}

return <>
  {messages.map(message => (
    <div key={message.id}>
      {message.role === 'user' ? 'User: ' : 'AI: '}
      {message.parts.map((part, index) => (
        part.type === 'text' ? (
          <span key={index}>{part.text}</span>
        ) : null
      ))}
      <button onClick={() => handleDelete(message.id)}>Delete</button>
    </div>
  ))}
  ...
```

你可以将 `messages` 和 `setMessages` 看作 React 中的一对 `state` 与 `setState`。

### 取消与重新生成 {#cancellation-and-regeneration}

另一种常见场景是：在响应消息仍然从 AI 供应商流式返回时中止它。调用 `useChat` Hook 返回的 `stop` 函数即可实现。

```tsx
const { stop, status } = useChat()

return <>
  <button onClick={stop} disabled={!(status === 'streaming' || status === 'submitted')}>Stop</button>
  ...
```

当用户点击 “Stop”（停止）按钮时，fetch 请求会被中止。这避免了不必要的资源消耗，并改善聊天机器人应用的用户体验。

类似地，还可以调用 `useChat` Hook 返回的 `regenerate` 函数，请求 AI 供应商重新处理最后一条消息：

```tsx
const { regenerate, status } = useChat();

return (
  <>
    <button
      onClick={regenerate}
      disabled={!(status === 'ready' || status === 'error')}
    >
      Regenerate
    </button>
    ...
  </>
);
```

当用户点击 “Regenerate”（重新生成）按钮时，AI 供应商会重新生成最后一条消息，并相应地替换当前消息。

### 对 UI 更新进行节流 {#throttling-ui-updates}

默认情况下，`useChat` 在处理每个数据块时发布消息更新。
React 可能将多次更新批处理为一次渲染。
React 和 Vue 应用可以使用 `throttle` 选项对响应式消息更新进行节流。
流处理与事件回调仍然即时进行，并且在聊天进入终态 `ready` 或 `error` 之前会发布最新消息。

#### React

```tsx title="page.tsx" {2-3}
const { messages, ... } = useChat({
  // Throttle reactive message updates to 50ms:
  throttle: 50,
});
```

#### Vue

```vue title="pages/index.vue" {4-6}
<script setup lang="ts">
import { useChat } from '@ai-sdk/vue';

const { messages } = useChat({
  throttle: 50,
});
</script>
```

### 消息排队 {#queueing-messages}

消息排队是一项实验性功能。

默认情况下，响应进行期间输入框处于禁用状态。使用 `experimental_queue` 时，用户可以继续输入：响应进行期间发送的消息等待在 `experimental_queuedMessages` 中，并在每个响应结束后逐条发送。

```tsx title="page.tsx"
const {
  messages,
  experimental_queuedMessages,
  sendMessage,
  experimental_removeQueuedMessage,
  experimental_sendQueuedMessageNow,
} = useChat({
  experimental_queue: true,
});

return (
  <>
    {/* messages */}

    {experimental_queuedMessages.map(message => (
      <div key={message.id}>
        {message.parts.map(part => (part.type === 'text' ? part.text : ''))}
        <button onClick={() => experimental_sendQueuedMessageNow(message.id)}>
          Send now
        </button>
        <button onClick={() => experimental_removeQueuedMessage(message.id)}>
          Remove
        </button>
      </div>
    ))}

    <form
      onSubmit={e => {
        e.preventDefault();
        sendMessage({ text: input });
        setInput('');
      }}
    >
      {/* the input stays enabled while a response is in progress */}
      <input value={input} onChange={e => setInput(e.target.value)} />
    </form>
  </>
);
```

- 排队的消息按发送顺序发送。新消息绝不会插队。
- 当助手等待用户时，队列也会等待，例如工具调用需要审批或客户端工具结果的情况。在添加结果之后继续执行。由 `sendAutomaticallyWhen` 触发的自动续接会优先发送。
- 已回答的审批总会在下一条排队消息之前到达模型。如果未配置 `sendAutomaticallyWhen`，它会在发送下一条消息时发送。
- 停止、错误或响应中断会暂停队列。当发送下一条消息或调用 `experimental_sendQueuedMessageNow` 时，队列恢复执行。
- 编辑消息或重新生成会停止正在进行的响应并清空队列，因为排队的消息是在发生变化的会话部分之后发送的。
- 要编辑一条排队消息，请先移除它，再发送新文本。新消息会添加到队列末尾。
- 消息加入队列后，`sendMessage` 即会完成。使用 `experimental_queuedMessages` 查看它所处的位置。
- 队列保存在聊天实例的内存中，不会持久化，页面重新加载后会丢失。

如果想将一条消息加入正在进行的响应，而不是等待其结束，请使用服务端的[运行中引导（steering）](/zh-doc-ai-sdk/docs/agents/loop-control/#steering)。

## 事件回调 {#event-callbacks}

`useChat` 提供可选的事件回调，用于处理聊天机器人生命周期的不同阶段：

- `onFinish`：助手响应完成时调用。该事件包含响应消息、全部消息，以及中止、断开连接和错误的标志。
- `onError`：fetch 请求期间发生错误时调用。
- `onData`：每当接收到数据片段时调用。

可以利用这些回调触发额外操作，例如日志记录、分析或自定义 UI 更新。

```tsx
import { UIMessage } from 'ai';

const {
  /* ... */
} = useChat({
  onFinish: ({ message, messages, isAbort, isDisconnect, isError }) => {
    // use information to e.g. update other UI states
  },
  onError: error => {
    console.error('An error occurred:', error);
  },
  onData: data => {
    console.log('Received data part from server:', data);
  },
});
```

值得注意的是，可以通过在 `onData` 回调中抛出错误来中止处理。这会触发 `onError` 回调，并阻止消息追加到聊天 UI 中。这对于处理 AI 供应商返回的意外响应可能很有帮助。

## 请求配置 {#request-configuration}

### 自定义请求头、请求体和凭据 {#custom-headers-body-and-credentials}

默认情况下，`useChat` Hook 向 `/api/chat` 端点发送 HTTP POST 请求，并将消息列表作为请求体。可以通过两种方式自定义请求：

#### Hook 级配置（适用于所有请求） {#hook-level-configuration-applied-to-all-requests}

可以配置传输层级别的选项，这些选项适用于由 Hook 发出的所有请求：

```tsx
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';

const { messages, sendMessage } = useChat({
  transport: new DefaultChatTransport({
    api: '/api/custom-chat',
    headers: {
      Authorization: 'your_token',
    },
    body: {
      user_id: '123',
    },
    credentials: 'same-origin',
  }),
});
```

#### 动态 Hook 级配置 {#dynamic-hook-level-configuration}

也可以提供返回配置值的函数。这对于需要刷新的身份认证 Token，或依赖运行时条件的配置非常有用：

```tsx
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';

const { messages, sendMessage } = useChat({
  transport: new DefaultChatTransport({
    api: '/api/custom-chat',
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

对于随时间变化的组件状态，请使用 `useRef` 保存当前值，并在配置函数中引用 `ref.current`；或者优先使用请求级选项（参见下一节），获得更好的可靠性。

#### 请求级配置（推荐） {#request-level-configuration-recommended}

**推荐**：使用请求级选项获得更灵活的控制。
请求级选项优先于 Hook 级选项，并允许对每次请求单独进行自定义。

```tsx
// Pass options as the second parameter to sendMessage
sendMessage(
  { text: input },
  {
    headers: {
      Authorization: 'Bearer token123',
      'X-Custom-Header': 'custom-value',
    },
    body: {
      temperature: 0.7,
      max_tokens: 100,
      user_id: '123',
    },
    metadata: {
      userId: 'user123',
      sessionId: 'session456',
    },
  },
);
```

请求级选项会与 Hook 级选项合并，其中请求级选项优先。在服务端，你可以利用这些附加信息处理请求。

### 为每次请求设置自定义 body 字段 {#setting-custom-body-fields-per-request}

可以使用 `sendMessage` 函数的第二个参数，为每次请求配置自定义 `body` 字段。
如果希望向后端传递不属于消息列表的附加信息，这会很有用。

```tsx title="app/page.tsx" {25-32}
'use client';

import { useChat } from '@ai-sdk/react';
import { useState } from 'react';

export default function Chat() {
  const { messages, sendMessage } = useChat();
  const [input, setInput] = useState('');

  return (
    <div>
      {messages.map(m => (
        <div key={m.id}>
          {m.role}:{' '}
          {m.parts.map((part, index) =>
            part.type === 'text' ? <span key={index}>{part.text}</span> : null,
          )}
        </div>
      ))}

      <form
        onSubmit={event => {
          event.preventDefault();
          if (input.trim()) {
            sendMessage(
              { text: input },
              {
                body: {
                  customKey: 'customValue',
                },
              },
            );
            setInput('');
          }
        }}
      >
        <input value={input} onChange={e => setInput(e.target.value)} />
      </form>
    </div>
  );
}
```

在服务端，可以通过解构请求体来获取这些自定义字段：

```ts title="app/api/chat/route.ts" {3,4}
export async function POST(req: Request) {
  // Extract additional information ("customKey") from the body of the request:
  const { messages, customKey }: { messages: UIMessage[]; customKey: string } =
    await req.json();
  //...
}
```

## 消息元数据 {#message-metadata}

可以为消息附加自定义元数据，用于跟踪时间戳、模型详细信息、Token 用量等信息。

```ts
// Server: Send metadata about the message
return createUIMessageStreamResponse({
  stream: toUIMessageStream({
    stream: result.stream,
    messageMetadata: ({ part }) => {
      if (part.type === 'start') {
        return {
          createdAt: Date.now(),
          model: 'gpt-6-astra',
        };
      }

      if (part.type === 'finish') {
        return {
          totalTokens: part.totalUsage.totalTokens,
        };
      }
    },
  }),
});
```

```tsx
// Client: Access metadata via message.metadata
{
  messages.map(message => (
    <div key={message.id}>
      {message.role}:{' '}
      {message.metadata?.createdAt &&
        new Date(message.metadata.createdAt).toLocaleTimeString()}
      {/* Render message content */}
      {message.parts.map((part, index) =>
        part.type === 'text' ? <span key={index}>{part.text}</span> : null,
      )}
      {/* Show token count if available */}
      {message.metadata?.totalTokens && (
        <span>{message.metadata.totalTokens} tokens</span>
      )}
    </div>
  ));
}
```

关于具备类型安全性的完整示例和高级用法，请参阅[消息元数据文档](/zh-doc-ai-sdk/docs/ai-sdk-ui/message-metadata/)。

## 传输层配置 {#transport-configuration}

可以使用 `transport` 选项配置自定义传输行为，定制将消息发送至 API 的方式：

```tsx title="app/page.tsx"
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';

export default function Chat() {
  const { messages, sendMessage } = useChat({
    id: 'my-chat',
    transport: new DefaultChatTransport({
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

  // ... rest of your component
}
```

对应的 API 路由接收自定义请求格式：

```ts title="app/api/chat/route.ts"
export async function POST(req: Request) {
  const { id, message } = await req.json();

  // Load existing messages and add the new one
  const messages = await loadMessages(id);
  messages.push(message);

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

### 进阶：基于触发类型的路由分发 {#advanced-trigger-based-routing}

对于消息重新生成等更复杂的场景，可以采用基于触发类型的路由分发：

```tsx title="app/page.tsx"
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';

export default function Chat() {
  const { messages, sendMessage, regenerate } = useChat({
    id: 'my-chat',
    transport: new DefaultChatTransport({
      prepareSendMessagesRequest: ({ id, messages, trigger, messageId }) => {
        if (trigger === 'submit-user-message') {
          return {
            body: {
              trigger: 'submit-user-message',
              id,
              message: messages[messages.length - 1],
              messageId,
            },
          };
        } else if (trigger === 'regenerate-assistant-message') {
          return {
            body: {
              trigger: 'regenerate-assistant-message',
              id,
              messageId,
            },
          };
        }
        throw new Error(`Unsupported trigger: ${trigger}`);
      },
    }),
  });

  // ... rest of your component
}
```

对应的 API 路由会处理不同的触发类型：

```ts title="app/api/chat/route.ts"
export async function POST(req: Request) {
  const { trigger, id, message, messageId } = await req.json();

  const chat = await readChat(id);
  let messages = chat.messages;

  if (trigger === 'submit-user-message') {
    // Handle new user message
    messages = [...messages, message];
  } else if (trigger === 'regenerate-assistant-message') {
    // Handle message regeneration - remove messages after messageId
    const messageIndex = messages.findIndex(m => m.id === messageId);
    if (messageIndex !== -1) {
      messages = messages.slice(0, messageIndex);
    }
  }

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

关于构建自定义传输层的更多信息，请参阅[传输层 API 文档](/zh-doc-ai-sdk/docs/ai-sdk-ui/transport/)。

### Direct Agent Transport（直接 Agent 传输） {#direct-agent-transport}

在希望无需 HTTP 就直接与 Agent 通信的场景中，可以使用 `DirectChatTransport`。它适用于：

- 服务端渲染场景。
- 无网络测试。
- 单进程应用。

```tsx title="app/page.tsx"
import { useChat } from '@ai-sdk/react';
import { DirectChatTransport, ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: 'You are a helpful assistant.',
});

export default function Chat() {
  const { messages, sendMessage, status } = useChat({
    transport: new DirectChatTransport({ agent }),
  });

  return (
    <>
      {messages.map(message => (
        <div key={message.id}>
          {message.role === 'user' ? 'User: ' : 'AI: '}
          {message.parts.map((part, index) =>
            part.type === 'text' ? <span key={index}>{part.text}</span> : null,
          )}
        </div>
      ))}

      <button
        onClick={() => sendMessage({ text: 'Hello!' })}
        disabled={status !== 'ready'}
      >
        Send
      </button>
    </>
  );
}
```

`DirectChatTransport` 直接调用 Agent 的 `stream()` 方法，将 UI 消息转换为模型消息，然后将响应作为 UI 消息块流式传回。

详情请参阅 [DirectChatTransport API 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/direct-chat-transport/)。

## 控制响应流 {#controlling-the-response-stream}

借助 `streamText`，可以控制向客户端传回错误消息和用量信息的方式。

### 错误消息 {#error-messages}

出于安全原因，默认情况下会隐藏流错误的具体信息。
默认错误消息为 “An error occurred.”（发生错误）。

失败的工具调用属于例外。客户端接收到的错误文本与模型接收到的相同，这是因为 UI 消息会在下次请求中回传给模型。有关如何避免在错误文本中包含具体信息，以及如何使用 `redactToolErrors` 对其进行脱敏，请参阅工具用法指南中的[错误](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-tool-usage/#errors)。

标记为 `providerExecuted: true` 的工具执行错误始终会绕过 UI 流的 `onError` 回调：字符串会原样转发，其他错误值则通过 `JSON.stringify` 序列化。这既能在将聊天历史转换回模型消息时保留供应商的错误码，也能保留来自 Harness 运行时的错误消息。不要依赖此回调在供应商执行的工具错误到达客户端之前对其进行脱敏。

可以通过提供 `onError` 函数转发错误消息，或者发送你自己的错误消息：

```ts title="app/api/chat/route.ts" {21-35}
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
  UIMessage,
} from 'ai';

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({
      stream: result.stream,
      onError: error => {
        if (error == null) {
          return 'unknown error';
        }

        if (typeof error === 'string') {
          return error;
        }

        if (error instanceof Error) {
          return error.toString();
        }

        return JSON.stringify(error);
      },
    }),
  });
}
```

自定义的 `onError` 也会处理失败的工具调用，除非将 `redactToolErrors` 设置为 `false`。
该函数返回的错误文本与模型针对失败的工具调用接收到的错误文本相同。
如果两者不同，存储的消息就不再与模型实际接收的内容匹配。
参阅[工具错误文本与消息历史](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-tool-usage/#tool-error-text-and-message-history)。

### 用量信息 {#usage-information}

使用[消息元数据](/zh-doc-ai-sdk/docs/ai-sdk-ui/message-metadata/)跟踪 Token 消耗及资源使用量：

1. 定义包含用量字段的自定义元数据类型（可选，用于类型安全）。
2. 通过响应中的 `messageMetadata` 附加用量数据。
3. 在 UI 组件中显示用量指标。

用量数据会作为元数据附加到消息上，并在模型完成响应生成时可用。

```ts
import { openai } from '@ai-sdk/openai';
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
  UIMessage,
  type LanguageModelUsage,
} from 'ai';

// Create a new metadata type (optional for type-safety)
type MyMetadata = {
  totalUsage: LanguageModelUsage;
};

// Create a new custom message type with your own metadata
export type MyUIMessage = UIMessage<MyMetadata>;

export async function POST(req: Request) {
  const { messages }: { messages: MyUIMessage[] } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({
      stream: result.stream,
      originalMessages: messages,
      messageMetadata: ({ part }) => {
        // Send total usage when generation is finished
        if (part.type === 'finish') {
          return { totalUsage: part.totalUsage };
        }
      },
    }),
  });
}
```

然后，可以在客户端访问消息级元数据。

```tsx
'use client';

import { useChat } from '@ai-sdk/react';
import type { MyUIMessage } from './api/chat/route';
import { DefaultChatTransport } from 'ai';

export default function Chat() {
  // Use custom message type defined on the server (optional for type-safety)
  const { messages } = useChat<MyUIMessage>({
    transport: new DefaultChatTransport({
      api: '/api/chat',
    }),
  });

  return (
    <div className="flex flex-col w-full max-w-md py-24 mx-auto stretch">
      {messages.map(m => (
        <div key={m.id} className="whitespace-pre-wrap">
          {m.role === 'user' ? 'User: ' : 'AI: '}
          {m.parts.map(part => {
            if (part.type === 'text') {
              return part.text;
            }
          })}
          {/* Render usage via metadata */}
          {m.metadata?.totalUsage && (
            <div>Total usage: {m.metadata?.totalUsage.totalTokens} tokens</div>
          )}
        </div>
      ))}
    </div>
  );
}
```

也可以从 `useChat` 的 `onFinish` 回调中访问自定义元数据：

```tsx
'use client';

import { useChat } from '@ai-sdk/react';
import type { MyUIMessage } from './api/chat/route';
import { DefaultChatTransport } from 'ai';

export default function Chat() {
  // Use custom message type defined on the server (optional for type-safety)
  const { messages } = useChat<MyUIMessage>({
    transport: new DefaultChatTransport({
      api: '/api/chat',
    }),
    onFinish: ({ message }) => {
      // Access message metadata via onFinish callback
      console.log(message.metadata?.totalUsage);
    },
  });
}
```

### 文本流 {#text-streams}

将 `streamProtocol` 选项设置为 `text` 后，`useChat` 可以处理纯文本流：

```tsx title="app/page.tsx" {7}
'use client';

import { useChat } from '@ai-sdk/react';
import { TextStreamChatTransport } from 'ai';

export default function Chat() {
  const { messages } = useChat({
    transport: new TextStreamChatTransport({
      api: '/api/chat',
    }),
  });

  return <>...</>;
}
```

此配置也适用于其他输出纯文本流的后端服务器。
更多信息请参阅[流协议指南](/zh-doc-ai-sdk/docs/ai-sdk-ui/stream-protocol/)。

使用 `TextStreamChatTransport` 时，工具调用、用量信息和结束原因不可用。

## 思考内容（Reasoning） {#reasoning}

某些模型（例如 DeepSeek `deepseek-r1` 和 Anthropic `claude-sonnet-5-5`）支持推理 Token。
这些 Token 通常在消息正文之前发送。
可以通过 `sendReasoning` 选项将其转发至客户端：

```ts title="app/api/chat/route.ts" {20}
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
  UIMessage,
} from 'ai';

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: 'deepseek/deepseek-r1',
    messages: await convertToModelMessages(messages),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({
      stream: result.stream,
      sendReasoning: true,
    }),
  });
}
```

在客户端，可以访问消息对象的 reasoning 片段。

reasoning 片段具有 `text` 属性，其中包含思考内容。

```tsx title="app/page.tsx"
messages.map(message => (
  <div key={message.id}>
    {message.role === 'user' ? 'User: ' : 'AI: '}
    {message.parts.map((part, index) => {
      // text parts:
      if (part.type === 'text') {
        return <div key={index}>{part.text}</div>;
      }

      // reasoning parts:
      if (part.type === 'reasoning') {
        return <pre key={index}>{part.text}</pre>;
      }
    })}
  </div>
));
```

某些模型也可能在推理过程中产生文件（例如图片）。
它们以 `reasoning-file` 片段（`ReasoningFileUIPart`）的形式提供，拥有 `mediaType` 和 `url` 属性，与普通文件片段类似。

## 来源 {#sources}

某些供应商（例如 [Perplexity](https://ai-sdk.dev/providers/ai-sdk-providers/perplexity#sources) 和 [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google#sources)）会在响应中包含来源。

可以通过 `sendSources` 选项将来源转发至客户端。此示例使用 Perplexity Agent API 的 `fast` 预设来搜索网络。请安装 `@ai-sdk/perplexity` 并在环境中设置 `PERPLEXITY_API_KEY`：

```bash
pnpm add @ai-sdk/perplexity
```

```ts title="app/api/chat/route.ts" {21}
import { perplexity } from '@ai-sdk/perplexity';
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
  UIMessage,
} from 'ai';

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: perplexity('fast'),
    messages: await convertToModelMessages(messages),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({
      stream: result.stream,
      sendSources: true,
    }),
  });
}
```

在客户端，可以访问消息对象的来源片段。
来源有两种类型：用于网页的 `source-url`，以及用于文档的 `source-document`。
以下是渲染两种来源的示例：

```tsx title="app/page.tsx"
messages.map(message => (
  <div key={message.id}>
    {message.role === 'user' ? 'User: ' : 'AI: '}

    {/* Render URL sources */}
    {message.parts
      .filter(part => part.type === 'source-url')
      .map(part => (
        <span key={`source-${part.sourceId}`}>
          [
          <a href={part.url} target="_blank">
            {part.title ?? new URL(part.url).hostname}
          </a>
          ]
        </span>
      ))}

    {/* Render document sources */}
    {message.parts
      .filter(part => part.type === 'source-document')
      .map(part => (
        <span key={`source-${part.sourceId}`}>
          [<span>{part.title ?? `Document ${part.sourceId}`}</span>]
        </span>
      ))}
  </div>
));
```

## 图片生成 {#image-generation}

某些模型（例如 Google `gemini-3.1-flash-image-preview`）支持生成图片。
生成的图片会以文件形式暴露给客户端。
在客户端，可以访问消息对象的文件片段，将其渲染为图片。

```tsx title="app/page.tsx"
messages.map(message => (
  <div key={message.id}>
    {message.role === 'user' ? 'User: ' : 'AI: '}
    {message.parts.map((part, index) => {
      if (part.type === 'text') {
        return <div key={index}>{part.text}</div>;
      } else if (part.type === 'file' && part.mediaType.startsWith('image/')) {
        return <img key={index} src={part.url} alt="Generated image" />;
      }
    })}
  </div>
));
```

## 附件 {#attachments}

`useChat` Hook 支持随消息发送文件附件，也支持在客户端渲染附件。对于涉及向 AI 供应商发送图片、文件或其他媒体内容的应用，这很有用。

有两种随消息发送文件的方式：使用文件输入元素产生的 `FileList` 对象，或者使用文件对象数组。

### FileList {#filelist}

通过 `FileList`，可以使用文件输入元素，随消息发送多个文件附件。`useChat` Hook 会自动将它们转换为 Data URL 并发送给 AI 供应商。

目前，只有 `image/*` 和 `text/*` 内容类型会自动转换为[多模态内容片段](/zh-doc-ai-sdk/docs/foundations/prompts/#file-parts)。其他内容类型需要手动处理。

```tsx title="app/page.tsx"
'use client';

import { useChat } from '@ai-sdk/react';
import { useRef, useState } from 'react';

export default function Page() {
  const { messages, sendMessage, status } = useChat();

  const [input, setInput] = useState('');
  const [files, setFiles] = useState<FileList | undefined>(undefined);
  const fileInputRef = useRef<HTMLInputElement>(null);

  return (
    <div>
      <div>
        {messages.map(message => (
          <div key={message.id}>
            <div>{`${message.role}: `}</div>

            <div>
              {message.parts.map((part, index) => {
                if (part.type === 'text') {
                  return <span key={index}>{part.text}</span>;
                }

                if (
                  part.type === 'file' &&
                  part.mediaType?.startsWith('image/')
                ) {
                  return <img key={index} src={part.url} alt={part.filename} />;
                }

                return null;
              })}
            </div>
          </div>
        ))}
      </div>

      <form
        onSubmit={event => {
          event.preventDefault();
          if (input.trim()) {
            sendMessage({
              text: input,
              files,
            });
            setInput('');
            setFiles(undefined);

            if (fileInputRef.current) {
              fileInputRef.current.value = '';
            }
          }
        }}
      >
        <input
          type="file"
          onChange={event => {
            if (event.target.files) {
              setFiles(event.target.files);
            }
          }}
          multiple
          ref={fileInputRef}
        />
        <input
          value={input}
          placeholder="Send message..."
          onChange={e => setInput(e.target.value)}
          disabled={status !== 'ready'}
        />
      </form>
    </div>
  );
}
```

### 文件对象 {#file-objects}

还可以将文件作为对象随消息发送。这对于发送预先上传的文件或 Data URL 很有帮助。

从客户端接收到的附件 URL 属于不可信输入，即使它们来自已认证用户。如果服务端在 Node.js 中下载这些附件，请通过 `streamText` 选项 `experimental_download: createDownload({fetch})` 传入 `guarded-fetch` 传输层。参阅[安全 URL 获取](/zh-doc-ai-sdk/docs/advanced/secure-url-fetching/#core-file-downloads)。

```tsx title="app/page.tsx"
'use client';

import { useChat } from '@ai-sdk/react';
import { useState } from 'react';
import { FileUIPart } from 'ai';

export default function Page() {
  const { messages, sendMessage, status } = useChat();

  const [input, setInput] = useState('');
  const [files] = useState<FileUIPart[]>([
    {
      type: 'file',
      filename: 'earth.png',
      mediaType: 'image/png',
      url: 'https://example.com/earth.png',
    },
    {
      type: 'file',
      filename: 'moon.png',
      mediaType: 'image/png',
      url: 'data:image/png;base64,iVBORw0KGgo...',
    },
  ]);

  return (
    <div>
      <div>
        {messages.map(message => (
          <div key={message.id}>
            <div>{`${message.role}: `}</div>

            <div>
              {message.parts.map((part, index) => {
                if (part.type === 'text') {
                  return <span key={index}>{part.text}</span>;
                }

                if (
                  part.type === 'file' &&
                  part.mediaType?.startsWith('image/')
                ) {
                  return <img key={index} src={part.url} alt={part.filename} />;
                }

                return null;
              })}
            </div>
          </div>
        ))}
      </div>

      <form
        onSubmit={event => {
          event.preventDefault();
          if (input.trim()) {
            sendMessage({
              text: input,
              files,
            });
            setInput('');
          }
        }}
      >
        <input
          value={input}
          placeholder="Send message..."
          onChange={e => setInput(e.target.value)}
          disabled={status !== 'ready'}
        />
      </form>
    </div>
  );
}
```

模型推理过程中生成的文件以 `reasoning-file` 片段（`ReasoningFileUIPart`）形式提供，具有相同的 `mediaType` 和 `url` 属性。

## 工具的类型推断 {#type-inference-for-tools}

使用 TypeScript 操作工具时，AI SDK UI 提供类型推断辅助类型，确保工具输入和输出的类型安全。

### InferUITool {#inferuitool}

`InferUITool` 类型辅助工具推断单个工具的输入和输出类型，供 UI 消息使用：

```tsx
import { InferUITool } from 'ai';
import { z } from 'zod';

const weatherTool = {
  description: 'Get the current weather',
  inputSchema: z.object({
    location: z.string().describe('The city and state'),
  }),
  execute: async ({ location }) => {
    return `The weather in ${location} is sunny.`;
  },
};

// Infer the types from the tool
type WeatherUITool = InferUITool<typeof weatherTool>;
// This creates a type with:
// {
//   input: { location: string };
//   output: string;
// }
```

### InferUITools {#inferuitools}

`InferUITools` 类型辅助工具推断一个 `ToolSet` 的输入和输出类型：

```tsx
import { InferUITools, ToolSet } from 'ai';
import { z } from 'zod';

const tools = {
  weather: {
    description: 'Get the current weather',
    inputSchema: z.object({
      location: z.string().describe('The city and state'),
    }),
    execute: async ({ location }) => {
      return `The weather in ${location} is sunny.`;
    },
  },
  calculator: {
    description: 'Perform basic arithmetic',
    inputSchema: z.object({
      operation: z.enum(['add', 'subtract', 'multiply', 'divide']),
      a: z.number(),
      b: z.number(),
    }),
    execute: async ({ operation, a, b }) => {
      switch (operation) {
        case 'add':
          return a + b;
        case 'subtract':
          return a - b;
        case 'multiply':
          return a * b;
        case 'divide':
          return a / b;
      }
    },
  },
} satisfies ToolSet;

// Infer the types from the tool set
type MyUITools = InferUITools<typeof tools>;
// This creates a type with:
// {
//   weather: { input: { location: string }; output: string };
//   calculator: { input: { operation: 'add' | 'subtract' | 'multiply' | 'divide'; a: number; b: number }; output: number };
// }
```

### 使用推断出的类型 {#using-inferred-types}

可以使用这些推断出的类型创建自定义 UIMessage 类型，并将其传给 AI SDK UI 的各种函数：

```tsx
import { InferUITools, UIMessage, UIDataTypes } from 'ai';

type MyUITools = InferUITools<typeof tools>;
type MyUIMessage = UIMessage<never, UIDataTypes, MyUITools>;
```

将自定义类型传给 `useChat` 或 `createUIMessageStream`：

```tsx
import { useChat } from '@ai-sdk/react';
import { createUIMessageStream } from 'ai';
import type { MyUIMessage } from './types';

// With useChat
const { messages } = useChat<MyUIMessage>();

// With createUIMessageStream
const stream = createUIMessageStream<MyUIMessage>(/* ... */);
```

这使客户端和服务端的工具输入和输出都具备完整的类型安全性。

---

## 延伸阅读 {#ai-sdk-read-more}

- [恢复聊天流](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-resume-streams/)：了解如何在客户端断开后恢复聊天机器人的流。
- [聊天机器人工具用法](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-tool-usage/)：了解如何将工具与 `useChat` Hook 搭配使用。
- [生成式用户界面](/zh-doc-ai-sdk/docs/ai-sdk-ui/generative-user-interfaces/)：了解如何使用 AI SDK UI 构建生成式 UI。
- [文本补全](/zh-doc-ai-sdk/docs/ai-sdk-ui/completion/)：了解如何使用 `useCompletion` Hook。
