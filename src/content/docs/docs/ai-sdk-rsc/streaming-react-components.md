---
title: "流式传输 React 组件"
slug: "docs/ai-sdk-rsc/streaming-react-components"
original: "https://ai-sdk.dev/docs/ai-sdk-rsc/streaming-react-components"
sourceHash: "3ee831225832b050f9d1f897d97531b5538bdebbebc49da6d681edc601dedd27"
---

AI SDK RSC 目前处于实验阶段。生产环境推荐使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移到 UI 的指导，请参见[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。

RSC API 允许你通过 [`streamUI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/) 函数将 React 组件从服务端流式传输到客户端。当你希望突破纯文本的限制，实时向客户端传输组件时，这很有用。

与 [AI SDK Core](/zh-doc-ai-sdk/docs/ai-sdk-core/overview/) API（例如 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/)）类似，`streamUI` 提供一个统一的函数来调用模型，并允许它使用 React Server Components 作出响应。它支持与 AI SDK Core API 相同的模型接口。

### 概念 {#concepts}

若要赋予模型使用 React 组件响应用户提示词的能力，可以借助[工具](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)。

记住，工具就像你可以交给模型的程序，模型能够根据对话上下文决定何时使用。

使用 `streamUI` 函数时，**你提供的是返回 React 组件的工具**。有了流式传输组件的能力，模型就像一个动态路由器，能够理解用户意图并显示相关 UI。

宏观而言，`streamUI` 的工作方式与其他 AI SDK Core 函数相似：你可以为模型提供提示词或一些对话历史，以及可选的工具。如果模型根据对话上下文决定调用某个工具，它会生成工具调用。随后 `streamUI` 函数执行相应的工具，返回 React 组件。如果没有适用的工具可用，模型会生成文本，该文本将被传入 `text` 函数，由你处理（渲染并返回 React 组件）。

请记住，`streamUI` 函数必须返回 React 组件。

```tsx
const result = await streamUI({
  model: openai('gpt-6-astra'),
  prompt: 'Get the weather for San Francisco',
  text: ({ content }) => <div>{content}</div>,
  tools: {},
});
```

这个示例使用 OpenAI 的 `gpt-6-astra` 模型调用 `streamUI` 函数，传入提示词，指定模型纯文本响应（`content`）的渲染方式，并提供一个空的工具对象。尽管示例没有定义任何工具，它仍会将模型响应作为 `div` 而不是纯文本进行流式传输。

### 添加工具 {#adding-a-tool}

在 `streamUI` 中使用工具，与在 `generateText` 和 `streamText` 中使用工具类似。工具是一个包含以下属性的对象：

- `description`：告诉模型工具的作用及使用时机的字符串
- `inputSchema`：描述工具运行所需输入的 Zod schema
- `generate`：模型调用该工具时执行的异步函数，必须返回 React 组件

让我们在上一个示例中添加一个工具。

```tsx {6-14}
const result = await streamUI({
  model: openai('gpt-6-astra'),
  prompt: 'Get the weather for San Francisco',
  text: ({ content }) => <div>{content}</div>,
  tools: {
    getWeather: {
      description: 'Get the weather for a location',
      inputSchema: z.object({ location: z.string() }),
      generate: async function* ({ location }) {
        yield <LoadingComponent />;
        const weather = await getWeather(location);
        return <WeatherComponent weather={weather} location={location} />;
      },
    },
  },
});
```

当用户询问其所在位置的天气时，就会运行该工具。如果用户没有指定位置，模型会先询问位置再调用工具。当模型调用工具时，generate 函数起初会返回一个加载组件。该组件将一直显示，直到等待中的 `getWeather` 调用完成，此时模型会将 `<WeatherComponent />` 流式传输给用户。

注意：此示例使用了[生成器函数](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function*)（`function*`）。它允许暂停执行并返回一个值，在下一次调用时从暂停处继续执行。这对于处理数据流很有用，因为你可以从 API 等异步数据源获取并返回数据，随后在需要时恢复函数执行，获取下一块数据。通过逐个 yield 值，生成器函数能够高效处理流式数据，而不会阻塞主线程。

## 在 Next.js 中使用 `streamUI` {#using-streamui-with-nextjs}

来看看如何在 Next.js 应用中使用上述示例。

要在 Next.js 应用中使用 `streamUI`，需要两样东西：

1. Server Action（在其中调用 `streamUI`）
2. 一个调用 Server Action 并渲染所得组件的页面

### 第一步：创建 Server Action {#step-1-create-a-server-action}

Server Actions 是可以直接从前端调用的服务端函数。更多信息请参见[文档](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations#with-client-components)。

在 `app/actions.tsx` 创建一个 Server Action 并添加以下代码：

```tsx title="app/actions.tsx"
'use server';

import { streamUI } from '@ai-sdk/rsc';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

const LoadingComponent = () => (
  <div className="animate-pulse p-4">getting weather...</div>
);

const getWeather = async (location: string) => {
  await new Promise(resolve => setTimeout(resolve, 2000));
  return '82°F️ ☀️';
};

interface WeatherProps {
  location: string;
  weather: string;
}

const WeatherComponent = (props: WeatherProps) => (
  <div className="border border-neutral-200 p-4 rounded-lg max-w-fit">
    The weather in {props.location} is {props.weather}
  </div>
);

export async function streamComponent() {
  const result = await streamUI({
    model: openai('gpt-6-astra'),
    prompt: 'Get the weather for San Francisco',
    text: ({ content }) => <div>{content}</div>,
    tools: {
      getWeather: {
        description: 'Get the weather for a location',
        inputSchema: z.object({
          location: z.string(),
        }),
        generate: async function* ({ location }) {
          yield <LoadingComponent />;
          const weather = await getWeather(location);
          return <WeatherComponent weather={weather} location={location} />;
        },
      },
    },
  });

  return result.value;
}
```

`getWeather` 工具应该很眼熟，因为它与上一节的示例完全相同。为了让这个工具正常工作：

1. 首先定义 `LoadingComponent`，它渲染一个具有脉动效果的 `div` 来显示加载提示。
2. 接下来定义 `getWeather` 函数，它会等待两秒（模拟从外部获取天气），再返回指定 `location` 的“天气”。注意：这里可以运行任意异步 TypeScript 代码。
3. 最后定义 `WeatherComponent`，接收 `location` 和 `weather` 作为 props，然后将它们渲染在 `div` 内。

你的 Server Action 是一个名为 `streamComponent` 的异步函数，不接收输入，返回 `ReactNode`。在 action 中调用 `streamUI` 函数，指定模型（`gpt-6-astra`）、提示词、模型选择返回文本时应渲染的组件，以及 `getWeather` 工具。最后通过 `result.value` 返回模型生成的组件。

要调用这个 Server Action 并显示所得 React 组件，还需要一个页面。

### 第二步：创建页面 {#step-2-create-a-page}

使用以下代码创建或更新根页面（`app/page.tsx`）：

```tsx title="app/page.tsx"
'use client';

import { useState } from 'react';
import { Button } from '@/components/ui/button';
import { streamComponent } from './actions';

export default function Page() {
  const [component, setComponent] = useState<React.ReactNode>();

  return (
    <div>
      <form
        onSubmit={async e => {
          e.preventDefault();
          setComponent(await streamComponent());
        }}
      >
        <Button>Stream Component</Button>
      </form>
      <div>{component}</div>
    </div>
  );
}
```

首先，由于页面需要使用 Hook 和交互功能，通过 `"use client";` 指令将其标记为客户端组件。页面中渲染一个表单，提交时调用上一步创建的 `streamComponent` action（就像调用任何其他函数一样）。它返回一个 `ReactNode`，随后可以通过 React 状态（`setComponent`）将其渲染到页面上。

## 超越单次提示词 {#going-beyond-a-single-prompt}

现在你已经能够让模型使用 React 组件响应提示词。不过，这个示例受限于 Server Action 中设定的静态提示词。你可以将示例改造成聊天机器人，使其具备交互性。

通过这个[示例](https://ai-sdk.dev/examples/next-app/interface/route-components)，学习如何使用 `streamUI` 和 Next.js App Router 流式传输 React 组件。

## 延伸阅读 {#ai-sdk-read-more}

- [保存与恢复状态](/zh-doc-ai-sdk/docs/ai-sdk-rsc/saving-and-restoring-states/) —— 使用 onGetUIState 和 onSetAIState 保存与恢复 AI 状态和 UI 状态。
- [多步骤界面](/zh-doc-ai-sdk/docs/ai-sdk-rsc/multistep-interfaces/) —— 使用 AI SDK RSC 构建多步骤界面概览。
- [流式传输值](/zh-doc-ai-sdk/docs/ai-sdk-rsc/streaming-values/) —— 流式传输 RSC 概览。
- [处理加载状态](/zh-doc-ai-sdk/docs/ai-sdk-rsc/loading-state/) —— 使用 AI SDK RSC 处理加载状态概览。
