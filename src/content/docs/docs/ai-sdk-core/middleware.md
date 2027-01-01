---
title: "语言模型中间件"
slug: "docs/ai-sdk-core/middleware"
original: "https://ai-sdk.dev/docs/ai-sdk-core/middleware"
sourceHash: "66935b7301aad4d1a7c21cb6609af71ca25c6cd502577e8f19799a51eea90240"
---

语言模型中间件是一种通过拦截和修改语言模型调用来增强模型行为的方式。

它可以以不依赖特定语言模型的方式增加安全护栏、RAG、缓存和日志记录等能力。这样的中间件可以独立于被应用的语言模型进行开发与分发。

## 使用语言模型中间件 {#using-language-model-middleware}

通过 `wrapLanguageModel` 函数即可使用语言模型中间件。该函数接收一个语言模型和语言模型中间件，返回一个集成了中间件的新语言模型。

```ts
import { wrapLanguageModel, streamText } from 'ai';

const wrappedLanguageModel = wrapLanguageModel({
  model: yourModel,
  middleware: yourLanguageModelMiddleware,
});
```

包装后的语言模型可以像其他任何语言模型一样使用，例如传给 `streamText`：

```ts {2}
const result = streamText({
  model: wrappedLanguageModel,
  prompt: 'What cities are in the United States?',
});
```

## 使用多个中间件 {#multiple-middlewares}

你可以向 `wrapLanguageModel` 函数传入多个中间件。它们将按提供的顺序应用。

```ts
const wrappedLanguageModel = wrapLanguageModel({
  model: yourModel,
  middleware: [firstMiddleware, secondMiddleware],
});

// applied as: firstMiddleware(secondMiddleware(yourModel))
```

## 内置中间件 {#built-in-middleware}

AI SDK 内置了数个可用于配置语言模型的中间件：

- `extractReasoningMiddleware`：从生成的文本中提取推理信息，并将其作为结果的 `reasoning` 属性提供。
- `extractJsonMiddleware`：通过移除 Markdown 代码围栏，从文本内容中提取 JSON。适合在使用 `Output.object()` 时处理那些将 JSON 响应包裹在代码块中的模型。
- `simulateStreamingMiddleware`：对非流式语言模型的响应模拟流式输出行为。
- `defaultInstructionsMiddleware`：当调用未提供自身指令时，应用默认指令。
- `defaultSettingsMiddleware`：为语言模型应用默认设置。
- `addToolInputExamplesMiddleware`：为不原生支持 `inputExamples` 属性的供应商，将工具输入示例加入工具描述。

### 提取推理内容 {#extract-reasoning}

一些供应商和模型使用特殊标签在生成的文本中提供推理信息，例如 `<think>` 和 `</think>`。

可以使用 `extractReasoningMiddleware` 函数提取这些推理信息，并将其作为结果的 `reasoning` 属性提供。

```ts
import { wrapLanguageModel, extractReasoningMiddleware } from 'ai';

const model = wrapLanguageModel({
  model: yourModel,
  middleware: extractReasoningMiddleware({ tagName: 'think' }),
});
```

随后可以在 `generateText` 和 `streamText` 等函数中使用这个增强后的模型。

