---
title: "Output"
slug: "docs/reference/ai-sdk-core/output"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/output"
sourceHash: "d8a8c61d9133309c37a041d9062c59c44776728ec50191d0bf025ad98c8bb319"
---

`Output` 对象为 [`generateText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/) 和 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 的结构化数据生成提供输出规范。它允许你指定生成数据的预期结构，并自动处理校验。

```ts
import { generateText, Output } from 'ai';
import { z } from 'zod';

const { output } = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  output: Output.object({
    schema: z.object({
      name: z.string(),
      age: z.number(),
    }),
  }),
  prompt: 'Generate a user profile.',
});
```

## 导入 {#import}

```
import { Output } from "ai"
```

## 输出类型 {#output-types}

### `Output.text()` {#outputtext}

用于生成纯文本的输出规范。这是在未指定 `output` 时的默认行为。

```ts
import { generateText, Output } from 'ai';

const { output } = await generateText({
  model: yourModel,
  output: Output.text(),
  prompt: 'Tell me a joke.',
});
// output is a string
```

#### 参数 {#parameters}

无需参数。

#### 返回值 {#returns}

一个 `Output<string, string>` 规范，用于生成纯文本，不执行 Schema 校验。

***

<span id="output-object"></span>

### `Output.object()` {#outputobject}

用于根据 Schema 生成类型化对象的输出规范。输出会根据所提供的 Schema 进行校验，以确保类型安全。

```ts
import { generateText, Output } from 'ai';
import { z } from 'zod';

const { output } = await generateText({
  model: yourModel,
  output: Output.object({
    schema: z.object({
      name: z.string(),
      age: z.number().nullable(),
      labels: z.array(z.string()),
    }),
  }),
  prompt: 'Generate information for a test user.',
});
// output matches the schema type
```

#### 参数 {#parameters-1}

- `schema` (`FlexibleSchema<OBJECT>`)：定义要生成的对象结构的 Schema。支持 Zod Schema、Standard JSON Schema 和自定义 JSON Schema。
- `name?` (`string`)：要生成的输出的可选名称。某些供应商使用它进一步引导大语言模型，例如通过工具名称或 Schema 名称。
- `description?` (`string`)：要生成的输出的可选描述。某些供应商使用它进一步引导大语言模型，例如通过工具描述或 Schema 描述。

#### 返回值 {#returns-1}

一个 `Output<OBJECT, DeepPartial<OBJECT>>` 规范，其中：

- 完整输出会完全根据 Schema 进行校验。
- 部分输出（流式传输期间）是 Schema 类型的深度部分类型版本。

通过 `streamText` 流式传输的部分输出无法根据你提供的 Schema 进行校验，因为尚未完成的数据可能还不符合预期结构。

***

### `Output.array()` {#outputarray}

用于生成类型化元素数组的输出规范。每个元素都会根据所提供的元素 Schema 进行校验。

```ts
import { generateText, Output } from 'ai';
import { z } from 'zod';

