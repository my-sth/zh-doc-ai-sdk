---
title: "多步骤界面"
slug: "docs/ai-sdk-rsc/multistep-interfaces"
original: "https://ai-sdk.dev/docs/ai-sdk-rsc/multistep-interfaces"
sourceHash: "8afff08e8546cffcf0152736f2cf6c09ff75662fec4e92a37e88124c2c4cacd5"
---

:::warning[实验性功能]
AI SDK RSC 目前仍处于实验阶段。生产环境推荐使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移至 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。
:::

多步骤界面是指需要依次执行多个独立步骤，才能完成特定任务的用户界面。

例如，如果你想构建一个能够预订航班的生成式 UI 聊天机器人，它可以包含三个步骤：

- 搜索所有航班
- 选择航班
- 查询余位

构建这类应用需要借助两个概念：**工具组合**与**应用上下文**。

**工具组合**是将多个[工具](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)组合成一个新工具的过程。这是一个强大的概念，能够将复杂任务拆分成更小、更容易管理的步骤。在上面的示例中，*“搜索所有航班”*、*“选择航班”*和*“查询余位”*共同组成一个完整的*“预订航班”*工具。

**应用上下文**是指应用在任意时刻的状态，包括用户输入、语言模型的输出及其他相关信息。在上面的示例中，*“选择航班”*环节所选的航班将作为完成*“查询余位”*任务所需的上下文。

## 概览 {#overview}

要使用 `@ai-sdk/rsc` 构建多步骤界面，你需要以下几个部分：

- 一个调用 `streamUI` 函数并返回其结果的 Server Action
- 一个或多个工具（完成整体任务所需的子任务）
- 调用工具时应渲染的一个或多个 React 组件
- 一个用于呈现聊天机器人的页面

一般流程如下：

- 用户发送消息（通过 `useActions` 调用 Server Action，将消息作为输入传入）
- 将消息追加到 AI 状态，然后连同若干工具一起传给模型
- 模型可以决定调用某个工具，从而渲染 `<SomeTool />` 组件
- 在该组件内部，可以使用 `useActions` 通过 Server Action 调用模型，再使用 `useUIState` 将模型的响应（`<SomeOtherTool />`）追加到 UI 状态，以添加交互能力
- 依此类推……

## 实现 {#implementation}

逐轮交互是多步骤界面最简单的实现形式。在这种实现中，用户与模型轮流参与对话。对于用户的每次输入，模型都会生成响应，对话就以这种方式逐轮进行。

在下面的示例中，你指定两个工具（`searchFlights` 和 `lookupFlight`），供模型搜索航班及查询特定航班的详情。

```tsx title="app/actions.tsx"
import { streamUI } from '@ai-sdk/rsc';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

const searchFlights = async (
  source: string,
  destination: string,
  date: string,
) => {
  return [
    {
      id: '1',
      flightNumber: 'AA123',
    },
    {
      id: '2',
      flightNumber: 'AA456',
    },
  ];
};

const lookupFlight = async (flightNumber: string) => {
  return {
    flightNumber: flightNumber,
    departureTime: '10:00 AM',
    arrivalTime: '12:00 PM',
  };
};

export async function submitUserMessage(input: string) {
  'use server';

  const ui = await streamUI({
    model: openai('gpt-6-astra'),
    instructions: 'you are a flight booking assistant',
    prompt: input,
    text: async ({ content }) => <div>{content}</div>,
    tools: {
      searchFlights: {
        description: 'search for flights',
        inputSchema: z.object({
          source: z.string().describe('The origin of the flight'),
          destination: z.string().describe('The destination of the flight'),
          date: z.string().describe('The date of the flight'),
        }),
        generate: async function* ({ source, destination, date }) {
          yield `Searching for flights from ${source} to ${destination} on ${date}...`;
          const results = await searchFlights(source, destination, date);

          return (
            <div>
              {results.map(result => (
                <div key={result.id}>
                  <div>{result.flightNumber}</div>
                </div>
              ))}
            </div>
          );
        },
      },
      lookupFlight: {
        description: 'lookup details for a flight',
        inputSchema: z.object({
          flightNumber: z.string().describe('The flight number'),
        }),
        generate: async function* ({ flightNumber }) {
          yield `Looking up details for flight ${flightNumber}...`;
          const details = await lookupFlight(flightNumber);

          return (
            <div>
              <div>Flight Number: {details.flightNumber}</div>
              <div>Departure Time: {details.departureTime}</div>
              <div>Arrival Time: {details.arrivalTime}</div>
            </div>
          );
        },
      },
    },
  });

  return ui.value;
}
```

