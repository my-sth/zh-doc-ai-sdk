---
title: "编程 Agent"
slug: "docs/getting-started/coding-agents"
original: "https://ai-sdk.dev/docs/getting-started/coding-agents"
sourceHash: "e67b4afa321333f3922911c1dad9f4561cb6caeea3500d0e456f4ae2d738d9ea"
---

本页介绍如何在编程 Agent（例如 Claude Code、Codex、OpenCode、Cursor 或其他任何 AI 辅助开发环境）内工作时，充分发挥 AI SDK 的能力。

## 安装 AI SDK Skill {#install-the-ai-sdk-skill}

让编程 Agent 深入了解 AI SDK 的最快方式是安装官方 AI SDK Skill。Skill 是轻量级 Markdown 文件，可以按需将专门的指令加载到 Agent 的上下文中。这样，无须你特意解释，Agent 就能准确了解如何使用 SDK。

使用 `npx skills add` 安装 AI SDK Skill：

```bash
npx skills add vercel/ai
```

该命令将 Skill 安装到 Agent 专用的 skills 目录中（例如 `.claude/skills`、`.codex/skills`）。如果选择了多个 Agent，CLI 会创建符号链接（symlink），让每个 Agent 都能发现这个 Skill。使用 `-a` 直接指定 Agent，例如 `-a amp` 会将 Skill 安装到通用的 `.agents/skills` 目录。使用 `-y` 进行非交互式安装。

安装后，任何支持 [Agent Skills](https://agentskills.io) 格式的 Agent 在处理 AI SDK 任务时，都会自动发现并加载 AI SDK Skill。

Agent Skills 采用**渐进式披露**机制：Agent 启动时仅加载 Skill 的名称和描述，只有任务需要时才将完整指令加载到上下文中，从而保持 Agent 高效且专注。

## `node_modules` 中的文档和源代码 {#docs-and-source-code-in-node_modules}

安装 `ai` 软件包后，已经拥有了随软件包提供的完整 AI SDK 文档和源代码。它们保存在本地的 `node_modules` 中，编程 Agent 可以直接读取，无须访问网络。

如果尚未安装 `ai` 软件包，请先安装：

```bash
pnpm add ai
```

安装完成后，Agent 可以参考随软件包提供的源代码和文档，例如以下路径：

```
node_modules/ai/src/              # Full source code organized by module
node_modules/ai/docs/             # Official documentation with examples
```

这意味着 Agent 可以直接从已安装的软件包中查阅准确的 API 签名、实现和使用示例，确保始终使用项目中实际安装的 SDK 版本所对应的信息。

## 安装 DevTools {#install-devtools}

AI SDK DevTools 让你在开发期间全面了解 AI SDK 的调用情况。它可以捕获 LLM 请求、响应、工具调用、Token 用量及多步骤交互，并在本地 Web UI 中展示这些信息。

:::warning[实验性功能]
AI SDK DevTools 为实验性功能，仅供本地开发使用。请勿在生产环境中使用。
:::

安装 DevTools 软件包：

```bash
pnpm add @ai-sdk/devtools
```

### 注册集成 {#register-the-integration}

在全局注册 `DevToolsTelemetry`，使其捕获所有 AI SDK 调用：

```ts
import { registerTelemetry } from 'ai';
import { DevToolsTelemetry } from '@ai-sdk/devtools';

registerTelemetry(DevToolsTelemetry());
```

注册集成后，所有 AI SDK 调用将自动启用[遥测](/zh-doc-ai-sdk/docs/ai-sdk-core/telemetry/)：

```ts
import { generateText } from 'ai';

const result = await generateText({
  model: openai('gpt-6-astra'),
  prompt: 'What cities are in the United States?',
});
```

### 启动查看器 {#launch-the-viewer}

在独立的终端中启动 DevTools 查看器：

```bash
npx @ai-sdk/devtools@latest
```

打开 `http://localhost:4983`，实时查看 AI SDK 的交互情况。

## 检查工具调用与输出 {#inspecting-tool-calls-and-outputs}

DevTools 会捕获并展示每次调用的下列信息：

- **输入参数和提示词**——发送给 LLM 的完整输入
- **输出内容和工具调用**——生成的文本以及被调用的工具
- **Token 用量和耗时**——每个步骤的资源消耗和延迟
- **原始供应商数据**——完整的请求体和响应体数据

对于多步骤 Agent 交互，DevTools 将所有内容归类为**运行（run）**（一次完整的交互）与**步骤（step）**（其中每一次单独的 LLM 调用），便于准确追踪 Agent 做了什么以及为什么这样做。

在开发期间，还可以直接在代码中记录工具结果：

```ts
import { streamText, tool, isStepCount } from 'ai';
import { z } from 'zod';

const result = streamText({
  model,
  prompt: "What's the weather in New York in celsius?",
  tools: {
    weather: tool({
      description: 'Get the weather in a location (fahrenheit)',
      inputSchema: z.object({
        location: z.string().describe('The location to get the weather for'),
      }),
      execute: async ({ location }) => ({
        location,
        temperature: Math.round(Math.random() * (90 - 32) + 32),
      }),
    }),
  },
  stopWhen: isStepCount(5),
  onStepEnd: async ({ toolResults }) => {
    if (toolResults.length) {
      console.log(JSON.stringify(toolResults, null, 2));
    }
  },
});
```

每完成一个 LLM 步骤，都会触发 `onStepEnd` 回调，并将任何工具结果打印到终端，这样即使不打开 DevTools 界面，也能方便地快速调试。

DevTools 将所有 AI 交互存储到本地的 `.devtools/generations.json` 文件中。它还会自动将 `.devtools` 加入 `.gitignore`，防止将敏感交互数据提交至版本库。

## 接下来 {#where-to-next}

- 了解 [Agent Skills](https://agentskills.io/specification)，掌握完整的 Skill 格式。
- 阅读 [DevTools 参考文档](/zh-doc-ai-sdk/docs/ai-sdk-core/devtools/)，获取捕获数据及配置选项的完整列表。
- 探索[工具与工具调用](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)，构建能够执行现实世界操作的 Agent。
- 阅读 Cookbook 中的[为 Agent 添加 Skills](https://ai-sdk.dev/cookbook/guides/agent-skills) 指南，获取分步骤的集成教程。
- 参阅[面向编程 Agent 的 Vercel Token Pass](https://vercel.com/docs/ai-gateway/token-pass/coding-agents)，通过 AI Gateway 连接编程 Agent（例如 fx、Claude Code、Codex、Cline 或 OpenCode），使用精选开放权重模型的每月额度。
