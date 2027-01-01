---
title: "将 AI SDK 3.2 迁移到 3.3"
slug: "docs/migration-guides/migration-guide-3-3"
original: "https://ai-sdk.dev/docs/migration-guides/migration-guide-3-3"
sourceHash: "5a6e6e1d7602f8fd93c548f039cdcde7d2226e860be133e50c60b848b1b2eb81"
---

有关该版本的更多信息，请查看 [AI SDK 3.3 发布博客](https://vercel.com/blog/vercel-ai-sdk-3-3)。

该版本没有破坏性变更。

以下变更日志包含 3.2.x 系列中的全部修改，为 AI SDK 及相关库引入了显著改进和新功能：

## 新功能 {#new-features}

### OpenTelemetry 支持 {#opentelemetry-support}

- 为所有 [AI SDK Core 函数](/zh-doc-ai-sdk/docs/ai-sdk-core/overview/#ai-sdk-core-functions)添加实验性 [OpenTelemetry 支持](/zh-doc-ai-sdk/docs/ai-sdk-core/telemetry/)，实现更好的可观测性和追踪能力。

### AI SDK UI 改进 {#ai-sdk-ui-improvements}

- 引入实验性 **`useObject`** Hook（用于 React），可与后端的 **`streamObject`** 配合，实现结构化数据的无缝流式传输。
- 增强 **`useChat`**，加入对附件及流式工具调用的实验性支持，提供更灵活的聊天功能。
- 修复 **`useChat`**，防止空提交，确保仅处理用户有意提供的输入，提升交互质量。
- 修复 **`useChat`** 的 **`reload`** 函数，现在可以正确发送 data、body 和 headers。
- 为 **`useAssistant`** 实现 **`setThreadId`** 辅助函数，简化线程管理。
- 为 **`useChat`** 和 **`useCompletion`** 编写流数据协议文档，开发者可以将这些函数与任意后端配合使用。流数据协议还支持将 **`streamText`** 与自定义前端配合使用。
- 增加自定义 fetch 函数及请求体定制支持，对 API 交互提供更细致的控制。
- 为 **`useChat`** Hook 添加 **`onFinish`**，用于获取 token 用量和结束原因。

### Core 增强 {#core-enhancements}

- 实现发送自定义请求标头的支持，便于定制 API 请求。
- 在原有 Zod 支持之外，增加原始 JSON schema 支持，为 schema 和数据验证提供更多选择。
- 为 **`embed`** 和 **`embedMany`** 函数引入用量信息，以了解 token 用量。
- 新增 **`stopSequences`** 和 **`topK`** 等设置，支持更精细地控制文本生成。
- 允许在 **`generateText`** 中获取所有步骤的信息，包括中间工具调用及结果。

### 新供应商 {#new-providers}

- [AWS Bedrock 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/amazon-bedrock)。

### 供应商改进 {#provider-improvements}

- 对 Anthropic、Google、Azure 和 OpenAI 等既有供应商进行了多项改进和漏洞修复。
- 升级 LangChain 适配器，支持 StreamEvent v2，并引入 **`toDataStreamResponse`** 函数，能够将 LangChain 输出流转换为数据流响应。
- 为 OpenAI 供应商添加旧版函数调用支持。
- 更新 Mistral AI 供应商，修复并改进工具调用支持。

### 扩展 UI 框架支持 {#ui-framework-support-expansion}

- SolidJS：更新 **`useChat`** 和 **`useCompletion`**，使其功能与 React 实现保持一致。
- Vue.js：引入 **`useAssistant`** Hook。
- Vue.js / Nuxt：[更新示例](https://github.com/vercel/ai/tree/main/examples/nuxt-openai)，展示最新功能和最佳实践。
- Svelte：为 **`useChat`** 添加工具调用支持。

## 修复与改进 {#fixes-and-improvements}

- 解决了 SDK 各个组件中的多个问题，包括竞态条件、错误处理及状态管理。

## 延伸阅读 {#ai-sdk-read-more}

- [将 AI SDK 3.0 迁移到 3.1](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-3-1/)：了解如何将 AI SDK 3.0 升级到 3.1。
- [迁移指南](/zh-doc-ai-sdk/docs/migration-guides/)：了解如何在 Vercel AI 版本之间升级。
- [版本管理](/zh-doc-ai-sdk/docs/migration-guides/versioning/)：了解 AI SDK 如何管理版本。
- [将 AI SDK 6.x 迁移到 7.0](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-7-0/)：了解如何将 AI SDK 6.x 升级到 7.0。
