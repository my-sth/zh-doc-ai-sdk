---
title: "可流式传输的 UI 错误"
slug: "docs/troubleshooting/streamable-ui-errors"
original: "https://ai-sdk.dev/docs/troubleshooting/streamable-ui-errors"
sourceHash: "1b720fdab6a5b21f2b627639669c8115568159840772d1408a593a4a11a1ea90"
---

## 问题 {#issue}

- 找不到变量（Variable Not Found）
- 找不到 `div`
- `Component` 指的是一个值，却被用作类型

## 解决方案 {#solution}

如果在 Server Actions 中使用可流式传输的 UI 时遇到这些错误，很可能是因为文件扩展名为 `.ts` 而不是 `.tsx`。

## 延伸阅读 {#ai-sdk-read-more}

- [部署后流式传输失效](/zh-doc-ai-sdk/docs/troubleshooting/streaming-not-working-when-deployed/)：排查已部署应用中的流式传输问题。
- [经过代理后流式传输失效](/zh-doc-ai-sdk/docs/troubleshooting/streaming-not-working-when-proxied/)：排查经过代理的应用中的流式传输问题。
- [部署到 Vercel 时出现超时](/zh-doc-ai-sdk/docs/troubleshooting/timeout-on-vercel/)：了解如何解决部署到 Vercel 时的超时与响应截断。
- [未关闭的流](/zh-doc-ai-sdk/docs/troubleshooting/unclosed-streams/)：排查未关闭流相关的错误。
