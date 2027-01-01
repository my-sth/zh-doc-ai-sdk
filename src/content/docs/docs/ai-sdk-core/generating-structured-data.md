---
title: "结构化数据生成"
slug: "docs/ai-sdk-core/generating-structured-data"
original: "https://ai-sdk.dev/docs/ai-sdk-core/generating-structured-data"
sourceHash: "72bc6dd52778bafa1655063f9f6d8081f7c9a856e85f73d931c4706634b998ef"
---

虽然文本生成很有用，但你的使用场景很可能需要生成结构化数据。例如，从文本中提取信息、对数据进行分类，或生成合成数据。

许多语言模型能够生成结构化数据，通常被称作使用“JSON 模式”或“工具”。但是，由于大语言模型可能生成不正确或不完整的结构化数据，你需要手动提供 schema，随后对生成的数据进行校验。

AI SDK 通过 [`generateText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/) 和 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 的 `output` 属性，在不同模型供应商之间统一了结构化对象的生成方式。可以使用 [Zod schema](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/zod-schema/)、[Valibot](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/valibot-schema/) 或 [JSON Schema](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/json-schema/) 指定所需的数据结构，AI 模型会生成符合该结构的数据。

结构化输出生成属于 `generateText` 和 `streamText` 流程的一部分。这意味着可以在同一个请求中将它与工具调用结合使用。

## 生成结构化输出 {#generating-structured-outputs}

使用 `generateText` 搭配 `Output.object()`，从提示词生成结构化数据。schema 也用于校验生成的数据，保证类型安全和正确性。

```ts
import { generateText, Output } from 'ai';
import { z } from 'zod';

const { output } = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  output: Output.object({
    schema: z.object({
      recipe: z.object({
        name: z.string(),
        ingredients: z.array(
          z.object({ name: z.string(), amount: z.string() }),
        ),
        steps: z.array(z.string()),
      }),
    }),
  }),
  prompt: 'Generate a lasagna recipe.',
});
```

在 AI SDK 的多轮执行模型中，结构化输出生成被计为一个步骤（每次模型调用或工具执行为一个步骤）。结合工具使用时，在 `stopWhen` 配置中应将此纳入考虑。

### 访问响应头与响应体 {#accessing-response-headers--body}

有时需要访问模型供应商的完整响应，例如读取特定供应商的响应头或响应体内容。

可以通过 `response` 属性访问原始响应头和响应体：

```ts
import { generateText, Output } from 'ai';

const result = await generateText({
  // ...
  output: Output.object({ schema }),
});

console.log(JSON.stringify(result.response.headers, null, 2));
console.log(JSON.stringify(result.response.body, null, 2));
```

## 流式生成结构化输出 {#stream-structured-outputs}

由于返回结构化数据的复杂度增加，模型响应时间可能无法满足交互场景的要求。使用 `streamText` 和 `output`，可以在生成过程中流式获取模型的结构化响应：

```ts
import { streamText, Output } from 'ai';
import { z } from 'zod';

const { partialOutputStream } = streamText({
  model: "anthropic/claude-sonnet-5.5",
  output: Output.object({
    schema: z.object({
      recipe: z.object({
        name: z.string(),
        ingredients: z.array(
          z.object({ name: z.string(), amount: z.string() }),
        ),
        steps: z.array(z.string()),
      }),
    }),
  }),
  prompt: 'Generate a lasagna recipe.',
});

// use partialOutputStream as an async iterable
for await (const partialObject of partialOutputStream) {
  console.log(partialObject);
}
```

可以在客户端通过 [`useObject`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-object/) Hook 消费结构化输出。

### 流中的错误处理 {#error-handling-in-streams}

`streamText` 立即开始流式输出。流式处理过程中发生的错误会成为流的一部分，而不是作为异常抛出（防止流崩溃）。

要处理错误，请提供 `onError` 回调：

```tsx {6-8}
import { streamText, Output } from 'ai';

