---
title: "未关闭的流"
slug: "docs/troubleshooting/unclosed-streams"
original: "https://ai-sdk.dev/docs/troubleshooting/unclosed-streams"
sourceHash: "e1605b3152a26787602cfc20410a5d4894971f006e7cc578e464e394d7b962c3"
---

有时流没有正确关闭，可能导致意外行为。以下是流未正确关闭时可能出现的一些常见问题。

## 问题 {#issue}

可流式传输的 UI 更新缓慢。

## 解决方案 {#solution}

使用 [`createStreamableUI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-ui/) 创建可流式传输的 UI 却未关闭流时，就会发生这种情况。
要修复此问题，必须通过调用 [`.done()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-ui/#done) 方法确保关闭流。
这样可以保证流被关闭。

```tsx title='app/actions.tsx'
import { createStreamableUI } from '@ai-sdk/rsc';

const submitMessage = async () => {
  'use server';

  const stream = createStreamableUI('1');

  stream.update('2');
  stream.append('3');
  stream.done('4'); // [!code ++]

  return stream.value;
};
```

## 延伸阅读 {#ai-sdk-read-more}

- [Server Action 普通对象错误](/zh-doc-ai-sdk/docs/troubleshooting/client-stream-error/)：排查在 Server Actions 中使用 AI SDK Core 函数时的错误。
- [useChat 无响应](/zh-doc-ai-sdk/docs/troubleshooting/use-chat-tools-no-response/)：排查 Use Chat Failed to Parse Stream 相关错误。
- [useChat 的自定义请求头、请求体和凭据不生效](/zh-doc-ai-sdk/docs/troubleshooting/use-chat-custom-request-options/)：排查 useChat Hook 中自定义请求配置相关错误。
- [Zod 与 AI SDK 5 的 TypeScript 性能问题](/zh-doc-ai-sdk/docs/troubleshooting/typescript-performance-zod/)：排查 Zod 与 AI SDK 5 配合使用时 TypeScript 服务器崩溃和性能缓慢的问题。
