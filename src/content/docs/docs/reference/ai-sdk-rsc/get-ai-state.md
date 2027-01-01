---
title: "getAIState"
slug: "docs/reference/ai-sdk-rsc/get-ai-state"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-rsc/get-ai-state"
sourceHash: "3059b5e353bc5371c9b932d363e8a28c88cdb7511944434a23e6cb761e604c29"
---

AI SDK RSC 目前处于实验阶段。我们建议在生产环境中使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移到 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。

获取当前 AI 状态。

## 导入 {#import}

```
import { getAIState } from "@ai-sdk/rsc"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `key?` (`string`): 如果 AI 状态是对象，则返回其中指定键的值。

### 返回值 {#returns}

AI 状态。

## 示例 {#examples}

- [了解如何在 Next.js 中渲染语言模型发起工具调用期间的 React 组件](https://ai-sdk.dev/examples/next-app/tools/render-interface-during-tool-call)

## 延伸阅读 {#ai-sdk-read-more}

- [useAIState](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-ai-state/)：AI SDK RSC 中 useAIState 函数的参考。
- [useActions](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-actions/)：AI SDK RSC 中 useActions 函数的参考。
- [useUIState](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-ui-state/)：AI SDK RSC 中 useUIState 函数的参考。
- [useStreamableValue](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-streamable-value/)：AI SDK RSC 中 useStreamableValue 函数的参考。
