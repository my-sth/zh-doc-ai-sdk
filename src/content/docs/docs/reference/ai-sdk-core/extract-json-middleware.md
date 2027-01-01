---
title: "extractJsonMiddleware"
slug: "docs/reference/ai-sdk-core/extract-json-middleware"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/extract-json-middleware"
sourceHash: "da49272b517db2f84e259d3e5702c76af5e7a245a94a7e7bf74c55d0404fc8e8"
---

`extractJsonMiddleware` 是一个中间件函数，通过去掉 Markdown 代码围栏和其他格式来从文本内容提取 JSON。使用 `Output.object()` 时，如果模型用 Markdown 代码块包裹 JSON 响应（例如 `` ```json ... ``` ``），这个中间件就很有用。

```ts
import { extractJsonMiddleware } from 'ai';

const middleware = extractJsonMiddleware();
```

## 导入 {#import}

```
import { extractJsonMiddleware } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `transform?` (`(text: string) => string`)：应用于文本内容的自定义转换函数。接收原始文本并应返回转换后的文本。若未提供，默认转换会去除 Markdown 代码围栏。

### 返回值 {#returns}

返回一个中间件对象，它会：

- 处理流式和非流式响应。
- 从文本内容中去掉 Markdown 代码围栏（`` ```json `` 和 `` ``` ``）。
- 提供 `transform` 函数时应用自定义转换。
- 采用高效缓冲，保持正确的流式行为。

## 使用示例 {#usage-examples}

### 基础用法 {#basic-usage}

使用结构化输出时，从模型响应中去除 Markdown 代码围栏：

```ts
import {
  generateText,
  wrapLanguageModel,
  extractJsonMiddleware,
  Output,
} from 'ai';
import { z } from 'zod';

const result = await generateText({
  model: wrapLanguageModel({
    model: yourModel,
    middleware: extractJsonMiddleware(),
  }),
  output: Output.object({
    schema: z.object({
      recipe: z.object({
        name: z.string(),
        steps: z.array(z.string()),
      }),
    }),
  }),
  prompt: 'Generate a lasagna recipe.',
});

console.log(result.output);
```

### 与流式响应配合使用 {#with-streaming}

此中间件也适用于流式响应：

```ts
import {
  streamText,
  wrapLanguageModel,
  extractJsonMiddleware,
  Output,
} from 'ai';
import { z } from 'zod';

const { partialOutputStream } = streamText({
  model: wrapLanguageModel({
    model: yourModel,
    middleware: extractJsonMiddleware(),
  }),
  output: Output.object({
    schema: z.object({
      recipe: z.object({
        ingredients: z.array(z.string()),
        steps: z.array(z.string()),
      }),
    }),
  }),
  prompt: 'Generate a detailed recipe.',
});

for await (const partialObject of partialOutputStream) {
  console.log(partialObject);
}
```

### 自定义转换函数 {#custom-transform-function}

对于采用不同格式的模型，可以提供自定义转换：

```ts
import { extractJsonMiddleware } from 'ai';

const middleware = extractJsonMiddleware({
  transform: text =>
    text
      .replace(/^PREFIX/, '')
      .replace(/SUFFIX$/, '')
      .trim(),
});
```

## 工作原理 {#how-it-works}

此中间件以两种方式处理文本内容：

### 非流式（generateText） {#non-streaming-generatetext}

1. 接收模型的完整响应。
2. 应用转换函数，去除 Markdown 围栏（或自定义格式）。
3. 返回清理后的文本内容。

### 流式（streamText） {#streaming-streamtext}

1. 缓冲初始内容，以检测 Markdown 围栏前缀（`` ```json\n ``）。
2. 如果检测到围栏，则去除前缀并切换到流式模式。
3. 保留一个小型后缀缓冲区，用来处理闭合围栏（`` \n``` ``）。
4. 当流结束时，从缓冲区移除任何末尾围栏。
5. 对于自定义转换，缓冲全部内容并在最后应用转换函数。

这种方式保证了流式处理的效率，同时能正确处理被拆分到多个数据块中的代码围栏。

## 延伸阅读 {#ai-sdk-read-more}

- [hasToolCall](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/has-tool-call/)：hasToolCall API 参考。
- [isLoopFinished](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/loop-finished/)：isLoopFinished API 参考。
- [simulateReadableStream](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/simulate-readable-stream/)：创建可配置延迟、逐个发出值的 ReadableStream。
- [smoothStream](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/smooth-stream/)：用于平滑文本与推理输出的流转换器。