接下来，创建一个 AI Context，用于保存 UI 状态与 AI 状态。

```ts title='app/ai.ts'
import { createAI } from '@ai-sdk/rsc';
import { submitUserMessage } from './actions';

export const AI = createAI<any[], React.ReactNode[]>({
  initialUIState: [],
  initialAIState: [],
  actions: {
    submitUserMessage,
  },
});
```

然后，用刚创建的 Context 包裹你的应用。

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

要调用 Server Action，请按如下方式更新根页面：

```tsx title="app/page.tsx"
'use client';

import { useState } from 'react';
import { AI } from './ai';
import { useActions, useUIState } from '@ai-sdk/rsc';

export default function Page() {
  const [input, setInput] = useState<string>('');
  const [conversation, setConversation] = useUIState<typeof AI>();
  const { submitUserMessage } = useActions();

  const handleSubmit = async (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    setInput('');
    setConversation(currentConversation => [
      ...currentConversation,
      <div>{input}</div>,
    ]);
    const message = await submitUserMessage(input);
    setConversation(currentConversation => [...currentConversation, message]);
  };

  return (
    <div>
      <div>
        {conversation.map((message, i) => (
          <div key={i}>{message}</div>
        ))}
      </div>
      <div>
        <form onSubmit={handleSubmit}>
          <input
            type="text"
            value={input}
            onChange={e => setInput(e.target.value)}
          />
          <button>Send Message</button>
        </form>
      </div>
    </div>
  );
}
```

此页面通过 `useUIState` Hook 获取当前 UI 状态，然后遍历并渲染到界面中。为了访问 Server Action，你使用 `useActions` Hook，它会返回 `actions.tsx` 文件中传给 `createAI` 函数的 `actions` 字段的所有 Action。最后，就像调用其他 TypeScript 函数一样调用 `submitUserMessage` 函数。该函数返回一个 React 组件（`message`），随后通过 `setConversation` 更新 UI 状态，将它渲染到界面上。

在这个示例中，要调用下一个工具，用户必须回复纯文本。**既然你正在流式传输 React 组件，就可以添加一个按钮，触发对话的下一步**。

要添加用户交互，需要将该组件转换为客户端组件，并使用 `useActions` Hook 触发对话的下一步。

```tsx title="components/flights.tsx"
'use client';

import { useActions, useUIState } from '@ai-sdk/rsc';
import { ReactNode } from 'react';

interface FlightsProps {
  flights: { id: string; flightNumber: string }[];
}

export const Flights = ({ flights }: FlightsProps) => {
  const { submitUserMessage } = useActions();
  const [_, setMessages] = useUIState();

  return (
    <div>
      {flights.map(result => (
        <div key={result.id}>
          <div
            onClick={async () => {
              const display = await submitUserMessage(
                `lookupFlight ${result.flightNumber}`,
              );

              setMessages((messages: ReactNode[]) => [...messages, display]);
            }}
          >
            {result.flightNumber}
          </div>
        </div>
      ))}
    </div>
  );
};
```

现在，更新 `searchFlights` 工具，让它渲染新的 `<Flights />` 组件。

```tsx title="actions.tsx"
...
searchFlights: {
  description: 'search for flights',
  inputSchema: z.object({
    source: z.string().describe('The origin of the flight'),
    destination: z.string().describe('The destination of the flight'),
    date: z.string().describe('The date of the flight'),
  }),
  generate: async function* ({ source, destination, date }) {
    yield `Searching for flights from ${source} to ${destination} on ${date}...`;
    const results = await searchFlights(source, destination, date);
    return (<Flights flights={results} />);
  },
}
...
```

在上面的示例中，`Flights` 组件用于展示搜索结果。当用户点击航班号时，就会以航班号作为参数调用 `lookupFlight` 工具，随后调用 `submitUserMessage` Action 触发对话的下一步。

要深入了解 Next.js App Router 中的工具调用，请参阅[这些示例](https://ai-sdk.dev/examples/next-app/tools)。

## 延伸阅读 {#ai-sdk-read-more}

- [处理加载状态](/zh-doc-ai-sdk/docs/ai-sdk-rsc/loading-state/)：使用 AI SDK RSC 处理加载状态的概览
- [错误处理](/zh-doc-ai-sdk/docs/ai-sdk-rsc/error-handling/)：了解如何使用 AI SDK 处理错误。
- [处理身份验证](/zh-doc-ai-sdk/docs/ai-sdk-rsc/authentication/)：了解如何使用 AI SDK 进行身份验证。
- [从 RSC 迁移至 UI](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)：了解如何从 AI SDK RSC 迁移至 AI SDK UI。
