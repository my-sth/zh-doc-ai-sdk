---
title: "rerank"
slug: "docs/reference/ai-sdk-core/rerank"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/rerank"
sourceHash: "5a56f301838b013bc8a965dad763bbebe9948653b0dea2f612e68433249af92a"
---

使用重排序模型，根据文档与查询的相关性对一组文档重新排序。

这非常适合通过语义理解查询和文档，对文档、电子邮件或其他内容进行重新排序，从而提高搜索相关性。

```ts
import { cohere } from '@ai-sdk/cohere';
import { rerank } from 'ai';

const { ranking } = await rerank({
  model: cohere.reranking('rerank-v5.0-pro'),
  documents: ['sunny day at the beach', 'rainy afternoon in the city'],
  query: 'talk about rain',
});
```

## 导入 {#import}

```
import { rerank } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `model` (`RerankingModel`)：使用的重排序模型。例如 `cohere.reranking('rerank-v5.0-pro')`。
- `documents` (`Array<VALUE>`)：待重新排序的文档，可以是字符串数组或 JSON 对象数组。
- `query` (`string`)：用于衡量文档相关性并进行排序的搜索查询。
- `topN?` (`number`)：最多返回排名靠前的多少篇文档。若未指定，则返回全部文档。
- `maxRetries?` (`number`)：最大重试次数。设为 0 禁用重试。默认值：2。
- `abortSignal?` (`AbortSignal`)：可选的中止信号，可用于取消调用。
- `headers?` (`Record<string, string>`)：随请求发送的额外 HTTP 请求头。仅适用于基于 HTTP 的供应商。
- `providerOptions?` (`ProviderOptions`)：用于重排序请求的供应商专属选项。
- `runtimeContext?` (`RUNTIME_CONTEXT`)：传递给生命周期回调的用户自定义运行时上下文。默认为空对象。遥测集成只接收通过 `telemetry.includeRuntimeContext` 显式纳入的顶层属性。
- `telemetry?` (`TelemetryOptions<RUNTIME_CONTEXT>`)：遥测配置。
  - `TelemetryOptions`
    - `isEnabled?` (`boolean`)：启用或禁用遥测。默认启用。设为 `false` 可退出。
    - `recordInputs?` (`boolean`)：启用或禁用输入记录。默认启用。
    - `recordOutputs?` (`boolean`)：启用或禁用输出记录。默认启用。
    - `functionId?` (`string`)：此函数的标识符，用于按函数对遥测数据分组。
    - `includeRuntimeContext?` (`{ [KEY in keyof RUNTIME_CONTEXT]?: boolean }`)：要纳入遥测数据的顶层运行时上下文属性。只有设置为 true 的属性才会被纳入。默认排除全部属性。用户回调仍会接收到完整的上下文。
    - `integrations?` (`Telemetry | Telemetry[]`)：接收生命周期事件的单次调用遥测集成。提供该值后，它们会替换此调用的所有全局注册集成。
- `onStart?` (`(event: RerankStartEvent<RUNTIME_CONTEXT>) => void | Promise<void>`)：在重排序操作开始、重排序模型被调用之前执行。事件包含完整、未经过滤的 runtimeContext。
- `onEnd?` (`(event: RerankEndEvent<RUNTIME_CONTEXT>) => void | Promise<void>`)：在重排序模型返回、重排序操作完成时执行。事件包含完整、未经过滤的 runtimeContext。

### 返回值 {#returns}

- `originalDocuments` (`Array<VALUE>`)：保持原始顺序的原始文档数组。
- `rerankedDocuments` (`Array<VALUE>`)：按相关性得分降序排列的文档。
- `ranking` (`Array<RankingItem<VALUE>>`)：包含得分和索引的排序结果项数组。
  - `RankingItem<VALUE>`
    - `originalIndex` (`number`)：文档在原始文档数组中的索引。
    - `score` (`number`)：文档的相关性得分（通常为 0-1，数值越高代表越相关）。
    - `document` (`VALUE`)：文档本身。
- `response` (`Response`)：响应数据。
  - `Response`
    - `id?` (`string`)：供应商返回的响应 ID。
    - `timestamp` (`Date`)：响应的时间戳。
    - `modelId` (`string`)：用于重排序的模型 ID。
    - `headers?` (`Record<string, string>`)：响应头。
    - `body?` (`unknown`)：原始响应体。
- `providerMetadata?` (`ProviderMetadata | undefined`)：来自供应商的可选元数据。外层键为供应商名称，内层值为元数据，具体内容取决于供应商。

## 示例 {#examples}

### 字符串文档 {#string-documents}

```ts
import { cohere } from '@ai-sdk/cohere';
import { rerank } from 'ai';

const { ranking, rerankedDocuments } = await rerank({
  model: cohere.reranking('rerank-v5.0-pro'),
  documents: [
    'sunny day at the beach',
    'rainy afternoon in the city',
    'snowy night in the mountains',
  ],
  query: 'talk about rain',
  topN: 2,
});

console.log(rerankedDocuments);
// ['rainy afternoon in the city', 'sunny day at the beach']

console.log(ranking);
// [
//   { originalIndex: 1, score: 0.9, document: 'rainy afternoon...' },
//   { originalIndex: 0, score: 0.3, document: 'sunny day...' }
// ]
```

### 对象文档 {#object-documents}

```ts
import { cohere } from '@ai-sdk/cohere';
import { rerank } from 'ai';

const documents = [
  {
    from: 'Paul Doe',
    subject: 'Follow-up',
    text: 'We are happy to give you a discount of 20%.',
  },
  {
    from: 'John McGill',
    subject: 'Missing Info',
    text: 'Here is the pricing from Oracle: $5000/month',
  },
];

const { ranking } = await rerank({
  model: cohere.reranking('rerank-v5.0-pro'),
  documents,
  query: 'Which pricing did we get from Oracle?',
  topN: 1,
});

console.log(ranking[0].document);
// { from: 'John McGill', subject: 'Missing Info', ... }
```

### 使用供应商专属选项 {#with-provider-options}

```ts
import { cohere } from '@ai-sdk/cohere';
import { rerank } from 'ai';

const { ranking } = await rerank({
  model: cohere.reranking('rerank-v5.0-pro'),
  documents: ['sunny day at the beach', 'rainy afternoon in the city'],
  query: 'talk about rain',
  providerOptions: {
    cohere: {
      maxTokensPerDoc: 1000,
    },
  },
});
```

## 延伸阅读 {#ai-sdk-read-more}

- [streamSpeechTranslation](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-speech-translation/)：streamSpeechTranslation 的 API 参考。
- [streamTranscription](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-transcription/)：streamTranscription 的 API 参考。
- [transcribe](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/transcribe/)：transcribe 的 API 参考。
- [generateSpeech](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-speech/)：generateSpeech 的 API 参考。
