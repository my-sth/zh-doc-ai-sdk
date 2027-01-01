---
title: "Azure OpenAI 流式传输缓慢"
slug: "docs/troubleshooting/azure-stream-slow"
original: "https://ai-sdk.dev/docs/troubleshooting/azure-stream-slow"
sourceHash: "53936b98d2f081a4dfc552d96a366c66964cf4bb081aadb038dde77c175912d6"
---

## 问题 {#issue}

使用托管在 Azure 上的 OpenAI 时，流式传输速度较慢，而且每次传输的数据块很大。

## 原因 {#cause}

这是 Microsoft Azure 的问题。有用户反馈以下解决方案：

- **更新内容筛选设置**：
  在 [Azure AI Studio](https://ai.azure.com/) 的 “Shared resources”（共享资源）> “Content filters”（内容筛选器）中创建新的内容筛选器，将 “Output filter”（输出筛选器）下的 “Streaming mode (Preview)”（流式传输模式，预览版）从 “Default”（默认）改为 “Asynchronous Filter”（异步筛选器）。

## 解决方案 {#solution}

可以使用 [`smoothStream` 转换](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-text/#smoothing-streams)，使文本逐词流式传输。

```tsx {6}
import { smoothStream, streamText } from 'ai';

const result = streamText({
  model,
  prompt,
  experimental_transform: smoothStream(),
});
```

## 延伸阅读 {#ai-sdk-read-more}

- [useChat/useCompletion 流输出为 0:... 而非文本](/zh-doc-ai-sdk/docs/troubleshooting/strange-stream-output/)：如何修复 UI 中异常的流输出。
- [Streamable UI 错误](/zh-doc-ai-sdk/docs/troubleshooting/streamable-ui-errors/)：排查可流式传输 UI 相关的错误。
- [工具调用缺少结果错误](/zh-doc-ai-sdk/docs/troubleshooting/tool-invocation-missing-result/)：使用未提供 execute 函数的工具时，如何修复 “ToolInvocation must have a result” 错误。
- [部署后流式传输不工作](/zh-doc-ai-sdk/docs/troubleshooting/streaming-not-working-when-deployed/)：排查已部署应用的流式传输问题。
