---
title: "simulateReadableStream"
slug: "docs/reference/ai-sdk-core/simulate-readable-stream"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/simulate-readable-stream"
sourceHash: "816b3fca2edfbf729465ef47802db30bc1db45fc6d734efa68756c31eafe3c69"
---

`simulateReadableStream` 是一个工具函数，用于创建一个 ReadableStream，以可配置的时间间隔依次发出给定的值。这对于测试流式功能或模拟带有时间延迟的数据流尤其有用。

```ts
import { simulateReadableStream } from 'ai';

const stream = simulateReadableStream({
  chunks: ['Hello', ' ', 'World'],
  initialDelayInMs: 100,
  chunkDelayInMs: 50,
});
```

## 导入 {#import}

```
import { simulateReadableStream } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `chunks` (`T[]`)：流需要发出的值组成的数组。
- `initialDelayInMs?` (`number | null`)：发出第一个值之前的初始延迟（毫秒）。默认为 0。设为 null 可完全跳过初始延迟。
- `chunkDelayInMs?` (`number | null`)：每次发出值之间的延迟（毫秒）。默认为 0。设为 null 可跳过数据块之间的延迟。

### 返回值 {#returns}

返回一个 `ReadableStream<T>`，它会：

- 依次发出给定的 `chunks` 数组中的每个值。
- 在发出第一个值之前等待 `initialDelayInMs`（如果不为 `null`）。
- 在发出后续值之间等待 `chunkDelayInMs`（如果不为 `null`）。
- 在所有数据块都发出后自动关闭。

### 类型参数 {#type-parameters}

- `T`：数据块数组中包含的、由流发出的值的类型。

## 示例 {#examples}

### 基本用法 {#basic-usage}

```ts
const stream = simulateReadableStream({
  chunks: ['Hello', ' ', 'World'],
});
```

### 带延迟 {#with-delays}

```ts
const stream = simulateReadableStream({
  chunks: ['Hello', ' ', 'World'],
  initialDelayInMs: 1000, // Wait 1 second before first chunk
  chunkDelayInMs: 500, // Wait 0.5 seconds between chunks
});
```

### 无延迟 {#without-delays}

```ts
const stream = simulateReadableStream({
  chunks: ['Hello', ' ', 'World'],
  initialDelayInMs: null, // No initial delay
  chunkDelayInMs: null, // No delay between chunks
});
```

## 延伸阅读 {#ai-sdk-read-more}

- [generateId](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-id/)：生成唯一标识符（API 参考）。
- [createIdGenerator](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-id-generator/)：创建可定制的唯一标识符生成器（API 参考）。
- [DefaultGeneratedFile](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/default-generated-file/)：DefaultGeneratedFile 的 API 参考。
- [AI SDK Core](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/)：AI SDK Core 的参考文档。
