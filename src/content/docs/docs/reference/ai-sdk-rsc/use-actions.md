---
title: "useActions"
slug: "docs/reference/ai-sdk-rsc/use-actions"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-rsc/use-actions"
sourceHash: "35f69a1d8d4c48662a5eb4b46240b332601f6d10fdf418d5edee5be1a4c45e8e"
---

AI SDK RSC 目前处于实验阶段。我们建议在生产环境中使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移到 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。

此 Hook 帮助你从客户端访问 Server Action，特别适合构建需要用户与服务器交互的界面。

必须通过此 Hook 访问 Server Action，因为当它们通过上下文传递时会被修补。直接访问它们可能导致[无法找到客户端组件错误](/zh-doc-ai-sdk/docs/troubleshooting/server-actions-in-client-components/)。

## 导入 {#import}

```
import { useActions } from "@ai-sdk/rsc"
```

## API 签名 {#api-signature}

### 返回值 {#returns}

`Record<string, Action>`，即 Server Action 的字典。

## 示例 {#examples}

- [了解如何在 Next.js 中管理 AI 和 UI 状态](https://ai-sdk.dev/examples/next-app/state-management/ai-ui-states)
- [了解如何在 Next.js 中使用语言模型路由 React 组件](https://ai-sdk.dev/examples/next-app/interface/route-components)

## 延伸阅读 {#ai-sdk-read-more}

- [useStreamableValue](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-streamable-value/)：AI SDK RSC 中 useStreamableValue 函数的参考。
- [render（已移除）](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/render/)：AI SDK RSC 中 render 函数的参考。
- [AI SDK RSC](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/)：AI SDK RSC 的参考文档。
- [streamUI](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/)：AI SDK RSC 中 streamUI 函数的参考。
