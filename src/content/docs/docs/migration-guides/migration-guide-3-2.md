---
title: "将 AI SDK 3.1 迁移到 3.2"
slug: "docs/migration-guides/migration-guide-3-2"
original: "https://ai-sdk.dev/docs/migration-guides/migration-guide-3-2"
sourceHash: "1ef4b675662d045d3d072fc10c0e9a583df30f43701002e1221e4042bed89ddb"
---

有关该版本的更多信息，请查看 [AI SDK 3.2 发布博客](https://vercel.com/blog/introducing-vercel-ai-sdk-3-2)。

本指南将帮助你升级至 AI SDK 3.2：

- 实验性的 `StreamingReactResponse` 功能已移除。
- 多项功能已弃用。
- UI 框架集成已迁移至各自的 Node 模块。

## 升级 {#upgrading}

### AI SDK {#ai-sdk}

若要升级至 AI SDK 3.2 版本，请使用你偏好的包管理器运行以下命令：

```
pnpm add ai@3.2
```

## 已移除功能 {#removed-functionality}

实验性的 `StreamingReactResponse` 已移除。可以使用 [AI SDK RSC](/zh-doc-ai-sdk/docs/ai-sdk-rsc/overview/) 构建流式 UI。

## 已弃用功能 {#deprecated-functionality}

`nanoid` 导出已弃用，请改用 [`generateId`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-id/)。

## UI 包拆分 {#ui-package-separation}

AI SDK UI 支持多个框架：[React](https://react.dev/)、[Svelte](https://svelte.dev/)、[Vue.js](https://vuejs.org/) 和 [SolidJS](https://www.solidjs.com/)。

这些集成（React 和 RSC 除外）已迁移到独立的 Node 模块。需要按如下方式更新 import 和 require 语句：

- 将 `ai/svelte` 改为 `@ai-sdk/svelte`。
- 将 `ai/vue` 改为 `@ai-sdk/vue`。
- 将 `ai/solid` 改为 `@ai-sdk/solid`。

旧导出仍然可用，但将在未来版本中移除。

## 延伸阅读 {#ai-sdk-read-more}

- [迁移指南](/zh-doc-ai-sdk/docs/migration-guides/)：了解如何在 Vercel AI 版本之间升级。
- [版本管理](/zh-doc-ai-sdk/docs/migration-guides/versioning/)：了解 AI SDK 如何管理版本。
- [将 AI SDK 6.x 迁移到 7.0](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-7-0/)：了解如何将 AI SDK 6.x 升级到 7.0。
- [将 AI SDK 5.x 迁移到 6.0](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-6-0/)：了解如何将 AI SDK 5.x 升级到 6.0。
