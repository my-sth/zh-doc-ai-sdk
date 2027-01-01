---
title: "embed"
slug: "docs/reference/ai-sdk-core/embed"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/embed"
sourceHash: "6f0a8a49f4ec3d53a74c98955de4eec6f8dba556dd824fb60aebf34f3ecab5ce"
---

使用嵌入模型为单个值生成嵌入向量。

适用于需要对单个值进行嵌入的场景，例如检索相似条目，或者将嵌入向量用于下游任务。

```ts
import { embed } from 'ai';

const { embedding } = await embed({
  model: 'openai/text-embedding-3-small',
  value: 'sunny day at the beach',
});
```

## 导入 {#import}

```
import { embed } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `model` (`EmbeddingModel`)：使用的嵌入模型。例如：`openai.embeddingModel('text-embedding-3-small')`。
- `value` (`VALUE`)：需要嵌入的值。类型取决于模型。
- `dimensions?` (`number`)：请求的输出嵌入维度数。必须为正整数。此参数会传递给模型，需要供应商的实现提供支持。各供应商的映射支持将分别添加。在你的供应商支持此设置之前，请使用 `providerOptions`。
- `maxRetries?` (`number`)：最大重试次数。设为 0 可禁用重试。默认值：2。
- `abortSignal?` (`AbortSignal`)：可选的中止信号，可用于取消调用。
- `headers?` (`Record<string, string>`)：随请求发送的额外 HTTP 请求头，仅适用于基于 HTTP 的供应商。
- `providerOptions?` (`ProviderOptions`)：透传给供应商的专属选项。
- `runtimeContext?` (`RUNTIME_CONTEXT`)：传递给生命周期回调的用户自定义运行时上下文。默认为空对象。遥测集成只会收到通过 `telemetry.includeRuntimeContext` 显式指定包含的顶层属性。
- `telemetry?` (`TelemetryOptions<RUNTIME_CONTEXT>`)：遥测配置。
  - `TelemetryOptions`
    - `isEnabled?` (`boolean`)：启用或禁用遥测。默认启用，设为 `false` 即可退出。
    - `recordInputs?` (`boolean`)：启用或禁用输入记录。默认启用。
    - `recordOutputs?` (`boolean`)：启用或禁用输出记录。默认启用。
    - `functionId?` (`string`)：当前函数的标识符，用于按函数对遥测数据分组。
    - `includeRuntimeContext?` (`{ [KEY in keyof RUNTIME_CONTEXT]?: boolean }`)：需要纳入遥测的运行时上下文顶层属性。只包含设为 `true` 的属性，默认排除所有属性。用户回调仍收到完整上下文。
    - `integrations?` (`Telemetry | Telemetry[]`)：接收生命周期事件的单次调用遥测集成。若提供此项，本次调用将以这些集成代替全局注册的集成。
- `onStart?` (`(event: EmbedStartEvent<RUNTIME_CONTEXT>) => PromiseLike<void> | void`)：embed 操作开始时、调用嵌入模型之前触发的回调。此回调抛出的错误会被静默捕获，不会中断嵌入流程。
  - `EmbedStartEvent<RUNTIME_CONTEXT>`
    - `runtimeContext` (`RUNTIME_CONTEXT`)：传入操作的完整、未经筛选的运行时上下文。
    - `callId` (`string`)：本次 embed 调用的唯一标识符。
    - `operationId` (`string`)：标识操作类型（`'ai.embed'`）。
    - `model` (`{ provider: string; modelId: string }`)：正在使用的嵌入模型。
    - `value` (`string | Array<string>`)：正在嵌入的值。
    - `dimensions?` (`number`)：指定时表示请求的输出嵌入维度数。
    - `maxRetries` (`number`)：失败请求的最大重试次数。
    - `abortSignal` (`AbortSignal | undefined`)：用于取消操作的中止信号。
    - `headers` (`Record<string, string | undefined> | undefined`)：随请求发送的额外 HTTP 请求头。
    - `providerOptions` (`ProviderOptions | undefined`)：额外的供应商专属选项。
- `onEnd?` (`(event: EmbedEndEvent<RUNTIME_CONTEXT>) => PromiseLike<void> | void`)：embed 操作完成且嵌入模型返回后触发的回调。此回调抛出的错误会被静默捕获，不会中断嵌入流程。
  - `EmbedEndEvent<RUNTIME_CONTEXT>`
    - `runtimeContext` (`RUNTIME_CONTEXT`)：传入操作的完整、未经筛选的运行时上下文。
    - `callId` (`string`)：本次 embed 调用的唯一标识符。
    - `operationId` (`string`)：标识操作类型（`'ai.embed'`）。
    - `model` (`{ provider: string; modelId: string }`)：已使用的嵌入模型。
    - `value` (`string | Array<string>`)：已嵌入的值。
    - `embedding` (`Embedding | Array<Embedding>`)：生成的嵌入向量。
    - `usage` (`EmbeddingModelUsage`)：嵌入操作的 token 用量。
    - `warnings` (`Array<Warning>`)：嵌入模型发出的警告。
    - `providerMetadata` (`ProviderMetadata | undefined`)：可选的供应商专属元数据。
    - `response` (`{ headers?: Record<string, string>; body?: unknown } | undefined`)：可选的响应数据，包括响应头和响应体。

### 返回值 {#returns}

- `value` (`VALUE`)：已嵌入的值。
- `embedding` (`number[]`)：该值的嵌入向量。
- `usage` (`EmbeddingModelUsage`)：生成嵌入向量所消耗的 token 用量。
  - `EmbeddingModelUsage`
    - `tokens` (`number`)：嵌入使用的 token 数量。
- `warnings` (`Warning[]`)：模型供应商发出的警告（例如不支持的设置）。
- `response?` (`Response`)：可选的响应数据。
  - `Response`
    - `headers?` (`Record<string, string>`)：响应头。
    - `body?` (`unknown`)：响应体。
- `providerMetadata?` (`ProviderMetadata | undefined`)：供应商提供的可选元数据。外层键为供应商名称，内层值为元数据。具体内容取决于供应商。

## 延伸阅读 {#ai-sdk-read-more}

- [rerank](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/rerank/)：rerank API 参考。
- [generateImage](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-image/)：generateImage API 参考。
- [streamSpeechTranslation](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-speech-translation/)：streamSpeechTranslation API 参考。
- [streamTranscription](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-transcription/)：streamTranscription API 参考。
