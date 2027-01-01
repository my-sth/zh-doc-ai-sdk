---
title: "文本补全"
slug: "docs/ai-sdk-ui/completion"
original: "https://ai-sdk.dev/docs/ai-sdk-ui/completion"
sourceHash: "c1c6945be833f108d7072b3bcd65d724336b38869fbd152aaa64d54006e849cc"
---

`useCompletion` Hook 让你能够在应用中创建用于处理文本补全的用户界面。它支持流式接收 AI 供应商生成的文本、管理聊天输入的状态，并在收到新消息时自动更新 UI。

`useCompletion` Hook 现在属于 `@ai-sdk/react` 包。

在本指南中，你将学习如何在应用中使用 `useCompletion` Hook 生成文本补全，并将结果实时流式传输给用户。

## 示例 {#example}

```tsx title='app/page.tsx'
'use client';

import { useCompletion } from '@ai-sdk/react';

export default function Page() {
  const { completion, input, handleInputChange, handleSubmit } = useCompletion({
    api: '/api/completion',
  });

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="prompt"
        value={input}
        onChange={handleInputChange}
        id="input"
      />
      <button type="submit">Submit</button>
      <div>{completion}</div>
    </form>
  );
}
```

```ts title='app/api/completion/route.ts'
import {
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
} from 'ai';

// Allow streaming responses up to 30 seconds
export const maxDuration = 30;

export async function POST(req: Request) {
  const { prompt }: { prompt: string } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    prompt,
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

在 `Page` 组件中，每当用户提交消息时，`useCompletion` Hook 都会向 AI 供应商的端点发起请求。补全内容随后实时流式返回，并显示在 UI 中。

这样就能提供流畅的文本补全体验：用户在 AI 响应一出现时就能看到它，无需等到完整响应接收完毕。

## 自定义 UI {#customized-ui}

`useCompletion` 还提供了以编程方式管理提示词、展示加载与错误状态，以及无需用户交互便可更新消息的方法。

### 加载与错误状态 {#loading-and-error-states}

若要在聊天机器人处理用户消息时展示加载动画，可以使用 `useCompletion` Hook 返回的 `isLoading` 状态：

```tsx
const { isLoading, ... } = useCompletion()

return(
  <>
    {isLoading ? <Spinner /> : null}
  </>
)
```

类似地，`error` 状态反映了 fetch 请求期间抛出的错误对象。可以用它展示错误消息或弹出 Toast 通知：

```tsx
const { error, ... } = useCompletion()

useEffect(() => {
  if (error) {
    toast.error(error.message)
  }
}, [error])

// Or display the error message in the UI:
return (
  <>
    {error ? <div>{error.message}</div> : null}
  </>
)
```

### 受控输入 {#controlled-input}

在最初的示例中，我们使用 `handleSubmit` 和 `handleInputChange` 回调来管理输入变化与表单提交。这些回调适合常见用例，但在表单校验、自定义组件等更复杂的场景下，你也可以使用非受控 API。

以下示例演示如何将 `setInput` 等更细粒度的 API 与自定义输入框和提交按钮组件配合使用：

```tsx
const { input, setInput } = useCompletion();

return (
  <>
    <MyCustomInput value={input} onChange={value => setInput(value)} />
  </>
);
```

### 取消 {#cancelation}

当 AI 供应商的响应消息仍在流式返回时，中止响应也是常见需求。可以调用 `useCompletion` Hook 返回的 `stop` 函数实现这一点。

```tsx
const { stop, isLoading, ... } = useCompletion()

return (
  <>
    <button onClick={stop} disabled={!isLoading}>Stop</button>
  </>
)
```

当用户点击“Stop”按钮时，fetch 请求将被中止。这可以避免消耗不必要的资源，并改善应用的用户体验。

### 对 UI 更新进行节流 {#throttling-ui-updates}

:::info
此功能目前仅适用于 React。
:::

默认情况下，`useCompletion` Hook 每收到一个新的数据块就会触发一次渲染。你可以使用 `throttle` 选项对 UI 更新进行节流。

```tsx title="page.tsx" {2-3}
const { completion, ... } = useCompletion({
  // Throttle the completion and data updates to 50ms:
  throttle: 50
})
```

## 事件回调 {#event-callbacks}

`useCompletion` 还提供了一些可选的事件回调，你可以用它们处理聊天机器人生命周期中的不同阶段。通过这些回调可以触发日志记录、数据分析或自定义 UI 更新等额外操作。

```tsx
const { ... } = useCompletion({
  onFinish: (prompt: string, completion: string) => {
    console.log('Finished streaming completion:', completion)
  },
  onError: (error: Error) => {
    console.error('An error occurred:', error)
  },
})
```

## 配置请求选项 {#configure-request-options}

默认情况下，`useCompletion` Hook 会向 `/api/completion` 端点发送 HTTP POST 请求，并将提示词作为请求体的一部分。你可以向 `useCompletion` Hook 传入额外选项，自定义请求：

```tsx
const { messages, input, handleInputChange, handleSubmit } = useCompletion({
  api: '/api/custom-completion',
  headers: {
    Authorization: 'your_token',
  },
  body: {
    user_id: '123',
  },
  credentials: 'same-origin',
});
```

在此示例中，`useCompletion` Hook 向 `/api/custom-completion` 端点发送 POST 请求，并指定该 fetch 请求的请求头、额外请求体字段和凭据。服务端可以利用这些额外信息处理请求。

你可以为额外的请求体字段提供类型。该类型同时适用于在 Hook 上配置的请求体以及传给 `complete` 的请求体：

```tsx
type CompletionBody = {
  model: 'fast' | 'smart';
};

const { complete } = useCompletion<CompletionBody>({
  body: {
    model: 'fast',
  },
});

await complete('What is a completion?', {
  body: {
    model: 'smart',
  },
});
```

## 延伸阅读 {#ai-sdk-read-more}

- [流式传输自定义数据](/zh-doc-ai-sdk/docs/ai-sdk-ui/streaming-data/) — 学习如何将自定义数据从服务端流式传输至客户端。
- [错误处理](/zh-doc-ai-sdk/docs/ai-sdk-ui/error-handling/) — 学习如何处理 AI SDK UI 中的错误。
- [传输层](/zh-doc-ai-sdk/docs/ai-sdk-ui/transport/) — 学习如何在 useChat 中使用自定义传输层。
- [读取 UIMessage 流](/zh-doc-ai-sdk/docs/ai-sdk-ui/reading-ui-message-streams/) — 学习如何读取 UIMessage 流。
