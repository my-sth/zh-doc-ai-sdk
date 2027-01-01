---
title: "处理加载状态"
slug: "docs/ai-sdk-rsc/loading-state"
original: "https://ai-sdk.dev/docs/ai-sdk-rsc/loading-state"
sourceHash: "8bf115caeea1183b70a54baf190b2d3d1d04d442df85081ea709226ea59acf3c"
---

:::warning[实验性功能]
AI SDK RSC 目前仍处于实验阶段。生产环境推荐使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移至 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。
:::

语言模型的响应通常需要一段时间才能完成，因此，能够向用户展示加载状态至关重要。这能够让用户直观地知道系统正在处理请求，有助于维持良好的用户体验。

使用 AI SDK RSC 处理加载状态有三种方法：

- 采用与传统 Next.js 应用类似的方式管理加载状态，即在客户端设置一个加载状态变量，并在收到响应时更新它。
- 将加载状态从服务端流式传输至客户端。这种方式能够更细粒度地追踪加载状态，并向用户提供更详细的反馈。
- 将加载组件从服务端流式传输至客户端。这种方式允许你在等待模型响应期间，将 React 服务端组件流式传输至客户端。

## 在客户端处理加载状态 {#handling-loading-state-on-the-client}

### 客户端 {#client}

创建一个简单的 Next.js 页面，在提交表单时调用 `generateResponse` 函数。该函数接收用户的提示词（`input`），然后生成响应（`response`）。使用 `loading` 状态变量处理加载状态：提交表单时将 `loading` 设置为 `true`，接收到响应时再将其设回 `false`。在流式传输响应期间，输入框将处于禁用状态。

```tsx title='app/page.tsx'
'use client';

import { useState } from 'react';
import { generateResponse } from './actions';
import { readStreamableValue } from '@ai-sdk/rsc';

// Force the page to be dynamic and allow streaming responses up to 30 seconds
export const maxDuration = 30;

export default function Home() {
  const [input, setInput] = useState<string>('');
  const [generation, setGeneration] = useState<string>('');
  const [loading, setLoading] = useState<boolean>(false);

  return (
    <div>
      <div>{generation}</div>
      <form
        onSubmit={async e => {
          e.preventDefault();
          setLoading(true);
          const response = await generateResponse(input);

          let textContent = '';

          for await (const delta of readStreamableValue(response)) {
            textContent = `${textContent}${delta}`;
            setGeneration(textContent);
          }
          setInput('');
          setLoading(false);
        }}
      >
        <input
          type="text"
          value={input}
          disabled={loading}
          className="disabled:opacity-50"
          onChange={event => {
            setInput(event.target.value);
          }}
        />
        <button>Send Message</button>
      </form>
    </div>
  );
}
```

### 服务端 {#server}

现在来实现 `generateResponse` 函数。使用 `streamText` 函数为输入生成响应。

```typescript title='app/actions.ts'
'use server';

import { streamText } from 'ai';
import { createStreamableValue } from '@ai-sdk/rsc';

export async function generateResponse(prompt: string) {
  const stream = createStreamableValue();

  (async () => {
    const { textStream } = streamText({
      model: "anthropic/claude-sonnet-5.5",
      prompt,
    });

    for await (const text of textStream) {
      stream.update(text);
    }

    stream.done();
  })();

  return stream.value;
}
```

## 从服务端流式传输加载状态 {#streaming-loading-state-from-the-server}

如果你想以更细的粒度追踪加载状态，可以创建一个新的可流式传输值，用于存储自定义变量，然后在前端读取它。更新上述示例，创建一个新的可流式传输值来追踪加载状态：

### 服务端 {#server-1}

```typescript title='app/actions.ts' {9,22,25}
'use server';

import { streamText } from 'ai';
import { createStreamableValue } from '@ai-sdk/rsc';

export async function generateResponse(prompt: string) {
  const stream = createStreamableValue();
  const loadingState = createStreamableValue({ loading: true });

  (async () => {
    const { textStream } = streamText({
      model: "anthropic/claude-sonnet-5.5",
      prompt,
    });

    for await (const text of textStream) {
      stream.update(text);
    }

    stream.done();
    loadingState.done({ loading: false });
  })();

  return { response: stream.value, loadingState: loadingState.value };
}
```