`extractReasoningMiddleware` 函数还提供 `startWithReasoning` 选项。设为 `true` 时，会在生成的文本前添加推理标签。这对于没有在响应开头包含推理标签的模型很有用。更多详情请参阅 [DeepSeek R1 指南](https://ai-sdk.dev/cookbook/guides/r1#deepseek-r1-middleware)。

### 提取 JSON {#extract-json}

即使请求的是结构化输出，某些模型仍会将 JSON 响应包裹在 Markdown 代码围栏中（例如 <code v-pre>```json ... ```</code>）。

`extractJsonMiddleware` 函数会从响应中移除这些代码围栏，使结果兼容 `Output.object()`。

```ts
import {
  wrapLanguageModel,
  extractJsonMiddleware,
  Output,
  generateText,
} from 'ai';
import { z } from 'zod';

const model = wrapLanguageModel({
  model: yourModel,
  middleware: extractJsonMiddleware(),
});

const result = await generateText({
  model,
  output: Output.object({
    schema: z.object({
      name: z.string(),
      ingredients: z.array(z.string()),
    }),
  }),
  prompt: 'Generate a recipe.',
});
```

对于采用不同格式的模型，你还可以提供自定义转换函数：

```ts
const model = wrapLanguageModel({
  model: yourModel,
  middleware: extractJsonMiddleware({
    transform: text => text.replace(/^PREFIX/, '').replace(/SUFFIX$/, ''),
  }),
});
```

### 模拟流式输出 {#simulate-streaming}

`simulateStreamingMiddleware` 函数可以为非流式语言模型的响应模拟流式输出行为。当你希望即便使用只能返回完整响应的模型，也能够保持一致的流式接口时，这会很有帮助。

```ts
import { wrapLanguageModel, simulateStreamingMiddleware } from 'ai';

const model = wrapLanguageModel({
  model: yourModel,
  middleware: simulateStreamingMiddleware(),
});
```

### 默认设置 {#default-settings}

`defaultSettingsMiddleware` 函数可用于向语言模型应用默认设置。

```ts
import { wrapLanguageModel, defaultSettingsMiddleware } from 'ai';

const model = wrapLanguageModel({
  model: yourModel,
  middleware: defaultSettingsMiddleware({
    settings: {
      temperature: 0.5,
      maxOutputTokens: 800,
      providerOptions: { openai: { store: false } },
    },
  }),
});
```

### 默认指令 {#default-instructions}

`defaultInstructionsMiddleware` 函数将指令应用于尚不包含系统消息的调用。调用中直接提供的指令优先于默认指令。

```ts
import { wrapLanguageModel, defaultInstructionsMiddleware } from 'ai';

const model = wrapLanguageModel({
  model: yourModel,
  middleware: defaultInstructionsMiddleware({
    instructions: 'You are a concise technical assistant.',
  }),
});
```

如果需要在指令上指定供应商选项，`instructions` 选项也接受一个 `SystemModelMessage` 或由 `SystemModelMessage` 对象组成的数组。

中间件会将规范化提示词中的任何系统消息视为调用级指令，因此不会再添加默认指令。仅对可信的消息历史启用 `allowSystemInMessages`，因为其中的系统消息可以覆盖默认设置。

### 添加工具输入示例 {#add-tool-input-examples}

`addToolInputExamplesMiddleware` 函数将工具输入示例加入工具描述。这对于不原生支持工具 `inputExamples` 属性的供应商很有用。中间件会将示例序列化到工具的描述文本中，使模型仍然能够利用输入示例。

```ts
import { wrapLanguageModel, addToolInputExamplesMiddleware } from 'ai';

const model = wrapLanguageModel({
  model: yourModel,
  middleware: addToolInputExamplesMiddleware({
    prefix: 'Input Examples:',
  }),
});
```

定义带有 `inputExamples` 的工具时，中间件会将示例追加到该工具的描述中：

```ts
import { generateText, tool } from 'ai';
import { z } from 'zod';

const result = await generateText({
  model, // wrapped model from above
  tools: {
    weather: tool({
      description: 'Get the weather in a location',
      inputSchema: z.object({
        location: z.string(),
      }),
      inputExamples: [
        { input: { location: 'San Francisco' } },
        { input: { location: 'London' } },
      ],
    }),
  },
  prompt: 'What is the weather in Tokyo?',
});
```

工具描述会被转换为：

```
Get the weather in a location

Input Examples:
{"location":"San Francisco"}
{"location":"London"}
```

#### 选项 {#options}

- `prefix`（可选）：添加在示例之前的前缀文本。默认值为 `'Input Examples:'`。
- `format`（可选）：用于每个示例的自定义格式化函数，接收示例对象及其索引。默认值为 `JSON.stringify(example.input)`。
- `remove`（可选）：将示例加入描述后，是否从工具中移除 `inputExamples` 属性。默认值为 `true`。

```ts
const model = wrapLanguageModel({
  model: yourModel,
  middleware: addToolInputExamplesMiddleware({
    prefix: 'Input Examples:',
    format: (example, index) =>
      `${index + 1}. ${JSON.stringify(example.input)}`,
    remove: true,
  }),
});
```

## 社区中间件 {#community-middleware}

AI SDK 提供了语言模型中间件规范。社区成员可以开发符合该规范的中间件，使其与 AI SDK 生态系统兼容。

以下是一些可以探索的社区中间件：

### 自定义工具调用解析器 {#custom-tool-call-parser}

[自定义工具调用解析器](https://github.com/minpeter/ai-sdk-tool-call-middleware) 中间件将工具调用能力扩展到不原生支持 OpenAI 风格 `tools` 参数的模型，其中包括很多缺乏原生函数调用能力的自托管模型和第三方模型。

在支持原生函数调用的模型上使用这个中间件，可能会意外降低性能。因此，在决定使用它之前，请先确认模型是否支持原生函数调用。

该中间件通过将函数 Schema 转换为提示指令，以及将模型响应解析为结构化函数调用来实现函数调用能力。具体来说，它将 JSON 格式的函数定义转换为模型能够理解的自然语言指令，然后分析生成的文本，从中提取尝试发起的函数调用。借助这种方式，即使模型不原生支持 OpenAI 风格的函数调用格式，开发者也可以跨不同模型供应商使用同一套函数调用 API，不论底层模型如何实现，都能获得一致的函数调用体验。

`@ai-sdk-tool/parser` 包提供三种中间件：

- `createToolMiddleware`：一个灵活的函数，用于创建针对特定模型定制的工具调用中间件。
- `hermesToolMiddleware`：面向 Hermes 和 Qwen 格式函数调用的开箱即用中间件。
- `gemmaToolMiddleware`：针对 Gemma 3 系列模型函数调用格式预配置的中间件。

以下展示如何在没有原生函数调用能力的 Gemma 模型中启用函数调用：

```ts
import { wrapLanguageModel } from 'ai';
import { gemmaToolMiddleware } from '@ai-sdk-tool/parser';

const model = wrapLanguageModel({
  model: openrouter('google/gemma-3-27b-it'),
  middleware: gemmaToolMiddleware,
});
```

在[此处](https://github.com/minpeter/ai-sdk-tool-call-middleware/tree/main/examples/core/src)可以找到更多示例。

## 实现语言模型中间件 {#implementing-language-model-middleware}

实现语言模型中间件属于高级功能，需要扎实理解[语言模型规范](https://github.com/vercel/ai/blob/main/packages/provider/src/language-model/v4/language-model-v4.ts)。

你可以实现以下三个函数中的任意一个，以修改语言模型的行为：

1. `transformParams`：在将参数传递给语言模型之前进行转换，同时适用于 `doGenerate` 和 `doStream`。
2. `wrapGenerate`：包装[语言模型](https://github.com/vercel/ai/blob/main/packages/provider/src/language-model/v4/language-model-v4.ts)的 `doGenerate` 方法。你可以修改参数、调用语言模型并修改结果。
3. `wrapStream`：包装[语言模型](https://github.com/vercel/ai/blob/main/packages/provider/src/language-model/v4/language-model-v4.ts)的 `doStream` 方法。你可以修改参数、调用语言模型并修改结果。

每个 `LanguageModelV4Middleware` 对象都必须设置 `specificationVersion: 'v4'`。

以下是一些实现语言模型中间件的示例：

## 示例 {#examples}

这些示例不适合在生产环境中直接使用。它们仅用于展示如何通过中间件增强语言模型的行为。

### 日志记录 {#logging}

该示例展示如何记录语言模型调用的参数及生成的文本。

```ts
import type {
  LanguageModelV4Middleware,
  LanguageModelV4StreamPart,
} from '@ai-sdk/provider';

export const yourLogMiddleware: LanguageModelV4Middleware = {
  specificationVersion: 'v4',

  wrapGenerate: async ({ doGenerate, params }) => {
    console.log('doGenerate called');
    console.log(`params: ${JSON.stringify(params, null, 2)}`);

    const result = await doGenerate();
    const generatedText = result.content
      .filter(part => part.type === 'text')
      .map(part => part.text)
      .join('');

    console.log('doGenerate finished');
    console.log(`generated text: ${generatedText}`);

    return result;
  },

  wrapStream: async ({ doStream, params }) => {
    console.log('doStream called');
    console.log(`params: ${JSON.stringify(params, null, 2)}`);

    const { stream, ...rest } = await doStream();

    let generatedText = '';
    const textBlocks = new Map<string, string>();

    const transformStream = new TransformStream<
      LanguageModelV4StreamPart,
      LanguageModelV4StreamPart
    >({
      transform(chunk, controller) {
        switch (chunk.type) {
          case 'text-start': {
            textBlocks.set(chunk.id, '');
            break;
          }
          case 'text-delta': {
            const existing = textBlocks.get(chunk.id) || '';
            textBlocks.set(chunk.id, existing + chunk.delta);
            generatedText += chunk.delta;
            break;
          }
          case 'text-end': {
            console.log(
              `Text block ${chunk.id} completed:`,
              textBlocks.get(chunk.id),
            );
            break;
          }
        }

        controller.enqueue(chunk);
      },

      flush() {
        console.log('doStream finished');
        console.log(`generated text: ${generatedText}`);
      },
    });

    return {
      stream: stream.pipeThrough(transformStream),
      ...rest,
    };
  },
};
```

### 缓存 {#caching}

该示例展示如何为语言模型调用所生成的文本构建简单缓存。缓存键包含供应商、模型 ID 和调用参数，因此只有在模型与请求都相同时才复用响应。

```ts
import type { LanguageModelV4Middleware } from '@ai-sdk/provider';

const cache = new Map<string, any>();

export const yourCacheMiddleware: LanguageModelV4Middleware = {
  specificationVersion: 'v4',

  wrapGenerate: async ({ doGenerate, params, model }) => {
    const cacheKey = JSON.stringify({
      provider: model.provider,
      modelId: model.modelId,
      params,
    });

    if (cache.has(cacheKey)) {
      return cache.get(cacheKey);
    }

    const result = await doGenerate();

    cache.set(cacheKey, result);

    return result;
  },

  // here you would implement the caching logic for streaming
};
```

### 检索增强生成（RAG） {#retrieval-augmented-generation-rag}

该示例展示如何将 RAG 用作中间件。

`getLastUserMessageText` 和 `findSources` 等辅助函数并不属于 AI SDK，只是在本示例中用来说明 RAG 的概念。

```ts
import type { LanguageModelV4Middleware } from '@ai-sdk/provider';

export const yourRagMiddleware: LanguageModelV4Middleware = {
  specificationVersion: 'v4',

  transformParams: async ({ params }) => {
    const lastUserMessageText = getLastUserMessageText({
      prompt: params.prompt,
    });

    if (lastUserMessageText == null) {
      return params; // do not use RAG (send unmodified parameters)
    }

    const instruction =
      'Use the following information to answer the question:\n' +
      findSources({ text: lastUserMessageText })
        .map(chunk => JSON.stringify(chunk))
        .join('\n');

    return addToLastUserMessage({ params, text: instruction });
  },
};
```

### 安全护栏 {#guardrails}

安全护栏用于确保语言模型调用生成的文本安全且得当。该示例展示如何将安全护栏用作中间件。

```ts
import type {
  LanguageModelV4Middleware,
  LanguageModelV4StreamPart,
} from '@ai-sdk/provider';

const redactText = (text: string) => text.replace(/badword/g, '<REDACTED>');

export const yourGuardrailMiddleware: LanguageModelV4Middleware = {
  specificationVersion: 'v4',

  wrapGenerate: async ({ doGenerate }) => {
    const result = await doGenerate();

    // filtering approach, e.g. for PII or other sensitive information:
    const content = result.content.map(part =>
      part.type === 'text' ? { ...part, text: redactText(part.text) } : part,
    );

    return { ...result, content };
  },

  wrapStream: async ({ doStream }) => {
    const { stream, ...rest } = await doStream();

    // Keep a separate buffer for each text block in the stream.
    const buffers = new Map<string, string>();

    const transformStream = new TransformStream<
      LanguageModelV4StreamPart,
      LanguageModelV4StreamPart
    >({
      transform(chunk, controller) {
        if (chunk.type === 'text-start') {
          buffers.set(chunk.id, '');
          controller.enqueue(chunk);
          return;
        }

        if (chunk.type === 'text-delta') {
          buffers.set(chunk.id, (buffers.get(chunk.id) ?? '') + chunk.delta);
          return;
        }

        if (chunk.type === 'text-end') {
          const bufferedText = buffers.get(chunk.id);

          if (bufferedText != null) {
            const redactedText = redactText(bufferedText);

            if (redactedText) {
              controller.enqueue({
                type: 'text-delta',
                id: chunk.id,
                delta: redactedText,
              });
            }

            buffers.delete(chunk.id);
          }
        }

        controller.enqueue(chunk);
      },

      flush(controller) {
        for (const [id, bufferedText] of buffers) {
          const redactedText = redactText(bufferedText);

          if (redactedText) {
            controller.enqueue({
              type: 'text-delta',
              id,
              delta: redactedText,
            });
          }
        }
      },
    });

    return {
      stream: stream.pipeThrough(transformStream),
      ...rest,
    };
  },
};
```

流式示例会缓冲每个文本块，直到收到 `text-end`，这样即便匹配项被拆分到多个 `text-delta` 分片中，也不会泄漏。这会推迟输出，并使用与文本块大小成正比的内存。不要独立对每个增量进行脱敏。增量式实现必须保留所有可能尚未完整匹配的内容。仅靠固定大小的缓冲区，无法安全处理长度无上限的可变长度模式。

## 配置每次请求的自定义元数据 {#configuring-per-request-custom-metadata}

你可以使用 `providerOptions` 向中间件传递自定义元数据，并在其中访问这些数据。这对于构建日志中间件很有用，因为你可以传入用户 ID、时间戳等额外上下文，帮助进行追踪和调试。

```ts
import { generateText, wrapLanguageModel } from 'ai';
import type { LanguageModelV4Middleware } from '@ai-sdk/provider';

export const yourLogMiddleware: LanguageModelV4Middleware = {
  specificationVersion: 'v4',

  wrapGenerate: async ({ doGenerate, params }) => {
    console.log('METADATA', params?.providerMetadata?.yourLogMiddleware);
    const result = await doGenerate();
    return result;
  },
};

const { text } = await generateText({
  model: wrapLanguageModel({
    model: "anthropic/claude-sonnet-5.5",
    middleware: yourLogMiddleware,
  }),
  prompt: 'Invent a new holiday and describe its traditions.',
  providerOptions: {
    yourLogMiddleware: {
      hello: 'world',
    },
  },
});

console.log(text);
```

## 延伸阅读 {#ai-sdk-read-more}

- [批处理](/zh-doc-ai-sdk/docs/ai-sdk-core/batch/)：学习如何使用 AI SDK 处理异步批量任务。
- [供应商与模型管理](/zh-doc-ai-sdk/docs/ai-sdk-core/provider-management/)：学习如何使用多个供应商与模型。
- [错误处理](/zh-doc-ai-sdk/docs/ai-sdk-core/error-handling/)：学习如何在 AI SDK Core 中处理错误。
- [测试](/zh-doc-ai-sdk/docs/ai-sdk-core/testing/)：学习如何使用 AI SDK Core 的模拟供应商进行测试。
