---
title: "React 错误 “Maximum update depth exceeded”"
slug: "docs/troubleshooting/react-maximum-update-depth-exceeded"
original: "https://ai-sdk.dev/docs/troubleshooting/react-maximum-update-depth-exceeded"
sourceHash: "32350d5b888a627153fbded75cf62ae61c8580e150dfeddac5f912a8f2e21010"
---

## 问题 {#issue}

在 React 项目中通过 `useChat` 或 `useCompletion` Hook 使用 AI SDK 时，AI 响应流式传入会出现以下错误：`Maximum update depth exceeded`（超过最大更新深度）。

## 背景 {#background}

默认情况下，每当有数据块到达时，UI 就会重新渲染。这可能使渲染负担过重，尤其是在速度较慢的设备上，或需要更新复杂组件（例如 Markdown）时。节流可以缓解这个问题。

## 解决方案 {#solution}

使用 `throttle` 选项对 UI 更新进行节流：

### `useChat` {#usechat}

```tsx title="page.tsx" {2-3}
const { messages } = useChat({
  // Throttle the messages and data updates to 50ms:
  throttle: 50,
});
```

### `useCompletion` {#usecompletion}

```tsx title="page.tsx" {2-3}
const { completion } = useCompletion({
  // Throttle the completion and data updates to 50ms:
  throttle: 50,
});
```

## 延伸阅读 {#ai-sdk-read-more}

- [处理大量图像时内存占用过高](/zh-doc-ai-sdk/docs/troubleshooting/high-memory-usage-with-images/)：排查使用 generateText 或 streamText 处理大量图像时内存占用过高的问题。
- [故障排查](/zh-doc-ai-sdk/docs/troubleshooting/)：AI SDK 常见问题的故障排查信息。
- [Azure OpenAI 流式传输缓慢](/zh-doc-ai-sdk/docs/troubleshooting/azure-stream-slow/)：了解如何排查 Azure OpenAI 流式传输缓慢的问题。
- [客户端组件中的 Server Actions](/zh-doc-ai-sdk/docs/troubleshooting/server-actions-in-client-components/)：排查客户端组件中 Server Actions 相关的错误。
