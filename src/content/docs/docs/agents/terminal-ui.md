---
title: "终端 UI"
slug: "docs/agents/terminal-ui"
original: "https://ai-sdk.dev/docs/agents/terminal-ui"
sourceHash: "6b7d689f17ef2690e85bef67f0419d6aa2d0b281bccbae6391670a61e14a6e6f"
---

`@ai-sdk/tui` 包让你在交互式终端界面中运行本地 `ToolLoopAgent`，或通过 `ChatTransport` 连接远程 Agent。当终端体验已经足够、不想构建自定义 UI 时，它适用于本地开发、演示及内部工具。

终端 UI 负责提示词输入、assistant 回复的流式展示、Markdown 渲染、工具卡片、推理区块、滚动以及工具审批提示。

## 安装 {#installation}

在安装 `ai` 与所使用的供应商包的同时，安装 `@ai-sdk/tui`：

```
pnpm add @ai-sdk/tui ai @ai-sdk/openai zod
```

## 运行 Agent {#running-an-agent}

创建一个 `ToolLoopAgent` 并传给 `runAgentTUI`：

```ts
import { openai } from '@ai-sdk/openai';
import { runAgentTUI } from '@ai-sdk/tui';
import { ToolLoopAgent, tool } from 'ai';
import { z } from 'zod';

const agent = new ToolLoopAgent({
  model: openai('gpt-6-astra'),
  instructions:
    'You are a helpful terminal assistant. Answer in markdown and use tools when they help.',
  tools: {
    weather: tool({
      description: 'Get the weather in a location',
      inputSchema: z.object({
        location: z.string().describe('The location to get the weather for'),
      }),
      execute: async ({ location }) => ({
        location,
        temperature: 72,
      }),
    }),
  },
});

await runAgentTUI({
  title: 'Weather Agent',
  agent,
});
```

将示例保存为 `agent.mts`，在环境中设置 `OPENAI_API_KEY`。运行 `pnpm dlx tsx agent.mts`，询问某个城市的天气。按 Esc 或 Ctrl+C 退出。

## 连接远程 Agent {#connecting-to-a-remote-agent}

传入 `ChatTransport` 而不是 `agent`，将终端 UI 连接到远程 AI SDK UI 消息端点：

```ts
import { runAgentTUI } from '@ai-sdk/tui';
import { DefaultChatTransport } from 'ai';

await runAgentTUI({
  title: 'Remote Agent',
  transport: new DefaultChatTransport({
    api: 'https://example.com/api/chat',
  }),
});
```

传输机制控制端点、身份验证、请求体及其他远程通信行为。终端 UI 将其内部聊天 ID 和消息历史限制在传输契约内，不向外暴露。

## 沙箱 {#sandbox}

Agent 的工具需要执行环境时，通过 `sandbox` 选项传入沙箱会话：

```ts
import { createJustBashNetworkSandboxSession } from '@ai-sdk/sandbox-just-bash';

const sandboxSession = await createJustBashNetworkSandboxSession({
  cwd: '/home/user',
});

try {
  await runAgentTUI({
    title: 'Sandbox Agent',
    agent,
    sandbox: sandboxSession.restricted(),
  });
} finally {
  await sandboxSession.destroy();
}
```

终端 UI 会在每次 Agent 调用中以 `experimental_sandbox` 转发沙箱。工具描述函数和工具的 `execute` 函数可以从各自的选项中读取沙箱，将命令或文件操作委托给它。如果希望模型知道工作目录、公共主机名或已暴露端口等信息，可将沙箱描述加入 Agent 指令。

## 显示选项 {#display-options}

可以控制工具调用、推理内容及回复统计数据的展示方式：

```ts
await runAgentTUI({
  title: 'Weather Agent',
  agent,
  tools: 'auto-collapsed',
  reasoning: 'collapsed',
  responseStatistics: 'outputTokensPerSecond',
  contextSize: 200_000,
});
```

配置项：

- `tools`：控制工具调用的渲染。使用 `"full"` 展示工具输入与输出；`"collapsed"` 只显示工具卡片；`"auto-collapsed"` 保持最新工具展开，直到出现另一个可见区块；`"hidden"` 隐藏工具调用。默认为 `"auto-collapsed"`。
- `reasoning`：控制推理内容渲染。使用 `"full"` 展示推理；`"collapsed"` 只显示推理卡片；`"auto-collapsed"` 保持最新推理展开，直到出现另一个可见区块；`"hidden"` 隐藏推理。默认为 `"auto-collapsed"`。
- `responseStatistics`：使用 `"outputTokensPerSecond"` 显示输出 token 吞吐量，或使用 `"outputTokenCount"` 显示输出 token 数量。默认为 `"outputTokensPerSecond"`。
- `contextSize`：提供此参数后，终端 UI 会以百分比显示 token 总用量占模型上下文窗口的比例。

## 工具审批 {#tool-approvals}

`runAgentTUI` 支持 `ToolLoopAgent` 的工具审批流程。Agent 发出人工审批请求时，终端 UI 提示用户批准或拒绝该工具调用，之后 Agent 才会继续。

```ts
const agent = new ToolLoopAgent({
  model: openai('gpt-6-astra'),
  tools: { weather },
  toolApproval: {
    weather: ({ location }) =>
      location.toLowerCase().includes('san francisco')
        ? 'approved'
        : 'user-approval',
  },
});

await runAgentTUI({ title: 'Weather Agent', agent });
```

工具调用按 Agent 请求的顺序逐个审批。终端 UI 等待决策时，对应工具调用会标记为 `approve? y/n`，并展示其输入，不受 `tools` 显示模式影响。如果输入无法在屏幕内完整显示，必须滚动至输入末尾才能批准。

工具区块原样展示工具输入与输出，不进行 Markdown 格式化。不可见 Unicode 格式字符，例如双向文本控制字符与零宽字符，会显示为类似 `\u{202e}` 的转义形式。

## 兼容性 {#compatibility}

使用 `agent` 选项时，Agent 必须能直接根据终端用户输入运行。它不能要求按调用传入选项，也不能使用结构化输出，因为终端 UI 无法从自由形式的提示词推断这些值。如果远程 Agent 需要自定义请求处理，请使用 `transport`。

当示例或应用需要固定提示词、调用选项、结构化输出、自定义结果检查或自定义流处理时，直接使用 `agent.generate()` 或 `agent.stream()`。

## 操作按键 {#controls}

- Enter：提交提示词。
- y / n：批准或拒绝工具调用。
- Up / Down：滚动对话记录。
- PageUp / PageDown：按整页滚动对话记录。
- Ctrl+L：重新绘制界面。
- Esc / Ctrl+C：退出。

## 后续步骤 {#next-steps}

- [构建 Agent](/zh-doc-ai-sdk/docs/agents/building-agents/)：创建 `ToolLoopAgent` 实例。
- [工具审批](/zh-doc-ai-sdk/docs/agents/tool-approvals/)：配置工具调用的人工审查。
- [runAgentTUI API 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-tui/run-agent-tui/)：详细的参数文档。
