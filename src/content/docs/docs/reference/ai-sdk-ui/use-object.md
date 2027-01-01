---
title: "useObject"
slug: "docs/reference/ai-sdk-ui/use-object"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-ui/use-object"
sourceHash: "09f4eca2d6078b1aac8e7bf6de6c305bc3b4c51f086e6865266669bff78ebe2c"
---

`useObject` 可用于 React、Svelte、Vue 和 SolidJS 的社区集成。Angular 提供等效的 `StructuredObject` 服务。

用于消费表示 JSON 对象的文本流，并根据 schema 将其解析为完整对象。可以与后端的 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 和 [`Output.object()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/output/#output-object) 配合使用。

```tsx
'use client';

import { useObject } from '@ai-sdk/react';

export default function Page() {
  const { object, submit } = useObject({
    api: '/api/use-object',
    schema: z.object({ content: z.string() }),
  });

  return (
    <div>
      <button onClick={() => submit('example input')}>Generate</button>
      {object?.content && <p>{object.content}</p>}
    </div>
  );
}
```

## 导入 {#import}

**React**

```
import { useObject } from '@ai-sdk/react'
```

**Svelte**

```
import { StructuredObject } from '@ai-sdk/svelte'
```

**Vue**

```
import { useObject } from '@ai-sdk/vue'
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `api` (`string`): 用于生成对象的 API 端点。它应以分块文本形式流式传输符合 schema 的 JSON。可以是相对路径（以 `/` 开头）或绝对 URL。
- `schema` (`Zod Schema | JSON Schema`): 定义完整对象结构的 schema。可以传入 Zod schema 或 JSON schema（使用 `jsonSchema` 函数）。
- `id?` (`string`): 唯一标识符。如果未提供，会随机生成一个。提供后，具有相同 `id` 的 `useObject` Hook 会跨组件共享状态。
- `initialValue?` (`DeepPartial<RESULT> | undefined`): 初始对象的值。可选。
- `fetch?` (`FetchFunction`): 用于 API 调用的自定义 fetch 函数。默认为全局 fetch 函数。可选。
- `headers?` (`Record<string, string> | Headers`): 传递给 API 端点的标头对象。可选。
- `credentials?` (`RequestCredentials`): fetch 请求所用的凭据模式。可用值为 "omit"、"same-origin"、"include"。可选。
- `onError?` (`(error: Error) => void`): 遇到错误时调用的回调函数。可选。
- `onFinish?` (`(result: OnFinishResult) => void`): 在流式响应结束时调用。
  - `OnFinishResult`
    - `object` (`T | undefined`): 生成的对象（根据 schema 确定类型）。如果最终对象不符合 schema，可能为 undefined。
    - `error` (`Error | undefined`): 可选的错误对象。例如在最终对象不符合 schema 时，该值为 TypeValidationError。

### 返回值 {#returns}

- `submit` (`(input: INPUT) => void`): 将提供的输入作为 JSON 请求体调用 API。
- `object` (`DeepPartial<RESULT> | undefined`): 当前生成对象的值。随 API 流式传输 JSON 数据块而更新。
- `error` (`Error | undefined`): API 调用失败时的错误对象。
- `isLoading` (`boolean`): 指示当前是否有正在进行的请求的布尔标志。
- `stop` (`() => void`): 中止当前 API 请求的函数。
- `clear` (`() => void`): 清除对象状态的函数。

## 示例 {#examples}

- [使用 useObject 流式生成对象](https://ai-sdk.dev/examples/next-pages/basics/streaming-object-generation)

## 延伸阅读 {#ai-sdk-read-more}

- [convertToModelMessages](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/convert-to-model-messages/)：将 useChat 消息转换为 AI 函数所用的 ModelMessage（API 参考）。
- [pruneMessages](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/prune-messages/)：pruneMessages 的 API 参考。
- [createUIMessageStream](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/create-ui-message-stream/)：createUIMessageStream 的 API 参考。
- [createUIMessageStreamResponse](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/create-ui-message-stream-response/)：createUIMessageStreamResponse 的 API 参考。