const result = streamText({
  // ...
  output: Output.object({ schema }),
  onError({ error }) {
    console.error(error); // log to your error tracking service
  },
});
```

有关使用 `generateText` 的非流式错误处理，请参见下文的[错误处理](#error-handling)。

## 输出类型 {#output-types}

AI SDK 通过 `Output` 对象提供多种指定生成数据预期结构的方式。可以选用不同的结构化/文本生成和校验策略。

### `Output.text()` {#outputtext}

使用 `Output.text()` 从模型生成纯文本。这一选项不会对结果强制执行任何 schema，只是以字符串形式接收模型文本。不指定 `output` 时即采用此默认行为。

```ts
import { generateText, Output } from 'ai';

const { output } = await generateText({
  // ...
  output: Output.text(),
  prompt: 'Tell me a joke.',
});
// output will be a string (the joke)
```

### `Output.object()` {#outputobject}

使用 `Output.object({ schema })` 根据 schema（例如 Zod schema）生成结构化对象。会对输出进行类型校验，以确保返回结果符合 schema。

```ts
import { generateText, Output } from 'ai';
import { z } from 'zod';

const { output } = await generateText({
  // ...
  output: Output.object({
    schema: z.object({
      name: z.string(),
      age: z.number().nullable(),
      labels: z.array(z.string()),
    }),
  }),
  prompt: 'Generate information for a test user.',
});
// output will be an object matching the schema above
```

通过 `streamText` 流式生成的部分输出无法依据所提供的 schema 进行校验，因为不完整的数据可能尚不符合预期结构。

### `Output.array()` {#outputarray}

使用 `Output.array({ element, minItems, maxItems })` 指定期望模型返回一个具有类型的对象数组。每个元素必须符合 `element` schema，可选的上下限约束元素数量。

```ts
import { generateText, Output } from 'ai';
import { z } from 'zod';

const { output } = await generateText({
  // ...
  output: Output.array({
    element: z.object({
      location: z.string(),
      temperature: z.number(),
      condition: z.string(),
    }),
    minItems: 2,
    maxItems: 2,
  }),
  prompt: 'List the weather for San Francisco and Paris.',
});
// output will be an array of objects like:
// [
//   { location: 'San Francisco', temperature: 70, condition: 'Sunny' },
//   { location: 'Paris', temperature: 65, condition: 'Cloudy' },
// ]
```

`minItems` 和 `maxItems` 必须为非负整数，`minItems` 不能大于 `maxItems`。将这两个选项设置为相同的值，即可要求固定长度。在供应商支持时，上下限会作为结构化输出 schema 的一部分发送给供应商，AI SDK 还会独立校验最终输出。

通过 `streamText` 流式生成数组时，可以使用 `elementStream` 在每个完整元素生成后立即接收它：

```ts
import { streamText, Output } from 'ai';
import { z } from 'zod';

const { elementStream } = streamText({
  // ...
  output: Output.array({
    element: z.object({
      name: z.string(),
      class: z.string(),
      description: z.string(),
    }),
  }),
  prompt: 'Generate 3 hero descriptions for a fantasy role playing game.',
});

for await (const hero of elementStream) {
  console.log(hero); // Each hero is complete and validated
}
```

`elementStream` 发出的每个元素都是完整的，并且已经根据 element schema 校验。这与 `partialOutputStream` 不同，后者流式输出整个部分数组，包括不完整的元素。如果模型生成的元素数多于 `maxItems`，`elementStream` 会在发出首个超出限制的元素之前报错。这并不会自动中止供应商的生成，最终的 `output` Promise 会被拒绝。

### `Output.choice()` {#outputchoice}

期望模型从一组特定的字符串选项中选择时，可使用 `Output.choice({ options })`，例如分类或固定枚举答案。

```ts
import { generateText, Output } from 'ai';

