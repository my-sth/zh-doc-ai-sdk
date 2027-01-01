---
title: "管理生成式 UI 状态"
slug: "docs/ai-sdk-rsc/generative-ui-state"
original: "https://ai-sdk.dev/docs/ai-sdk-rsc/generative-ui-state"
sourceHash: "e7b6098fb88277c6100ac2fdfda39bce95f7caa82432308daf606fdb852b1f54"
---

AI SDK RSC 目前处于实验阶段。生产环境推荐使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移到 UI 的指导，请参见[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。

状态是任何应用不可或缺的一部分。在 AI 应用中，状态尤其重要：每次请求都要将其传给大语言模型（LLM），确保模型拥有生成优质内容所需的上下文。传统聊天机器人以文本为基础，结构与任何聊天应用类似。

例如，在聊天机器人中，状态是一个 `messages` 数组，每条 `message` 包含：

- `id`：唯一标识符
- `role`：消息发送者（user/assistant/system/tool）
- `content`：消息内容

这个状态无需任何修改即可在 UI 中渲染并发送给模型。

有了生成式 UI，模型现在可以返回 React 组件，而不仅仅是纯文本消息。客户端渲染该组件没有问题，但由于 React 组件无法序列化，该状态无法再发送给模型。那么，该怎么办？

**解决方案是将状态拆分为两部分，其中一部分（AI 状态）成为另一部分（UI 状态）的代理表示**。

可以用乐高来理解这个概念。想象一个由一万块积木组成的乐高模型，搭建完成后因为结构脆弱而难以运输。将模型拆开，就能轻松运输，之后再按照说明书中的步骤重新搭建。这样一来，说明书就是实体结构的代理表示。同样，AI 状态提供 UI 的可序列化（JSON）表示，可以在应用和模型之间来回传递。

## 什么是 AI 状态和 UI 状态？ {#what-is-ai-and-ui-state}

RSC API 简化了 AI 状态和 UI 状态的管理，并提供稳健的方式，让它们在数据库、服务端与客户端之间保持同步。

### AI 状态 {#ai-state}

AI 状态是指应用以可序列化格式表示的状态，它将在服务端使用，并可以与语言模型共享。

对于聊天应用而言，AI 状态是用户与助手之间的对话历史（消息）。模型生成的组件以 JSON 格式表示为工具以及任何必要的 props。AI 状态也可用于保存其他值及元信息，例如每条消息的 `createdAt` 和每个会话的 `chatId`。LLM 读取这段历史，以生成下一条消息。此状态是当前应用状态的唯一可信来源。

**注意**：AI 状态可以在服务端与客户端访问、修改。

### UI 状态 {#ui-state}

UI 状态是指应用在客户端渲染的状态。它完全属于客户端（类似 `useState`），可以保存从 JavaScript 值到 React 元素的任意内容。UI 状态是实际渲染在客户端的 UI 元素列表。

**注意**：UI 状态只能在客户端访问。

## 使用 AI / UI 状态 {#using-ai--ui-state}

### 创建 AI Context {#creating-the-ai-context}

AI SDK RSC 提供了多个 Hook，简化整个应用中的 AI 状态和 UI 状态管理。它们底层由 [React Context](https://react.dev/reference/react/hooks#context-hooks) 提供支持。

值得注意的是，这意味着不需要每次请求都显式将消息历史传给服务端。你还可以在 Context Provider 的任何子组件中访问和更新应用状态。当开始构建[多步骤生成式界面](/zh-doc-ai-sdk/docs/ai-sdk-rsc/multistep-interfaces/)时，这一点尤其有帮助。

要使用 `@ai-sdk/rsc` 管理应用的 AI 状态和 UI 状态，可以通过 [`createAI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-ai/) 创建 React Context：

```tsx title='app/actions.tsx'
// Define the AI state and UI state types
export type ServerMessage = {
  role: 'user' | 'assistant';
  content: string;
};

export type ClientMessage = {
  id: string;
  role: 'user' | 'assistant';
  display: ReactNode;
};

export const sendMessage = async (input: string): Promise<ClientMessage> => {
  "use server"
  ...
}
```

```tsx title='app/ai.ts'
import { createAI } from '@ai-sdk/rsc';
import { ClientMessage, ServerMessage, sendMessage } from './actions';

export type AIState = ServerMessage[];
export type UIState = ClientMessage[];

// Create the AI provider with the initial states and allowed actions
export const AI = createAI<AIState, UIState>({
  initialAIState: [],
  initialUIState: [],
  actions: {
    sendMessage,
  },
});
```

必须将 Server Actions 传入 `actions` 对象。

在此示例中，分别定义了 AI 状态和 UI 状态的类型。

接下来，用新创建的 Context 包裹应用。有了它，便可在整个应用中获取和设置 AI 状态与 UI 状态。

```tsx title='app/layout.tsx'
import { type ReactNode } from 'react';
import { AI } from './ai';

export default function RootLayout({
  children,
}: Readonly<{ children: ReactNode }>) {
  return (
    <AI>
      <html lang="en">
        <body>{children}</body>
      </html>
    </AI>
  );
}
```

## 在客户端读取 UI 状态 {#reading-ui-state-in-client}

可以在 Client Components（客户端组件）中使用 RSC API 提供的 [`useUIState`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-ui-state/) Hook 访问 UI 状态。与 React 的 `useState` 类似，该 Hook 返回当前 UI 状态以及更新 UI 状态的函数。

```tsx title='app/page.tsx'
'use client';

import { useUIState } from '@ai-sdk/rsc';

export default function Page() {
  const [messages, setMessages] = useUIState();

  return (
    <ul>
      {messages.map(message => (
        <li key={message.id}>{message.display}</li>
      ))}
    </ul>
  );
}
```

## 在客户端读取 AI 状态 {#reading-ai-state-in-client}

可以在 Client Components 中使用 RSC API 提供的 [`useAIState`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-ai-state/) Hook 访问 AI 状态。该 Hook 返回当前 AI 状态。

```tsx title='app/page.tsx'
'use client';

import { useAIState } from '@ai-sdk/rsc';

export default function Page() {
  const [messages, setMessages] = useAIState();

  return (
    <ul>
      {messages.map(message => (
        <li key={message.id}>{message.content}</li>
      ))}
    </ul>
  );
}
```

## 在服务端读取 AI 状态 {#reading-ai-state-on-server}

在传给 `createAI` Context 的任意 Server Action 中，都可以通过 [`getAIState`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/get-ai-state/) 函数访问 AI 状态。它以只读值的形式返回当前 AI 状态：

```tsx title='app/actions.ts'
import { getAIState } from '@ai-sdk/rsc';

export async function sendMessage(message: string) {
  'use server';

  const history = getAIState();

  const response = await generateText({
    model: "anthropic/claude-sonnet-5.5",
    messages: [...history, { role: 'user', content: message }],
  });

  return response;
}
```

请记住，只有在通过 `actions` 键传给 `createAI` Context 的 action 内部才能访问状态。

## 在服务端更新 AI 状态 {#updating-ai-state-on-server}

还可以在你的 Server Action 内使用 [`getMutableAIState`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/get-mutable-ai-state/) 函数更新 AI 状态。此函数与 `getAIState` 类似，但返回的状态带有读取和更新状态的方法：

```tsx title='app/actions.ts'
import { getMutableAIState } from '@ai-sdk/rsc';

export async function sendMessage(message: string) {
  'use server';

  const history = getMutableAIState();

  // Update the AI state with the new user message.
  history.update([...history.get(), { role: 'user', content: message }]);

  const response = await generateText({
    model: "anthropic/claude-sonnet-5.5",
    messages: history.get(),
  });

  // Update the AI state again with the response from the model.
  history.done([...history.get(), { role: 'assistant', content: response }]);

  return response;
}
```

务必使用 `.update()` 和 `.done()` 将新的响应更新到 AI 状态中，以保持对话历史同步。

## 从客户端调用 Server Actions {#calling-server-actions-from-the-client}

要从客户端调用 `sendMessage` action，可以使用 [`useActions`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-actions/) Hook。该 Hook 返回传给 `createAI` 的全部可用 Actions：

```tsx title='app/page.tsx'
'use client';

import { useActions, useUIState } from '@ai-sdk/rsc';
import { AI } from './ai';

export default function Page() {
  const { sendMessage } = useActions<typeof AI>();
  const [messages, setMessages] = useUIState();

  const handleSubmit = async event => {
    event.preventDefault();

    setMessages(currentMessages => [
      ...currentMessages,
      {
        id: Date.now().toString(),
        role: 'user',
        display: event.target.message.value,
      },
    ]);

    const response = await sendMessage(event.target.message.value);

    setMessages(currentMessages => [...currentMessages, response]);
  };

  return (
    <>
      <ul>
        {messages.map(message => (
          <li key={message.id}>{message.display}</li>
        ))}
      </ul>
      <form onSubmit={handleSubmit}>
        <input type="text" name="message" />
        <button type="submit">Send</button>
      </form>
    </>
  );
}
```

当用户提交消息时，`sendMessage` action 会以消息内容为参数被调用。随后将 action 的响应添加到 UI 状态中，更新显示的消息。

重要！调用 Server Action 后别忘了更新 UI 状态，否则流式传输的组件不会显示在 UI 中。

要深入了解，请查看这个使用 `@ai-sdk/rsc` 管理 AI 状态和 UI 状态的[示例](https://ai-sdk.dev/examples/next-app/state-management/ai-ui-states)。

***

接下来，你将学习如何使用 `@ai-sdk/rsc` 保存和恢复状态。

## 延伸阅读 {#ai-sdk-read-more}

- [多步骤界面](/zh-doc-ai-sdk/docs/ai-sdk-rsc/multistep-interfaces/) —— 使用 AI SDK RSC 构建多步骤界面概览。
- [流式传输值](/zh-doc-ai-sdk/docs/ai-sdk-rsc/streaming-values/) —— 流式传输 RSC 概览。
- [处理加载状态](/zh-doc-ai-sdk/docs/ai-sdk-rsc/loading-state/) —— 使用 AI SDK RSC 处理加载状态概览。
- [错误处理](/zh-doc-ai-sdk/docs/ai-sdk-rsc/error-handling/) —— 学习如何使用 AI SDK 处理错误。
