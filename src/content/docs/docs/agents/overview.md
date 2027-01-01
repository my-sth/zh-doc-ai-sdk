---
title: "概述"
slug: "docs/agents/overview"
original: "https://ai-sdk.dev/docs/agents/overview"
sourceHash: "746e4c8c33de067f5bd74218fe0fb3cde497b4578b0bef980c44d0fc9a78ab3c"
---

Agent（智能体）是使用**工具**、通过**循环**完成任务的**大语言模型（LLM）**。

这三个部分协同工作：

- **LLM**：处理输入并决定下一步行动。
- **工具**：扩展文本生成之外的能力，例如读取文件、调用 API、写入数据库。
- **循环**：通过以下机制编排执行过程：
  - **上下文管理**：维护对话历史，并决定模型在每一步能看到哪些输入。
  - **停止条件**：判断循环（任务）何时完成。

## Agent 状态与上下文 {#agent-state-and-context}

Agent 经常需要一些不应直接放入提示词的服务端状态，例如租户设置、请求 ID、功能开关、凭证或当前任务进度。

使用 `runtimeContext` 作为 Agent 共享的运行时状态。它会贯穿 Agent 循环，可在 `prepareStep` 和生命周期回调中访问，并且可以在步骤之间更新。使用 `toolsContext` 为各个工具提供相应的值，例如 API Key 或限定范围的权限；每个工具根据自己的 `contextSchema`，只接收自己的类型化 `context`。

进一步了解[运行时与工具上下文](/zh-doc-ai-sdk/docs/ai-sdk-core/runtime-and-tool-context/)。

## ToolLoopAgent 类 {#toolloopagent-class}

ToolLoopAgent 类负责处理上述三个部分。下面的 Agent 会在循环中使用多个工具来完成任务：

```ts
import { ToolLoopAgent, tool } from 'ai';
import { z } from 'zod';

const weatherAgent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    weather: tool({
      description: 'Get the weather in a location (in Fahrenheit)',
      inputSchema: z.object({
        location: z.string().describe('The location to get the weather for'),
      }),
      execute: async ({ location }) => ({
        location,
        temperature: 72 + Math.floor(Math.random() * 21) - 10,
      }),
    }),
    convertFahrenheitToCelsius: tool({
      description: 'Convert temperature from Fahrenheit to Celsius',
      inputSchema: z.object({
        temperature: z.number().describe('Temperature in Fahrenheit'),
      }),
      execute: async ({ temperature }) => {
        const celsius = Math.round((temperature - 32) * (5 / 9));
        return { celsius };
      },
    }),
  },
});

const result = await weatherAgent.generate({
  prompt: 'What is the weather in San Francisco in celsius?',
});

console.log(result.text); // agent's final answer
console.log(result.steps); // steps taken by the agent
```

该 Agent 会自动：

1. 调用 `weather` 工具，获取华氏温度。
2. 调用 `convertFahrenheitToCelsius` 工具进行转换。
3. 生成包含结果的最终文本回复。

ToolLoopAgent 负责循环、上下文管理和停止条件。

## 为什么使用 ToolLoopAgent？ {#why-use-the-toolloopagent}

ToolLoopAgent 是 AI SDK 推荐的 Agent 构建方式，因为它：

- **减少样板代码**：管理循环与消息数组。
- **提高可复用性**：定义一次，即可在整个应用中使用。
- **简化维护**：集中更新 Agent 配置。

大多数场景可以从 ToolLoopAgent 开始。如果要在复杂的结构化工作流中显式控制每一个步骤，则使用 Core 函数（`generateText`、`streamText`）。

## HarnessAgent 类 {#harnessagent-class}

如果你想运行预先配置好的成熟 Harness（例如 Claude Code、Codex 或 Pi），而不是自己围绕语言模型搭建循环，请使用 `HarnessAgent`。Harness 是独立于模型供应商和模型之外的一层抽象，但它可以输出与 AI SDK 兼容的流式结果和 UI 基础结构。

进一步了解 [Harnesses](https://ai-sdk.dev/docs/ai-sdk-harnesses) 和 [HarnessAgent](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-agent/)。

本章节的其余部分将主要介绍 `ToolLoopAgent`，也就是 AI SDK 中用于构建自定义模型与工具循环的 Agent 类。

## 终端 UI {#terminal-ui}

使用 `@ai-sdk/tui` 可以在交互式终端 UI 中运行 `ToolLoopAgent`。它适用于本地 Agent 开发、演示和内部工具，无需构建自定义界面，就能实现提示词输入、流式回复、工具卡片、推理区块、滚动以及工具审批提示。

```ts
import { runAgentTUI } from '@ai-sdk/tui';

await runAgentTUI({
  title: 'Weather Agent',
  agent: weatherAgent,
});
```

进一步了解[终端 UI](/zh-doc-ai-sdk/docs/agents/terminal-ui/)。

## 结构化工作流 {#structured-workflows}

Agent 灵活且强大，但不是确定性的。当你需要可靠、可重复的结果和显式的控制流时，可以使用 Core 函数，结合以下结构化工作流模式：

- 使用条件语句进行显式分支。
- 使用普通函数实现逻辑复用。
- 通过错误处理提高健壮性。
- 通过显式控制流提高可预测性。

[探索工作流模式](/zh-doc-ai-sdk/docs/agents/workflows/)，了解如何构建结构化、可靠的系统。

## Agent 框架 {#agent-frameworks}

本章节的 Agent 类是可在自己的应用中组装的基础构件。如果需要一个适用于持久、长时间运行的生产级 Agent 的框架，内置渠道、调度、审批与测试功能，[eve](https://eve.dev) 是基于 AI SDK 构建的开源框架。它使用相同的 `tool()` 形式和模型设置，可以在 Vercel 上或自行托管，持久地运行 Agent。

进一步了解 [eve](/zh-doc-ai-sdk/docs/agents/eve/)。

## 后续步骤 {#next-steps}

- **[构建 Agent](/zh-doc-ai-sdk/docs/agents/building-agents/)**：使用 ToolLoopAgent 创建 Agent 的指南。
- **[运行时与工具上下文](/zh-doc-ai-sdk/docs/ai-sdk-core/runtime-and-tool-context/)**：如何传递 Agent 共享状态与各工具的上下文。
- **[工作流模式](/zh-doc-ai-sdk/docs/agents/workflows/)**：利用 Core 函数构建复杂工作流的结构化模式。
- **[循环控制](/zh-doc-ai-sdk/docs/agents/loop-control/)**：通过 stopWhen 与 prepareStep 控制执行。
- **[聊天平台](/zh-doc-ai-sdk/docs/agents/chat-platforms/)**：借助 Chat SDK 在 Slack、Microsoft Teams、Discord 等平台运行 Agent。
- **[eve](/zh-doc-ai-sdk/docs/agents/eve/)**：构建能够持久、长期运行的生产级 Agent。