const { output } = await generateText({
  // ...
  output: Output.choice({
    options: ['sunny', 'rainy', 'snowy'],
  }),
  prompt: 'Is the weather sunny, rainy, or snowy today?',
});
// output will be one of: 'sunny', 'rainy', or 'snowy'
```

可以提供任意一组字符串选项，输出始终为与指定选项之一匹配的单个字符串值。AI SDK 会校验结果是否与某个选项匹配，如果模型返回了无效结果则抛出异常。

这对于分类式生成，或者为了兼容 API 而强制使用有效值尤其有用。

### `Output.json()` {#outputjson}

希望从模型生成并解析非结构化的 JSON 值，而不强制执行特定 schema 时，可以使用 `Output.json()`。在需要获取任意对象、灵活结构，或希望依赖模型自然输出而非严格校验的情况下，这很有用。

```ts
import { generateText, Output } from 'ai';

const { output } = await generateText({
  // ...
  output: Output.json(),
  prompt:
    'For each city, return the current temperature and weather condition as a JSON object.',
});

// output could be any valid JSON, for example:
// {
//   "San Francisco": { "temperature": 70, "condition": "Sunny" },
//   "Paris": { "temperature": 65, "condition": "Cloudy" }
// }
```

使用 `Output.json` 时，AI SDK 只检查响应是否是有效 JSON，不会校验值的结构或类型。如果需要 schema 校验，请改用 `.object` 或 `.array` 输出。

有关更高级的校验或不同结构，请参见 [Output API 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/output/)。

## 结合工具生成结构化输出 {#generating-structured-outputs-with-tools}

在 `generateText` 和 `streamText` 中使用结构化输出的关键优势之一，是可以将其与工具调用结合起来。

```ts
import { generateText, Output, tool, isStepCount } from 'ai';
import { z } from 'zod';

const { output } = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    weather: tool({
      description: 'Get the weather for a location',
      inputSchema: z.object({ location: z.string() }),
      execute: async ({ location }) => {
        // fetch weather data
        return { temperature: 72, condition: 'sunny' };
      },
    }),
  },
  output: Output.object({
    schema: z.object({
      summary: z.string(),
      recommendation: z.string(),
    }),
  }),
  stopWhen: isStepCount(5),
  prompt: 'What should I wear in San Francisco today?',
});
```

结合工具使用结构化输出时，记住生成结构化输出本身会计作一步。请配置 `stopWhen`，为工具执行和输出生成预留足够的步骤。

## 属性描述 {#property-descriptions}

可以对 schema 中的单个属性添加 `.describe("...")`，提示模型各属性的用途。这样有助于提高生成的结构化数据的质量和准确性：

```ts {9,16,19-20}
import { generateText, Output } from 'ai';
import { z } from 'zod';

const { output } = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  output: Output.object({
    schema: z.object({
      name: z.string().describe('The name of the recipe'),
      ingredients: z
        .array(
          z.object({
            name: z.string(),
            amount: z
              .string()
              .describe('The amount of the ingredient (grams or ml)'),
          }),
        )
        .describe('List of ingredients with amounts'),
      steps: z.array(z.string()).describe('Step-by-step cooking instructions'),
    }),
  }),
  prompt: 'Generate a lasagna recipe.',
});
```

属性描述特别适合：

- 明确含义模糊的属性名称。
- 指定预期格式或约定。
- 为复杂嵌套结构提供上下文。

## 输出名称和描述 {#output-name-and-description}

可以选择为输出指定 `name` 和 `description`。一些供应商会使用这些字段进一步引导 LLM，例如通过工具名称或 schema 名称。

```ts {8-9}
import { generateText, Output } from 'ai';
import { z } from 'zod';

const { output } = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  output: Output.object({
    name: 'Recipe',
    description: 'A recipe for a dish.',
    schema: z.object({
      name: z.string(),
      ingredients: z.array(z.object({ name: z.string(), amount: z.string() })),
      steps: z.array(z.string()),
    }),
  }),
  prompt: 'Generate a lasagna recipe.',
});
```

它适用于支持结构化生成的所有输出类型：

- `Output.object({ name, description, schema })`
- `Output.array({ name, description, element, minItems, maxItems })`
- `Output.choice({ name, description, options })`
- `Output.json({ name, description })`

## 访问推理内容 {#accessing-reasoning}

可以通过结果的 `reasoningText` 属性访问语言模型用于生成对象的推理内容。如果模型提供，该属性包含以字符串形式表示的推理过程。

```ts
import { generateText, Output } from 'ai';
import { z } from 'zod';

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5", // must be a reasoning model
  output: Output.object({
    schema: z.object({
      recipe: z.object({
        name: z.string(),
        ingredients: z.array(
          z.object({
            name: z.string(),
            amount: z.string(),
          }),
        ),
        steps: z.array(z.string()),
      }),
    }),
  }),
  prompt: 'Generate a lasagna recipe.',
});

