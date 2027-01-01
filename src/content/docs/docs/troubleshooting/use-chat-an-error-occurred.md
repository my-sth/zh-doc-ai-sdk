---
title: "useChat 提示 An error occurred"
slug: "docs/troubleshooting/use-chat-an-error-occurred"
original: "https://ai-sdk.dev/docs/troubleshooting/use-chat-an-error-occurred"
sourceHash: "db3e8cb992b83078077ef04b659a206565a04a63f33e26ce123bd8f00bb2d094"
---

## 问题 {#issue}

我正在使用 [`useChat`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/)，并收到 "An error occurred" 错误。

## 背景 {#background}

出于安全考虑（默认安全），使用 `toUIMessageStream` 时，来自 `streamText` 的错误消息默认会被屏蔽。
这样可以防止向客户端泄露敏感信息。

失败的工具调用默认不会被屏蔽。其错误文本会按模型接收到的内容发送给客户端，除非你设置 `redactToolErrors` 或传入自己的 `onError`。
请参阅工具使用指南中的[错误](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-tool-usage/#errors)章节。

## 解决方案 {#solution}

要将错误详情转发给客户端或记录错误，请在调用 `toUIMessageStream` 时使用 `onError` 函数。

```tsx
export function errorHandler(error: unknown) {
  if (error == null) {
    return 'unknown error';
  }

  if (typeof error === 'string') {
    return error;
  }

  if (error instanceof Error) {
    // matches the error text that the model receives for a failed tool call
    return error.toString();
  }

  return JSON.stringify(error);
}
```

自定义的 `onError` 也会处理失败的工具调用，除非将 `redactToolErrors` 设置为 `false`。
该函数返回的错误文本应与模型收到的失败工具调用的错误文本相同。
如果两段文本不同，存储的消息就不再与模型收到的内容一致。
请参阅[工具错误文本与消息历史](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-tool-usage/#tool-error-text-and-message-history)。

```tsx
const result = streamText({
  // ...
});

return createUIMessageStreamResponse({
  stream: toUIMessageStream({
    stream: result.stream,
    onError: errorHandler,
  }),
});
```

如果使用 `createUIMessageStream`，也可以向它传入 `onError` 函数：

```tsx
const response = createUIMessageStreamResponse({
  stream: createUIMessageStream({
    // ...
    async execute({ writer }) {
      // ...
    },
    onError: errorHandler,
  }),
});
```

## 延伸阅读 {#ai-sdk-read-more}

- [流中止时未调用 onEnd](/zh-doc-ai-sdk/docs/troubleshooting/stream-abort-handling/)：排查使用 toUIMessageStream 的流中止时 onEnd 回调未执行的问题。
- [工具调用与结构化输出](/zh-doc-ai-sdk/docs/troubleshooting/tool-calling-with-structured-outputs/)：排查工具调用和结构化输出生成结合使用时的问题。
- [中止和可恢复流](/zh-doc-ai-sdk/docs/troubleshooting/abort-breaks-resumable-streams/)：排查可恢复流的中止与停止行为。
- [streamText 静默失败](/zh-doc-ai-sdk/docs/troubleshooting/stream-text-not-working/)：排查 streamText 函数无法正常工作的问题。
