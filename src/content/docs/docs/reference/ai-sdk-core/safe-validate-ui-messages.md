---
title: "safeValidateUIMessages"
slug: "docs/reference/ai-sdk-core/safe-validate-ui-messages"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/safe-validate-ui-messages"
sourceHash: "34c792fc1c0dc8e01107210afec8c9c356a9b9342f8653566217670d7882a8f5"
---

`safeValidateUIMessages` 是一个异步函数，和 [`validateUIMessages`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/validate-ui-messages/) 一样验证 UI 消息，但它不会抛出异常，而是返回一个包含 `success` 键以及 `data` 或 `error` 的对象。

对消息和消息组成部分数组进行结构验证时，遇到第一个无效元素便停止，并在返回的错误中保留该元素的路径。

## 基本用法 {#basic-usage}

不使用自定义 schema 的简单验证：

```typescript
import { safeValidateUIMessages } from 'ai';

const messages = [
  {
    id: '1',
    role: 'user',
    parts: [{ type: 'text', text: 'Hello!' }],
  },
];

const result = await safeValidateUIMessages({
  messages,
});

if (!result.success) {
  console.error(result.error.message);
} else {
  const validatedMessages = result.data;
}
```

## 已弃用的 `rawInput` 字段 {#deprecated-rawinput-field}

为了向后兼容，验证过程仍接受处于 `output-error` 状态的工具组成部分上的 `rawInput`。发现已定义的 `rawInput` 值时，`safeValidateUIMessages` 会通过 `AI_SDK_LOG_WARNINGS` 输出 AI SDK 弃用警告。

请迁移已持久化的消息，将工具参数存入 `input`，并移除 `rawInput`。为了向后兼容，在 `input` 为 `null` 或 `undefined` 时，转换过程会使用 `rawInput` 作为后备值。`rawInput` 将在下一个主版本中移除。

## 进阶用法 {#advanced-usage}

利用自定义元数据、数据组成部分和工具进行全面验证：

```typescript
import { safeValidateUIMessages, tool } from 'ai';
import { z } from 'zod';

// Define schemas
const metadataSchema = z.object({
  timestamp: z.string().datetime(),
  userId: z.string(),
});

const dataSchemas = {
  chart: z.object({
    data: z.array(z.number()),
    labels: z.array(z.string()),
  }),
  image: z.object({
    url: z.string().url(),
    caption: z.string(),
  }),
};

const tools = {
  weather: tool({
    description: 'Get weather info',
    inputSchema: z.object({
      location: z.string(),
    }),
    execute: async ({ location }) => `Weather in ${location}: sunny`,
  }),
};

// Messages with custom parts
const messages = [
  {
    id: '1',
    role: 'user',
    metadata: { timestamp: '2024-01-01T00:00:00Z', userId: 'user123' },
    parts: [
      { type: 'text', text: 'Show me a chart' },
      {
        type: 'data-chart',
        data: { data: [1, 2, 3], labels: ['A', 'B', 'C'] },
      },
    ],
  },
  {
    id: '2',
    role: 'assistant',
    parts: [
      {
        type: 'tool-weather',
        toolCallId: 'call_123',
        state: 'output-available',
        input: { location: 'San Francisco' },
        output: 'Weather in San Francisco: sunny',
      },
    ],
  },
];

// Validate with all schemas
const result = await safeValidateUIMessages({
  messages,
  metadataSchema,
  dataSchemas,
  tools,
});

if (!result.success) {
  console.error(result.error.message);
} else {
  const validatedMessages = result.data;
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [createProviderRegistry](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/provider-registry/)：用于管理多个供应商与模型的注册表（API 参考）。
- [customProvider](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/custom-provider/)：使用其他供应商模型的自定义供应商（API 参考）。
- [cosineSimilarity](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/cosine-similarity/)：计算两个向量间的余弦相似度（API 参考）。
- [wrapLanguageModel](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/wrap-language-model/)：使用中间件包装语言模型的函数（API 参考）。
