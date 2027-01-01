---
title: "eve"
slug: "docs/agents/eve"
original: "https://ai-sdk.dev/docs/agents/eve"
sourceHash: "d9a09326bb7258c4454768fcfa35cb28237280f0478490383322b010b150ad97"
---

[eve](https://eve.dev) 是一个面向持久、长时间任务的开源 Agent 框架。它支持构建、治理及持续演进可扩展的企业级 Agent，内置聊天渠道、持久运行、审批和测试。

eve 基于 AI SDK 构建：

- `defineTool` 使用与 [`tool()`](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/) 相同的结构：`description`、`inputSchema`（Zod、任意 Standard Schema 或 JSON Schema 对象）、`execute` 函数。
- `defineAgent` 接受 [AI Gateway](https://vercel.com/ai-gateway) 模型 ID，例如 `openai/gpt-6-luna-fast`，也接受[供应商包](https://ai-sdk.dev/providers)中的任意 AI SDK `LanguageModel`。
- `reasoning` 等选项映射到 AI SDK 模型配置。
- [Chat SDK](/zh-doc-ai-sdk/docs/agents/chat-platforms/) 渠道可将任意 Chat SDK 适配器连接到 Agent。

## 面向生产环境构建 {#built-for-production}

- **渠道**：在 Slack、Teams、iMessage、WhatsApp 及 Web 上实现多人和单人聊天。渠道是该框架的基础能力。
- **持久运行**：为每个步骤记录检查点，可在崩溃、重启及长达数天的等待后继续运行。也支持 Cron 定时运行。
- **自主 Agent 或确定性流程**：支持完全自主的 Agent 循环、确定性工作流，或在一次运行中结合两种方式。可针对每项任务选择。
- **人工参与**：暂停等待审批，收到审批后以持久方式恢复。
- **任意供应商**：只需修改一行即可切换模型。内置供应商故障回退，支持将不同任务路由至不同模型。
- **按用户提供能力**：技能、调度计划、记忆和工具在运行时针对各用户解析。
- **MCP、OpenAPI 与子 Agent**：通过 MCP 和 OpenAPI 连接服务，或委托给专注特定任务的子 Agent。凭据留在运行时。
- **测试**：在每次变更前后测试 Agent 行为。

## 快速开始 {#quick-start}

创建一个新的 Agent 项目：

```bash
npx eve@latest init my-agent
```

这会创建 `my-agent` 目录、安装依赖、初始化 Git，并启动交互式终端 UI。若要向现有项目添加 Agent，请传入路径：

```bash
cd myapp
npx eve@latest init .
```

与 `ai` 包类似，`eve` 随包附带完整文档，使编码 Agent 可以在本地 `node_modules/eve/docs` 中读取。有关 AI SDK 的同样工作流程，请参阅[编码 Agent](/zh-doc-ai-sdk/docs/getting-started/coding-agents/)。

## 最小示例 {#a-minimal-example}

eve Agent 位于 `agent/` 目录中。替换 `agent/instructions.md` 中的系统提示词：

```md title="agent/instructions.md"
You are a concise weather demo assistant. Tell users that the weather data is mocked.
```

在 `agent/tools/get_weather.ts` 添加一个工具。文件名就是模型所看到的工具名称：

```ts title="agent/tools/get_weather.ts"
import { defineTool } from 'eve/tools';
import { z } from 'zod';

export default defineTool({
  description: 'Return mock weather data for a city.',
  inputSchema: z.object({ city: z.string().min(1) }),
  async execute({ city }) {
    return { city, condition: 'Sunny', temperatureF: 72 };
  },
});
```

在 `agent/agent.ts` 中选择模型：

```ts title="agent/agent.ts"
import { defineAgent } from 'eve';

export default defineAgent({
  model: 'openai/gpt-6-luna-fast',
  reasoning: 'high',
});
```

## 何时选择 eve {#when-to-choose-eve}

AI SDK 提供基础能力；eve 是围绕这些能力构建的生产框架。

- 当你想要完整的生产级 Agent，能够跨聊天渠道、调度和审批执行持续的长时间任务，又不想自行组装这些能力时，请使用 eve。
- 在应用内部自行组装模型与工具的循环时，请使用 [`ToolLoopAgent`](/zh-doc-ai-sdk/docs/agents/building-agents/)。
- 需要具有明确工作流步骤的持久、可恢复执行时，请使用 `@ai-sdk/workflow` 的 [`WorkflowAgent`](/zh-doc-ai-sdk/docs/agents/workflow-agent/)。
- 当要将 Agent 接入聊天平台时，请使用 [Chat SDK](/zh-doc-ai-sdk/docs/agents/chat-platforms/)。

## 后续步骤 {#next-steps}

- [eve 文档](https://eve.dev/docs)：完整项目结构及指南。
- [eve GitHub 仓库](https://github.com/vercel/eve)：源码与讨论。
