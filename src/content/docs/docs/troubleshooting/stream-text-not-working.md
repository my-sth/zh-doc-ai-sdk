---
title: "streamText 静默失败"
slug: "docs/troubleshooting/stream-text-not-working"
original: "https://ai-sdk.dev/docs/troubleshooting/stream-text-not-working"
sourceHash: "21f3112156d43246113347853bd5c9dd29cb211fc41249cf1762c37e772b7352"
---

## 问题 {#issue}

我正在使用 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 函数，但它无法正常工作。
它没有抛出任何错误，流中仅包含错误部分（error parts）。

## 背景 {#background}

`streamText` 会立即开始流式传输，以便无需等待模型就能发送数据。
为避免服务器崩溃等问题，错误会成为流的一部分，而不是直接抛出。

## 解决方案 {#solution}

要记录错误，可以提供一个在出错时触发的 `onError` 回调。

```tsx {7-9}
import { streamText } from 'ai';

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Invent a new holiday and describe its traditions.',
  onError({ error }) {
    console.error(error); // your error logging logic here
  },
});
```

## 延伸阅读 {#ai-sdk-read-more}

- [useChat 中的 body 值过期](/zh-doc-ai-sdk/docs/troubleshooting/use-chat-stale-body-data/)：排查通过 useChat 的 body 参数传递信息时值过期的问题。
- [onToolCall 类型错误](/zh-doc-ai-sdk/docs/troubleshooting/ontoolcall-type-narrowing/)：如何处理使用 onToolCall 回调时的 TypeScript 类型错误。
- [不受支持的模型版本错误](/zh-doc-ai-sdk/docs/troubleshooting/unsupported-model-version/)：排查迁移至 AI SDK 5 时的 AI_UnsupportedModelVersionError。
- [使用 OpenAI 生成对象失败](/zh-doc-ai-sdk/docs/troubleshooting/no-object-generated-content-filter/)：排查使用 OpenAI 结构化输出时不兼容的 Zod schema 类型导致 finish reason 为 content-filter 的 NoObjectGeneratedError。
