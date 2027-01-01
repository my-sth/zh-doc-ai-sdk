---
title: "createStreamableValue"
slug: "docs/reference/ai-sdk-rsc/create-streamable-value"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-rsc/create-streamable-value"
sourceHash: "4e136ddd5c582b926975dc1e97d97574247026abd4d5c7eabfc8f4f7fe8bcabd"
---

AI SDK RSC 目前处于实验阶段。我们建议在生产环境中使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移到 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。

创建从服务器向客户端发送值的流。值可以是任何可序列化的数据。

## 导入 {#import}

```
import { createStreamableValue } from "@ai-sdk/rsc"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `value` (`any`): RSC 支持的任意数据，例如 JSON。

### 返回值 {#returns}

- `value` (`StreamableValue`): 可流式传输的值。可从 Server Action 返回并由客户端接收。使用 `readStreamableValue` 或 `useStreamableValue` API 读取流式传输的值。

### 方法 {#methods}

- `update` (`(value: T) => StreamableValueWrapper`): 使用新值更新当前值。
- `append` (`(value: T) => StreamableValueWrapper`): 将增量字符串追加到当前值。要求当前可流式传输的值为字符串。
- `done` (`(value?: T) => StreamableValueWrapper`): 将值标记为已完成。既可不带参数调用，也可传入新值作为最终状态。调用后，不能再更新值或追加内容。一定要调用此方法，否则响应会一直处于加载状态。
- `error` (`(error: any) => StreamableValueWrapper`): 表示值流发生错误。当客户端通过 `readStreamableValue` 或 `useStreamableValue` 消费流时，会抛出该错误。

## 延伸阅读 {#ai-sdk-read-more}

- [getAIState](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/get-ai-state/)：AI SDK RSC 中 getAIState 函数的参考。
- [getMutableAIState](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/get-mutable-ai-state/)：AI SDK RSC 中 getMutableAIState 函数的参考。
- [useAIState](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-ai-state/)：AI SDK RSC 中 useAIState 函数的参考。
- [useActions](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-actions/)：AI SDK RSC 中 useActions 函数的参考。
