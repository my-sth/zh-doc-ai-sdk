---
title: "experimental_getBatchResults"
slug: "docs/reference/ai-sdk-core/get-batch-results"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/get-batch-results"
sourceHash: "b1cd4aa9d51a38c623d2a2ffae9a6c9106d12b260a1b6dab676e0e378ee56f58"
---

批处理支持是一项实验性功能，API 可能在补丁版本中发生变化。

返回一个异步可迭代对象，其中包含异步批处理中各请求的终态结果。有关批处理生命周期的完整指南，请参阅[批处理](/zh-doc-ai-sdk/docs/ai-sdk-core/batch/)。

```ts
import { anthropic } from '@ai-sdk/anthropic';
import { experimental_getBatchResults as getBatchResults } from 'ai';

for await (const item of getBatchResults({ provider: anthropic, batch })) {
  if (item.status === 'succeeded') {
    console.log(item.id, item.text);
  } else {
    console.error(item.id, item.error);
  }
}
```

## 导入 {#import}

```
import { experimental_getBatchResults } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `provider?` (`Experimental_BatchProvider`): 用于访问批处理的供应商。默认使用全局供应商；如果未配置全局供应商，则使用 AI Gateway。
- `batch` (`Experimental_BatchReference`): `experimental_startBatch` 返回的可序列化引用。
- `tools?` (`ToolSet`): 批处理中请求所提供的客户端定义工具。用于验证和规范化返回的工具调用，绝不会执行工具的 execute 函数。
- `output?` (`Output`): 批处理中请求所提供的输出规范。设置后，每个成功项的文本都会被解析和验证。每项结果要么包含 `output`，要么包含 `outputError`；解析失败不会导致该项失败。
- `providerOptions?` (`ProviderOptions`): 获取结果时使用的额外供应商专属选项。
- `maxRetries?` (`number`): 获取结果的最大重试次数。设置为 0 可禁用重试。默认值：2。
- `abortSignal?` (`AbortSignal`): 可选的中止信号，用于取消结果获取。
- `timeout?` (`number | { totalMs?: number }`): 获取结果所允许的最长时间。
- `headers?` (`Record<string, string | undefined>`): 请求的额外 HTTP 请求头。

### 返回值 {#returns}

一个 `AsyncIterableStream<Experimental_BatchItemResult>`，包含成功、失败、已取消或已过期的请求结果。可以将此流作为异步可迭代对象或 `ReadableStream` 来消费。

成功项包含 `id`、`status: 'succeeded'`、`text`、规范化的 `content`（包括文本、推理内容、来源、文件、工具调用及工具结果）、`finishReason`、`usage`，以及可选的响应与供应商元数据。`text` 是所有文本部分拼接后的结果；如果结果不含文本部分，它可能是空字符串。

失败、已取消及已过期的结果包含请求的 `id`、其终态 `status` 和可选的错误详情。
