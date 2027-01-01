---
title: "useChat/useCompletion 流输出为 0:... 而非文本"
slug: "docs/troubleshooting/strange-stream-output"
original: "https://ai-sdk.dev/docs/troubleshooting/strange-stream-output"
sourceHash: "8209a75e7822a48c94b6765b54297a27368c1e14946063927b475f0ac0946269"
---

## 问题 {#issue}

正在使用自定义客户端代码处理以 `StreamingTextResponse` 发送的服务端响应，使用的 AI SDK 版本为 `3.0.20` 或更新版本。发送查询时，UI 流式显示 `0: "Je"`、`0: " suis"`、`0: "des"...` 等文本，而非期望的文本。

## 背景 {#background}

AI SDK 从 `3.0.20` 版本开始切换到流数据协议。它发送不同类型的流片段，以支持数据、工具调用等。当前看到的是原始的流数据协议响应。

## 解决方案 {#solution}

有以下几种选择：

1. 使用 AI Core 的 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 函数发送原始文本流：

   ```tsx
   export async function POST(req: Request) {
     const { prompt } = await req.json();

     const result = streamText({
       model: openai.completion('gpt-3.5-turbo-instruct'),
       maxOutputTokens: 2000,
       prompt,
     });

     return createTextStreamResponse({
       stream: toTextStream({ stream: result.stream }),
     });
   }
   ```

2. 将 AI SDK 版本锁定为 `3.0.19`。这样可以继续使用原始文本流。

## 延伸阅读 {#ai-sdk-read-more}

- [工具调用缺少结果错误](/zh-doc-ai-sdk/docs/troubleshooting/tool-invocation-missing-result/)：使用未提供 execute 函数的工具时，如何修复 “ToolInvocation must have a result” 错误。
- [部署后流式传输不工作](/zh-doc-ai-sdk/docs/troubleshooting/streaming-not-working-when-deployed/)：排查已部署应用的流式传输问题。
- [代理后流式传输不工作](/zh-doc-ai-sdk/docs/troubleshooting/streaming-not-working-when-proxied/)：排查使用代理的应用中的流式传输问题。
- [部署到 Vercel 时出现超时](/zh-doc-ai-sdk/docs/troubleshooting/timeout-on-vercel/)：了解如何修复部署到 Vercel 时出现的超时与响应截断问题。
