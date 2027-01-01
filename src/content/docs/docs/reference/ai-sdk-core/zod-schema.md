---
title: "zodSchema"
slug: "docs/reference/ai-sdk-core/zod-schema"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/zod-schema"
sourceHash: "955a3b19abba8b4d845962781c39f637e8a80f86d6d743b9a14f028395f39088"
---

`zodSchema` 是一个辅助函数，用于将 Zod Schema 转换为与 AI SDK 兼容的 JSON Schema 对象。它接收 Zod Schema 和可选配置作为输入，返回具有类型信息的 Schema。

可以用它[生成结构化数据](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-structured-data/)，也可以在[工具](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)中使用。

你也可以直接将 Zod 对象传给 AI SDK 函数。AI SDK 内部会通过 `zodSchema()` 将 Zod Schema 转换为 JSON Schema。不过，如果你需要指定 `useReferences` 等选项，可以改为传入 `zodSchema()` 辅助函数的结果。

使用 `.meta()` 或 `.describe()` 为 Zod Schema 添加元数据时，务必在 Schema 链的**末尾**调用这些方法。

元数据附着于特定的 Schema 实例，而大多数 Schema 方法（`.min()`、`.optional()`、`.extend()` 等）都会返回一个新的 Schema 实例，并且不继承上一个实例的元数据。由于 Zod 的不可变性，只有 `.meta()` 或 `.describe()` 是链式调用中的最后一个方法时，元数据才会包含在生成的 JSON Schema 中。

```ts
// ❌ Metadata will be lost - .min() returns a new instance without metadata
z.string().meta({ describe: 'first name' }).min(1);

// ✅ Metadata is preserved - .meta() is the final method
z.string().min(1).meta({ describe: 'first name' });
```

## 递归 Schema 示例 {#example-with-recursive-schemas}

```ts
import { zodSchema } from 'ai';
import { z } from 'zod';

// Define a base category schema
const baseCategorySchema = z.object({
  name: z.string(),
});

// Define the recursive Category type
type Category = z.infer<typeof baseCategorySchema> & {
  subcategories: Category[];
};

// Create the recursive schema using z.lazy
const categorySchema: z.ZodType<Category> = baseCategorySchema.extend({
  subcategories: z.lazy(() => categorySchema.array()),
});

// Create the final schema with useReferences enabled for recursive support
const mySchema = zodSchema(
  z.object({
    category: categorySchema,
  }),
  { useReferences: true },
);
```

## 导入 {#import}

```
import { zodSchema } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `zodSchema` (`z.Schema`): Zod Schema 定义。
- `options` (`object`): Schema 转换的附加选项。
  - `object`
    - `useReferences?` (`boolean`): 启用 Schema 中的引用支持。递归 Schema（例如使用 `z.lazy`）必须启用此选项。但并非所有语言模型和供应商都支持这样的引用。默认为 `false`。

### 返回值 {#returns}

与 AI SDK 兼容的 Schema 对象，同时包含 JSON Schema 表示形式和校验功能。

## 延伸阅读 {#ai-sdk-read-more}

- [Output](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/output/)：Output 的 API 参考。
- [filterActiveTools](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/filter-active-tools/)：筛选工具集合，仅保留当前启用的工具（API 参考）。
- [ModelMessage](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/model-message/)：AI SDK Core 的消息类型（API 参考）。
- [UIMessage](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/ui-message/)：UIMessage 的 API 参考。
