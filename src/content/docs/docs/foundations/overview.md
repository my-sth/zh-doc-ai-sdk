---
title: "概述"
slug: "docs/foundations/overview"
original: "https://ai-sdk.dev/docs/foundations/overview"
sourceHash: "bff1fa25f097cbcee4998d20069fe58f6a2c8c4a417d785f79cadeae7f727741"
---

本页面向初学者，介绍人工智能（AI）的高层概念。如果你希望直接动手使用 AI SDK，可以跳转到[快速开始](/zh-doc-ai-sdk/docs/getting-started/)，或了解[受支持的模型与供应商](/zh-doc-ai-sdk/docs/foundations/providers-and-models/)。

AI SDK 为[受支持的供应商](/zh-doc-ai-sdk/docs/foundations/providers-and-models/)提供标准化的 AI 模型集成方式，让开发者将精力放在构建出色的 AI 应用上，而不必耗费时间处理技术细节。

例如，下面的示例演示了如何使用 AI SDK 通过不同的模型生成文本：

:::info[交互示例]
[在官方文档中查看不同模型的文本生成示例](https://ai-sdk.dev/docs/foundations/overview)。
:::

为了有效地利用 AI SDK，建议先熟悉以下概念：

## 生成式人工智能 {#generative-artificial-intelligence}

**生成式人工智能**是指能够从训练数据中习得的模式出发，依据统计概率预测并生成各种类型输出（例如文本、图像或音频）的模型。例如：

- 给定一张照片，生成式模型可以为其生成图像描述。
- 给定一个音频文件，生成式模型可以将其转录为文本。
- 给定一段文本描述，生成式模型可以生成图像。

## 大语言模型 {#large-language-models}

**大语言模型（LLM）**是生成式模型中的一个子集，主要聚焦于**文本**。LLM 接收一段词语序列作为输入，尝试预测最有可能紧随其后的序列。它为各种可能的后续序列分配概率，并从中选择一个。模型会持续生成序列，直至满足指定的停止条件。

LLM 通过大量文本语料进行训练，因此相较于其他场景，它们通常更擅长某些特定的使用场景。例如，用 GitHub 数据训练的模型会尤其擅长理解源代码中的序列概率分布。

不过，理解 LLM 的局限性至关重要。当被问及鲜为人知或训练数据中没有的信息时，例如你某位亲属的生日，LLM 可能会产生“幻觉”，即编造信息。因此，需要充分考虑模型对所需信息的掌握程度。

## 嵌入模型（Embedding Model） {#embedding-models}

**嵌入模型**用于将复杂数据（例如词语或图像）转换成密集的向量表示（即一组数字），这种表示称为嵌入（embedding）。与生成式模型不同，嵌入模型并不生成新的文本或数据，而是提供实体间语义和句法关系的表示，供其他模型或自然语言处理任务使用。

下一节将介绍模型供应商与模型之间的区别，以及 AI SDK 支持哪些供应商与模型。
