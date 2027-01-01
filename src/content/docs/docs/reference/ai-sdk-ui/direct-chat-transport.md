---
title: "DirectChatTransport"
slug: "docs/reference/ai-sdk-ui/direct-chat-transport"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-ui/direct-chat-transport"
sourceHash: "f68c661e1c03068dfb72efb49f8dcdac0424a89ff07ebf386a03afd130d39898"
---

一种不经过 HTTP、直接在进程内与 [Agent](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/agent/) 通信的传输方式。它适用于：

- 服务端渲染场景。
- 无网络测试。
- 单进程应用。

与向 API 端点发送 HTTP 请求的 `DefaultChatTransport` 不同，`DirectChatTransport` 直接调用 Agent 的 `stream()` 方法，并将结果转换为 UI 消息流。

```tsx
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

  // ... render chat UI
}
```

## 导入 {#import}

```
import { DirectChatTransport } from "ai"
```

## 构造函数 {#constructor}

### 参数 {#parameters}

- `agent` (`Agent`): 用于生成响应的 Agent 实例。对于每条消息，都会调用 Agent 的 `stream()`。
- `options?` (`CALL_OPTIONS`): 调用 Agent 时传递给它的选项。这些是创建 Agent 时定义的 Agent 特定选项。
- `originalMessages?` (`UIMessage[]`): 原始消息。如果提供，则视为持久化模式，并为响应消息提供消息 ID（使用 `generateMessageId` 生成，或在最后一条消息为助手消息时复用该消息的 ID）。
- `generateMessageId?` (`IdGenerator`): 为响应消息生成消息 ID。若未提供，则不会为响应消息设置消息 ID（除非提供了原始消息且最后一条消息为助手消息）。
- `messageMetadata?` (`(options: { part: TextStreamPart }) => METADATA | undefined`): 提取将发送给客户端的消息元数据。在 `start` 和 `finish` 事件时调用。
- `onStepEnd?` (`UIMessageStreamOnStepEndCallback`): 每一步转换为 UI 消息片段后调用。接收 messages、isContinuation 及累积的 responseMessage（包含步骤元数据），供检查或持久化使用。
- `onStepFinish?` (`UIMessageStreamOnStepFinishCallback`): onStepEnd 的已弃用别名。
- `sendReasoning?` (`boolean`): 将推理片段发送给客户端。默认为 true。
- `sendSources?` (`boolean`): 将来源片段发送给客户端。默认为 false。
- `sendFinish?` (`boolean`): 将结束事件发送给客户端。如果使用额外的 streamText 调用发送额外数据，请设置为 false。默认为 true。
- `sendStart?` (`boolean`): 将消息开始事件发送给客户端。如果使用额外的 streamText 调用且已经发送过消息开始事件，请设置为 false。默认为 true。
- `onError?` (`(error: unknown) => string`): 处理错误，例如记录日志。默认为 `() => 'An error occurred.'`。返回要包含在数据流中的错误消息。处理流错误；当启用 `redactToolErrors` 时（提供此回调时默认启用），也处理失败的工具调用（工具执行错误和无效工具调用）。
- `redactToolErrors?` (`boolean`): 用 onError 的结果替换失败的工具调用（工具执行错误和无效工具调用）的错误文本。默认情况下，客户端收到与模型相同的错误文本，因为下一次请求会将 UI 消息送回模型，而不同的文本会改变消息历史。提供 onError 时默认为 true，否则默认为 false。

## 方法 {#methods}

### `sendMessages()` {#sendmessages}

向 Agent 发送消息并返回流式响应。该方法校验 UI 消息并将其转换为模型消息，调用 Agent 的 `stream()` 方法，再以 UI 消息流的形式返回结果。

```ts
const stream = await transport.sendMessages({
  chatId: 'chat-123',
  trigger: 'submit-message',
  messages: [...],
  abortSignal: controller.signal,
});
```

- `chatId` (`string`): 聊天会话的唯一标识符。
- `trigger` (`'submit-message' | 'regenerate-message'`): 消息提交类型，即新消息或重新生成。
- `messageId` (`string | undefined`): 要重新生成的消息的 ID；新消息则为 undefined。
- `messages` (`UIMessage[]`): 表示会话历史的 UI 消息数组。
- `abortSignal` (`AbortSignal | undefined`): 必要时用于中止请求的信号。
- `headers?` (`Record<string, string> | Headers`): 附加请求头（DirectChatTransport 忽略此参数）。
- `body?` (`object`): 附加请求体属性（DirectChatTransport 忽略此参数）。
- `metadata?` (`unknown`): 自定义元数据（DirectChatTransport 忽略此参数）。

