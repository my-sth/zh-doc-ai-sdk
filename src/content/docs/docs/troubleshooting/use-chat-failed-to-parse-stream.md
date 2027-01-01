---
title: "useChat 无法解析流"
slug: "docs/troubleshooting/use-chat-failed-to-parse-stream"
original: "https://ai-sdk.dev/docs/troubleshooting/use-chat-failed-to-parse-stream"
sourceHash: "18a531b7ec4c65e2dd810faca1bb2f0c117ce287f3bce093ed232fb24f9b0605"
---

## 问题 {#issue}

我正在使用 [`useChat`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/) 或 [`useCompletion`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-completion/)，并收到 `"Failed to parse stream string. Invalid code"` 错误。我使用的是 AI SDK `3.0.20` 或更高版本。

## 背景 {#background}

AI SDK 在 `3.0.20` 版本中切换到了流数据协议。
[`useChat`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/) 和 [`useCompletion`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-completion/) 期望收到支持数据、工具调用等内容的流部分（stream parts）。
你看到的是流解析失败。
原因可能是后端使用了较旧版本的 AI SDK、通过自定义供应商提供了文本流，或者使用了原始的 LangChain 流结果。

## 解决方案 {#solution}

可以通过 [`streamProtocol`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-completion/#stream-protocol) 参数，将 [`useChat`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/) 和 [`useCompletion`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-completion/) 切换为原始文本流处理。
将其设置为 `text`，如下所示：

```tsx
const { messages, append } = useChat({ streamProtocol: 'text' });
```

## 延伸阅读 {#ai-sdk-read-more}

- [useChat 无响应](/zh-doc-ai-sdk/docs/troubleshooting/use-chat-tools-no-response/)：排查 Use Chat Failed to Parse Stream 相关错误。
- [useChat 的自定义请求头、请求体和凭据不生效](/zh-doc-ai-sdk/docs/troubleshooting/use-chat-custom-request-options/)：排查 useChat Hook 中自定义请求配置相关错误。
- [Zod 与 AI SDK 5 的 TypeScript 性能问题](/zh-doc-ai-sdk/docs/troubleshooting/typescript-performance-zod/)：排查 Zod 与 AI SDK 5 配合使用时 TypeScript 服务器崩溃和性能缓慢的问题。
- [useChat 提示 An error occurred](/zh-doc-ai-sdk/docs/troubleshooting/use-chat-an-error-occurred/)：排查 useChat 中 "An error occurred" 错误。
