---
title: "提示词工程"
slug: "docs/advanced/prompt-engineering"
original: "https://ai-sdk.dev/docs/advanced/prompt-engineering"
sourceHash: "1cc97eaed9d031a99ce8d3e973f5efd3331280472d3c18f58bba66b2e772919d"
---

## 什么是大语言模型（LLM）？ {#what-is-a-large-language-model-llm}

大语言模型本质上是一个预测引擎，以一系列词为输入，试图预测最有可能紧随其后的序列。它为各种可能的后续序列分配概率，然后选择其中一个。模型会继续生成序列，直到满足指定的停止条件。

这类模型通过在海量文本语料库上训练来学习，因此相较于其他用例，它们会更适合某些用例。例如，在 GitHub 数据上训练的模型，尤其擅长理解源代码中各种序列出现的概率。不过，必须认识到，生成的序列虽然往往看起来合理，却有时可能是随机的，并没有现实依据。随着模型变得更加准确，它们也涌现出许多令人意想不到的能力和应用。

## 什么是提示词？ {#what-is-a-prompt}

提示词是大语言模型的起点，是触发模型生成文本的输入。提示词工程不仅涉及编写提示词，还涉及理解相关概念，例如隐藏提示词、Token、Token 限制，以及提示词攻击的可能性，包括越狱、泄露等现象。

## 为什么需要提示词工程？ {#why-is-prompt-engineering-needed}

目前，提示词工程在塑造大语言模型的响应方式方面发挥着关键作用。它使我们能够调整模型，让模型更有效地回答更广泛的问题。其中包括语义搜索、命令语法以及 ReActive 模型架构等技术。不同模型和模型供应商的性能、上下文窗口及成本各不相同，这又带来了进一步的限制。例如，GPT-4 模型比 GPT-3.5-turbo 更昂贵，速度也明显更慢，但在某些任务中可能更有效。因此，与软件工程中的许多事情一样，这里也存在成本与性能之间的权衡。

为了帮助你比较并调整大语言模型，我们构建了一个 AI Playground，可以在线并排比较不同模型的表现。准备就绪后，你甚至可以生成使用 AI SDK 的代码，将提示词和选定的模型快速集成到自己的应用中。

## 示例：构建口号生成器 {#example-build-a-slogan-generator}

### 从一条指令开始 {#start-with-an-instruction}

假设你希望为营销活动构建一个口号生成器。想出朗朗上口的口号可并不总是那么容易！

首先需要一条明确表达你想要什么的提示词。先从一条指令开始，提交这段提示词，生成你的第一个补全结果。

:::info[交互示例]

**提示词**

Create a slogan for a coffee shop.

[在官网生成](https://ai-sdk.dev/docs/advanced/prompt-engineering#start-with-an-instruction)，生成的响应会显示在原文演示中。

:::

不错！现在试着让指令更具体一些。

:::info[交互示例]

**提示词**

Create a slogan for an organic coffee shop.

[在官网生成](https://ai-sdk.dev/docs/advanced/prompt-engineering#start-with-an-instruction)，生成的响应会显示在原文演示中。

:::

在提示词中，仅仅引入一个描述性词语就会影响补全结果。本质上，编写提示词就是你“指示”或“编程”模型的方式。

### 加入示例 {#include-examples}

清晰的指令是获得高质量结果的关键，但可能还不够。再试着改善一下这条指令。

:::info[交互示例]

**提示词**

Create three slogans for a coffee shop with live music.

[在官网生成](https://ai-sdk.dev/docs/advanced/prompt-engineering#include-examples)，生成的响应会显示在原文演示中。

:::

这些口号还不错，不过可以更好。似乎模型忽略了提示词里“现场演奏”的部分。稍微调整一下，让它生成更合适的建议。

通常，既向模型说明要求，又向它展示要求，会很有帮助。将示例加入提示词，可以帮助传达规律或细微差别。试试这条包含几个示例的提示词。

:::info[交互示例]

**提示词**

Create three slogans for a business with unique features.<br><br>Business: Bookstore with cats<br>Slogans: "Purr-fect Pages", "Books and Whiskers", "Novels and Nuzzles"<br>Business: Gym with rock climbing<br>Slogans: "Peak Performance", "Reach New Heights", "Climb Your Way Fit"<br>Business: Coffee shop with live music<br>Slogans:

[在官网生成](https://ai-sdk.dev/docs/advanced/prompt-engineering#include-examples)，生成的响应会显示在原文演示中。

:::

太好了！为特定输入提供预期输出的示例，促使模型生成了我们希望得到的那类名称。

### 调整设置 {#tweak-your-settings}

除了设计提示词，还可以通过调整模型设置影响补全结果。其中一个关键设置是 **temperature（温度）**。

你可能已经发现，重复提交同一提示词时，生成的结果相同或几乎相同。这是温度为 0 时的情况。

试着将温度设为 1，再多次提交完全相同的提示词。

:::info[交互示例]

**提示词**

Create three slogans for a business with unique features.<br><br>Business: Bookstore with cats<br>Slogans: "Purr-fect Pages", "Books and Whiskers", "Novels and Nuzzles"<br>Business: Gym with rock climbing<br>Slogans: "Peak Performance", "Reach New Heights", "Climb Your Way Fit"<br>Business: Coffee shop with live music<br>Slogans:

**Temperature：1.0**

[在官网生成](https://ai-sdk.dev/docs/advanced/prompt-engineering#tweak-your-settings)，生成的响应会显示在原文演示中。

:::

发现区别了吗？温度大于 0 时，同一提示词每次会得到不同的补全结果。

请记住，模型预测的是最有可能接续前文的文本。温度取值范围为 0 到 1，本质上控制模型作出这些预测时的置信程度。较低的温度意味着模型更少冒险，补全结果更精确、更具确定性。较高的温度则会产生更多样的补全结果。

对于口号生成器，你可能希望得到大量名称建议。0.6 这一适中的温度应该比较合适。

## 推荐资源 {#recommended-resources}

提示词工程发展迅速，每周都会涌现新方法与研究论文。以下是我们认为有助于学习提示词工程和开展实验的一些资源：

- [Vercel AI Playground](https://ai-sdk.dev/playground)
- [Brex 提示词工程](https://github.com/brexhq/prompt-engineering)
- [Dair AI 提示词工程指南](https://www.promptingguide.ai/)