#### 返回值 {#returns}

返回 `Promise<ReadableStream<UIMessageChunk>>`，即一个可由聊天 UI 处理的 UI 消息 chunk 流。

### `reconnectToStream()` {#reconnecttostream}

直接传输不支持重新连接，因为没有持久的服务端流可供重新连接。

#### 返回值 {#returns-1}

始终返回 `Promise<null>`。

## 示例 {#examples}

### 基本用法 {#basic-usage}

```tsx
import { useChat } from '@ai-sdk/react';
import { DirectChatTransport, ToolLoopAgent } from 'ai';
import { openai } from '@ai-sdk/openai';

const agent = new ToolLoopAgent({
  model: openai('gpt-6-astra'),
  instructions: 'You are a helpful assistant.',
});

export default function Chat() {
  const { messages, sendMessage, status } = useChat({
    transport: new DirectChatTransport({ agent }),
  });

  return (
    <div>
      {messages.map(message => (
        <div key={message.id}>
          {message.role === 'user' ? 'User: ' : 'AI: '}
          {message.parts.map((part, index) =>
            part.type === 'text' ? <span key={index}>{part.text}</span> : null,
          )}
        </div>
      ))}
      <button onClick={() => sendMessage({ text: 'Hello!' })}>Send</button>
    </div>
  );
}
```

### 配合 Agent 工具使用 {#with-agent-tools}

```tsx
import { useChat } from '@ai-sdk/react';
import { DirectChatTransport, ToolLoopAgent, tool } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

const weatherTool = tool({
  description: 'Get the current weather',
  inputSchema: z.object({
    location: z.string().describe('The city and state'),
  }),
  execute: async ({ location }) => {
    return `The weather in ${location} is sunny and 72°F.`;
  },
});

const agent = new ToolLoopAgent({
  model: openai('gpt-6-astra'),
  instructions: 'You are a helpful assistant with access to weather data.',
  tools: { weather: weatherTool },
});

export default function Chat() {
  const { messages, sendMessage } = useChat({
    transport: new DirectChatTransport({ agent }),
  });

  // ... render chat UI with tool results
}
```

### 配合自定义 Agent 选项使用 {#with-custom-agent-options}

```tsx
import { useChat } from '@ai-sdk/react';
import { DirectChatTransport, ToolLoopAgent } from 'ai';
import { openai } from '@ai-sdk/openai';

const agent = new ToolLoopAgent<{ userId: string }>({
  model: openai('gpt-6-astra'),
  prepareCall: ({ options, ...rest }) => ({
    ...rest,
    providerOptions: {
      openai: { user: options.userId },
    },
  }),
});

export default function Chat({ userId }: { userId: string }) {
  const { messages, sendMessage } = useChat({
    transport: new DirectChatTransport({
      agent,
      options: { userId },
    }),
  });

  // ... render chat UI
}
```

### 配合推理使用 {#with-reasoning}

```tsx
import { useChat } from '@ai-sdk/react';
import { DirectChatTransport, ToolLoopAgent } from 'ai';
import { openai } from '@ai-sdk/openai';

const agent = new ToolLoopAgent({
  model: openai('o1-preview'),
});

export default function Chat() {
  const { messages, sendMessage } = useChat({
    transport: new DirectChatTransport({
      agent,
      sendReasoning: true,
    }),
  });

  return (
    <div>
      {messages.map(message => (
        <div key={message.id}>
          {message.parts.map((part, index) => {
            if (part.type === 'text') {
              return <p key={index}>{part.text}</p>;
            }
            if (part.type === 'reasoning') {
              return (
                <pre key={index} style={{ opacity: 0.6 }}>
                  {part.text}
                </pre>
              );
            }
            return null;
          })}
        </div>
      ))}
    </div>
  );
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI SDK UI](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/)：AI SDK UI 的参考文档。
- [useChat](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/)：useChat Hook 的 API 参考。
- [useCompletion](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-completion/)：useCompletion Hook 的 API 参考。
- [useObject](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-object/)：useObject Hook 的 API 参考。
