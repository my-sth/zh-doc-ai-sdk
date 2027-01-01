---
title: "流式传输"
slug: "docs/foundations/streaming"
original: "https://ai-sdk.dev/docs/foundations/streaming"
sourceHash: "c14936f6e7b2fbc2eacc40209d0ed180f60da4b016a78db75309d3b70b5e2ba2"
---

在过去几个月中，流式对话文本界面（例如 ChatGPT）广受欢迎。本节将探讨流式界面与阻塞式界面各自的优缺点。

[大语言模型（LLM）](/zh-doc-ai-sdk/docs/foundations/overview/#large-language-models)的能力极其强大。然而，在生成较长的输出时，其耗时可能远超过你习惯的响应延迟。如果采用传统的阻塞式 UI，用户很容易盯着加载动画等待 5 秒、10 秒，甚至长达 40 秒，直到 LLM 的整个响应生成完毕。这可能带来糟糕的用户体验，尤其是聊天机器人等对话应用。流式 UI 可以**在响应的各部分生成后立即展示它们**，从而缓解这一问题。

**阻塞式 UI**

阻塞式响应需要等待完整响应就绪，之后才会显示内容。

**流式 UI**

流式响应可以在响应的各部分生成后立即传输这些内容。

## 实际示例 {#real-world-examples}

下面两个示例展示了流式 UI 如何在实际场景中提升用户体验：第一个使用阻塞式 UI，第二个则使用流式 UI。

### 阻塞式 UI {#blocking-ui}

:::info[交互示例]
[在官方文档中体验阻塞式 UI](https://ai-sdk.dev/docs/foundations/streaming#blocking-ui)。
:::

### 流式 UI {#streaming-ui}

:::info[交互示例]
[在官方文档中体验流式 UI](https://ai-sdk.dev/docs/foundations/streaming#streaming-ui)。
:::

正如你所看到的，流式 UI 远早于阻塞式 UI 开始显示响应内容。这是因为阻塞式 UI 需要等待整个响应生成完毕才能展示内容，而流式 UI 可以在每个响应片段就绪后立即将其显示出来。

尽管流式界面能显著提升用户体验（尤其是使用大型语言模型时），但它不一定始终是必要或有益的。如果使用更小、速度更快的模型就能在不采用流式传输的情况下实现所需功能，那么这种方案通常能使开发过程更简单、更易于管理。

然而，无论模型的速度如何，AI SDK 都致力于让实现流式 UI 尽可能简单。在下面的示例中，我们使用 SDK 的 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 函数，仅用不到 10 行代码便实现了流式文本生成：

```ts
import { streamText } from 'ai';

const { textStream } = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Write a poem about embedding models.',
});

for await (const textPart of textStream) {
  console.log(textPart);
}
```

如需了解流式 UI 和 AI SDK 的入门知识，请参阅我们的[快速开始指南](/zh-doc-ai-sdk/docs/getting-started/)。
