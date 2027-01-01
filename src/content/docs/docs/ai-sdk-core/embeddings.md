---
title: "嵌入"
slug: "docs/ai-sdk-core/embeddings"
original: "https://ai-sdk.dev/docs/ai-sdk-core/embeddings"
sourceHash: "12cbc09fca53743acbcaacf9e79d726de6fe0a372c4667eb4780e80f78a8c2fc"
---

嵌入（Embedding）是一种将词语、短语或图像表示为高维空间中向量的方式。在这个空间中，相似的词语彼此接近，而词语之间的距离可以用来衡量它们的相似性。

## 嵌入单个值 {#embedding-a-single-value}

AI SDK 提供了 [`embed`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/embed/) 函数来嵌入单个值，它适用于查找相似的词语或短语、对文本进行聚类等任务。你可以将它与嵌入模型配合使用，例如 `openai.embeddingModel('text-embedding-3-large')` 或 `mistral.embeddingModel('mistral-embed')`。

```tsx
import { embed } from 'ai';

// 'embedding' is a single embedding object (number[])
const { embedding } = await embed({
  model: 'openai/text-embedding-3-small',
  value: 'sunny day at the beach',
});
```

## 嵌入多个值 {#embedding-many-values}

加载数据时，例如为检索增强生成（RAG）准备数据存储时，一次嵌入多个值（批量嵌入）往往很有用。

AI SDK 为此提供了 [`embedMany`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/embed-many/) 函数。与 `embed` 类似，可以把它和嵌入模型配合使用，例如 `openai.embeddingModel('text-embedding-3-large')` 或 `mistral.embeddingModel('mistral-embed')`。

```tsx
import { embedMany } from 'ai';

// 'embeddings' is an array of embedding objects (number[][]).
// It is sorted in the same order as the input values.
const { embeddings } = await embedMany({
  model: 'openai/text-embedding-3-small',
  values: [
    'sunny day at the beach',
    'rainy afternoon in the city',
    'snowy night in the mountains',
  ],
});
```

## 嵌入相似度 {#embedding-similarity}

对值进行嵌入之后，可以使用 [`cosineSimilarity`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/cosine-similarity/) 函数计算它们之间的相似度。这对于在数据集中寻找相似的词语或短语等任务很有用。还可以根据相似度对相关条目排序和过滤。

```ts {1,9}
import { cosineSimilarity, embedMany } from 'ai';

const { embeddings } = await embedMany({
  model: 'openai/text-embedding-3-small',
  values: ['sunny day at the beach', 'rainy afternoon in the city'],
});

console.log(
  `cosine similarity: ${cosineSimilarity(embeddings[0], embeddings[1])}`,
);
```

## Token 使用量 {#token-usage}

许多供应商根据生成嵌入时使用的 Token 数收费。`embed` 和 `embedMany` 均在结果对象的 `usage` 属性中提供 Token 使用量信息：

```ts {3,8}
import { embed } from 'ai';

const { embedding, usage } = await embed({
  model: 'openai/text-embedding-3-small',
  value: 'sunny day at the beach',
});

console.log(usage); // { tokens: 10 }
```

## 设置 {#settings}

### 输出维度 {#output-dimensions}

`embed` 和 `embedMany` 均接受一个可选的 `dimensions` 参数，用于请求输出向量的大小。它必须为正整数。省略时，模型原有的行为保持不变。对于 `embedMany`，同一值会转发给每个批次。

```ts
import { openai } from '@ai-sdk/openai';
import { embed } from 'ai';

const { embedding } = await embed({
  model: openai.embedding('text-embedding-3-small'),
  value: 'sunny day at the beach',
  dimensions: 512,
});
```

供应商将 `dimensions` 映射到其原生的输出维度设置。`providerOptions` 中显式指定的维度设置优先于 `dimensions`。其他供应商选项可以与顶层设置组合使用。

是否支持以及允许的维度值取决于模型。SDK 将请求的大小转发给供应商 API，不会截断返回的嵌入或调整其大小。AI Gateway 会转发 `dimensions` 和 `providerOptions`，由所选供应商解析。

### 供应商选项 {#provider-options}

可以使用 `providerOptions` 配置嵌入模型中供应商特定的参数：

```ts {4-8}
import { embed } from 'ai';

const { embedding } = await embed({
  model: 'openai/text-embedding-3-small',
  value: 'sunny day at the beach',
  providerOptions: {
    openai: {
      dimensions: 512, // Reduce embedding dimensions
    },
  },
});
```

Google 的 `gemini-embedding-2` 模型（也可通过 `gemini-embedding-2-preview` 使用）通过 `providerOptions.google.content` 支持多模态嵌入内容。其中每一项对应相同索引处的值，可以包含 `{ text: string }`、`{ inlineData: { mimeType: string; data: string } }` 或 `{ fileData: { fileUri: string; mimeType: string } }` 部分。`fileUri` 可以引用远程内容，例如 HTTP URL 或 Google Cloud Storage URI（`gs://...`）。

### 并行请求 {#parallel-requests}

`embedMany` 函数现在支持并行处理，可以配置 `maxParallelCalls` 来优化性能：

```ts {4}
import { embedMany } from 'ai';

const { embeddings, usage } = await embedMany({
  maxParallelCalls: 2, // Limit parallel requests
  model: 'openai/text-embedding-3-small',
  values: [
    'sunny day at the beach',
    'rainy afternoon in the city',
    'snowy night in the mountains',
  ],
});
```

