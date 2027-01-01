---
title: "流协议"
slug: "docs/ai-sdk-ui/stream-protocol"
original: "https://ai-sdk.dev/docs/ai-sdk-ui/stream-protocol"
sourceHash: "b87cdadbf2b398d0d2df5fd216405935a6a44022bc6c0da3442264df97b536a3"
---

`useChat` 和 `useCompletion` 等 AI SDK UI 函数都支持文本流和数据流。流协议定义了如何在 HTTP 协议之上将数据流式传输到前端。

本页介绍两种协议，以及如何在后端和前端使用它们。

你可以利用这些信息，根据实际使用场景开发自定义后端和前端。例如，使用 Python 等其他语言实现兼容的 API 端点。

例如，这是一个使用 [FastAPI](https://github.com/vercel/ai/tree/main/examples/next-fastapi) 作为后端的示例。

## 文本流协议 {#text-stream-protocol}

文本流包含以纯文本形式流式传输到前端的数据块。随后，将各个数据块依次拼接起来，形成完整的文本响应。

`useChat`、`useCompletion` 和 `useObject` 均支持文本流。若要启用文本流，在 `useChat` 中使用 `TextStreamChatTransport`，或在 `useCompletion` 中将 `streamProtocol` 选项设为 `text`。

在后端可以使用 `streamText` 生成文本流。将结果的 `stream` 传入 `toTextStream` 并使用 `createTextStreamResponse` 返回它，即可创建流式 HTTP 响应。

文本流仅支持基本的文本数据。如果需要流式传输工具调用等其他类型的数据，请使用数据流。

### 文本流示例 {#text-stream-example}

以下是使用文本流协议的 Next.js 示例：

```tsx title='app/page.tsx'
'use client';

import { useChat } from '@ai-sdk/react';
import { TextStreamChatTransport } from 'ai';
import { useState } from 'react';

export default function Chat() {
  const [input, setInput] = useState('');
  const { messages, sendMessage } = useChat({
    transport: new TextStreamChatTransport({ api: '/api/chat' }),
  });

  return (
    <div className="flex flex-col w-full max-w-md py-24 mx-auto stretch">
      {messages.map(message => (
        <div key={message.id} className="whitespace-pre-wrap">
          {message.role === 'user' ? 'User: ' : 'AI: '}
          {message.parts.map((part, i) => {
            switch (part.type) {
              case 'text':
                return <div key={`${message.id}-${i}`}>{part.text}</div>;
            }
          })}
        </div>
      ))}

      <form
        onSubmit={e => {
          e.preventDefault();
          sendMessage({ text: input });
          setInput('');
        }}
      >
        <input
          className="fixed dark:bg-zinc-900 bottom-0 w-full max-w-md p-2 mb-8 border border-zinc-300 dark:border-zinc-800 rounded shadow-xl"
          value={input}
          placeholder="Say something..."
          onChange={e => setInput(e.currentTarget.value)}
        />
      </form>
    </div>
  );
}
```

```ts title='app/api/chat/route.ts'
import {
  convertToModelMessages,
  createTextStreamResponse,
  streamText,
  toTextStream,
  UIMessage,
} from 'ai';

// Allow streaming responses up to 30 seconds
export const maxDuration = 30;

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
  });

  return createTextStreamResponse({
    stream: toTextStream({ stream: result.stream }),
  });
}
```

## 数据流协议 {#data-stream-protocol}

数据流遵循 AI SDK 提供的特殊协议，用于向前端发送信息。

数据流协议使用服务端发送事件（Server-Sent Events，SSE）格式，以获得更好的标准化支持、通过 ping 保持连接、重连能力，以及更好的缓存处理。

从自定义后端提供数据流时，需要将 `x-vercel-ai-ui-message-stream` 响应头设置为 `v1`。

目前支持以下流 part：

### 消息开始 part {#message-start-part}

表示一条新消息的开始。可以选择包含 `messageId` 和 `messageMetadata`。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"start","messageId":"msg_123","messageMetadata":{"createdAt":1760500000000}}

```

如果提供了 `messageId`，它会用作客户端助手消息的 ID，`messageMetadata` 则会被添加到 `message.metadata`（参见[消息元数据 part](#message-metadata-part)）。

### 文本 part {#text-parts}

文本内容采用开始 / 增量 / 结束（start/delta/end）模式流式传输，每个文本块都有唯一 ID。

#### 文本开始 part {#text-start-part}

表示一个文本块的开始。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"text-start","id":"msg_68679a454370819ca74c8eb3d04379630dd1afb72306ca5d"}

```

#### 文本增量 part {#text-delta-part}

包含文本块的增量文本内容。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"text-delta","id":"msg_68679a454370819ca74c8eb3d04379630dd1afb72306ca5d","delta":"Hello"}

