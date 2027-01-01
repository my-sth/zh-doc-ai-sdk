---
title: "对象生成"
slug: "docs/ai-sdk-ui/object-generation"
original: "https://ai-sdk.dev/docs/ai-sdk-ui/object-generation"
sourceHash: "810ab45a0ea7b487daba5de92243329e8f32f37e5a89e0eea4dadfe4e041d04c"
---

:::info
React、Svelte、Vue 和 SolidJS 社区集成均支持 `useObject`。Angular 提供等效的 `StructuredObject` 服务。
:::

[`useObject`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-object/) Hook 让你能够创建用于呈现正在流式生成的结构化 JSON 对象的界面。

在本指南中，你将学习如何在应用中使用 `useObject` Hook，动态生成用于展示结构化数据的 UI。

## 示例 {#example}

此示例展示了一个小型通知演示应用，它会实时生成模拟通知。

### Schema {#schema}

建议在单独的文件中定义 Schema，让客户端和服务端共同导入该文件。

```ts title='app/api/notifications/schema.ts'
import { z } from 'zod';

// define a schema for the notifications
export const notificationSchema = z.object({
  notifications: z.array(
    z.object({
      name: z.string().describe('Name of a fictional person.'),
      message: z.string().describe('Message. Do not use emojis or links.'),
    }),
  ),
});
```

### 客户端 {#client}

客户端使用 [`useObject`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-object/) 对对象的生成过程进行流式处理。

返回的结果是部分结果，收到之后便会显示。请注意 JSX 中处理 `undefined` 值的代码。

```tsx title='app/page.tsx'
'use client';

import { useObject } from '@ai-sdk/react';
import { notificationSchema } from './api/notifications/schema';

export default function Page() {
  const { object, submit } = useObject({
    api: '/api/notifications',
    schema: notificationSchema,
  });

  return (
    <>
      <button onClick={() => submit('Messages during finals week.')}>
        Generate notifications
      </button>

      {object?.notifications?.map((notification, index) => (
        <div key={index}>
          <p>{notification?.name}</p>
          <p>{notification?.message}</p>
        </div>
      ))}
    </>
  );
}
```

### 服务端 {#server}

