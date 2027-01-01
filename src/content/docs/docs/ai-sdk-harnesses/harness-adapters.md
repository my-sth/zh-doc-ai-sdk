---
title: "Harness 适配器"
slug: "docs/ai-sdk-harnesses/harness-adapters"
original: "https://ai-sdk.dev/docs/ai-sdk-harnesses/harness-adapters"
sourceHash: "b89411097dac6f16579ecfdc1aaf71dd441c1266506fd0cff084ac7ad1e801b6"
---

Harness 适配器将 `HarnessAgent` 连接到特定 Agent 运行时。它们相当于 Harness 领域中的 AI SDK 模型供应商：每个适配器封装一个运行时，并将运行时的会话、流事件、工具、用量、生命周期状态和配置统一为 Harness 契约所规定的形式。

## AI SDK Harness 适配器 {#ai-sdk-harness-adapters}

### HarnessV2 适配器 {#harnessv2-adapters}

这些适配器实现了当前的 `HarnessV2` 规范，支持原生持久化执行、运行中引导（steering）、细粒度会话控制以及统一的审批策略：

- [AI SDK](https://ai-sdk.dev/providers/ai-sdk-harnesses/ai-sdk)（`@ai-sdk/harness-ai-sdk`）
- [Claude Code](https://ai-sdk.dev/providers/ai-sdk-harnesses/claude-code)（`@ai-sdk/harness-claude-code`）
- [Codex](https://ai-sdk.dev/providers/ai-sdk-harnesses/codex)（`@ai-sdk/harness-codex`）
- [fx](https://ai-sdk.dev/providers/ai-sdk-harnesses/fx)（`@ai-sdk/harness-fx`）
- [OpenCode](https://ai-sdk.dev/providers/ai-sdk-harnesses/opencode)（`@ai-sdk/harness-opencode`）
- [Pi](https://ai-sdk.dev/providers/ai-sdk-harnesses/pi)（`@ai-sdk/harness-pi`）

### HarnessV1 适配器 {#harnessv1-adapters}

以下适配器仍使用旧版 `HarnessV1` 规范，并将很快迁移到 `HarnessV2`。关于 V1 与 V2 适配器的使用差异，请参见[从 V1 迁移至 V2](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/migrating-from-v1-to-v2/)。

- [Cline](https://ai-sdk.dev/providers/ai-sdk-harnesses/cline)（`@ai-sdk/harness-cline`）
- [Cursor](https://ai-sdk.dev/providers/ai-sdk-harnesses/cursor)（`@ai-sdk/harness-cursor`）
- [Deep Agents](https://ai-sdk.dev/providers/ai-sdk-harnesses/deepagents)（`@ai-sdk/harness-deepagents`）
- [GitHub Copilot](https://ai-sdk.dev/providers/ai-sdk-harnesses/github-copilot)（`@ai-sdk/harness-github-copilot`）
- [Grok Build](https://ai-sdk.dev/providers/ai-sdk-harnesses/grok-build)（`@ai-sdk/harness-grok-build`）

### 即将支持 {#coming-soon}

- Amp（`@ai-sdk/harness-amp`）
- Goose（`@ai-sdk/harness-goose`）
- Mastra（`@ai-sdk/harness-mastra`）

## 适配器能力 {#adapter-capabilities}

| 适配器 | 运行时位置 | 持久化执行 | 运行中引导 | 结构化输出 | 图片输入 |
| --- | --- | --- | --- | --- | --- |
| [AI SDK](https://ai-sdk.dev/providers/ai-sdk-harnesses/ai-sdk) | 宿主进程或浏览器 | ✓ | ✓ | ✓ | ✓ |
| [Claude Code](https://ai-sdk.dev/providers/ai-sdk-harnesses/claude-code) | 沙箱 CLI | ✓ | ✓ | ✓ | ✓ |
| [Codex](https://ai-sdk.dev/providers/ai-sdk-harnesses/codex) | 沙箱 CLI | ✓ | ✓ | ✓ | ✓ |
| [fx](https://ai-sdk.dev/providers/ai-sdk-harnesses/fx) | 宿主进程或浏览器 | ✓ | ✓ | ✓ | ✓ |
| [OpenCode](https://ai-sdk.dev/providers/ai-sdk-harnesses/opencode) | 宿主进程 | ✓ | ✓ | ✗ | ✓ |
| [Pi](https://ai-sdk.dev/providers/ai-sdk-harnesses/pi) | 宿主进程 | ✓ | ✓ | ✗ | ✓ |
| [Cline](https://ai-sdk.dev/providers/ai-sdk-harnesses/cline) | 宿主进程 | ✗ | ✗ | ✓ | ✓ |
| [Cursor](https://ai-sdk.dev/providers/ai-sdk-harnesses/cursor) | 通过 ACP 接入的沙箱 | ✗ | ✗ | ✗ | ✓ |
| [Deep Agents](https://ai-sdk.dev/providers/ai-sdk-harnesses/deepagents) | 沙箱桥接 | ✗ | ✗ | ✓ | ✓ |
| [GitHub Copilot](https://ai-sdk.dev/providers/ai-sdk-harnesses/github-copilot) | 通过 ACP 接入的沙箱 | ✗ | ✗ | ✗ | ✓ |
| [Grok Build](https://ai-sdk.dev/providers/ai-sdk-harnesses/grok-build) | 通过 ACP 接入的沙箱 | ✗ | ✗ | ✗ | ✓ |

---

## 延伸阅读 {#ai-sdk-read-more}

- [UI](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/ui/)：在 Next.js 中将支持持久化运行的 AI SDK Harness 与 `useChat` 搭配使用。
- [终端 UI](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/terminal-ui/)：将 `@ai-sdk/tui` 与 HarnessAgent 搭配使用。
- [从 V1 迁移至 V2](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/migrating-from-v1-to-v2/)：将 HarnessAgent 应用从 V1 API 升级至支持持久化运行的 V2 API。
- [概述](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/overview/)：了解 AI SDK Harness 是什么，以及它们在 AI SDK 中的定位。
