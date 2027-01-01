---
title: "概览"
slug: "docs/ai-sdk-rsc/overview"
original: "https://ai-sdk.dev/docs/ai-sdk-rsc/overview"
sourceHash: "041ceddda2606e004c88beab9b1170fa830e0907e1486baf584db285282e9fb6"
---

AI SDK RSC 目前处于实验阶段。生产环境推荐使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移到 UI 的指导，请参见[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。

`@ai-sdk/rsc` 包兼容支持 React Server Components 的框架。

[React Server Components](https://nextjs.org/docs/app/building-your-application/rendering/server-components)（RSC，React 服务端组件）允许你编写在服务端渲染并以流式方式传输到客户端的 UI。RSC 支持 [Server Actions](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations#with-client-components)：一种像调用普通函数一样从客户端直接调用服务端代码的新方式，同时具备端到端的类型安全性。二者结合开辟了一种新的 AI 应用构建方式，让大语言模型（LLM）可以直接从服务端生成 UI 并将其流式传输到客户端。

## AI SDK RSC 函数 {#ai-sdk-rsc-functions}

AI SDK RSC 提供了多种函数，旨在帮助你使用 React Server Components 构建 AI 原生应用。这些函数：

1. 为构建生成式 UI 应用提供抽象。
   - [`streamUI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/)：调用模型，并允许模型使用 React Server Components 作出响应。
   - [`useUIState`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-ui-state/)：返回当前 UI 状态和更新 UI 状态的函数（类似 React 的 `useState`）。UI 状态是 AI 状态的视觉表示。
   - [`useAIState`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-ai-state/)：返回当前 AI 状态和更新 AI 状态的函数（类似 React 的 `useState`）。AI 状态用于保存与模型共享的上下文和信息，例如系统消息、函数响应和其他相关数据。
   - [`useActions`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-actions/)：允许在客户端访问 Server Actions。在构建需要用户与服务端交互的界面时尤其有用。
   - [`createAI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-ai/)：创建一个客户端与服务端共享的 Context Provider，可用于包裹应用树的某个部分，方便管理应用的 UI 状态和 AI 状态。
2. 简化服务端与客户端之间可流式传输值的使用。
   - [`createStreamableValue`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-value/)：创建从服务端向客户端发送值的流。值可以是任意可序列化数据。
   - [`readStreamableValue`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/read-streamable-value/)：在客户端读取最初由 `createStreamableValue` 创建的可流式传输值。
   - [`createStreamableUI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-ui/)：创建从服务端向客户端发送 UI 的流。
   - [`useStreamableValue`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-streamable-value/)：接收通过 `createStreamableValue` 创建的可流式传输值，并返回当前值、错误和等待状态。

## 模板 {#templates}

查看以下模板，了解 AI SDK RSC 的实际应用。

- [Gemini 聊天机器人](https://vercel.com/templates/next.js/gemini-ai-chatbot) —— 使用 Google Gemini、AI SDK 和 Next.js。
- [使用 RSC 构建生成式 UI（实验性）](https://vercel.com/templates/next.js/rsc-genui) —— 使用 Next.js、AI SDK 和 streamUI，借助 React Server Components 创建生成式 UI。

## API 参考 {#api-reference}

有关各函数的更多详情，请查阅 [AI SDK RSC API 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/)。

## 延伸阅读 {#ai-sdk-read-more}

- [管理生成式 UI 状态](/zh-doc-ai-sdk/docs/ai-sdk-rsc/generative-ui-state/) —— AI 状态和 UI 状态概览。
- [保存与恢复状态](/zh-doc-ai-sdk/docs/ai-sdk-rsc/saving-and-restoring-states/) —— 使用 onGetUIState 和 onSetAIState 保存与恢复 AI 状态和 UI 状态。
- [多步骤界面](/zh-doc-ai-sdk/docs/ai-sdk-rsc/multistep-interfaces/) —— 使用 AI SDK RSC 构建多步骤界面概览。
- [流式传输值](/zh-doc-ai-sdk/docs/ai-sdk-rsc/streaming-values/) —— 流式传输 RSC 概览。
