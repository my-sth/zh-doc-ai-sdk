---
title: "useStreamableValue"
slug: "docs/reference/ai-sdk-rsc/use-streamable-value"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-rsc/use-streamable-value"
sourceHash: "dd448df239763d22fde583ae9c1314571ee90ca6d81343ea6e780377e7c20db1"
---

AI SDK RSC 目前处于实验阶段。我们建议在生产环境中使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移到 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。

此 React Hook 接受使用 [`createStreamableValue`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-value/) 创建的可流式传输的值，并返回当前值、错误和等待状态。

## 导入 {#import}

```
import { useStreamableValue } from "@ai-sdk/rsc"
```

## 示例 {#example}

适合消费从组件 props 接收到的可流式传输的值。

```tsx
function MyComponent({ streamableValue }) {
  const [data, error, pending] = useStreamableValue(streamableValue);

  if (pending) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return <div>Data: {data}</div>;
}
```

## API 签名 {#api-signature}

### 参数 {#parameters}

接受使用 `createStreamableValue` 创建的可流式传输的值。

### 返回值 {#returns}

返回一个数组：第一个元素包含数据，第二个元素包含流式传输过程中任意时刻抛出的错误（如果有），第三个元素为布尔值，表示该值是否仍处于等待状态。

## 延伸阅读 {#ai-sdk-read-more}

- [AI SDK RSC](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/)：AI SDK RSC 的参考文档。
- [streamUI](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/)：AI SDK RSC 中 streamUI 函数的参考。
- [createAI](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-ai/)：AI SDK RSC 中 createAI 函数的参考。
- [createStreamableUI](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-ui/)：AI SDK RSC 中 createStreamableUI 函数的参考。
