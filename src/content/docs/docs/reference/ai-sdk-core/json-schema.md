---
title: "jsonSchema"
slug: "docs/reference/ai-sdk-core/json-schema"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/json-schema"
sourceHash: "62a05d02879b6e11eda55fcb58314e53ac8e9b2ea3917a75491760f4c4c410b9"
---

`jsonSchema` 是一个辅助函数，用于创建与 AI SDK 兼容的 JSON Schema 对象。它接受 JSON Schema 和可选的校验函数作为输入，并支持指定类型。

可以用它来[生成结构化数据](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-structured-data/)，也可以用在[工具](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)中。

`jsonSchema` 可以替代 Zod schema，使你在动态场景（例如使用 OpenAPI 定义）或使用其他校验库时更加灵活。

`jsonSchema()` 不内置 JSON Schema 校验器。如果省略 `options.validate`，AI SDK 会解析模型返回的 JSON，并直接传递解析结果，而不在本地校验类型或约束。由于供应商在将 schema 传给模型前也可能清理或移除不支持的 JSON Schema 关键字，因此只要依赖运行时校验，就应该传入 `validate` 函数（或使用具备校验能力的 schema，例如 Zod、Valibot 或 Standard JSON Schema 库），尤其是在执行工具之前。

```ts
import { jsonSchema } from 'ai';

const mySchema = jsonSchema<{
  recipe: {
    name: string;
    ingredients: { name: string; amount: string }[];
    steps: string[];
  };
}>({
  type: 'object',
  properties: {
    recipe: {
      type: 'object',
      properties: {
        name: { type: 'string' },
        ingredients: {
          type: 'array',
          items: {
            type: 'object',
            properties: {
              name: { type: 'string' },
              amount: { type: 'string' },
            },
            required: ['name', 'amount'],
          },
        },
        steps: {
          type: 'array',
          items: { type: 'string' },
        },
      },
      required: ['name', 'ingredients', 'steps'],
    },
  },
  required: ['recipe'],
});
```

## 导入 {#import}

```
import { jsonSchema } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `schema` (`JSONSchema7`)：JSON Schema 定义。
- `options` (`SchemaOptions`)：JSON Schema 的附加选项。
  - `SchemaOptions`
    - `validate?` (`(value: unknown) => { success: true; value: OBJECT } | { success: false; error: Error };`)：根据 JSON Schema 校验值的函数。如果省略，则不会进行本地校验，直接接受解析后的值。如果值有效，函数应返回一个对象，将 `success` 属性设为 `true`，将 `value` 属性设为校验后的值。如果值无效，函数应返回一个对象，将 `success` 属性设为 `false`，将 `error` 属性设为对应的错误。

### 返回值 {#returns}

一个与 AI SDK 兼容的 JSON Schema 对象。
