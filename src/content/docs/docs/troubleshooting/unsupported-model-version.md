---
title: "不受支持的模型版本错误"
slug: "docs/troubleshooting/unsupported-model-version"
original: "https://ai-sdk.dev/docs/troubleshooting/unsupported-model-version"
sourceHash: "1bdb432cbfca5fba64db56d6d0ec573f54c46e879adde5c816a41c12e5996a44"
---

## 问题 {#issue}

迁移到 AI SDK 5 时，可能遇到提示模型使用了不受支持版本的错误：

```
AI_UnsupportedModelVersionError: Unsupported model version v1 for provider "ollama.chat" and model "gamma3:4b".
AI SDK 5 only supports models that implement specification version "v2".
```

发生此错误是因为你使用的供应商包版本实现的是较旧的（v1）模型规范。

## 背景 {#background}

AI SDK 5 要求所有供应商包实现 "v2" 版本的规范。升级到 AI SDK 5 却没有将供应商包更新至兼容版本时，这些包仍会使用旧的 "v1" 规范，导致此错误。

## 解决方案 {#solution}

### 将供应商包更新至 AI SDK 5 兼容版本 {#update-provider-packages-to-ai-sdk-5-compatible-versions}

将所有 `@ai-sdk/*` 供应商包更新至兼容版本 `2.0.0` 或更高版本。这些版本实现了 AI SDK 5 所需的 v2 规范。

```bash
pnpm install ai@latest @ai-sdk/openai@latest @ai-sdk/anthropic@latest
```

为了兼容 AI SDK 5，你需要：

- `ai` 包：`5.0.0` 或更高版本
- `@ai-sdk/*` 包：`2.0.0` 或更高版本（例如 `@ai-sdk/openai`、`@ai-sdk/anthropic`、`@ai-sdk/google`）
- `@ai-sdk/provider` 包：`2.0.0` 或更高版本
- `zod` 包：`4.1.8` 或更高版本

### 检查供应商兼容性 {#check-provider-compatibility}

如果使用第三方或自定义供应商，请验证它已更新以支持 AI SDK 5。并非所有供应商都已经提供兼容 v2 的版本。

要检查供应商是否支持 AI SDK 5：

1. 检查供应商的 package.json，确认 `@ai-sdk/provider` peer dependency 的版本为 `2.0.0` 或更高
2. 查阅供应商的变更日志或迁移指南
3. 查看供应商仓库中对 AI SDK 5 的支持情况

有关迁移到 AI SDK 5 的更多信息，请参阅 [AI SDK 5.0 迁移指南](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-5-0/)。

## 延伸阅读 {#ai-sdk-read-more}

- [缺少工具结果错误](/zh-doc-ai-sdk/docs/troubleshooting/missing-tool-results-error/)：如何修复使用 AI SDK 时的 "Tool results are missing for tool calls" 错误。
- [存储消息时提示词缓存未命中](/zh-doc-ai-sdk/docs/troubleshooting/prompt-cache-misses-with-stored-messages/)：如何修复从不保留 JSON 对象键顺序的数据库加载对话历史时的提示词缓存未命中。
- [Model 无法赋值给类型 LanguageModelV1](/zh-doc-ai-sdk/docs/troubleshooting/model-is-not-assignable-to-type/)：排查模型不兼容的错误。
- [TypeScript 错误：找不到命名空间 JSX](/zh-doc-ai-sdk/docs/troubleshooting/typescript-cannot-find-namespace-jsx/)：排查 TypeScript 与 JSX 相关错误。
