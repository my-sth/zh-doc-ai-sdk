---
title: "AI SDK by Vercel"
slug: "docs/introduction"
original: "https://ai-sdk.dev/docs/introduction"
sourceHash: "1fac1865fc429eac98053841d3d330a6d7ee2cad6ef3c8594941d8ab99765dbd"
---

AI SDK 是一套 TypeScript 工具包，旨在帮助开发者使用 React、Next.js、Vue、Svelte、Node.js 等技术构建 AI 应用与 Agent（智能体）。

## 为什么使用 AI SDK？ {#why-use-the-ai-sdk}

将大语言模型（LLM）集成到应用中是一项复杂的工作，其具体实现很大程度上取决于所使用的模型供应商。

AI SDK 为[受支持的供应商](/zh-doc-ai-sdk/docs/foundations/providers-and-models/)提供标准化的 AI 模型集成方式，让开发者将精力放在构建出色的 AI 应用上，而不必耗费时间处理技术细节。

AI SDK 还提供了 [Harness 抽象层](https://ai-sdk.dev/docs/ai-sdk-harnesses)，可以通过 `HarnessAgent` 使用 Claude Code、Codex 和 Pi 等成熟的 Agent 执行框架（harness）。Harness 与模型供应商解耦，但采用兼容的流与响应基础类型，因此 AI SDK UI 和 Agent 相关接口可以用统一的方式使用它们。

例如，下面的示例演示了如何使用 AI SDK 通过不同的模型生成文本：

:::info[交互示例]
[在官方文档中查看不同模型的文本生成示例](https://ai-sdk.dev/docs/introduction#why-use-the-ai-sdk)。
:::

AI SDK 主要包括以下几部分：

- **[AI SDK Core](https://ai-sdk.dev/docs/ai-sdk-core)：** 用于生成文本和结构化对象、调用工具，以及借助 LLM 构建 Agent 的统一 API。
- **[AI SDK UI](https://ai-sdk.dev/docs/ai-sdk-ui)：** 一组不依赖具体框架的 Hook，帮助你快速构建聊天界面和生成式用户界面。
- **[AI SDK Harnesses](https://ai-sdk.dev/docs/ai-sdk-harnesses)：** 通过 `HarnessAgent` 运行成熟 Agent 执行框架的统一 API。

## 模型供应商 {#model-providers}

AI SDK 支持[多种模型供应商](https://ai-sdk.dev/providers)。

:::info[模型供应商列表]
[查看官方文档中的完整供应商列表](https://ai-sdk.dev/docs/introduction#model-providers)。
:::

## 模板 {#templates}

我们为不同的使用场景、供应商和框架构建了一些集成 AI SDK 的[模板](https://vercel.com/templates?type=ai)。你可以借助这些模板快速开始构建自己的 AI 应用。

### 入门套件 {#starter-kits}

[查看官方入门套件模板](https://ai-sdk.dev/docs/introduction#starter-kits)。

### 功能探索 {#feature-exploration}

[查看官方功能探索模板](https://ai-sdk.dev/docs/introduction#feature-exploration)。

### 框架 {#frameworks}

[查看官方框架模板](https://ai-sdk.dev/docs/introduction#frameworks)。

### 生成式 UI {#generative-ui}

[查看官方生成式 UI 模板](https://ai-sdk.dev/docs/introduction#generative-ui)。

### 安全 {#security}

[查看官方安全模板](https://ai-sdk.dev/docs/introduction#security)。

## 加入我们的社区 {#join-our-community}

如果你有任何与 AI SDK 相关的问题，欢迎随时前往 [Vercel 社区](https://community.vercel.com/c/ai-sdk/62)提问。

## `llms.txt`（适用于 Cursor、Windsurf、Copilot、Claude 等） {#llmstxt-for-cursor-windsurf-copilot-claude-etc}

你可以在 [ai-sdk.dev/llms.txt](https://ai-sdk.dev/llms.txt) 获取 Markdown 格式的完整 AI SDK 文档。借助这份文档，可以让任何拥有足够大上下文窗口的 LLM 根据最新文档回答关于 AI SDK 的问题。

### 使用示例 {#example-usage}

例如，要向 LLM 询问有关 AI SDK 的问题：

1. 复制 [ai-sdk.dev/llms.txt](https://ai-sdk.dev/llms.txt) 中的文档内容。
2. 使用以下提示词格式：

```txt
Documentation:
{paste documentation here}
---
Based on the above documentation, answer the following:
{your question}
```
