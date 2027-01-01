---
title: "部署后流式传输失效"
slug: "docs/troubleshooting/streaming-not-working-when-deployed"
original: "https://ai-sdk.dev/docs/troubleshooting/streaming-not-working-when-deployed"
sourceHash: "9e18537e6f34327d702b8e464ffd7cf30e846bfd7081acf065488a7eca2c2ee6"
---

## 问题 {#issue}

在本地开发环境中使用 AI SDK 进行流式传输时一切正常。
但部署之后，流式传输在已部署的应用中失效。
等待一段时间后才会返回完整响应，而不是逐步传输。

## 原因 {#cause}

导致该问题的原因多种多样，取决于部署环境。

## 解决方案 {#solution}

可以尝试以下操作：

- 添加 `'Transfer-Encoding': 'chunked'` 和/或 `Connection: 'keep-alive'` 响应头

  ```tsx
  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
    headers: {
      'Transfer-Encoding': 'chunked',
      Connection: 'keep-alive',
    },
  });
  ```

## 延伸阅读 {#ai-sdk-read-more}

- [部署到 Vercel 时出现超时](/zh-doc-ai-sdk/docs/troubleshooting/timeout-on-vercel/)：了解如何解决部署到 Vercel 时的超时与响应截断。
- [未关闭的流](/zh-doc-ai-sdk/docs/troubleshooting/unclosed-streams/)：排查未关闭流相关的错误。
- [useChat 无法解析流](/zh-doc-ai-sdk/docs/troubleshooting/use-chat-failed-to-parse-stream/)：排查 Use Chat Failed to Parse Stream 相关错误。
- [Server Action 普通对象错误](/zh-doc-ai-sdk/docs/troubleshooting/client-stream-error/)：排查在 Server Actions 中使用 AI SDK Core 函数时的错误。
