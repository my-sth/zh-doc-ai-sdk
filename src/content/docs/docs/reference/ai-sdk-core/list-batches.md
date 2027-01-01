---
title: "experimental_listBatches"
slug: "docs/reference/ai-sdk-core/list-batches"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/list-batches"
sourceHash: "04dd239ed29d0a6f32256cc174685b1d5104b826792fd7056377474f1d83af89"
---

批处理支持是一项实验性功能，API 可能在补丁版本中发生变化。

分页列出异步批处理任务及其最新的标准化状态。有关批处理完整生命周期的指南，请参阅[批处理](/zh-doc-ai-sdk/docs/ai-sdk-core/batch/)。

```ts
import { experimental_listBatches as listBatches } from 'ai';

const page = await listBatches({
  provider,
  limit: 20,
  cursor,
});

console.log(page.batches, page.nextCursor);
```

## 导入 {#import}

```
import { experimental_listBatches } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `provider?` (`Experimental_BatchProvider`)：要列出批处理任务的供应商。默认使用全局供应商；如果未配置全局供应商，则使用 AI Gateway。
- `limit?` (`number`)：当前页返回的批处理任务数量上限。
- `cursor?` (`string`)：上一次列表查询返回的 nextCursor（不透明游标）。
- `providerOptions?` (`ProviderOptions`)：用于列出批处理任务的附加供应商专属选项。
- `maxRetries?` (`number`)：列出批处理任务的最大重试次数。设为 0 可禁用重试。默认值：2。
- `abortSignal?` (`AbortSignal`)：用于取消请求的可选中止信号。
- `timeout?` (`number | { totalMs?: number }`)：列表查询请求允许的最长时间。
- `headers?` (`Record<string, string | undefined>`)：请求的附加 HTTP 标头。

### 返回值 {#returns}

- `batches` (`Array<Experimental_Batch>`)：当前页的批处理任务。每一项包含可序列化的批处理任务引用及其最新的标准化状态。
- `nextCursor?` (`string`)：获取下一页时传给 cursor 的不透明游标。没有更多批处理任务时省略。
- `providerMetadata?` (`ProviderMetadata`)：此次列表查询的供应商专属元数据。

如果对不支持列出批处理任务的供应商调用此函数，会抛出 `UnsupportedFunctionalityError`。
