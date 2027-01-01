---
title: "runAgentTUI"
slug: "docs/reference/ai-sdk-tui/run-agent-tui"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-tui/run-agent-tui"
sourceHash: "31ecf2d73c3e79bb2745f5989a08221ab0b363f2c0bb7c53613d227a5b8ba36c"
---

在交互式终端 UI 中运行本地 Agent 或聊天传输。终端 UI 读取用户提示词、流式输出助手响应、渲染 Markdown、显示工具与推理部分，以及处理手动工具审批。

`runAgentTUI` 持续运行，直到用户按下 `Esc` 或 `Ctrl+C` 退出。

```ts
import { openai } from '@ai-sdk/openai';
import { runAgentTUI } from '@ai-sdk/tui';
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: openai('gpt-6-astra'),
  instructions: 'You are a helpful terminal assistant.',
});

await runAgentTUI({
  title: 'Assistant',
  agent,
});
```

## 导入 {#import}

```
import { runAgentTUI } from "@ai-sdk/tui"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `options` (`RunAgentTUIOptions`): 启动终端 UI 的选项。
  - `RunAgentTUIOptions`
    - `agent?` (`AgentTUIAgent`): 要运行的 Agent。`agent` 或 `transport` 必须且只能提供其中一个。Agent 不得要求逐次调用选项，也不得使用结构化输出。
    - `transport?` (`ChatTransport<UIMessage>`): 用于与远程 Agent 通信的传输。`agent` 或 `transport` 必须且只能提供其中一个。
    - `title?` (`string`): 终端 UI 中展示的标题。如果省略，则不显示标题。
    - `tools?` (`'full' | 'collapsed' | 'auto-collapsed' | 'hidden'`): 控制工具调用部分的显示方式。默认为 `auto-collapsed`。
    - `reasoning?` (`'full' | 'collapsed' | 'auto-collapsed' | 'hidden'`): 控制推理部分的显示方式。默认为 `auto-collapsed`。
    - `responseStatistics?` (`'outputTokenCount' | 'outputTokensPerSecond'`): 控制响应头部显示哪项响应统计数据。默认为 `outputTokensPerSecond`。
    - `contextSize?` (`number`): 以 token 数计的模型上下文窗口大小。提供时，终端 UI 会将 token 总用量显示为该上下文窗口的百分比。
    - `sandbox?` (`Experimental_SandboxSession`): 每次调用均以 `experimental_sandbox` 传递给 Agent 的沙箱会话。

### 返回值 {#returns}

- `returns` (`Promise<void>`): 一个在终端 UI 退出时兑现的 Promise。

## 类型 {#types}

### `AgentTUIAgent` {#agenttuiagent}

与终端 UI 兼容的 Agent：

```ts
type AgentTUIAgent = Agent<undefined, any, any, never>;
```

这意味着 Agent 不具有逐次调用选项，也不具有结构化输出。

### `TerminalPartDisplayMode` {#terminalpartdisplaymode}

控制终端各部分的显示方式：

```ts
type TerminalPartDisplayMode =
  | 'full'
  | 'collapsed'
  | 'auto-collapsed'
  | 'hidden';
```

- `"full"`：显示部分标题及完整内容。
- `"collapsed"`：仅显示部分标题。
- `"auto-collapsed"`：保持最新部分展开，直到出现另一个可见部分，然后折叠它。
- `"hidden"`：完全省略该部分。

对于等待作出审批决定的工具调用，无论显示模式如何，在决定作出之前总会显示该调用及其输入。

### `ResponseStatisticsMode` {#responsestatisticsmode}

控制显示哪项响应统计数据：

```ts
type ResponseStatisticsMode = 'outputTokenCount' | 'outputTokensPerSecond';
```

- `"outputTokenCount"`：显示响应中的输出 token 数量。
- `"outputTokensPerSecond"`：显示响应的输出 token 吞吐速率。

## 工具显示选项示例 {#example-with-tool-display-options}

```ts
await runAgentTUI({
  title: 'Assistant',
  agent,
  tools: 'auto-collapsed',
  reasoning: 'collapsed',
  responseStatistics: 'outputTokenCount',
  contextSize: 200_000,
});
```

## 聊天传输示例 {#example-with-a-chat-transport}

```ts
import { DefaultChatTransport } from 'ai';

await runAgentTUI({
  title: 'Remote Assistant',
  transport: new DefaultChatTransport({
    api: 'https://example.com/api/chat',
  }),
});
```

## 沙箱示例 {#example-with-sandbox}

```ts
import { createJustBashNetworkSandboxSession } from '@ai-sdk/sandbox-just-bash';

const sandboxSession = await createJustBashNetworkSandboxSession({
  cwd: '/home/user',
});

try {
  await runAgentTUI({
    title: 'Sandbox Assistant',
    agent,
    sandbox: sandboxSession.restricted(),
  });
} finally {
  await sandboxSession.destroy();
}
```

沙箱作为 `experimental_sandbox` 转发给每次 `agent.stream()` 调用，使其可以被工具描述函数和工具的 `execute` 函数访问。当模型需要了解沙箱特定的细节（例如工作目录或暴露的端口）时，请将沙箱描述包含在 Agent 的指令中。

## 兼容性 {#compatibility}

对于可以直接从自由形式的用户输入运行的 Agent，使用 `agent` 选项。要与远程 Agent 通信，则使用 `transport` 选项。需要固定提示词、逐次调用选项、结构化输出、自定义结果检查或自定义流处理时，请直接使用 `agent.generate()` 或 `agent.stream()`。

## 相关内容 {#related}

- [终端 UI 指南](/zh-doc-ai-sdk/docs/agents/terminal-ui/)
- [构建 Agent](/zh-doc-ai-sdk/docs/agents/building-agents/)
- [ToolLoopAgent 指南](/zh-doc-ai-sdk/docs/agents/overview/#toolloopagent-class)
