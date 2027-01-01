---
title: "经过代理后流式传输失效"
slug: "docs/troubleshooting/streaming-not-working-when-proxied"
original: "https://ai-sdk.dev/docs/troubleshooting/streaming-not-working-when-proxied"
sourceHash: "27fc3af7b687e90272459e79ba4199cf33daedc9b2cb1eefdf7b987d8e8cc9fc"
---

## 问题 {#issue}

在本地开发环境中使用 AI SDK，或者部署到某些代理环境时，流式传输无法正常工作。
等待一段时间后才会返回完整响应，而不是逐步传输。

## 原因 {#cause}

此问题由代理中间件引起。

如果中间件被配置为压缩响应，就会导致流式传输失效。

## 解决方案 {#solution}

可以尝试以下操作，该解决方案仅影响流式传输 API：

- 添加 `'Content-Encoding': 'none'` 响应头

  ```tsx
  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
    headers: {
      'Content-Encoding': 'none',
    },
  });
  ```

## 延伸阅读 {#ai-sdk-read-more}

- [未关闭的流](/zh-doc-ai-sdk/docs/troubleshooting/unclosed-streams/)：排查未关闭流相关的错误。
- [useChat 无法解析流](/zh-doc-ai-sdk/docs/troubleshooting/use-chat-failed-to-parse-stream/)：排查 Use Chat Failed to Parse Stream 相关错误。
- [Server Action 普通对象错误](/zh-doc-ai-sdk/docs/troubleshooting/client-stream-error/)：排查在 Server Actions 中使用 AI SDK Core 函数时的错误。
- [useChat 无响应](/zh-doc-ai-sdk/docs/troubleshooting/use-chat-tools-no-response/)：排查 Use Chat Failed to Parse Stream 相关错误。
