---
title: "流式传输值"
slug: "docs/ai-sdk-rsc/streaming-values"
original: "https://ai-sdk.dev/docs/ai-sdk-rsc/streaming-values"
sourceHash: "16a10e63cd30a998b5ec736b9557f8c60646a9fa49ac84fd57cda86435bd9c7c"
---

:::warning[实验性功能]
AI SDK RSC 目前仍处于实验阶段。生产环境推荐使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移至 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。
:::

RSC API 提供了几个实用函数，让你能够将值从服务端流式传输到客户端。当你需要更精细地控制传输的内容及方式时，这些函数非常有用。

这些实用函数也可以与 [AI SDK Core](https://ai-sdk.dev/docs/ai-sdk-core) 的 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 等函数配合使用，轻松将大语言模型生成的内容从服务端流式传输到客户端。

RSC API 提供了两个用于创建可流式传输值的函数：

- [`createStreamableValue`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-value/)：创建一个可流式传输的（可序列化）值，完全控制流的创建、更新与关闭。
- [`createStreamableUI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-ui/)：创建一个可流式传输的 React 组件，完全控制流的创建、更新与关闭。

## `createStreamableValue` {#createstreamablevalue}

RSC API 允许你使用 [`createStreamableValue`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-value/) 将可序列化的 JavaScript 值（例如字符串、数字、对象和数组）从服务端流式传输到客户端。

当你想流式传输下列内容时，这很有用：

- 语言模型实时生成的文本。
- 多模态模型生成的图像和音频的 Buffer 值。
- 多步骤 Agent 运行过程中的进度更新。

## 创建可流式传输的值 {#creating-a-streamable-value}

你可以从 `@ai-sdk/rsc` 导入 `createStreamableValue`，并使用它创建一个可流式传输的值。

```tsx title='app/actions.ts'
'use server';

import { createStreamableValue } from '@ai-sdk/rsc';

export const runThread = async () => {
  const streamableStatus = createStreamableValue('thread.init');

  setTimeout(() => {
    streamableStatus.update('thread.run.create');
    streamableStatus.update('thread.run.update');
    streamableStatus.update('thread.run.end');
    streamableStatus.done('thread.end');
  }, 1000);

  return {
    status: streamableStatus.value,
  };
};
```

## 读取可流式传输的值 {#reading-a-streamable-value}

在客户端，可以使用 `readStreamableValue` 读取可流式传输的值。它返回一个异步迭代器，在流中的值更新时产出相应的值：

```tsx title='app/page.tsx'
import { readStreamableValue } from '@ai-sdk/rsc';
import { runThread } from '@/actions';

export default function Page() {
  return (
    <button
      onClick={async () => {
        const { status } = await runThread();

        for await (const value of readStreamableValue(status)) {
          console.log(value);
        }
      }}
    >
      Ask
    </button>
  );
}
```

请参阅这个[示例](https://ai-sdk.dev/examples/next-app/basics/streaming-text-generation)，了解如何使用 Next.js App Router 和 `createStreamableValue` 流式传输文本生成结果（使用 `streamText`）。

## `createStreamableUI` {#createstreamableui}

`createStreamableUI` 创建一个持有 React 组件的流。与 AI SDK Core API 不同，此函数不会调用大语言模型，而是提供一个基础能力，用于细粒度控制 React 组件的流式传输。

## 使用 `createStreamableUI` {#using-createstreamableui}

看看如何将 `createStreamableUI` 函数与 Server Action 配合使用。

```tsx title='app/actions.tsx'
'use server';

import { createStreamableUI } from '@ai-sdk/rsc';

export async function getWeather() {
  const weatherUI = createStreamableUI();

  weatherUI.update(<div style={{ color: 'gray' }}>Loading...</div>);

  setTimeout(() => {
    weatherUI.done(<div>It&apos;s a sunny day!</div>);
  }, 1000);

  return weatherUI.value;
}
```

首先，创建一个初始状态为空的可流式传输 UI，然后使用加载提示更新它。1 秒后，将实际天气信息作为最终值，标记流已完成。`.value` 属性包含可以发送给客户端的实际 UI。

## 读取可流式传输的 UI {#reading-a-streamable-ui}

在客户端，你可以调用 `getWeather` Server Action，并像渲染其他 React 组件一样渲染返回的 UI。

```tsx title='app/page.tsx'
'use client';

import { useState } from 'react';
import { readStreamableValue } from '@ai-sdk/rsc';
import { getWeather } from '@/actions';

export default function Page() {
  const [weather, setWeather] = useState<React.ReactNode | null>(null);

  return (
    <div>
      <button
        onClick={async () => {
          const weatherUI = await getWeather();
          setWeather(weatherUI);
        }}
      >
        What&apos;s the weather?
      </button>

      {weather}
    </div>
  );
}
```

点击按钮时，`getWeather` 函数被调用，返回的 UI 被设置到 `weather` 状态中，并在页面上渲染。用户首先看到加载提示，1 秒后看到实际天气信息。

请参阅[多个可流式传输对象](/zh-doc-ai-sdk/docs/advanced/multiple-streamables/)指南，了解如何在单个请求中处理多个流。

请参阅 [AI/UI 状态](/zh-doc-ai-sdk/docs/ai-sdk-rsc/generative-ui-state/)，了解更复杂场景中的状态处理。

## 延伸阅读 {#ai-sdk-read-more}

- [错误处理](/zh-doc-ai-sdk/docs/ai-sdk-rsc/error-handling/)：了解如何使用 AI SDK 处理错误。
- [处理身份验证](/zh-doc-ai-sdk/docs/ai-sdk-rsc/authentication/)：了解如何使用 AI SDK 进行身份验证。
- [从 RSC 迁移至 UI](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)：了解如何从 AI SDK RSC 迁移至 AI SDK UI。
- [概览](/zh-doc-ai-sdk/docs/ai-sdk-rsc/overview/)：AI SDK RSC 概览。
