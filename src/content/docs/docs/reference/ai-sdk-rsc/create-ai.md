---
title: "createAI"
slug: "docs/reference/ai-sdk-rsc/create-ai"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-rsc/create-ai"
sourceHash: "6b746f5a5aaa8c33ce6c87a0c8bd5ca914a006ecfce7419f398e51fa0ad9c505"
---

AI SDK RSC 目前处于实验阶段。我们建议在生产环境中使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移到 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。

创建客户端与服务器间的上下文 Provider，用于包裹应用组件树中的部分内容，轻松管理应用的 UI 状态和 AI 状态。

## 导入 {#import}

```
import { createAI } from "@ai-sdk/rsc"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `actions` (`Record<string, Action>`): 可从客户端调用的服务器端 Action。
- <span id="initial-ai-state"></span>`initialAIState` (`any`): 客户端要使用的初始 AI 状态。
- `initialUIState` (`any`): 客户端要使用的初始 UI 状态。
- <span id="on-get-ui-state"></span>`onGetUIState` (`() => Promise<UIState | undefined>`): 在 SSR 期间调用，用于比较和更新 UI 状态。
- <span id="on-set-ai-state"></span>`onSetAIState` (`(Event) => void`): 每当 Action 中的可变 AI 状态调用 update() 或 done() 时触发，以便安全地将 AI 状态存入数据库。
  - `Event`
    - `state` (`AIState`): 更新后的 AI 状态。
    - `done` (`boolean`): AI 状态更新是否已完成。

### 返回值 {#returns}

返回 `<AI/>` 上下文 Provider。

## 示例 {#examples}

- [了解如何在 Next.js 中管理 AI 和 UI 状态](https://ai-sdk.dev/examples/next-app/state-management/ai-ui-states)
- [了解如何在 Next.js 中持久化和恢复 UI/AI 状态](https://ai-sdk.dev/examples/next-app/state-management/save-and-restore-states)

## 延伸阅读 {#ai-sdk-read-more}

- [createStreamableValue](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-value/)：AI SDK RSC 中 createStreamableValue 函数的参考。
- [readStreamableValue](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/read-streamable-value/)：AI SDK RSC 中 readStreamableValue 函数的参考。
- [getAIState](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/get-ai-state/)：AI SDK RSC 中 getAIState 函数的参考。
- [getMutableAIState](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/get-mutable-ai-state/)：AI SDK RSC 中 getMutableAIState 函数的参考。