```

#### 文本结束 part {#text-end-part}

表示一个文本块已完成。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"text-end","id":"msg_68679a454370819ca74c8eb3d04379630dd1afb72306ca5d"}

```

### 推理 part {#reasoning-parts}

推理内容采用开始 / 增量 / 结束模式流式传输，每个推理块都有唯一 ID。

#### 推理开始 part {#reasoning-start-part}

表示一个推理块的开始。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"reasoning-start","id":"reasoning_123"}

```

#### 推理增量 part {#reasoning-delta-part}

包含推理块的增量推理内容。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"reasoning-delta","id":"reasoning_123","delta":"This is some reasoning"}

```

#### 推理结束 part {#reasoning-end-part}

表示一个推理块已完成。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"reasoning-end","id":"reasoning_123"}

```

### 推理文件 part {#reasoning-file-part}

推理文件 part 包含推理过程中生成的文件的引用，例如在推理过程中生成的图片。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"reasoning-file","url":"data:image/png;base64,iVBOR...","mediaType":"image/png"}

```

### 来源 part {#source-parts}

来源 part 提供对外部内容来源的引用。

#### 来源 URL part {#source-url-part}

引用外部 URL。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"source-url","sourceId":"https://example.com","url":"https://example.com"}

```

#### 来源文档 part {#source-document-part}

引用文档或文件。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"source-document","sourceId":"https://example.com","mediaType":"file","title":"Title"}

```

### 文件 part {#file-part}

文件 part 包含 URL 及媒体类型。也可以设置 `filename`，以在 UIMessage 中保留文件的原始名称。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"file","url":"https://example.com/file.png","mediaType":"image/png","filename":"chart.png"}

```

### 自定义 part {#custom-part}

自定义 part 表示不适合标准 part 类型的供应商特定内容。`kind` 字段以 `{provider}.{provider-type}` 格式标识具体的自定义内容类型。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"custom","kind":"openai.compaction","providerMetadata":{"openai":{"itemId":"cmp_123"}}}

```

### 数据 part {#data-parts}

自定义数据 part 允许流式传输任意结构化数据，并针对具体类型进行相应处理。

格式：包含 JSON 对象的 SSE 事件，其中类型带有自定义后缀。

示例：

```
data: {"type":"data-weather","data":{"location":"SF","temperature":100}}

```

`data-*` 类型模式允许你定义自定义数据类型，以便前端有针对性地处理它们。

### 错误 part {#error-part}

错误 part 会在被接收时追加到消息中。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"error","errorText":"error message"}

```

### 工具输入开始 part {#tool-input-start-part}

表示工具输入流式传输的开始。

可选字段 `inputEncoding` 指定如何解释之后的输入增量。如果省略或设为 `'json'`，UI 会将累积的文本解析为部分 JSON。如果设为 `'text'`，UI 会直接将累积文本作为字符串输入。对于代码或 HTML 等原始自定义工具输入，应使用 `'text'`。编码方式也会保留在已持久化的 `input-streaming` 工具 part 上，从而使流式传输能够正确恢复。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"tool-input-start","toolCallId":"call_fJdQDqnXeGxTmr4E3YPSR7Ar","toolName":"getWeatherInformation"}

```

### 工具输入增量 part {#tool-input-delta-part}

工具输入在生成过程中的增量数据块。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"tool-input-delta","toolCallId":"call_fJdQDqnXeGxTmr4E3YPSR7Ar","inputTextDelta":"San Francisco"}

```

### 工具输入可用 part {#tool-input-available-part}

表示工具输入已完整生成，可以执行。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"tool-input-available","toolCallId":"call_fJdQDqnXeGxTmr4E3YPSR7Ar","toolName":"getWeatherInformation","input":{"city":"San Francisco"}}

```

### 工具审批请求 part {#tool-approval-request-part}

表示工具调用需要审批，或者记录审批决定已由系统自动做出。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"tool-approval-request","toolCallId":"call_fJdQDqnXeGxTmr4E3YPSR7Ar","approvalId":"approval_123","approvalDescriptor":{"scope":"account:delete"},"reason":"Requires operator review"}

```

省略 `isAutomatic` 时，请求期望客户端显式返回审批响应。`reason` 为可选字段，用于说明工具调用需要审批的原因。`approvalDescriptor` 为可选的不透明审批元数据。当流被处理为 UIMessage 时，可通过 `part.approval.descriptor` 获取，并且在后续的审批状态中继续保留。

### 工具审批响应 part {#tool-approval-response-part}

记录工具调用的审批决定。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"tool-approval-response","approvalId":"approval_123","approved":false,"reason":"User denied the request"}

```

对于由模型供应商执行的工具，响应还可包含 `providerExecuted: true`。

### 工具输出可用 part {#tool-output-available-part}

