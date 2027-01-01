---
title: "Server Action 普通对象错误"
slug: "docs/troubleshooting/client-stream-error"
original: "https://ai-sdk.dev/docs/troubleshooting/client-stream-error"
sourceHash: "5917c06f8e262d06c9994acf9aa99a7e09bdfe9dffc336a0d5b7da5fd2bf5192"
---

## 问题 {#issue}

在 Server Actions 中使用 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 时，遇到 `"only plain objects and a few built ins can be passed from client components"`（只允许从客户端组件传递普通对象和少数内置类型）错误。

## 背景 {#background}

尝试从 Server Action 向客户端组件返回不可序列化的对象时，会出现此错误。`streamText` 函数可能返回包含方法或复杂结构的对象，这些对象无法直接序列化并传递到客户端。

## 解决方案 {#solution}

为解决这一问题，需要确保 Server Action 仅返回可序列化的数据。可以按以下方式修改原方案：

1. 不要返回 streamText 的完整结果对象，只提取必要的可序列化数据。
2. 使用 [`createStreamableValue`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-value/) 函数创建一个可以安全地传递给客户端的可流式传输值。

以下示例展示如何实现此方案：[流式文本生成](https://ai-sdk.dev/examples/next-app/basics/streaming-text-generation)。

这一方案确保仅将可序列化的数据（文本）传到客户端，避免 “only plain objects” 错误。

## 延伸阅读 {#ai-sdk-read-more}

- [自定义 headers、body 和 credentials 在 useChat 中无效](/zh-doc-ai-sdk/docs/troubleshooting/use-chat-custom-request-options/)：排查 useChat Hook 中自定义请求配置相关的错误。
- [Zod 与 AI SDK 5 的 TypeScript 性能问题](/zh-doc-ai-sdk/docs/troubleshooting/typescript-performance-zod/)：排查使用 Zod 与 AI SDK 5 时 TypeScript 服务崩溃和性能缓慢的问题。
- [useChat “An error occurred”](/zh-doc-ai-sdk/docs/troubleshooting/use-chat-an-error-occurred/)：排查 useChat 中与 “An error occurred” 错误相关的问题。
- [useChat 中重复的助手消息](/zh-doc-ai-sdk/docs/troubleshooting/repeated-assistant-messages/)：排查 useChat 与 streamText 配合使用时重复出现助手消息的问题。
