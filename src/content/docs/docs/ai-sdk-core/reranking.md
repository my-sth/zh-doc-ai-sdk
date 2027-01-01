---
title: "重排序"
slug: "docs/ai-sdk-core/reranking"
original: "https://ai-sdk.dev/docs/ai-sdk-core/reranking"
sourceHash: "5eea3f9f4291df1c97b559cc5520de249b4b995507ae1345e30d5394b1d4e761"
---

重排序（Reranking）是一种根据文档与查询的相关性重新排列一组文档，从而提高搜索相关性的技术。与基于嵌入的相似度搜索不同，重排序模型专门接受训练以理解查询与文档之间的关系，通常能给出更准确的相关性分数。

## 对文档进行重排序 {#reranking-documents}

AI SDK 提供了 [`rerank`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/rerank/) 函数，可根据文档与查询的相关性对其重新排序。可以将它与重排序模型配合使用，例如 `cohere.reranking('rerank-v5.0-pro')` 或 `bedrock.reranking('cohere.rerank-v3-5:0')`。

```tsx
import { rerank } from 'ai';
import { cohere } from '@ai-sdk/cohere';

const documents = [
  'sunny day at the beach',
  'rainy afternoon in the city',
  'snowy night in the mountains',
];

const { ranking } = await rerank({
  model: cohere.reranking('rerank-v5.0-pro'),
  documents,
  query: 'talk about rain',
  topN: 2, // Return top 2 most relevant documents
});

console.log(ranking);
// [
//   { originalIndex: 1, score: 0.9, document: 'rainy afternoon in the city' },
//   { originalIndex: 0, score: 0.3, document: 'sunny day at the beach' }
// ]
```

## 处理对象文档 {#working-with-object-documents}

重排序也支持结构化文档（JSON 对象），非常适合搜索数据库、电子邮件或其他结构化内容：

```tsx
import { rerank } from 'ai';
import { cohere } from '@ai-sdk/cohere';

const documents = [
  {
    from: 'Paul Doe',
    subject: 'Follow-up',
    text: 'We are happy to give you a discount of 20% on your next order.',
  },
  {
    from: 'John McGill',
    subject: 'Missing Info',
    text: 'Sorry, but here is the pricing information from Oracle: $5000/month',
  },
];

const { ranking, rerankedDocuments } = await rerank({
  model: cohere.reranking('rerank-v5.0-pro'),
  documents,
  query: 'Which pricing did we get from Oracle?',
  topN: 1,
});

console.log(rerankedDocuments[0]);
// { from: 'John McGill', subject: 'Missing Info', text: '...' }
```

## 理解结果 {#understanding-the-results}

`rerank` 函数返回一个全面的结果对象：

```ts
import { cohere } from '@ai-sdk/cohere';
import { rerank } from 'ai';

const { ranking, rerankedDocuments, originalDocuments } = await rerank({
  model: cohere.reranking('rerank-v5.0-pro'),
  documents: ['sunny day at the beach', 'rainy afternoon in the city'],
  query: 'talk about rain',
});

// ranking: sorted array of { originalIndex, score, document }
// rerankedDocuments: documents sorted by relevance (convenience property)
// originalDocuments: original documents array
```

`ranking` 数组中的每一项都包含：

- `originalIndex`：在原始文档数组中的位置。
- `score`：相关性分数（通常为 0 至 1，越高越相关）。
- `document`：原始文档。

## 设置 {#settings}

### Top-N 结果 {#top-n-results}

使用 `topN` 限制返回结果的数量。这对于仅获取最相关的文档很有用：

```ts {8}
import { cohere } from '@ai-sdk/cohere';
import { rerank } from 'ai';

const { ranking } = await rerank({
  model: cohere.reranking('rerank-v5.0-pro'),
  documents: ['doc1', 'doc2', 'doc3', 'doc4', 'doc5'],
  query: 'relevant information',
  topN: 3, // Return only top 3 most relevant documents
});
```

### 供应商选项 {#provider-options}

可以使用 `providerOptions` 配置重排序模型中供应商特定的参数：

```ts {8-12}
import { cohere } from '@ai-sdk/cohere';
import { rerank } from 'ai';

const { ranking } = await rerank({
  model: cohere.reranking('rerank-v5.0-pro'),
  documents: ['sunny day at the beach', 'rainy afternoon in the city'],
  query: 'talk about rain',
  providerOptions: {
    cohere: {
      maxTokensPerDoc: 1000, // Limit tokens per document
    },
  },
});
```

### 重试 {#retries}

`rerank` 函数接受类型为 `number` 的可选 `maxRetries` 参数，用于设置重排序过程的最大重试次数。默认重试 `2` 次（总计尝试 3 次）。可以将其设为 `0` 禁用重试。

