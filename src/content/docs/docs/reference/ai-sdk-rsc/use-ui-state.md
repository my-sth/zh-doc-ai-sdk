---
title: "useUIState"
slug: "docs/reference/ai-sdk-rsc/use-ui-state"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-rsc/use-ui-state"
sourceHash: "412ece478bcc95997ae6fe474e9257d4c3ad2600139a072c1069efe1884ab418"
---

AI SDK RSC 目前处于实验阶段。我们建议在生产环境中使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移到 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。

此 Hook 用于读取和更新 UI 状态。该状态位于客户端，可以包含函数、React 节点及其他数据。UIState 是 AI 状态的视觉表示。

## 导入 {#import}

```
import { useUIState } from "@ai-sdk/rsc"
```

## API 签名 {#api-signature}

### 返回值 {#returns}

与 useState 类似，返回一个数组，第一个元素是当前 UI 状态，第二个元素是更新状态的函数。

## 示例 {#examples}

- [了解如何在 Next.js 中管理 AI 和 UI 状态](https://ai-sdk.dev/examples/next-app/state-management/ai-ui-states)

## 延伸阅读 {#ai-sdk-read-more}

- [render（已移除）](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/render/)：AI SDK RSC 中 render 函数的参考。
- [AI SDK RSC](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/)：AI SDK RSC 的参考文档。
- [streamUI](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/)：AI SDK RSC 中 streamUI 函数的参考。
- [createAI](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-ai/)：AI SDK RSC 中 createAI 函数的参考。
