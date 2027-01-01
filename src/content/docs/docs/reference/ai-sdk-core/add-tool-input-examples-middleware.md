---
title: "addToolInputExamplesMiddleware"
slug: "docs/reference/ai-sdk-core/add-tool-input-examples-middleware"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/add-tool-input-examples-middleware"
sourceHash: "60ebcb889da3942869d89279b6abb7ff49bc62d3ec23de16f6546756c38db270"
---

`addToolInputExamplesMiddleware` 是一个将工具输入示例追加到工具描述的中间件函数。对于**不原生支持 `inputExamples` 属性**的语言模型供应商尤其有用：中间件会将示例序列化后注入工具的 `description`，以便模型从示例中学习。

## 导入 {#import}

```
import { addToolInputExamplesMiddleware } from "ai"
```

## API {#api}

### 签名 {#signature}

```ts
function addToolInputExamplesMiddleware(options?: {
  prefix?: string;
  format?: (example: { input: JSONObject }, index: number) => string;
  remove?: boolean;
}): LanguageModelMiddleware;
```

### 参数 {#parameters}

- `prefix?`（`string`）：添加到输入示例部分之前的前缀。默认为 `'Input Examples:'`。
- `format?`（`(example: { input: JSONObject }, index: number) => string`）：可选的自定义示例格式化函数，接收示例对象及其索引。默认使用 `JSON.stringify(example.input)`。
- `remove?`（`boolean`）：将示例添加到描述后，是否从工具中移除 `inputExamples` 属性。默认为 true。

### 返回值 {#returns}

一个 [LanguageModelMiddleware](/zh-doc-ai-sdk/docs/ai-sdk-core/middleware/)，它会：

- 找到带有 `inputExamples` 属性的函数工具。
- 将每个输入示例序列化（默认使用 JSON，也可以使用自定义格式化函数）。
- 在工具描述末尾追加一段内容，以 `prefix` 为前缀，包含所有格式化后的示例。
- 从工具中移除 `inputExamples` 属性（除非 `remove: false`）。
- 对其他所有工具（包括没有示例的工具）保持原样。

## 使用示例 {#usage-example}

```ts
import {
  generateText,
  tool,
  wrapLanguageModel,
  addToolInputExamplesMiddleware,
} from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

const model = wrapLanguageModel({
  model: "anthropic/claude-sonnet-5.5",
  middleware: addToolInputExamplesMiddleware({
    prefix: 'Input Examples:',
    format: (example, index) =>
      `${index + 1}. ${JSON.stringify(example.input)}`,
  }),
});

const result = await generateText({
  model,
  tools: {
    weather: tool({
      description: 'Get the weather in a location',
      inputSchema: z.object({ location: z.string() }),
      inputExamples: [
        { input: { location: 'San Francisco' } },
        { input: { location: 'London' } },
      ],
    }),
  },
  prompt: 'What is the weather in Tokyo?',
});
```

## 工作原理 {#how-it-works}

1. 对每个定义了 `inputExamples` 的函数工具，中间件会：
   - 使用 `format` 函数格式化每个示例（默认使用 JSON.stringify）。

   - 构建类似以下的段落：

     ```
     Input Examples:
     {"location":"San Francisco"}
     {"location":"London"}
     ```

   - 将该段落追加到工具的 `description` 末尾。

2. 默认情况下，追加后会移除 `inputExamples` 属性，以防止重复（可通过 `remove: false` 禁用此行为）。

3. 不带输入示例的工具及非函数工具保持原样。

> **提示：** 对于 OpenAI 或 Anthropic 等不具备原生 `inputExamples` 支持的供应商，此中间件尤其有用。

## 效果示例 {#example-effect}

假设原来的工具定义如下：

```ts
{
  type: 'function',
  name: 'weather',
  description: 'Get the weather in a location',
  inputSchema: { ... },
  inputExamples: [
    { input: { location: 'San Francisco' } },
    { input: { location: 'London' } }
  ]
}
```

应用该中间件后（使用默认设置），传给模型的工具将如下所示：

```ts
{
  type: 'function',
  name: 'weather',
  description: `Get the weather in a location

Input Examples:
{"location":"San Francisco"}
{"location":"London"}`,
  inputSchema: { ... }
  // inputExamples is removed by default
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [isStepCount](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/is-step-count/)：isStepCount 的 API 参考。
- [hasToolCall](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/has-tool-call/)：hasToolCall 的 API 参考。
- [isLoopFinished](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/loop-finished/)：isLoopFinished 的 API 参考。
- [simulateReadableStream](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/simulate-readable-stream/)：创建按可配置延迟发出值的 ReadableStream。
