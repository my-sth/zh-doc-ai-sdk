---
title: "experimental_getBatchStatus"
slug: "docs/reference/ai-sdk-core/get-batch-status"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/get-batch-status"
sourceHash: "8259233a4147232ff3c511f77b23f32fd7de00b13fec86774a50f1afb2d83e91"
---

批处理支持是一项实验性功能，API 可能在补丁版本中发生变化。

获取异步批处理的最新状态。有关批处理生命周期的完整指南，请参阅[批处理](/zh-doc-ai-sdk/docs/ai-sdk-core/batch/)。

```ts
import { anthropic } from '@ai-sdk/anthropic';
import { experimental_getBatchStatus as getBatchStatus } from 'ai';

const status = await getBatchStatus({
  provider: anthropic,
  batch,
});

console.log(status.status, status.requestCounts);
```

## 导入 {#import}

```
import { experimental_getBatchStatus } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `provider?` (`Experimental_BatchProvider`): 用于访问批处理的供应商。默认使用全局供应商；如果未配置全局供应商，则使用 AI Gateway。
- `batch` (`Experimental_BatchReference`): `experimental_startBatch` 返回的可序列化引用。
- `providerOptions?` (`ProviderOptions`): 获取状态时使用的额外供应商专属选项。
- `maxRetries?` (`number`): 获取状态的最大重试次数。设置为 0 可禁用重试。默认值：2。
- `abortSignal?` (`AbortSignal`): 可选的中止信号，用于取消请求。
- `timeout?` (`number | { totalMs?: number }`): 状态查询请求所允许的最长时间。
- `headers?` (`Record<string, string | undefined>`): 请求的额外 HTTP 请求头。

### 返回值 {#returns}

- `status` (`'pending' | 'completed' | 'failed'`): 最新的规范化批处理状态。
- `rawStatus?` (`string`): 供应商专属的批处理状态（如有）。
- `requestCounts?` (`{ total: number; pending: number; completed: number; failed: number }`): 供应商报告的请求数量统计。
- `error?` (`Experimental_BatchError`): 批处理失败时的错误详情。
- `createdAt?` (`string`): 创建时间戳（如果供应商提供）。
- `expiresAt?` (`string`): 过期时间戳（如果供应商提供）。
- `providerMetadata?` (`ProviderMetadata`): 此批处理专属的供应商元数据。
