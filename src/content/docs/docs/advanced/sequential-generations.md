---
title: "顺序生成"
slug: "docs/advanced/sequential-generations"
original: "https://ai-sdk.dev/docs/advanced/sequential-generations"
sourceHash: "190ac36903187c8aec54d09606a5cc8fc7f2273c8cca3c1e6484e83be0d9b774"
---

使用 AI SDK 时，你可能希望创建一系列连续的生成操作（通常称为“链”或“管道”），将一次生成的输出作为下一次生成的输入。这有助于构建更复杂的 AI 工作流，或将较大的任务拆分成更小、更易管理的步骤。

## 示例 {#example}

在顺序链中，一次生成的输出直接用作下一次生成的输入。这样便可以创建一系列相互依赖的生成操作，每一步都建立在前一步的基础之上。

下面是实现顺序操作的示例：

```typescript
import { generateText } from 'ai';

async function sequentialActions() {
  // Generate blog post ideas
  const ideasGeneration = await generateText({
    model: "anthropic/claude-sonnet-5.5",
    prompt: 'Generate 10 ideas for a blog post about making spaghetti.',
  });

  console.log('Generated Ideas:\n', ideasGeneration);

  // Pick the best idea
  const bestIdeaGeneration = await generateText({
    model: "anthropic/claude-sonnet-5.5",
    prompt: `Here are some blog post ideas about making spaghetti:
${ideasGeneration}

Pick the best idea from the list above and explain why it's the best.`,
  });

  console.log('\nBest Idea:\n', bestIdeaGeneration);

  // Generate an outline
  const outlineGeneration = await generateText({
    model: "anthropic/claude-sonnet-5.5",
    prompt: `We've chosen the following blog post idea about making spaghetti:
${bestIdeaGeneration}

Create a detailed outline for a blog post based on this idea.`,
  });

  console.log('\nBlog Post Outline:\n', outlineGeneration);
}

sequentialActions().catch(console.error);
```

在本例中，我们先生成博客文章的创意，然后挑选最佳创意，最后根据该创意创建大纲。每一步都将上一步的输出作为下一次生成的输入。

## 延伸阅读 {#ai-sdk-read-more}

- [安全地获取 URL](/zh-doc-ai-sdk/docs/advanced/secure-url-fetching/)：保护服务端针对用户、模型、工具和外部服务提供的 URL 发起的请求。
- [进阶](/zh-doc-ai-sdk/docs/advanced/)：了解如何使用 AI SDK 和 RSC API 的高级功能。
- [提示词工程](/zh-doc-ai-sdk/docs/advanced/prompt-engineering/)：了解如何使用 AI SDK 为大语言模型设计提示词。
- [停止流](/zh-doc-ai-sdk/docs/advanced/stopping-streams/)：了解如何使用 AI SDK 取消流。
