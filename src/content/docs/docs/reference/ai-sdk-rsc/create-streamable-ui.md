---
title: "createStreamableUI"
slug: "docs/reference/ai-sdk-rsc/create-streamable-ui"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-rsc/create-streamable-ui"
sourceHash: "8dd90274a1fe1f1ef0da7b0d0de9b66b4588f53ae2b47239f19f52fba4c97629"
---

AI SDK RSC 目前处于实验阶段。我们建议在生产环境中使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移到 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。

创建从服务器向客户端发送 UI 的流。在客户端，可以像普通 React 节点一样渲染它。

## 导入 {#import}

```
import { createStreamableUI } from "@ai-sdk/rsc"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `initialValue?` (`ReactNode`): 可流式传输 UI 的初始值。

### 返回值 {#returns}

- `value` (`ReactNode`): 可流式传输 UI 的值。可从 Server Action 返回并由客户端接收。

### 方法 {#methods}

- `update` (`(ReactNode) => void`): 更新当前 UI 节点。接受一个新 UI 节点，并替换原节点。
- `append` (`(ReactNode) => void`): 将新的 UI 节点追加到原节点末尾。追加新节点后，先前的 UI 节点便不能再更新。
- <span id="done"></span>`done` (`(ReactNode | null) => void`): 将 UI 节点标记为已完成并关闭流。调用后，不能再更新或追加 UI 节点。一定要调用此方法，否则响应会一直处于加载状态。
- `error` (`(any) => StreamableUIWrapper`): 表示 UI 流发生错误。该错误会在客户端抛出，并由最近的错误边界组件捕获。

## 示例 {#examples}

- [在工具调用期间渲染 React 组件](https://ai-sdk.dev/examples/next-app/tools/render-interface-during-tool-call)

## 延伸阅读 {#ai-sdk-read-more}

- [readStreamableValue](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/read-streamable-value/)：AI SDK RSC 中 readStreamableValue 函数的参考。
- [getAIState](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/get-ai-state/)：AI SDK RSC 中 getAIState 函数的参考。
- [getMutableAIState](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/get-mutable-ai-state/)：AI SDK RSC 中 getMutableAIState 函数的参考。
- [useAIState](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-ai-state/)：AI SDK RSC 中 useAIState 函数的参考。