包含工具执行的结果。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"tool-output-available","toolCallId":"call_fJdQDqnXeGxTmr4E3YPSR7Ar","output":{"city":"San Francisco","weather":"sunny"}}

```

### 工具输出被拒绝 part {#tool-output-denied-part}

表示审批流程完成后，工具执行被拒绝。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"tool-output-denied","toolCallId":"call_fJdQDqnXeGxTmr4E3YPSR7Ar"}

```

### Steering 消息 part {#steering-message-part}

实验性。通过 [steering](/zh-doc-ai-sdk/docs/agents/loop-control/#steering) 添加到运行中的用户消息。它会在接收该消息的步骤的 `start-step` part 之前发送，`useChat` 将它作为 `steering-message` part 添加到助手消息中。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"steering-message","id":"steer-1","parts":[{"type":"text","text":"I meant Paris, Texas."}]}

```

### 步骤开始 part {#start-step-part}

表示一个步骤开始的 part。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"start-step"}

```

### 步骤结束 part {#finish-step-part}

表示一个步骤（即后端的一次 LLM API 调用）已经完成的 part。

要正确处理多个拼接在一起的助手调用（例如在后端调用工具、同时在 `useChat` 中使用步骤时），这个 part 是必需的。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"finish-step"}

```

### 步骤重置 part {#reset-step-part}

移除自最近一次 `start-step` part 以来接收的所有消息 part。如果没有步骤边界，则移除当前消息中的所有 part。当一个流式步骤需要重试，必须在发送替换输出前使失败尝试的部分输出失效时，这很有用。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"reset-step"}

```

### 消息结束 part {#finish-message-part}

表示一条消息完成的 part，可以选择包含 `finishReason` 和 `messageMetadata`。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"finish","finishReason":"stop","messageMetadata":{"totalTokens":123}}

```

`finishReason` 必须是 `stop`、`length`、`content-filter`、`tool-calls`、`interrupted`、`error` 或 `other` 之一。

### 消息元数据 part {#message-metadata-part}

将元数据附加到当前消息。在流式传输中的任何时间点都能发送。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"message-metadata","messageMetadata":{"model":"gpt-4o"}}

```

来自 `start`、`message-metadata` 和 `finish` part 的元数据在客户端会合并到 `message.metadata` 中，而不是替换它。如果向 `useChat` 传入 `messageMetadataSchema`，合并后的元数据将按照该 Schema 进行校验。更多详情参见[消息元数据](/zh-doc-ai-sdk/docs/ai-sdk-ui/message-metadata/)。

### 中止 part {#abort-part}

表示流已被中止。

格式：包含 JSON 对象的 SSE 事件。

示例：

```
data: {"type":"abort","reason":"user cancelled"}

```

### 流终止 {#stream-termination}

流以一个特别的 `[DONE]` 标记结束。

格式：内容为字面值 `[DONE]` 的 SSE 事件。

示例：

```
data: [DONE]

```

前端的 `useChat` 和 `useCompletion` 均支持数据流协议，并默认使用该协议。`useCompletion` 仅支持 `text` 和 `data` 流 part。

在后端，可以将 `streamText` 的结果流传入 `toUIMessageStream`，再通过 `createUIMessageStreamResponse` 返回。

### UIMessage 流示例 {#ui-message-stream-example}

以下是使用 UIMessage 流协议的 Next.js 示例：

```tsx title='app/page.tsx'
'use client';

import { useChat } from '@ai-sdk/react';
import { useState } from 'react';

export default function Chat() {
  const [input, setInput] = useState('');
  const { messages, sendMessage } = useChat();

  return (
    <div className="flex flex-col w-full max-w-md py-24 mx-auto stretch">
      {messages.map(message => (
        <div key={message.id} className="whitespace-pre-wrap">
          {message.role === 'user' ? 'User: ' : 'AI: '}
          {message.parts.map((part, i) => {
            switch (part.type) {
              case 'text':
                return <div key={`${message.id}-${i}`}>{part.text}</div>;
            }
          })}
        </div>
      ))}

      <form
        onSubmit={e => {
          e.preventDefault();
          sendMessage({ text: input });
          setInput('');
        }}
      >
        <input
          className="fixed dark:bg-zinc-900 bottom-0 w-full max-w-md p-2 mb-8 border border-zinc-300 dark:border-zinc-800 rounded shadow-xl"
          value={input}
          placeholder="Say something..."
          onChange={e => setInput(e.currentTarget.value)}
        />
      </form>
    </div>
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
    messages: await convertToModelMessages(messages),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [概览](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/) —— AI SDK UI 概览。
- [聊天机器人](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot/) —— 学习如何使用 useChat Hook。
- [聊天消息持久化](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-message-persistence/) —— 学习如何在聊天机器人中存储和加载聊天消息。
- [恢复聊天流](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-resume-streams/) —— 学习如何在客户端断开连接之后恢复聊天机器人流。
