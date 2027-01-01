---
title: "cosineSimilarity"
slug: "docs/reference/ai-sdk-core/cosine-similarity"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/cosine-similarity"
sourceHash: "278753b55de957f858ca3d6b49f2ff7343d011d8295aec4a48f9cd1989493632"
---

当你想比较嵌入向量的相似程度时，通常会使用余弦相似度等标准向量相似度指标。

`cosineSimilarity` 用于计算两个向量之间的余弦相似度。数值较高（接近 1）表示两个向量非常相似，数值较低（接近 -1）则表示它们存在差异。

```ts
import { cosineSimilarity, embedMany } from 'ai';

const { embeddings } = await embedMany({
  model: 'openai/text-embedding-3-small',
  values: ['sunny day at the beach', 'rainy afternoon in the city'],
});

console.log(
  `cosine similarity: ${cosineSimilarity(embeddings[0], embeddings[1])}`,
);
```

## 导入 {#import}

```
import { cosineSimilarity } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `vector1`（`number[]`）：待比较的第一个向量。
- `vector2`（`number[]`）：待比较的第二个向量。

### 返回值 {#returns}

一个介于 -1 和 1 之间的数值，表示两个向量之间的余弦相似度。

## 延伸阅读 {#ai-sdk-read-more}

- [wrapImageModel](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/wrap-image-model/)：使用中间件包装图像模型的函数（API 参考）。
- [LanguageModelV4Middleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/language-model-v2-middleware/)：用于增强语言模型行为的中间件（API 参考）。
- [extractReasoningMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/extract-reasoning-middleware/)：使用可配置的分隔符从生成文本中提取推理内容的中间件。
- [simulateStreamingMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/simulate-streaming-middleware/)：为不支持流式输出的语言模型模拟流式输出的中间件。