console.log(result.reasoningText);
```

## 错误处理 {#error-handling}

`generateText` 可以通过两种方式报告结构化输出失败：

- 如果模型响应无法解析或未通过 schema 校验，`generateText` 会以 [`AI_NoObjectGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-object-generated-error/) 拒绝。
- 如果 `generateText` 返回的结果中没有输出，访问 `result.output` 会抛出 [`AI_NoOutputGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-output-generated-error/)。当最后一步不是以 `stop` 原因结束时，可能发生这种情况，例如以 `tool-calls` 结束。

`output` 属性是 getter，因此解构它也会触发访问。

`NoObjectGeneratedError` 保留以下信息，帮助记录问题：

- `text`：模型生成的文本。根据对象生成模式，可能是原始文本或工具调用文本。
- `response`：语言模型响应的元数据，包括响应 ID、时间戳和模型。
- `usage`：请求的 token 用量。
- `cause`：错误原因（例如 JSON 解析错误）。可以利用它进行更详细的错误处理。

```ts
import {
  generateText,
  NoObjectGeneratedError,
  NoOutputGeneratedError,
  Output,
} from 'ai';

try {
  const result = await generateText({
    model,
    output: Output.object({ schema }),
    prompt,
  });

  console.log(result.output);
} catch (error) {
  if (NoObjectGeneratedError.isInstance(error)) {
    console.log('NoObjectGeneratedError');
    console.log('Cause:', error.cause);
    console.log('Text:', error.text);
    console.log('Response:', error.response);
    console.log('Usage:', error.usage);
  } else if (NoOutputGeneratedError.isInstance(error)) {
    console.log('NoOutputGeneratedError');
  }
}
```

## 更多示例 {#more-examples}

可以在以下使用不同框架的示例中了解结构化输出生成的实际应用：

### 搭配 Output 使用 `generateText` {#generatetext-with-output}

- [在 Node.js 中生成结构化数据](https://ai-sdk.dev/examples/node/generating-structured-data/generate-object)
- [在 Next.js 中使用 Route Handlers 生成结构化数据（AI SDK UI）](https://ai-sdk.dev/examples/next-pages/basics/generating-object)
- [在 Next.js 中使用 Server Actions 生成结构化数据（AI SDK RSC）](https://ai-sdk.dev/examples/next-app/basics/generating-object)

### 搭配 Output 使用 `streamText` {#streamtext-with-output}

- [在 Node.js 中流式生成结构化数据](https://ai-sdk.dev/examples/node/streaming-structured-data/stream-object)
- [在 Next.js 中使用 Route Handlers 流式生成结构化数据（AI SDK UI）](https://ai-sdk.dev/examples/next-pages/basics/streaming-object-generation)
- [在 Next.js 中使用 Server Actions 流式生成结构化数据（AI SDK RSC）](https://ai-sdk.dev/examples/next-app/basics/streaming-object-generation)

## 延伸阅读 {#ai-sdk-read-more}

- [模型上下文协议（MCP）](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-tools/)：了解如何连接 MCP 服务器并使用 AI SDK Core 调用其工具。
- [MCP Apps](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-apps/)：了解如何连接 MCP Apps，并使用 AI SDK 渲染交互式工具 UI。
- [MCP 事件](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-events/)：理解 MCP Webhook 事件契约及 AI SDK 用于订阅、验证和接收事件的 API。
- [运行时与工具上下文](/zh-doc-ai-sdk/docs/ai-sdk-core/runtime-and-tool-context/)：了解运行时上下文、工具上下文和遥测上下文过滤如何协同工作。