### 重试 {#retries}

`embed` 和 `embedMany` 均接受类型为 `number` 的可选 `maxRetries` 参数，用于设置嵌入过程的最大重试次数。默认重试 `2` 次（总计尝试 3 次）。可以将其设为 `0` 来禁用重试。

```ts {6}
import { embed } from 'ai';

const { embedding } = await embed({
  model: 'openai/text-embedding-3-small',
  value: 'sunny day at the beach',
  maxRetries: 0, // Disable retries
});
```

### 中止信号与超时 {#abort-signals-and-timeouts}

`embed` 和 `embedMany` 均接受类型为 [`AbortSignal`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) 的可选 `abortSignal` 参数，用于中止嵌入过程或设置超时。

```ts {6}
import { embed } from 'ai';

const { embedding } = await embed({
  model: 'openai/text-embedding-3-small',
  value: 'sunny day at the beach',
  abortSignal: AbortSignal.timeout(1000), // Abort after 1 second
});
```

### 自定义请求头 {#custom-headers}

`embed` 和 `embedMany` 均接受类型为 `Record<string, string>` 的可选 `headers` 参数，用于在嵌入请求中添加自定义请求头。

```ts {6}
import { embed } from 'ai';

const { embedding } = await embed({
  model: 'openai/text-embedding-3-small',
  value: 'sunny day at the beach',
  headers: { 'X-Custom-Header': 'custom-value' },
});
```

## 响应信息 {#response-information}

`embed` 和 `embedMany` 均会返回响应信息，其中包括供应商的原始响应：

```ts {3,8}
import { embed } from 'ai';

const { embedding, response } = await embed({
  model: 'openai/text-embedding-3-small',
  value: 'sunny day at the beach',
});

console.log(response); // Raw provider response
```

## 嵌入中间件 {#embedding-middleware}

可以使用 `wrapEmbeddingModel` 和 `EmbeddingModelMiddleware` 增强嵌入模型，例如设置默认值。

下面是使用内置 `defaultEmbeddingSettingsMiddleware` 的示例：

```ts
import {
  defaultEmbeddingSettingsMiddleware,
  embed,
  wrapEmbeddingModel,
  gateway,
} from 'ai';

const embeddingModelWithDefaults = wrapEmbeddingModel({
  model: gateway.embeddingModel('google/gemini-embedding-001'),
  middleware: defaultEmbeddingSettingsMiddleware({
    settings: {
      providerOptions: {
        google: {
          outputDimensionality: 256,
          taskType: 'CLASSIFICATION',
        },
      },
    },
  }),
});
```

## 嵌入供应商与模型 {#embedding-providers--models}

多个供应商提供嵌入模型：

| 供应商 | 模型 | 嵌入维度 | 多模态 |
| --- | --- | --- | --- |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai#embedding-models) | `text-embedding-3-large` | 3072 | ✗ |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai#embedding-models) | `text-embedding-3-small` | 1536 | ✗ |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai#embedding-models) | `text-embedding-ada-002` | 1536 | ✗ |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google#embedding-models) | `gemini-embedding-001` | 3072 | ✗ |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google#embedding-models) | `gemini-embedding-2` | 3072 | ✓ |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google#embedding-models) | `gemini-embedding-2-preview` | 3072 | ✓ |
| [Mistral](https://ai-sdk.dev/providers/ai-sdk-providers/mistral#embedding-models) | `mistral-embed` | 1024 | ✗ |
| [Cohere](https://ai-sdk.dev/providers/ai-sdk-providers/cohere#embedding-models) | `embed-english-v3.0` | 1024 | ✗ |
| [Cohere](https://ai-sdk.dev/providers/ai-sdk-providers/cohere#embedding-models) | `embed-multilingual-v3.0` | 1024 | ✗ |
| [Cohere](https://ai-sdk.dev/providers/ai-sdk-providers/cohere#embedding-models) | `embed-english-light-v3.0` | 384 | ✗ |
| [Cohere](https://ai-sdk.dev/providers/ai-sdk-providers/cohere#embedding-models) | `embed-multilingual-light-v3.0` | 384 | ✗ |
| [Amazon Bedrock](https://ai-sdk.dev/providers/ai-sdk-providers/amazon-bedrock#embedding-models) | `amazon.titan-embed-text-v1` | 1536 | ✗ |
| [Amazon Bedrock](https://ai-sdk.dev/providers/ai-sdk-providers/amazon-bedrock#embedding-models) | `amazon.titan-embed-text-v2:0` | 1024 | ✗ |

## 延伸阅读 {#ai-sdk-read-more}

- [决策](/zh-doc-ai-sdk/docs/ai-sdk-core/decisions/)：根据共享 state 决定 Choice、Score 和 Boolean 问题的答案。
- [提取](/zh-doc-ai-sdk/docs/ai-sdk-core/extractions/)：从共享 state 提取具有类型的字段值。
- [图像生成](/zh-doc-ai-sdk/docs/ai-sdk-core/image-generation/)：了解如何使用 AI SDK 生成图像。
- [实时](/zh-doc-ai-sdk/docs/ai-sdk-core/realtime/)：了解如何使用 AI SDK 构建实时语音对话。
