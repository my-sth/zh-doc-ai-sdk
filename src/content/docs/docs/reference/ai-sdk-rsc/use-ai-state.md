---
title: "useAIState"
slug: "docs/reference/ai-sdk-rsc/use-ai-state"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-rsc/use-ai-state"
sourceHash: "f788d305b9df7b438c0c90e530b3e758bd8623585a8ee9ea378b0a819de871af"
---

AI SDK RSC 目前处于实验阶段。我们建议在生产环境中使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移到 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。

此 Hook 用于读取和更新 AI 状态。同一个 `<AI/>` Provider 下的所有 `useAIState` Hook 全局共享 AI 状态。

AI 状态用于包含与 AI 模型共享的上下文和信息，例如系统消息、函数响应及其他相关数据。

## 导入 {#import}

```
import { useAIState } from "@ai-sdk/rsc"
```

## API 签名 {#api-signature}

### 返回值 {#returns}

与 useState 类似，返回一个数组，第一个元素是当前 AI 状态，第二个元素是更新状态的函数。

## 延伸阅读 {#ai-sdk-read-more}

- [useUIState](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-ui-state/)：AI SDK RSC 中 useUIState 函数的参考。
- [useStreamableValue](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-streamable-value/)：AI SDK RSC 中 useStreamableValue 函数的参考。
- [render（已移除）](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/render/)：AI SDK RSC 中 render 函数的参考。
- [AI SDK RSC](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/)：AI SDK RSC 的参考文档。
