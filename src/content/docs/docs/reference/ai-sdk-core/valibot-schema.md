---
title: "valibotSchema"
slug: "docs/reference/ai-sdk-core/valibot-schema"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/valibot-schema"
sourceHash: "55fbc6ecaa43148545947a1db5b5398f45ee35093547a1a82916c90ae6a43f9c"
---

`valibotSchema` 是一个辅助函数，用于将 Valibot schema 转换为与 AI SDK 兼容的 JSON schema 对象。它接受 Valibot schema 作为输入，并返回一个带类型的 schema。

可以使用它[生成结构化数据](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-structured-data/)，也可以在[工具](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)中使用。

## 示例 {#example}

```ts
import { valibotSchema } from '@ai-sdk/valibot';
import { object, string, array } from 'valibot';

const recipeSchema = valibotSchema(
  object({
    name: string(),
    ingredients: array(
      object({
        name: string(),
        amount: string(),
      }),
    ),
    steps: array(string()),
  }),
);
```

## 导入 {#import}

```
import { valibotSchema } from "@ai-sdk/valibot"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `valibotSchema` (`GenericSchema<unknown, T>`)：Valibot schema 定义。

### 返回值 {#returns}

与 AI SDK 兼容的 Schema 对象，既包含 JSON schema 表示，也包含验证功能。

## 延伸阅读 {#ai-sdk-read-more}

- [filterActiveTools](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/filter-active-tools/)：根据当前激活的工具筛选工具集合（API 参考）。
- [ModelMessage](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/model-message/)：AI SDK Core 的消息类型（API 参考）。
- [UIMessage](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/ui-message/)：UIMessage 的 API 参考。
- [validateUIMessages](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/validate-ui-messages/)：validateUIMessages 的 API 参考。
