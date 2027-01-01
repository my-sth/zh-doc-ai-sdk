---
title: "experimental_startBatch"
slug: "docs/reference/ai-sdk-core/start-batch"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/start-batch"
sourceHash: "6b0e79265aaefba90d90e7e7afda2eda640e8bb3aa6f0531da05bb7bb1726a1a"
---

批处理支持属于实验性功能，其 API 可能在补丁版本中发生变化。

启动一批异步文本或图像生成请求。有关批处理完整生命周期的指南，请参见[批处理](/zh-doc-ai-sdk/docs/ai-sdk-core/batch/)。

```ts
import { experimental_startBatch as startBatch } from 'ai';

const batch = await startBatch({
  requests: [
    {
      id: 'france',
      type: 'text',
      model: 'gpt-5.4-nano',
      prompt: 'What is the capital of France?',
    },
  ],
});
```

## 导入 {#import}

```
import { experimental_startBatch } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `provider?` (`Experimental_BatchProvider`)：要使用的供应商。默认为全局供应商，如果没有配置全局供应商，则使用 AI Gateway。
- `requests` (`Array<Experimental_BatchRequest>`)：需要处理的独立请求。每个请求必须具有唯一且非空的 id、受支持的类型，以及特定于该类型的属性，例如文本请求的 model 和 prompt 或 messages。
- `output?` (`Output`)：文本响应中结构化数据的规范，与 generateText 相同。每个文本请求都会携带其响应格式；图像请求会忽略此选项。调用 getBatchResults 时传入相同的值，以解析和验证结果。
- `providerOptions?` (`ProviderOptions`)：批处理的其他供应商专属选项。
- `webhookUrl?` (`string`)：批处理达到终止状态时发送通知的 URL。是否支持及通知负载取决于供应商。
- `abortSignal?` (`AbortSignal`)：用于取消启动批处理请求的可选中止信号。
- `timeout?` (`number | { totalMs?: number }`)：批处理创建请求允许的最长时间。
- `headers?` (`Record<string, string | undefined>`)：请求的额外 HTTP 请求头。

### 返回值 {#returns}

- `version` (`2`)：可序列化批处理引用的版本。
- `id` (`string`)：供应商的批处理标识符。
- `provider` (`string`)：批处理的供应商标识符。
- `status` (`'pending' | 'completed' | 'failed'`)：归一化后的初始批处理状态。
- `rawStatus?` (`string`)：供应商专属批处理状态（如果有）。
- `requestCounts?` (`{ total: number; pending: number; completed: number; failed: number }`)：供应商报告的各类请求数量。
- `error?` (`Experimental_BatchError`)：批处理失败时的错误详情。
- `createdAt?` (`string`)：创建时间戳（如果供应商提供）。
- `expiresAt?` (`string`)：过期时间戳（如果供应商提供）。
- `providerMetadata?` (`ProviderMetadata`)：批处理的供应商专属元数据。
- `warnings` (`Warning[]`)：启动批处理时返回的警告。

## 延伸阅读 {#ai-sdk-read-more}

- [experimental_getBatchStatus](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/get-batch-status/)：experimental_getBatchStatus 的 API 参考。
- [dynamicTool](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/dynamic-tool/)：用于创建类型未知的动态工具的辅助函数。
- [experimental_getBatchResults](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/get-batch-results/)：experimental_getBatchResults 的 API 参考。
- [experimental_cancelBatch](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/cancel-batch/)：experimental_cancelBatch 的 API 参考。
