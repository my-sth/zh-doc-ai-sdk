---
title: "从 RSC 迁移至 UI"
slug: "docs/ai-sdk-rsc/migrating-to-ui"
original: "https://ai-sdk.dev/docs/ai-sdk-rsc/migrating-to-ui"
sourceHash: "5e3ff70961a142fa5162790bb839f7bca86f6d4190860c99957998511b214b22"
---

本指南将帮助你从 AI SDK RSC 迁移至 AI SDK UI。

## 背景 {#background}

AI SDK 提供了两个用于构建应用前端的包：[AI SDK UI](https://ai-sdk.dev/docs/ai-sdk-ui) 和 [AI SDK RSC](https://ai-sdk.dev/docs/ai-sdk-rsc)。

我们在 AI SDK 中引入了对 [React Server Components](https://react.dev/reference/rsc/server-components)（RSC）的支持，以便在支持 RSC 的框架中更轻松地构建生成式用户界面。

然而，由于我们正在探索这项技术的能力边界，AI SDK RSC 目前仍存在一些重大限制，不适合在要求稳定性的生产环境中使用。

- 无法使用 Server Actions 中止流。这一点将在 React 和 Next.js 的未来版本中得到改善 [（1122）](https://github.com/vercel/ai/issues/1122)。
- 使用 `createStreamableUI` 和 `streamUI` 时，组件会在调用 `.done()` 时重新挂载，导致闪烁 [（2939）](https://github.com/vercel/ai/issues/2939)。
- 大量 Suspense 边界可能导致崩溃 [（2843）](https://github.com/vercel/ai/issues/2843)。
- 使用 `createStreamableUI` 可能导致数据传输量呈平方级增长。改用 `createStreamableValue`，并在客户端渲染组件，即可避免这个问题。
- 已关闭的 RSC 流会导致更新问题 [（3007）](https://github.com/vercel/ai/issues/3007)。

由于这些限制，AI SDK RSC 被标记为实验性功能，我们不推荐将其用于要求稳定性的生产环境。

因此，我们强烈建议迁移至 AI SDK UI。它经过了大量开发工作，可提供更稳定、更符合生产环境要求的体验。

在构建 [v0](https://v0.dev) 的过程中，我们投入了大量时间探索如何打造最佳的 Web 聊天体验。AI SDK UI 内置了许多由此总结出的最佳实践和常用模式，例如[语言模型中间件](/zh-doc-ai-sdk/docs/ai-sdk-core/middleware/)、[多步工具调用](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/#multi-step-calls-using-stopwhen)、[附件](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot/#attachments)、[遥测](/zh-doc-ai-sdk/docs/ai-sdk-core/telemetry/)、[供应商注册表](/zh-doc-ai-sdk/docs/ai-sdk-core/provider-management/#provider-registry)等。这些功能经过精心设计，封装为清晰的抽象层，你可以借此可靠地将 AI 集成到应用中。

## 流式聊天补全 {#streaming-chat-completions}

### 基础配置 {#basic-setup}

如下面的示例所示，`streamUI` 函数在 Server Action 中执行。

#### 迁移前：在单个 Server Action 中处理生成与渲染 {#before-handle-generation-and-rendering-in-a-single-server-action}

```tsx title="@/app/actions.tsx"
import { openai } from '@ai-sdk/openai';
import { getMutableAIState, streamUI } from '@ai-sdk/rsc';

export async function sendMessage(message: string) {
  'use server';

  const messages = getMutableAIState('messages');

  messages.update([...messages.get(), { role: 'user', content: message }]);

  const { value: stream } = await streamUI({
    model: openai('gpt-6-astra'),
    instructions: 'you are a friendly assistant!',
    messages: messages.get(),
    text: async function* ({ content, done }) {
      // process text
    },
    tools: {
      // tool definitions
    },
  });

  return stream;
}
```

#### 迁移前：调用 Server Action 并更新 UI 状态 {#before-call-server-action-and-update-ui-state}

聊天界面调用 Server Action，随后通过 `useUIState` Hook 保存响应。

```tsx title="@/app/page.tsx"
'use client';

import { useState, ReactNode } from 'react';
import { useActions, useUIState } from '@ai-sdk/rsc';

export default function Page() {
  const { sendMessage } = useActions();
  const [input, setInput] = useState('');
  const [messages, setMessages] = useUIState();

  return (
    <div>
      {messages.map(message => message)}

      <form
        onSubmit={async event => {
          event.preventDefault();
          const response: ReactNode = await sendMessage(input);
          setMessages(msgs => [...msgs, response]);
        }}
      >
        <input type="text" />
        <button type="submit">Submit</button>
      </form>
    </div>
  );
}
```

`streamUI` 函数将文本生成和用户界面渲染结合在一起。迁移到 AI SDK UI 时，你需要**将这两项职责分离**：使用 `streamText` 流式生成内容，使用 `useChat` 渲染 UI。

#### 迁移后：将 Server Action 替换为路由处理函数 {#after-replace-server-action-with-route-handler}

`streamText` 函数在路由处理函数中执行，并将响应流式传输到客户端。客户端的 `useChat` Hook 对该流进行解码，在聊天界面中渲染响应。

```ts title="@/app/api/chat/route.ts"
import {
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
} from 'ai';
import { openai } from '@ai-sdk/openai';

export async function POST(request) {
  const { messages } = await request.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    instructions: 'you are a friendly assistant!',
    messages,
    tools: {
      // tool definitions
    },
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

#### 迁移后：更新客户端，使用聊天 Hook {#after-update-client-to-use-chat-hook}

```tsx title="@/app/page.tsx"
'use client';

import { useChat } from '@ai-sdk/react';

export default function Page() {
  const { messages, input, setInput, handleSubmit } = useChat();

  return (
    <div>
      {messages.map(message => (
        <div key={message.id}>
          <div>{message.role}</div>
          <div>{message.content}</div>
        </div>
      ))}

      <form onSubmit={handleSubmit}>
        <input
          type="text"
          value={input}
          onChange={event => {
            setInput(event.target.value);
          }}
        />
        <button type="submit">Send</button>
      </form>
    </div>
  );
}
```

### 并行工具调用 {#parallel-tool-calls}

在 AI SDK RSC 中，`streamUI` 不支持并行工具调用。你需要组合使用 `streamText`、`createStreamableUI` 和 `createStreamableValue`。

在 AI SDK UI 中，`useChat` 内置了对并行工具调用的支持。你可以在 `streamText` 中定义多个工具，让它们并行调用。随后 `useChat` Hook 会自动处理这些并行工具调用。

### 多步工具调用 {#multi-step-tool-calls}

在 AI SDK RSC 中，`streamUI` 不支持多步工具调用。你需要组合使用 `streamText`、`createStreamableUI` 和 `createStreamableValue`。

在 AI SDK UI 中，`useChat` 内置了对多步工具调用的支持。你可以在 `streamText` 函数中设置 `stopWhen`，定义模型何时应当停止工具调用。随后 `useChat` Hook 会自动处理这些多步工具调用。

### 生成式用户界面 {#generative-user-interfaces}

`streamUI` 函数利用 `tools` 根据用户输入执行函数，并根据函数输出渲染 React 组件，从而让聊天界面不仅能够呈现文本，还能够呈现其他内容。

#### 迁移前：在 Server Action 中渲染组件并流式传输至客户端 {#before-render-components-within-the-server-action-and-stream-to-client}

```tsx title="@/app/actions.tsx"
import { z } from 'zod';
import { streamUI } from '@ai-sdk/rsc';
import { openai } from '@ai-sdk/openai';
import { getWeather } from '@/utils/queries';
import { Weather } from '@/components/weather';

const { value: stream } = await streamUI({
  model: openai('gpt-6-astra'),
  instructions: 'you are a friendly assistant!',
  messages,
  text: async function* ({ content, done }) {
    // process text
  },
  tools: {
    displayWeather: {
      description: 'Display the weather for a location',
      inputSchema: z.object({
        latitude: z.number(),
        longitude: z.number(),
      }),
      generate: async function* ({ latitude, longitude }) {
        yield <div>Loading weather...</div>;

        const { value, unit } = await getWeather({ latitude, longitude });

        return <Weather value={value} unit={unit} />;
      },
    },
  },
});
```

如前所述，`streamUI` 在一次 Server Action 调用中完成文本生成与 React 组件渲染。

#### 迁移后：替换为路由处理函数，并向客户端流式传输 props 数据 {#after-replace-with-route-handler-and-stream-props-data-to-client}

`streamText` 函数以响应的形式将 props 数据流式传输至客户端，而 `useChat` 将该流解码为 `toolInvocations`，并渲染聊天界面。

```ts title="@/app/api/chat/route.ts"
import { z } from 'zod';
import { openai } from '@ai-sdk/openai';
import { getWeather } from '@/utils/queries';
import {
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
} from 'ai';

export async function POST(request) {
  const { messages } = await request.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    instructions: 'you are a friendly assistant!',
    messages,
    tools: {
      displayWeather: {
        description: 'Display the weather for a location',
        inputSchema: z.object({
          latitude: z.number(),
          longitude: z.number(),
        }),
        execute: async function ({ latitude, longitude }) {
          const props = await getWeather({ latitude, longitude });
          return props;
        },
      },
    },
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

#### 迁移后：更新客户端，使用聊天 Hook 并根据工具调用渲染组件 {#after-update-client-to-use-chat-hook-and-render-components-using-tool-invocations}

```tsx title="@/app/page.tsx"
'use client';

import { useChat } from '@ai-sdk/react';
import { Weather } from '@/components/weather';

export default function Page() {
  const { messages, input, setInput, handleSubmit } = useChat();

  return (
    <div>
      {messages.map(message => (
        <div key={message.id}>
          <div>{message.role}</div>
          <div>{message.content}</div>

          <div>
            {message.toolInvocations.map(toolInvocation => {
              const { toolName, toolCallId, state } = toolInvocation;

              if (state === 'result') {
                const { result } = toolInvocation;

                return (
                  <div key={toolCallId}>
                    {toolName === 'displayWeather' ? (
                      <Weather weatherAtLocation={result} />
                    ) : null}
                  </div>
                );
              } else {
                return (
                  <div key={toolCallId}>
                    {toolName === 'displayWeather' ? (
                      <div>Loading weather...</div>
                    ) : null}
                  </div>
                );
              }
            })}
          </div>
        </div>
      ))}

      <form onSubmit={handleSubmit}>
        <input
          type="text"
          value={input}
          onChange={event => {
            setInput(event.target.value);
          }}
        />
        <button type="submit">Send</button>
      </form>
    </div>
  );
}
```

### 处理客户端交互 {#handling-client-interactions}

在 AI SDK RSC 中，流式传输至客户端的组件可以通过 `useActions` Hook 调用相关的 Server Action，从而触发后续生成。只要该组件是 `<AI/>` Context Provider 的后代组件，就可以这样做。

#### 迁移前：使用 Actions Hook 发送消息 {#before-use-actions-hook-to-send-messages}

```tsx title="@/app/components/list-flights.tsx"
'use client';

import { useActions, useUIState } from '@ai-sdk/rsc';

export function ListFlights({ flights }) {
  const { sendMessage } = useActions();
  const [_, setMessages] = useUIState();

  return (
    <div>
      {flights.map(flight => (
        <div
          key={flight.id}
          onClick={async () => {
            const response = await sendMessage(
              `I would like to choose flight ${flight.id}!`,
            );

            setMessages(msgs => [...msgs, response]);
          }}
        >
          {flight.name}
        </div>
      ))}
    </div>
  );
}
```

#### 迁移后：在组件中使用另一个具有相同 ID 的聊天 Hook {#after-use-another-chat-hook-with-same-id-from-the-component}

切换至 AI SDK UI 之后，可以在组件中初始化 `useChat` Hook，并使用与父组件相同的 `id`，以同步这些消息。

```tsx title="@/app/components/list-flights.tsx"
'use client';

import { useChat } from '@ai-sdk/react';

export function ListFlights({ chatId, flights }) {
  const { append } = useChat({
    id: chatId,
    body: { id: chatId },
  });

  return (
    <div>
      {flights.map(flight => (
        <div
          key={flight.id}
          onClick={async () => {
            await append({
              role: 'user',
              content: `I would like to choose flight ${flight.id}!`,
            });
          }}
        >
          {flight.name}
        </div>
      ))}
    </div>
  );
}
```

### 加载指示器 {#loading-indicators}

在 AI SDK RSC 中，你可以使用 `streamUI` 的 `initial` 参数，指定生成进行期间显示的组件。

#### 迁移前：使用 `loading` 显示加载指示器 {#before-use-loading-to-show-loading-indicator}

```tsx title="@/app/actions.tsx"
import { openai } from '@ai-sdk/openai';
import { streamUI } from '@ai-sdk/rsc';

const { value: stream } = await streamUI({
  model: openai('gpt-6-astra'),
  instructions: 'you are a friendly assistant!',
  messages,
  initial: <div>Loading...</div>,
  text: async function* ({ content, done }) {
    // process text
  },
  tools: {
    // tool definitions
  },
});

return stream;
```

在 AI SDK UI 中，可以利用工具调用状态，在工具执行期间显示加载指示器。

#### 迁移后：使用工具调用状态显示加载指示器 {#after-use-tool-invocation-state-to-show-loading-indicator}

```tsx title="@/app/components/message.tsx"
'use client';

export function Message({ role, content, toolInvocations }) {
  return (
    <div>
      <div>{role}</div>
      <div>{content}</div>

      {toolInvocations && (
        <div>
          {toolInvocations.map(toolInvocation => {
            const { toolName, toolCallId, state } = toolInvocation;

            if (state === 'result') {
              const { result } = toolInvocation;

              return (
                <div key={toolCallId}>
                  {toolName === 'getWeather' ? (
                    <Weather weatherAtLocation={result} />
                  ) : null}
                </div>
              );
            } else {
              return (
                <div key={toolCallId}>
                  {toolName === 'getWeather' ? (
                    <Weather isLoading={true} />
                  ) : (
                    <div>Loading...</div>
                  )}
                </div>
              );
            }
          })}
        </div>
      )}
    </div>
  );
}
```

### 保存聊天记录 {#saving-chats}

在将 `streamUI` 实现为 Server Action 之前，你应创建 `<AI/>` Provider，并在根布局中包裹整个应用，以同步 AI 状态和 UI 状态。初始化时，通常会使用 `onSetAIState` 回调函数跟踪 AI 状态的更新，并在调用 `done(...)` 时将其保存到数据库。

#### 迁移前：使用 Context Provider 的回调函数保存聊天记录 {#before-save-chats-using-callback-function-of-context-provider}

```ts title="@/app/actions.ts"
import { createAI } from '@ai-sdk/rsc';
import { saveChat } from '@/utils/queries';

export const AI = createAI({
  initialAIState: {},
  initialUIState: {},
  actions: {
    // server actions
  },
  onSetAIState: async ({ state, done }) => {
    'use server';

    if (done) {
      await saveChat(state);
    }
  },
});
```

#### 迁移后：使用 `streamText` 的回调函数保存聊天记录 {#after-save-chats-using-callback-function-of-streamtext}

使用 AI SDK UI 时，在路由处理函数中通过 `streamText` 的 `onEnd` 回调函数保存聊天记录。

```ts title="@/app/api/chat/route.ts"
import { openai } from '@ai-sdk/openai';
import { saveChat } from '@/utils/queries';
import {
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
  convertToModelMessages,
} from 'ai';

export async function POST(request) {
  const { id, messages } = await request.json();

  const coreMessages = await convertToModelMessages(messages);

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    instructions: 'you are a friendly assistant!',
    messages: coreMessages,
    onEnd: async ({ responseMessages }) => {
      try {
        await saveChat({
          id,
          messages: [...coreMessages, ...responseMessages],
        });
      } catch (error) {
        console.error('Failed to save chat');
      }
    },
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

### 恢复聊天记录 {#restoring-chats}

使用 AI SDK RSC 时，`useUIState` Hook 包含聊天界面的 UI 状态。恢复先前保存的聊天记录时，需要将消息加载到 UI 状态中。

与通常在 AI SDK RSC 中保存聊天记录的方式类似，你应使用 `onGetUIState` 回调函数从数据库中检索聊天记录，将其转换为 UI 状态并返回，使其能够通过 `useUIState` 访问。

#### 迁移前：使用 Context Provider 的回调函数从数据库加载聊天记录 {#before-load-chat-from-database-using-callback-function-of-context-provider}

```ts title="@/app/actions.ts"
import { createAI } from '@ai-sdk/rsc';
import { loadChatFromDB, convertToUIState } from '@/utils/queries';

export const AI = createAI({
  actions: {
    // server actions
  },
  onGetUIState: async () => {
    'use server';

    const chat = await loadChatFromDB();
    const uiState = convertToUIState(chat);

    return uiState;
  },
});
```

AI SDK UI 使用 `useChat` 的 `messages` 字段来存储消息。要在 `useChat` 挂载时加载消息，应使用 `initialMessages`。

由于消息通常从数据库中加载，我们可以在 Page 组件中使用 Server Action，在静态生成期间获取数据库中的历史聊天记录，并将消息作为 props 传递给 `<Chat/>` 组件。

#### 迁移后：在页面静态生成期间从数据库加载聊天记录 {#after-load-chat-from-database-during-static-generation-of-page}

```tsx title="@/app/chat/[id]/page.tsx"
import { Chat } from '@/app/components/chat';
import { getChatById } from '@/utils/queries';

// link to example implementation: https://github.com/vercel/ai-chatbot/blob/00b125378c998d19ef60b73fe576df0fe5a0e9d4/lib/utils.ts#L87-L127
import { convertToUIMessages } from '@/utils/functions';

export default async function Page({ params }: { params: any }) {
  const { id } = params;
  const chatFromDb = await getChatById({ id });

  const chat: Chat = {
    ...chatFromDb,
    messages: convertToUIMessages(chatFromDb.messages),
  };

  return <Chat key={id} id={chat.id} initialMessages={chat.messages} />;
}
```

#### 迁移后：将聊天消息作为 props 传递并加载到聊天 Hook 中 {#after-pass-chat-messages-as-props-and-load-into-chat-hook}

```tsx title="@/app/components/chat.tsx"
'use client';

import { Message } from 'ai';
import { useChat } from '@ai-sdk/react';

export function Chat({
  id,
  initialMessages,
}: {
  id;
  initialMessages: Array<Message>;
}) {
  const { messages } = useChat({
    id,
    initialMessages,
  });

  return (
    <div>
      {messages.map(message => (
        <div key={message.id}>
          <div>{message.role}</div>
          <div>{message.content}</div>
        </div>
      ))}
    </div>
  );
}
```

## 流式对象生成 {#streaming-object-generation}

`createStreamableValue` 函数可以将任意可序列化数据从服务端流式传输至客户端。因此，将此函数与 `streamText` 和 `Output` 配合使用时，就可以把生成的对象从服务端流式传输至客户端。

#### 迁移前：使用 streamable value 流式传输生成的对象 {#before-use-streamable-value-to-stream-object-generations}

```ts title="@/app/actions.ts"
import { Output, streamText } from 'ai';
import { openai } from '@ai-sdk/openai';
import { createStreamableValue } from '@ai-sdk/rsc';
import { notificationsSchema } from '@/utils/schemas';

export async function generateSampleNotifications() {
  'use server';

  const stream = createStreamableValue();

  (async () => {
    const { partialOutputStream } = streamText({
      model: "anthropic/claude-sonnet-5.5",
      instructions: 'generate sample ios messages for testing',
      prompt: 'messages from a family group chat during diwali, max 4',
      output: Output.object({ schema: notificationsSchema }),
    });

    for await (const partialObject of partialOutputStream) {
      stream.update(partialObject);
    }

    stream.done();
  })();

  return { partialNotificationsStream: stream.value };
}
```

#### 迁移前：读取 streamable value 并更新对象 {#before-read-streamable-value-and-update-object}

```tsx title="@/app/page.tsx"
'use client';

import { useState } from 'react';
import { readStreamableValue } from '@ai-sdk/rsc';
import { generateSampleNotifications } from '@/app/actions';

export default function Page() {
  const [notifications, setNotifications] = useState(null);

  return (
    <div>
      <button
        onClick={async () => {
          const { partialNotificationsStream } =
            await generateSampleNotifications();

          for await (const partialNotifications of readStreamableValue(
            partialNotificationsStream,
          )) {
            if (partialNotifications) {
              setNotifications(partialNotifications.notifications);
            }
          }
        }}
      >
        Generate
      </button>
    </div>
  );
}
```

迁移至 AI SDK UI 时，应当使用 `useObject` Hook，并在路由处理函数中结合 `Output` 实现 `streamText`。

#### 迁移后：替换为路由处理函数并流式传输文本响应 {#after-replace-with-route-handler-and-stream-text-response}

```ts title="@/app/api/object/route.ts"
import { Output, createTextStreamResponse, streamText, toTextStream } from 'ai';
import { openai } from '@ai-sdk/openai';
import { notificationSchema } from '@/utils/schemas';

export async function POST(req: Request) {
  const context = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    output: Output.object({ schema: notificationSchema }),
    prompt:
      `Generate 3 notifications for a messages app in this context:` + context,
  });

  return createTextStreamResponse({
    stream: toTextStream({ stream: result.stream }),
  });
}
```

#### 迁移后：使用 Object Hook 解码流并更新对象 {#after-use-object-hook-to-decode-stream-and-update-object}

```tsx title="@/app/page.tsx"
'use client';

import { useObject } from '@ai-sdk/react';
import { notificationSchema } from '@/utils/schemas';

export default function Page() {
  const { object, submit } = useObject({
    api: '/api/object',
    schema: notificationSchema,
  });

  return (
    <div>
      <button onClick={() => submit('Messages during finals week.')}>
        Generate notifications
      </button>

      {object?.notifications?.map((notification, index) => (
        <div key={index}>
          <p>{notification?.name}</p>
          <p>{notification?.message}</p>
        </div>
      ))}
    </div>
  );
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [概览](/zh-doc-ai-sdk/docs/ai-sdk-rsc/overview/)：AI SDK RSC 概览。
- [流式传输 React 组件](/zh-doc-ai-sdk/docs/ai-sdk-rsc/streaming-react-components/)：流式传输 RSC 的概览。
- [管理生成式 UI 状态](/zh-doc-ai-sdk/docs/ai-sdk-rsc/generative-ui-state/)：AI 状态与 UI 状态的概览。
- [保存与恢复状态](/zh-doc-ai-sdk/docs/ai-sdk-rsc/saving-and-restoring-states/)：使用 `onGetUIState` 和 `onSetAIState` 保存与恢复 AI 和 UI 状态。