### 客户端 {#client-1}

```tsx title='app/page.tsx' {22,34-42}
'use client';

import { useState } from 'react';
import { generateResponse } from './actions';
import { readStreamableValue } from '@ai-sdk/rsc';

// Force the page to be dynamic and allow streaming responses up to 30 seconds
export const maxDuration = 30;

export default function Home() {
  const [input, setInput] = useState<string>('');
  const [generation, setGeneration] = useState<string>('');
  const [loading, setLoading] = useState<boolean>(false);

  return (
    <div>
      <div>{generation}</div>
      <form
        onSubmit={async e => {
          e.preventDefault();
          setLoading(true);
          const { response, loadingState } = await generateResponse(input);

          let textContent = '';

          // read both streamable values concurrently
          await Promise.all([
            (async () => {
              for await (const responseDelta of readStreamableValue(response)) {
                textContent = `${textContent}${responseDelta}`;
                setGeneration(textContent);
              }
            })(),
            (async () => {
              for await (const loadingDelta of readStreamableValue(
                loadingState,
              )) {
                if (loadingDelta) {
                  setLoading(loadingDelta.loading);
                }
              }
            })(),
          ]);
          setInput('');
          setLoading(false);
        }}
      >
        <input
          type="text"
          value={input}
          disabled={loading}
          className="disabled:opacity-50"
          onChange={event => {
            setInput(event.target.value);
          }}
        />
        <button>Send Message</button>
      </form>
    </div>
  );
}
```

这样，你就可以向用户提供有关生成过程的更详细反馈。

## 使用 `streamUI` 流式传输加载组件 {#streaming-loading-components-with-streamui}

如果你使用的是 [`streamUI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/) 函数，就可以将加载状态以 React 组件的形式流式传输到客户端。`streamUI` 支持使用 [JavaScript 生成器函数](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function*)，这样就能在其他阻塞性工作完成之前，通过 yield 产出某个值（此处为 React 组件）。

## 服务端 {#server-2}

```ts
'use server';

import { openai } from '@ai-sdk/openai';
import { streamUI } from '@ai-sdk/rsc';

export async function generateResponse(prompt: string) {
  const result = await streamUI({
    model: openai('gpt-6-astra'),
    prompt,
    text: async function* ({ content }) {
      yield <div>loading...</div>;
      return <div>{content}</div>;
    },
  });

  return result.value;
}
```

记得将文件扩展名从 `.ts` 改为 `.tsx`，因为你在 `streamUI` 函数中定义了 React 组件。

## 客户端 {#client-2}

```tsx
'use client';

import { useState } from 'react';
import { generateResponse } from './actions';
import { readStreamableValue } from '@ai-sdk/rsc';

// Force the page to be dynamic and allow streaming responses up to 30 seconds
export const maxDuration = 30;

export default function Home() {
  const [input, setInput] = useState<string>('');
  const [generation, setGeneration] = useState<React.ReactNode>();

  return (
    <div>
      <div>{generation}</div>
      <form
        onSubmit={async e => {
          e.preventDefault();
          const result = await generateResponse(input);
          setGeneration(result);
          setInput('');
        }}
      >
        <input
          type="text"
          value={input}
          onChange={event => {
            setInput(event.target.value);
          }}
        />
        <button>Send Message</button>
      </form>
    </div>
  );
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [处理身份验证](/zh-doc-ai-sdk/docs/ai-sdk-rsc/authentication/)：了解如何使用 AI SDK 进行身份验证。
- [从 RSC 迁移至 UI](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)：了解如何从 AI SDK RSC 迁移至 AI SDK UI。
- [概览](/zh-doc-ai-sdk/docs/ai-sdk-rsc/overview/)：AI SDK RSC 概览。
- [流式传输 React 组件](/zh-doc-ai-sdk/docs/ai-sdk-rsc/streaming-react-components/)：流式传输 RSC 概览
