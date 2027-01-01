---
title: "概述"
slug: "docs/ai-sdk-core/overview"
original: "https://ai-sdk.dev/docs/ai-sdk-core/overview"
sourceHash: "edcc3aea134261f611287d8ebed91f31c82eade377c7d76cda9b2333d48bb873"
---

大语言模型（LLM）是一类能够大规模理解、生成并运用人类语言进行交互的先进程序。它们通过大量文本材料进行训练，学习语言规律，并预测给定文本接下来可能出现的内容。

AI SDK Core **提供标准化的集成方式，让开发者更轻松地在应用中使用大语言模型**。这样，你就可以将精力集中在为用户打造出色的 AI 应用上，而不必在技术细节上耗费过多时间。

例如，下面展示了如何通过 AI SDK 使用不同模型生成文本。



**Gateway**

```ts [Gateway]
import { generateText } from "ai";

const { text } = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: "What is love?",
});
```

**Provider**

```ts [Provider]
import { generateText } from "ai";
import { anthropic } from "@ai-sdk/anthropic";

const { text } = await generateText({
  model: anthropic("claude-sonnet-5-5"),
  prompt: "What is love?",
});
```

**Custom**

```ts [Custom]
import { generateText } from "ai";
import { yourProvider } from "your-custom-provider";

const { text } = await generateText({
  model: yourProvider("your-model-id"),
  prompt: "What is love?",
});
```



> **示例输出：** 爱是一种复杂而多面的情感，可以通过许多不同的方式感受和表达。它包含对另一个人或事物深切的喜爱、关怀、同理心以及情感联结。

> 译注：本地版保留原网页默认选中的 Claude Sonnet 5.5 及三种接入选项。动态模型选择器可在[原文](https://ai-sdk.dev/docs/ai-sdk-core/overview)中使用，未在本地调用模型。

## AI SDK Core 提供的函数 {#ai-sdk-core-functions}

AI SDK Core 提供了多种函数，分别用于[文本生成](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-text/)、[结构化数据生成](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-structured-data/)以及[工具调用](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)。这些函数采用统一的方式配置[提示词](/zh-doc-ai-sdk/docs/foundations/prompts/)与[参数设置](/zh-doc-ai-sdk/docs/ai-sdk-core/settings/)，从而降低使用不同模型的复杂度。

- [`generateText`](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-text/)：生成文本和[工具调用](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)。适合非交互式场景，例如需要撰写文本的自动化任务（起草邮件、总结网页内容等），也适用于需要调用工具的 Agent（智能体）。
- [`streamText`](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-text/)：以流式方式返回文本和工具调用。适合[聊天机器人](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot/)、[内容流式输出](/zh-doc-ai-sdk/docs/ai-sdk-ui/completion/)等交互式场景。

`generateText` 与 `streamText` 都支持通过 `output` 属性指定[结构化输出](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-structured-data/)（例如 `Output.object()`、`Output.array()`）。因此，你可以生成具备类型约束、经过 Schema（数据模式）校验的数据，用于信息提取、合成数据生成、分类任务，以及[流式生成用户界面](/zh-doc-ai-sdk/docs/ai-sdk-ui/object-generation/)。

## API 参考 {#api-reference}

有关各个函数的详细说明，请查阅 [AI SDK Core API 参考文档](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/)。

## 延伸阅读 {#ai-sdk-read-more}

- [生成结构化数据](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-structured-data/)：了解如何使用 AI SDK 生成结构化数据。
- [工具调用](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)：学习 AI SDK Core 的工具调用及多步调用（使用 `stopWhen`）。
- [模型上下文协议（MCP）](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-tools/)：连接 MCP 服务端并使用其工具。
- [MCP Apps](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-apps/)：连接 MCP 应用并渲染交互式工具界面。
