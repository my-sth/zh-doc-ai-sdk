---
title: "错误处理"
slug: "docs/ai-sdk-rsc/error-handling"
original: "https://ai-sdk.dev/docs/ai-sdk-rsc/error-handling"
sourceHash: "e283334af08fe78eed069bd78cbcab06e31043e9b3170ac0bcbbbc35b2582ec2"
---

:::warning[实验性功能]
AI SDK RSC 目前仍处于实验阶段。生产环境推荐使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移至 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。
:::

使用 RSC API 时可能出现两类错误：流式传输用户界面时的错误，以及流式传输其他值时的错误。

## 处理 UI 错误 {#handling-ui-errors}

为处理生成 UI 时出现的错误，[`streamableUI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-ui/) 对象提供了一个 `error()` 方法。

```tsx title='app/actions.tsx'
'use server';

import { createStreamableUI } from '@ai-sdk/rsc';

export async function getStreamedUI() {
  const ui = createStreamableUI();

  (async () => {
    ui.update(<div>loading</div>);
    const data = await fetchData();
    ui.done(<div>{data}</div>);
  })().catch(e => {
    ui.error(<div>Error: {e.message}</div>);
  });

  return ui.value;
}
```

通过此方法，可以捕获流中出现的任何错误，并返回对应的 UI。在客户端，还可以使用 [React 错误边界](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)包裹流式传输的组件，以捕获其他错误。

```tsx title='app/page.tsx'
'use client';

import { getStreamedUI } from '@/actions';
import { useState } from 'react';
import { ErrorBoundary } from './ErrorBoundary';

export default function Page() {
  const [streamedUI, setStreamedUI] = useState(null);

  return (
    <div>
      <button
        onClick={async () => {
          const newUI = await getStreamedUI();
          setStreamedUI(newUI);
        }}
      >
        What does the new UI look like?
      </button>
      <ErrorBoundary>{streamedUI}</ErrorBoundary>
    </div>
  );
}
```

## 处理其他错误 {#handling-other-errors}

要处理流式传输期间的其他错误，可以返回一个错误对象，接收方可借助它确定失败原因。

```tsx title='app/actions.tsx'
'use server';

import { createStreamableValue } from '@ai-sdk/rsc';
import { fetchData, emptyData } from '../utils/data';

export const getStreamedData = async () => {
  const streamableData = createStreamableValue<string>(emptyData);

  (async () => {
    const data1 = await fetchData();
    streamableData.update(data1);

    const data2 = await fetchData();
    streamableData.update(data2);

    const data3 = await fetchData();
    streamableData.done(data3);
  })().catch(e => {
    streamableData.error(e);
  });

  return { data: streamableData.value };
};
```

## 延伸阅读 {#ai-sdk-read-more}

- [从 RSC 迁移至 UI](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)：了解如何从 AI SDK RSC 迁移至 AI SDK UI。
- [概览](/zh-doc-ai-sdk/docs/ai-sdk-rsc/overview/)：AI SDK RSC 概览。
- [流式传输 React 组件](/zh-doc-ai-sdk/docs/ai-sdk-rsc/streaming-react-components/)：流式传输 RSC 概览
- [管理生成式 UI 状态](/zh-doc-ai-sdk/docs/ai-sdk-rsc/generative-ui-state/)：AI 状态与 UI 状态概览
