---
title: "experimental_cancelBatch"
slug: "docs/reference/ai-sdk-core/cancel-batch"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/cancel-batch"
sourceHash: "acec7038e1ad37407b0cc73ff8bffa6fba4ff275a15d651fd7ccada6f81f8547"
---

批处理功能处于实验阶段，API 可能会在补丁版本中发生变化。

请求取消异步批次。调用成功意味着供应商已接受取消请求，而不代表取消已经完成。关于批次生命周期的完整指南，请参阅[批处理](/zh-doc-ai-sdk/docs/ai-sdk-core/batch/)。

```ts
import { experimental_cancelBatch as cancelBatch } from 'ai';

const result = await cancelBatch({
  provider,
  batch,
});

console.log(result.providerMetadata);
```

## 导入 {#import}

```
import { experimental_cancelBatch } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `provider?`（`Experimental_BatchProvider`）：用于访问批次的供应商。默认为全局供应商；如果未配置全局供应商，则使用 AI Gateway。
- `batch`（`Experimental_BatchReference`）：experimental_startBatch 返回的可序列化引用。
- `providerOptions?`（`ProviderOptions`）：取消请求的额外供应商专用选项。
- `abortSignal?`（`AbortSignal`）：可选的中止信号，用于取消 API 请求。
- `timeout?`（`number | { totalMs?: number }`）：取消请求允许的最长时间。
- `headers?`（`Record<string, string | undefined>`）：请求的额外 HTTP 请求头。

### 返回值 {#returns}

- `providerMetadata?`（`ProviderMetadata`）：取消响应中的供应商专用元数据。

如果供应商不支持取消批次，调用此函数会抛出 `UnsupportedFunctionalityError`。

## 延伸阅读 {#ai-sdk-read-more}

- [createMCPClient](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-mcp-client/)：创建用于连接 MCP 服务器的客户端。
- [experimental_getRealtimeToolDefinitions](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/get-realtime-tool-definitions/)：experimental_getRealtimeToolDefinitions 的 API 参考。
- [toolSearch](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool-search/)：搜索延迟加载的工具并按需加载其定义，以供直接调用或代码模式使用。
- [experimental_listBatches](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/list-batches/)：experimental_listBatches 的 API 参考。