const { output } = await generateText({
  model: yourModel,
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
// output is an array of weather objects
```

#### 参数 {#parameters-2}

- `element` (`FlexibleSchema<ELEMENT>`)：定义数组中每个元素结构的 Schema。支持 Zod Schema、Valibot Schema 或 JSON Schema。
- `minItems?` (`number`)：要生成的最少元素数量。必须是非负整数。
- `maxItems?` (`number`)：要生成的最多元素数量。必须是非负整数且大于或等于 `minItems`。
- `name?` (`string`)：要生成的输出的可选名称。某些供应商使用它进一步引导大语言模型，例如通过工具名称或 Schema 名称。
- `description?` (`string`)：要生成的输出的可选描述。某些供应商使用它进一步引导大语言模型，例如通过工具描述或 Schema 描述。

#### 返回值 {#returns-2}

一个 `Output<Array<ELEMENT>, Array<ELEMENT>>` 规范，其中：

- 完整输出是一个所有元素都已经校验的数组。
- 完整输出会根据 `minItems` 和 `maxItems` 进行校验。
- 部分输出仅包含已经完整校验的元素（未完成的元素会被排除）。

将 `minItems` 和 `maxItems` 设置为相同的值，可要求生成精确数量的元素。如果供应商支持这些限制，它们会包含在发送给供应商的 Schema 中。AI SDK 还会校验完整输出，因此即使某些供应商忽略这些 Schema 关键字，也不能返回超出范围的结果。

#### 使用 `elementStream` 进行流式传输 {#streaming-with-elementstream}

当 `streamText` 与 `Output.array()` 结合使用时，可以通过 `elementStream` 在元素生成的同时对其进行迭代：

```ts
import { streamText, Output } from 'ai';
import { z } from 'zod';

const { elementStream } = streamText({
  model: yourModel,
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

`elementStream` 发出的每个元素都已完整生成并根据元素 Schema 进行校验，从而确保各元素在生成时具有类型安全性。如果模型生成的元素数量超过 `maxItems`，`elementStream` 会在发出第一个多余元素之前报错。供应商的生成过程不会自动中止，最终的 `output` Promise 也会被拒绝。

***

### `Output.choice()` {#outputchoice}

用于从一组预先定义的字符串选项中进行选择的输出规范。适用于分类任务或答案限定为固定枚举值的场景。

```ts
import { generateText, Output } from 'ai';

const { output } = await generateText({
  model: yourModel,
  output: Output.choice({
    options: ['sunny', 'rainy', 'snowy'] as const,
  }),
  prompt: 'Is the weather sunny, rainy, or snowy today?',
});
// output is 'sunny' | 'rainy' | 'snowy'
```

#### 参数 {#parameters-3}

- `options` (`Array<CHOICE>`)：模型可以选择的字符串选项数组。输出必须是其中某一个值。
- `name?` (`string`)：要生成的输出的可选名称。某些供应商使用它进一步引导大语言模型，例如通过工具名称或 Schema 名称。
- `description?` (`string`)：要生成的输出的可选描述。某些供应商使用它进一步引导大语言模型，例如通过工具描述或 Schema 描述。

#### 返回值 {#returns-3}

一个 `Output<CHOICE, CHOICE>` 规范，其中：

- 完整输出会经过校验，确保它恰好是所提供选项中的某一个。

***

### `Output.json()` {#outputjson}

用于非结构化 JSON 生成的输出规范。如果要生成任意 JSON 而不强制其遵循特定 Schema，请使用它。

```ts
import { generateText, Output } from 'ai';

const { output } = await generateText({
  model: yourModel,
  output: Output.json(),
  prompt:
    'For each city, return the current temperature and weather condition as a JSON object.',
});
// output is any valid JSON value
```

#### 参数 {#parameters-4}

- `name?` (`string`)：要生成的输出的可选名称。某些供应商使用它进一步引导大语言模型，例如通过工具名称或 Schema 名称。
- `description?` (`string`)：要生成的输出的可选描述。某些供应商使用它进一步引导大语言模型，例如通过工具描述或 Schema 描述。

#### 返回值 {#returns-4}

一个 `Output<JSONValue, JSONValue>` 规范，它：

- 校验输出是否为有效的 JSON。
- 不要求任何特定结构。

使用 `Output.json()` 时，AI SDK 只检查响应是否为有效的 JSON，而不会校验结构或值的类型。如果需要 Schema 校验，请改用 `Output.object()` 或 `Output.array()`。

## 错误处理 {#error-handling}

当使用结构化输出的 `generateText` 无法生成有效对象时，会抛出 [`NoObjectGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-object-generated-error/)。

```ts
import { generateText, Output, NoObjectGeneratedError } from 'ai';

try {
  await generateText({
    model: yourModel,
    output: Output.object({ schema }),
    prompt: 'Generate a user profile.',
  });
} catch (error) {
  if (NoObjectGeneratedError.isInstance(error)) {
    console.log('NoObjectGeneratedError');
    console.log('Cause:', error.cause);
    console.log('Text:', error.text);
    console.log('Response:', error.response);
    console.log('Usage:', error.usage);
  }
}
```

## 另请参阅 {#see-also}

- [生成结构化数据](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-structured-data/)
- [`generateText()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/)
- [`streamText()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/)
- [`zod-schema`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/zod-schema/)
- [`json-schema`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/json-schema/)
