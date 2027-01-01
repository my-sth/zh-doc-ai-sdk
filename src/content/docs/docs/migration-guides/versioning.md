---
title: "版本管理"
slug: "docs/migration-guides/versioning"
original: "https://ai-sdk.dev/docs/migration-guides/versioning"
sourceHash: "067d87f8abd4c0320ba2510e240132dd3af65911d0d1b18b34bc389172dcc946"
---

每个版本号遵循以下格式：`MAJOR.MINOR.PATCH`

- **主版本（Major）**：需要修改代码的破坏性 API 更新。
- **次版本（Minor）**：通过博客文章将新功能与改进汇总成公开版本，突出这些变更带来的优势。
- **补丁版本（Patch）**：新功能和 Bug 修复。

## API 稳定性 {#api-stability}

我们通过以下方式传达 API 的稳定程度：

### 稳定 API {#stable-apis}

不包含特殊前缀的 API 都被视为稳定且可用于生产环境。我们为稳定功能保持向后兼容，仅在发布主版本时引入破坏性变更。

### 实验性 API {#experimental-apis}

以 `experimental_` 或 `Experimental_` 为前缀的 API（例如 `experimental_generateImage()`）仍在开发中，可能在任何版本发生变化。为安全使用实验性 API：

1. 先在开发环境中测试，不要直接用于生产环境。
2. 升级前查看发布说明。
3. 为可能的代码更新提前做好准备。

如果使用实验性 API，请务必将 AI SDK 版本号严格锁定（避免使用 ^ 或 ~ 版本范围），以防意外的破坏性变更。

### 已弃用 API {#deprecated-apis}

标记为 `deprecated` 的 API 将在未来主版本中移除。可以等到主版本发布后再更新代码。处理弃用的方法：

1. 切换至推荐的替代 API。
2. 遵循迁移指南（随主版本同步发布）。

对于主版本，我们尽可能提供自动化 Codemod，帮助将代码迁移到新版本。

## 延伸阅读 {#ai-sdk-read-more}

- [将 AI SDK 5.x 迁移到 6.0](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-6-0/)：了解如何将 AI SDK 5.x 升级到 6.0。
- [将数据迁移到 AI SDK 5.0](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-5-0-data/)：了解如何将持久化消息和聊天数据从 AI SDK 4.x 迁移到 5.0。
- [将 AI SDK 4.x 迁移到 5.0](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-5-0/)：了解如何将 AI SDK 4.x 升级到 5.0。
- [将 AI SDK 4.1 升级到 4.2](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-4-2/)：了解如何将 AI SDK 4.1 升级到 4.2。
