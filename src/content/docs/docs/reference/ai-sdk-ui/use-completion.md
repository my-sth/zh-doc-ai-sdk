---
title: "useCompletion"
slug: "docs/reference/ai-sdk-ui/use-completion"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-ui/use-completion"
sourceHash: "49dc7ee98746bdcd0e3cda136c2bfa24e7e47879387d11833915dba91fcd5bca"
---

用于为应用创建基于文本补全的功能。它支持从 AI 供应商流式获取文本补全结果、管理聊天输入的状态，并在收到新消息时自动更新 UI。

## 导入 {#import}

**React**

```
import { useCompletion } from '@ai-sdk/react'
```

**Svelte**

```
import { Completion } from '@ai-sdk/svelte'
```

**Vue**

```
import { useCompletion } from '@ai-sdk/vue'
```

**Angular**

```
import { Completion } from '@ai-sdk/angular'
```

## API 签名 {#api-signature}

### 类型参数 {#type-parameters}

- `BODY` (`object`): 通过 Hook 选项或 complete 函数传递的附加请求体类型。默认为 object。

### 参数 {#parameters}

- `api` (`string = '/api/completion'`): 用于生成文本的 API 端点。可以是相对路径（以 `/` 开头）或绝对 URL。
- `id` (`string`): 补全的唯一标识符。若未提供，会随机生成一个。提供后，具有相同 `id` 的 `useCompletion` Hook 会跨组件共享状态。多个组件展示相同聊天流时会很有用。
- `initialInput` (`string`): 可选的初始提示词输入字符串。
- `initialCompletion` (`string`): 可选的初始补全结果字符串。
- `onFinish` (`(prompt: string, completion: string) => void`): 可选回调函数，在补全流结束时调用。
- `onError` (`(error: Error) => void`): 可选回调，在聊天流遇到错误时调用。
- `headers` (`Record<string, string> | Headers`): 可选的标头对象，传递给 API 端点。
- `body` (`BODY`): 可选的附加请求体对象，传递给 API 端点。
- `credentials` (`'omit' | 'same-origin' | 'include'`): 可选字面值，设置请求使用的凭据模式。默认为 same-origin。
- <span id="stream-protocol"></span>`streamProtocol?` (`'text' | 'data'`): 可选字面值，设置所使用的流类型。默认为 `data`。如果设为 `text`，流将被视为文本流。请注意，不论使用哪种协议，`useCompletion` 都仅通过 `completion` 字段暴露文本内容，服务器发出的非文本部分（例如 `data-*` 部分）会被忽略。如果需要访问这些部分，请使用 `useChat`。
- `fetch?` (`FetchFunction`): 可选。用于 API 调用的自定义 fetch 函数。默认为全局 fetch 函数。
- `throttle?` (`number`): 仅 React。补全和数据更新的自定义节流等待时间，以毫秒为单位。指定后，将限制流式传输期间 UI 更新的频率。默认为 undefined，即禁用节流。

### 返回值 {#returns}

- `completion` (`string`): 当前的文本补全结果。
- `complete` (`(prompt: string, options?: { headers?: Record<string, string> | Headers, body?: BODY }) => Promise<string | null | undefined>`): 根据给定提示词执行文本补全的函数。完成后返回补全结果。
- `error` (`undefined | Error`): 补全过程中抛出的错误（如果有）。
- `setCompletion` (`(completion: string) => void`): 更新 `completion` 状态的函数。
- `stop` (`() => void`): 中止当前 API 请求的函数。
- `input` (`string`): 输入字段的当前值。
- `setInput` (`React.Dispatch<React.SetStateAction<string>>`): 更新输入值的函数。
- `handleInputChange` (`(event: any) => void`): 输入字段的 `onChange` 事件处理函数，用于控制输入值。
- `handleSubmit` (`(event?: { preventDefault?: () => void }) => void`): 表单提交处理函数，会自动重置输入字段并追加用户消息。
- `isLoading` (`boolean`): 指示当前是否正在执行 fetch 操作的布尔标志。

## 延伸阅读 {#ai-sdk-read-more}

- [experimental_useRealtime](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-realtime/)：experimental_useRealtime Hook 的 API 参考。
- [convertToModelMessages](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/convert-to-model-messages/)：将 useChat 消息转换为 AI 函数所用的 ModelMessage（API 参考）。
- [pruneMessages](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/prune-messages/)：pruneMessages 的 API 参考。
- [createUIMessageStream](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/create-ui-message-stream/)：createUIMessageStream 的 API 参考。
