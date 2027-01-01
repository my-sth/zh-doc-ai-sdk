---
title: "getMutableAIState"
slug: "docs/reference/ai-sdk-rsc/get-mutable-ai-state"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-rsc/get-mutable-ai-state"
sourceHash: "58028a4fcda452741f52f208ed2c802d3e9f0dce378d04b8dbf621843708b115"
---

AI SDK RSC 目前处于实验阶段。我们建议在生产环境中使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移到 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。

获取 AI 状态的可变副本。可以用它在服务器上更新状态。

## 导入 {#import}

```
import { getMutableAIState } from "@ai-sdk/rsc"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `key?` (`string`): 如果 AI 状态是对象，则返回其中指定键的值。

### 返回值 {#returns}

可变的 AI 状态。

### 方法 {#methods}

- `update` (`(newState: any) => void`): 使用新状态更新 AI 状态。
- `done` (`(newState: any) => void`): 使用新状态更新 AI 状态，将其标记为已完成并关闭流。

## 示例 {#examples}

- [了解如何在 Next.js 中持久化和恢复 AI 与 UI 状态](https://ai-sdk.dev/examples/next-app/state-management/save-and-restore-states)

## 延伸阅读 {#ai-sdk-read-more}

- [useActions](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-actions/)：AI SDK RSC 中 useActions 函数的参考。
- [useUIState](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-ui-state/)：AI SDK RSC 中 useUIState 函数的参考。
- [useStreamableValue](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-streamable-value/)：AI SDK RSC 中 useStreamableValue 函数的参考。
- [render（已移除）](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/render/)：AI SDK RSC 中 render 函数的参考。
