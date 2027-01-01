---
title: "TypeScript 错误：找不到命名空间 JSX"
slug: "docs/troubleshooting/typescript-cannot-find-namespace-jsx"
original: "https://ai-sdk.dev/docs/troubleshooting/typescript-cannot-find-namespace-jsx"
sourceHash: "9f8d80bcea083e193bde04976eb32700679f70dd182aa90f6154ff1d7eb334ba"
---

## 问题 {#issue}

我在没有 React 的项目（例如 Hono 服务器）中使用 AI SDK，并遇到以下错误：

`error TS2503: Cannot find namespace 'JSX'.`

## 背景 {#background}

AI SDK 依赖于定义 `JSX` 命名空间的 `@types/react`。
该依赖将在 AI SDK 的下一个主版本中移除。

## 解决方案 {#solution}

可以将 `@types/react` 作为依赖安装，以修复该错误。

```bash
npm install @types/react
```

## 延伸阅读 {#ai-sdk-read-more}

- [Jest 找不到模块 @ai-sdk/rsc](/zh-doc-ai-sdk/docs/troubleshooting/jest-cannot-find-module-ai-rsc/)：排查 Jest 找不到 @ai-sdk/rsc 模块的 AI SDK 错误。
- [处理大量图片时内存占用过高](/zh-doc-ai-sdk/docs/troubleshooting/high-memory-usage-with-images/)：排查使用 generateText 或 streamText 处理大量图片时的高内存占用。
- [故障排查](/zh-doc-ai-sdk/docs/troubleshooting/)：AI SDK 常见问题的故障排查信息。
- [Azure OpenAI 流式传输缓慢](/zh-doc-ai-sdk/docs/troubleshooting/azure-stream-slow/)：了解如何排查 Azure OpenAI 流式传输缓慢的问题。
