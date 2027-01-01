---
title: "如何选择 SDK 模块"
slug: "docs/getting-started/navigating-the-library"
original: "https://ai-sdk.dev/docs/getting-started/navigating-the-library"
sourceHash: "44390bda0484c49f0a9c9cdb48194922f71a3fd2c5598de63d62c1aee7cd0a43"
---

AI SDK 是一套功能强大的 AI 应用构建工具包。本页将帮助你根据自身需求选择合适的工具。

先快速了解一下 AI SDK，它由三部分组成：

- **[AI SDK Core](/zh-doc-ai-sdk/docs/ai-sdk-core/overview/)：** 不依赖具体供应商的统一 API，用于借助 LLM 生成文本、结构化对象和工具调用。
- **[AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)：** 一组不依赖具体框架的 Hook，用于构建聊天界面和生成式用户界面。
- [AI SDK RSC](/zh-doc-ai-sdk/docs/ai-sdk-rsc/overview/)：利用 React Server Components（RSC）流式传输生成式用户界面。目前，其开发仍处于实验阶段，建议使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。

## 根据运行环境选择合适的工具 {#choosing-the-right-tool-for-your-environment}

决定使用 AI SDK 的哪一部分时，首先应考虑你的运行环境和现有技术栈。SDK 的不同组成部分分别针对特定框架和运行环境进行设计。

| 库 | 用途 | 运行环境兼容性 |
| --- | --- | --- |
| [AI SDK Core](/zh-doc-ai-sdk/docs/ai-sdk-core/overview/) | 通过统一 API 调用任意 LLM（例如 [generateText](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/) 与 [streamText](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/)） | 任意 JavaScript 运行环境（例如 Node.js、Deno、浏览器） |
| [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/) | 构建流式聊天和生成式 UI（例如 [useChat](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/)） | React 与 Next.js、Vue 与 Nuxt、Svelte 与 SvelteKit |
| [AI SDK RSC](/zh-doc-ai-sdk/docs/ai-sdk-rsc/overview/) | 从服务器向客户端流式传输生成式 UI（例如 [streamUI](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/)）。目前开发尚处于实验阶段，建议使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。 | 任意支持 React Server Components 的框架（例如 Next.js） |

## 运行环境兼容性 {#environment-compatibility}

这些工具被设计为可以无缝协作，你也很有可能同时使用它们。下面来看看如何根据应用的运行环境、现有技术栈及需求，决定使用哪些库。

下表概述了 AI SDK 在不同运行环境中的兼容情况：

| 运行环境 | [AI SDK Core](/zh-doc-ai-sdk/docs/ai-sdk-core/overview/) | [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/) | [AI SDK RSC](/zh-doc-ai-sdk/docs/ai-sdk-rsc/overview/) |
| --- | --- | --- | --- |
| 无框架 / Node.js / Deno | ✓ | ✗ | ✗ |
| Vue / Nuxt | ✓ | ✓ | ✗ |
| Svelte / SvelteKit | ✓ | ✓ | ✗ |
| Next.js Pages Router | ✓ | ✓ | ✗ |
| Next.js App Router | ✓ | ✓ | ✓ |

## 何时使用 AI SDK UI {#when-to-use-ai-sdk-ui}

AI SDK UI 提供一组不依赖具体框架的 Hook，帮助你快速构建**可用于生产环境的 AI 原生应用**。它提供：

- 对流式聊天和客户端生成式 UI 的完整支持
- 处理常见 AI 交互模式（即聊天、补全和助手）的实用工具
- 经过生产环境验证的可靠性与性能
- 对多个热门框架的兼容性

## AI SDK UI 的框架兼容性 {#ai-sdk-ui-framework-compatibility}

AI SDK UI 支持 [React](https://react.dev/)、[Svelte](https://svelte.dev/) 和 [Vue.js](https://vuejs.org/) 框架。下面对比各个框架所支持的功能：

| 函数或功能 | React | Svelte | Vue.js |
| --- | --- | --- | --- |
| [useChat](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/) | ✓ | ✓ | ✓ |
| [useChat](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/) 工具调用 | ✓ | ✓ | ✗ |
| [useCompletion](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-completion/) | ✓ | ✓ | ✓ |
| [useObject](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-object/) | ✓ | ✗ | ✗ |
| [MCP Apps](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-apps/) | ✓ | ✗ | ✗ |

欢迎[贡献代码](https://github.com/vercel/ai/blob/main/CONTRIBUTING.md)，为 React 以外的框架补充尚未实现的功能。

## 何时使用 AI SDK RSC {#when-to-use-ai-sdk-rsc}

:::info[实验性功能]
AI SDK RSC 目前处于实验阶段。我们建议在生产环境中使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移到 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。
:::

[React Server Components](https://nextjs.org/docs/app/building-your-application/rendering/server-components)（RSC）提供了一种构建 React 应用的新方式，允许组件在服务器端渲染、直接获取数据，并将结果流式传输给客户端，从而减小打包产物体积并提高性能。RSC 还引入了一种名为 [Server Actions](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations) 的新方式，能够从应用中的任意位置调用服务器端函数。

AI SDK RSC 提供了许多实用工具，让你可以将值和 UI 直接从服务器流式传输给客户端。然而，**了解当前的限制十分重要**：

- **取消操作**：目前无法通过 Server Actions 中止流。后续的 React 和 Next.js 版本将改进这一点。
- **数据传输量增加**：使用 [`createStreamableUI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-ui/) 可能导致数据传输量呈平方级增长（相对于生成文本的长度）。可以改用 [`createStreamableValue`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-value/)，然后在客户端渲染组件，从而避免这一问题。
- **流式传输期间的重新挂载问题**：使用 `createStreamableUI` 时，组件在调用 `.done()` 后重新挂载，导致[闪烁](https://github.com/vercel/ai/issues/2232)。

考虑到这些限制，**我们建议生产应用使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)**。
