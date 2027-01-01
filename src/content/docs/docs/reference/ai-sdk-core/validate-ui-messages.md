---
title: "validateUIMessages"
slug: "docs/reference/ai-sdk-core/validate-ui-messages"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/validate-ui-messages"
sourceHash: "f474fe07e84567c8d5eae160b7556cecf46fc227deb3c2d35042f47afd60b290"
---

`validateUIMessages` 是一个异步函数，根据元数据、数据组成部分及工具的 schema 验证 UI 消息。它可确保消息数组在处理或渲染前具有类型安全性和数据完整性。

结构验证在消息数组和组成部分数组中遇到第一个无效元素时停止。根据组成部分类型及工具状态选择适用的 schema，然后验证其字段。错误会保留验证失败元素的路径，而不会累积每个格式不正确的元素的错误。对于有效的消息数组及组成部分数组，SDK 不限制其数量；请根据应用自身情况设置适当的请求大小和消息历史上限。

## 基本用法 {#basic-usage}

不使用自定义 schema 的简单验证：

```typescript
import { validateUIMessages } from 'ai';

const messages = [
  {
    id: '1',
    role: 'user',
    parts: [{ type: 'text', text: 'Hello!' }],
  },
];

const validatedMessages = await validateUIMessages({
  messages,
});
```

## 进阶用法 {#advanced-usage}

利用自定义元数据、数据组成部分和工具进行全面验证：

```typescript
import { validateUIMessages, tool } from 'ai';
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
const validatedMessages = await validateUIMessages({
  messages,
  metadataSchema,
  dataSchemas,
  tools,
});
```

在验证通过 `experimental_refineToolInput` 产生的审批消息时，请传入相同的细化函数，使 `validateUIMessages` 能够重新构建并验证已批准的输入：

```typescript
const experimental_refineToolInput = {
  weather: (input: { location: string }) => ({
    location: input.location.trim(),
  }),
};

const validatedMessages = await validateUIMessages({
  messages,
  tools,
  experimental_refineToolInput,
});
```

## 已弃用的 `rawInput` 字段 {#deprecated-rawinput-field}

为了向后兼容，验证过程仍接受处于 `output-error` 状态的工具组成部分上的 `rawInput`。发现已定义的 `rawInput` 值时，`validateUIMessages` 会通过 `AI_SDK_LOG_WARNINGS` 输出 AI SDK 弃用警告。

请迁移已持久化的消息，将工具参数存入 `input`，并移除 `rawInput`。为了向后兼容，在 `input` 为 `null` 或 `undefined` 时，转换过程会使用 `rawInput` 作为后备值。`rawInput` 将在下一个主版本中移除。

## 延伸阅读 {#ai-sdk-read-more}

- [Experimental_SandboxSession](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/sandbox/)：Experimental_SandboxSession 接口的 API 参考。
- [createProviderRegistry](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/provider-registry/)：用于管理多个供应商与模型的注册表（API 参考）。
- [customProvider](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/custom-provider/)：使用其他供应商模型的自定义供应商（API 参考）。
- [cosineSimilarity](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/cosine-similarity/)：计算两个向量间的余弦相似度（API 参考）。