在服务端，我们使用 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 和 [`Output.object()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/output/#output-object) 对对象生成过程进行流式处理。

```typescript title='app/api/notifications/route.ts'
import { createTextStreamResponse, Output, streamText, toTextStream } from 'ai';
import { notificationSchema } from './schema';

// Allow streaming responses up to 30 seconds
export const maxDuration = 30;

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

## 枚举输出模式 {#enum-output-mode}

当需要将输入归类到预定义选项中时，可以在 `useObject` 中使用 `enum` 输出模式。这要求采用特定的 Schema 结构：对象包含名为 `enum` 的键，其值为包含所有可能值的 `z.enum`。

### 示例：文本分类 {#example-text-classification}

此示例展示如何构建一个简单的文本分类器，将陈述划分为真或假。

#### 客户端 {#client-1}

在 `useObject` 中使用枚举输出模式时，Schema 必须是一个以 `enum` 为键的对象：

```tsx title='app/classify/page.tsx'
'use client';

import { useObject } from '@ai-sdk/react';
import { z } from 'zod';

export default function ClassifyPage() {
  const { object, submit, isLoading } = useObject({
    api: '/api/classify',
    schema: z.object({ enum: z.enum(['true', 'false']) }),
  });

  return (
    <>
      <button onClick={() => submit('The earth is flat')} disabled={isLoading}>
        Classify statement
      </button>

      {object && <div>Classification: {object.enum}</div>}
    </>
  );
}
```

#### 服务端 {#server-1}

在服务端，使用 `streamText` 和 `Output.choice()` 流式返回分类结果：

```typescript title='app/api/classify/route.ts'
import { createTextStreamResponse, Output, streamText, toTextStream } from 'ai';

export async function POST(req: Request) {
  const context = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    output: Output.choice({ options: ['true', 'false'] }),
    prompt: `Classify this statement as true or false: ${context}`,
  });

  return createTextStreamResponse({
    stream: toTextStream({ stream: result.stream }),
  });
}
```

## 自定义 UI {#customized-ui}

`useObject` 还提供了展示加载和错误状态的方法：

### 加载状态 {#loading-state}

`useObject` Hook 返回的 `isLoading` 状态有多种用途：

- 在生成对象时展示加载动画。
- 禁用提交按钮。

```tsx title='app/page.tsx' {6,13-20,24}
'use client';

import { useObject } from '@ai-sdk/react';

export default function Page() {
  const { isLoading, object, submit } = useObject({
    api: '/api/notifications',
    schema: notificationSchema,
  });

  return (
    <>
      {isLoading && <Spinner />}

      <button
        onClick={() => submit('Messages during finals week.')}
        disabled={isLoading}
      >
        Generate notifications
      </button>

      {object?.notifications?.map((notification, index) => (
        <div key={index}>
          <p>{notification?.name}</p>
          <p>{notification?.message}</p>
        </div>
      ))}
    </>
  );
}
```

### 停止处理函数 {#stop-handler}

`stop` 函数可用于停止对象生成过程。如果用户希望取消请求，或者服务端响应时间过长，这一功能就很有用。

```tsx title='app/page.tsx' {6,14-16}
'use client';

import { useObject } from '@ai-sdk/react';

export default function Page() {
  const { isLoading, stop, object, submit } = useObject({
    api: '/api/notifications',
    schema: notificationSchema,
  });

  return (
    <>
      {isLoading && (
        <button type="button" onClick={() => stop()}>
          Stop
        </button>
      )}

      <button onClick={() => submit('Messages during finals week.')}>
        Generate notifications
      </button>

      {object?.notifications?.map((notification, index) => (
        <div key={index}>
          <p>{notification?.name}</p>
          <p>{notification?.message}</p>
        </div>
      ))}
    </>
  );
}
```

### 错误状态 {#error-state}

类似地，`error` 状态反映 fetch 请求期间抛出的错误对象。可以用它展示错误消息或禁用提交按钮：

:::info
我们建议向用户展示通用的错误消息，例如“出错了”。这是一种避免泄露服务端信息的良好实践。
:::

```tsx title="app/page.tsx" {6,13}
'use client';

import { useObject } from '@ai-sdk/react';

export default function Page() {
  const { error, object, submit } = useObject({
    api: '/api/notifications',
    schema: notificationSchema,
  });

  return (
    <>
      {error && <div>An error occurred.</div>}

      <button onClick={() => submit('Messages during finals week.')}>
        Generate notifications
      </button>

      {object?.notifications?.map((notification, index) => (
        <div key={index}>
          <p>{notification?.name}</p>
          <p>{notification?.message}</p>
        </div>
      ))}
    </>
  );
}
```

## 事件回调 {#event-callbacks}

`useObject` 提供了可选的事件回调，可以使用它们处理生命周期事件。

- `onFinish`：对象生成完毕时调用。
- `onError`：fetch 请求期间发生错误时调用。

这些回调可用于触发日志记录、数据分析或自定义 UI 更新等额外操作。

```tsx title='app/page.tsx' {10-20}
'use client';

import { useObject } from '@ai-sdk/react';
import { notificationSchema } from './api/notifications/schema';

export default function Page() {
  const { object, submit } = useObject({
    api: '/api/notifications',
    schema: notificationSchema,
    onFinish({ object, error }) {
      // typed object, undefined if schema validation fails:
      console.log('Object generation completed:', object);

      // error, undefined if schema validation succeeds:
      console.log('Schema validation error:', error);
    },
    onError(error) {
      // error during fetch request:
      console.error('An error occurred:', error);
    },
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

## 配置请求选项 {#configure-request-options}

你可以使用 `api`、`headers` 和 `credentials` 设置配置 API 端点、可选的请求头和凭据。

```tsx {2-5}
const { submit, object } = useObject({
  api: '/api/use-object',
  headers: {
    'X-Custom-Header': 'CustomValue',
  },
  credentials: 'include',
  schema: yourSchema,
});
```

## 延伸阅读 {#ai-sdk-read-more}

- [错误处理](/zh-doc-ai-sdk/docs/ai-sdk-ui/error-handling/) — 学习如何处理 AI SDK UI 中的错误。
- [传输层](/zh-doc-ai-sdk/docs/ai-sdk-ui/transport/) — 学习如何在 useChat 中使用自定义传输层。
- [读取 UIMessage 流](/zh-doc-ai-sdk/docs/ai-sdk-ui/reading-ui-message-streams/) — 学习如何读取 UIMessage 流。
- [消息元数据](/zh-doc-ai-sdk/docs/ai-sdk-ui/message-metadata/) — 学习如何在 AI SDK UI 中为消息附加和使用元数据。
