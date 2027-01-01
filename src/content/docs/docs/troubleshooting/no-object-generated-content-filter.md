---
title: "使用 OpenAI 生成对象失败"
slug: "docs/troubleshooting/no-object-generated-content-filter"
original: "https://ai-sdk.dev/docs/troubleshooting/no-object-generated-content-filter"
sourceHash: "e696759bedf82885fb07e1ca0509378e2b200cd9a308b370929eaf6fdfc94cbb"
---

## 问题 {#issue}

通过 OpenAI 生成结构化输出时，可能会遇到完成原因为 `content-filter` 的 `NoObjectGeneratedError`。当 Zod Schema 中包含与 OpenAI 结构化输出功能不兼容、无法处理的类型时，就会出现此错误。

```typescript
// Problematic code - incompatible schema types
import { generateText, Output } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

const result = await generateText({
  model: openai('gpt-4o-2024-08-06'),
  output: Output.object({
    schema: z.object({
      name: z.string().nullish(), // ❌ .nullish() is not supported
      email: z.string().optional(), // ❌ .optional() is not supported
      age: z.number().nullable(), // ✅ .nullable() is supported
    }),
  }),
  prompt: 'Generate a user profile',
});

// Error: NoObjectGeneratedError: No object generated.
// Finish reason: content-filter
```

## 背景 {#background}

OpenAI 的结构化输出生成在底层使用 JSON Schema，并对 Schema 兼容性有特定要求。Zod 的 `.nullish()` 和 `.optional()` 方法会生成与 OpenAI 实现不兼容的 JSON Schema 模式，导致模型拒绝该 Schema，并返回 `content-filter` 完成原因。

## 解决方案 {#solution}

使用 OpenAI 模型生成结构化输出时，请在 Zod Schema 中用 `.nullable()` 取代 `.nullish()` 和 `.optional()`。

```typescript
import { generateText, Output } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

// Correct approach - use .nullable()
const result = await generateText({
  model: openai('gpt-4o-2024-08-06'),
  output: Output.object({
    schema: z.object({
      name: z.string().nullable(), // ✅ Use .nullable() instead of .nullish()
      email: z.string().nullable(), // ✅ Use .nullable() instead of .optional()
      age: z.number().nullable(),
    }),
  }),
  prompt: 'Generate a user profile',
});

console.log(result.output);
// { name: "John Doe", email: "john@example.com", age: 30 }
// or { name: null, email: null, age: 25 }
```

### Schema 类型比较 {#schema-type-comparison}

| Zod 类型 | 是否兼容 | JSON Schema 行为 |
| --- | --- | --- |
| `.nullable()` | ✅ 是 | 允许 `null` 或指定类型 |
| `.optional()` | ❌ 否 | 字段可以省略（不支持） |
| `.nullish()` | ❌ 否 | 允许 `null`、`undefined` 或省略（不支持） |

## 相关信息 {#related-information}

- 有关结构化输出生成的详细信息，参见[生成结构化数据](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-structured-data/)。
- 有关 OpenAI 特有结构化输出的配置，参见 [OpenAI 供应商 - 结构化输出](https://ai-sdk.dev/providers/ai-sdk-providers/openai#structured-outputs)。