```ts {8}
import { cohere } from '@ai-sdk/cohere';
import { rerank } from 'ai';

const { ranking } = await rerank({
  model: cohere.reranking('rerank-v5.0-pro'),
  documents: ['sunny day at the beach', 'rainy afternoon in the city'],
  query: 'talk about rain',
  maxRetries: 0, // Disable retries
});
```

### 中止信号与超时 {#abort-signals-and-timeouts}

`rerank` 函数接受类型为 [`AbortSignal`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) 的可选 `abortSignal` 参数，用于中止重排序过程或设置超时。

```ts {8}
import { cohere } from '@ai-sdk/cohere';
import { rerank } from 'ai';

const { ranking } = await rerank({
  model: cohere.reranking('rerank-v5.0-pro'),
  documents: ['sunny day at the beach', 'rainy afternoon in the city'],
  query: 'talk about rain',
  abortSignal: AbortSignal.timeout(5000), // Abort after 5 seconds
});
```

### 自定义请求头 {#custom-headers}

`rerank` 函数接受类型为 `Record<string, string>` 的可选 `headers` 参数，用于在重排序请求中添加自定义请求头。

```ts {8}
import { cohere } from '@ai-sdk/cohere';
import { rerank } from 'ai';

const { ranking } = await rerank({
  model: cohere.reranking('rerank-v5.0-pro'),
  documents: ['sunny day at the beach', 'rainy afternoon in the city'],
  query: 'talk about rain',
  headers: { 'X-Custom-Header': 'custom-value' },
});
```

## 响应信息 {#response-information}

`rerank` 函数返回响应信息，其中包括供应商的原始响应：

```ts {4,10}
import { cohere } from '@ai-sdk/cohere';
import { rerank } from 'ai';

const { ranking, response } = await rerank({
  model: cohere.reranking('rerank-v5.0-pro'),
  documents: ['sunny day at the beach', 'rainy afternoon in the city'],
  query: 'talk about rain',
});

console.log(response); // { id, timestamp, modelId, headers, body }
```

## 重排序供应商与模型 {#reranking-providers--models}

多个供应商提供重排序模型：

| 供应商 | 模型 |
| --- | --- |
| [Cohere](https://ai-sdk.dev/providers/ai-sdk-providers/cohere#reranking-models) | `rerank-v5.0-pro` |
| [Cohere](https://ai-sdk.dev/providers/ai-sdk-providers/cohere#reranking-models) | `rerank-v5.0-fast` |
| [Cohere](https://ai-sdk.dev/providers/ai-sdk-providers/cohere#reranking-models) | `rerank-v4.0-pro` |
| [Cohere](https://ai-sdk.dev/providers/ai-sdk-providers/cohere#reranking-models) | `rerank-v4.0-fast` |
| [Cohere](https://ai-sdk.dev/providers/ai-sdk-providers/cohere#reranking-models) | `rerank-v3.5` |
| [Cohere](https://ai-sdk.dev/providers/ai-sdk-providers/cohere#reranking-models) | `rerank-english-v3.0` |
| [Cohere](https://ai-sdk.dev/providers/ai-sdk-providers/cohere#reranking-models) | `rerank-multilingual-v3.0` |
| [Amazon Bedrock](https://ai-sdk.dev/providers/ai-sdk-providers/amazon-bedrock#reranking-models) | `amazon.rerank-v1:0` |
| [Amazon Bedrock](https://ai-sdk.dev/providers/ai-sdk-providers/amazon-bedrock#reranking-models) | `cohere.rerank-v3-5:0` |
| [Together.ai](https://ai-sdk.dev/providers/ai-sdk-providers/togetherai#reranking-models) | `Salesforce/Llama-Rank-v1` |
| [Together.ai](https://ai-sdk.dev/providers/ai-sdk-providers/togetherai#reranking-models) | `mixedbread-ai/Mxbai-Rerank-Large-V2` |

## 延伸阅读 {#ai-sdk-read-more}

- [提取](/zh-doc-ai-sdk/docs/ai-sdk-core/extractions/)：从共享 state 提取具有类型的字段值。
- [图像生成](/zh-doc-ai-sdk/docs/ai-sdk-core/image-generation/)：了解如何使用 AI SDK 生成图像。
- [实时](/zh-doc-ai-sdk/docs/ai-sdk-core/realtime/)：了解如何使用 AI SDK 构建实时语音对话。
- [转录](/zh-doc-ai-sdk/docs/ai-sdk-core/transcription/)：了解如何使用 AI SDK 转录音频。
