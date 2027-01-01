---
title: "工具"
slug: "docs/ai-sdk-harnesses/tools"
original: "https://ai-sdk.dev/docs/ai-sdk-harnesses/tools"
sourceHash: "534ea5fd3e677d22000bd4fa21ef228f7c3e76b19a6096ec61877e390980a5e5"
---

Harness 提供三类工具接口：

- 底层 Harness 运行时暴露的内置工具，例如文件读取、编辑、Shell 命令和网络搜索。
- 通过 `tools` 设置传递给 `HarnessAgent` 的 AI SDK 工具（由宿主或客户端执行）。
- 通过 `HarnessAgent` 的顶层 `mcpServers` 设置配置的远程 MCP 服务器。

本页介绍 Harness 专属行为。关于通用 AI SDK 工具概念、Schema、工具结果及 `tool()` 的用法，请参见[工具](/zh-doc-ai-sdk/docs/foundations/tools/)。

## 内置工具 {#built-in-tools}

每个适配器都会声明其运行时能够原生调用的内置工具。`HarnessAgent` 会将这些工具与你定义的宿主工具合并，并通过 `agent.tools` 暴露组合后的工具集：

```ts
import { HarnessAgent } from '@ai-sdk/harness/agent';
import { claudeCode } from '@ai-sdk/harness-claude-code';
import {
  createVercelNetworkSandboxSession,
  resumeVercelNetworkSandboxSession,
} from '@ai-sdk/sandbox-vercel';
import { createWorld } from '@workflow/world-local';

async function getSandboxSession({ sandboxId }: { sandboxId: string }) {
  try {
    return await resumeVercelNetworkSandboxSession({ sandboxId });
  } catch {
    return createVercelNetworkSandboxSession({ sandboxId });
  }
}

export const agent = new HarnessAgent({
  id: 'coding-assistant',
  harness: claudeCode,
  world: createWorld(),
  getSandboxSession,
});

agent.tools.Bash;
agent.tools.Read;
agent.tools.Edit;
```

内置工具调用由 Harness 运行时执行，而不是由 `HarnessAgent` 引擎执行。不过，它们只在提供的沙箱内运行，绝不会直接操作宿主文件系统，以维持清晰的边界及兼容多租户环境的行为。

流片段携带 `providerExecuted: true` 和规范化的 `toolMetadata.canonicalTool` 元数据（例如 `{ kind: 'readFile', filePath }` 或 `{ kind: 'shell', command }`），使 UI 与审批层能够以一致的方式跨适配器检查工具调用。

宿主工具名称不得与适配器声明的任何内置工具名称冲突。

## 宿主执行的工具 {#host-executed-tools}

将 AI SDK 工具传给 `HarnessAgent` 的方式，与传给 `ToolLoopAgent` 相同：

```ts
import { HarnessAgent } from '@ai-sdk/harness/agent';
import { claudeCode } from '@ai-sdk/harness-claude-code';
import { createWorld } from '@workflow/world-local';
import { tool } from 'ai';
import { z } from 'zod';

const weather = tool({
  description: 'Get the current temperature for a city.',
  inputSchema: z.object({
    city: z.string(),
  }),
  execute: async ({ city }) => {
    const temperatures: Record<string, number> = {
      Paris: 12,
      Tokyo: 18,
      Reykjavik: 3,
    };

    return { city, celsius: temperatures[city] ?? 20 };
  },
});

export const agent = new HarnessAgent({
  id: 'weather-assistant',
  harness: claudeCode,
  world: createWorld(),
  getSandboxSession,
  tools: { weather },
});
```

当 Harness 调用 `weather` 时，`HarnessAgent` 会在宿主进程中执行该工具，将结果持久化记录于会话日志，并返回给 Harness 运行时。

由宿主执行的工具可以声明 `contextSchema`，通过 `toolsContext` 接收轮次范围内的上下文：

```ts
const lookupAccount = tool({
  inputSchema: z.object({}),
  contextSchema: z.object({ userId: z.string() }),
  execute: async (_, { context }) => {
    return loadAccount(context.userId);
  },
});

const agent = new HarnessAgent({
  id: 'account-assistant',
  harness: claudeCode,
  world: createWorld(),
  getSandboxSession,
  tools: { lookupAccount },
  toolsContext: {
    lookupAccount: { userId: 'user-123' },
  },
});
```

使用 `prepareCall` 从可序列化的调用 `options` 派生每轮的 `toolsContext`。因为 `toolsContext` 仅宿主可见，所以持久化轮次在后续推进中恢复时，`HarnessAgent` 会重新运行 `prepareCall`。这样工具总能获得其上下文，而不必将宿主对象序列化到日志中。

缺少上下文或上下文无效时，会在宿主工具执行前验证失败。返回 Harness 运行时的验证错误刻意保持通用，避免向模型披露仅宿主可见的上下文值和 Schema 细节。详细的验证错误只传递给 `onToolExecutionEnd` 等宿主回调。

## 客户端工具 {#client-side-tools}

如果由浏览器、用户交互或外部进程提供工具结果，则省略 `execute`：

```ts
const getUserName = tool({
  description: 'Ask the user to enter their name in the client.',
  inputSchema: z.object({}),
});
```

Harness 调用客户端工具时，API 响应以 `result.stoppedBy === 'tool-without-execute'` 结束，底层轮次则在会话日志中等待。

在 `useChat` 与高层 `generate()` / `stream()` 流程中，发送尾部包含 `tool-result` 片段的 `tool` 消息，即可自动继续轮次：

```ts
const first = await agent.generate({
  session,
  prompt: 'Ask for the user name with getUserName, then greet them.',
});

if (first.stoppedBy === 'tool-without-execute') {
  const toolCall = first.toolCalls[0];

  const resumed = await agent.generate({
    session,
    messages: [
      {
        role: 'user',
        content: 'Ask for the user name with getUserName, then greet them.',
      },
      {
        role: 'assistant',
        content: [
          {
            type: 'tool-call',
            toolCallId: toolCall.toolCallId,
            toolName: toolCall.toolName,
            input: toolCall.input,
          },
        ],
      },
      {
        role: 'tool',
        content: [
          {
            type: 'tool-result',
            toolCallId: toolCall.toolCallId,
            toolName: toolCall.toolName,
            output: { type: 'json', value: { name: 'Felix' } },
          },
        ],
      },
    ],
  });

  console.log(resumed.text);
}
```

对于解耦的持久化工作流，请调用 `agent.sendToolResults({ session, results })`，之后再调用 `agent.drive({ session })`：

```ts
await agent.sendToolResults({
  session,
  results: [
    {
      type: 'tool-result',
      toolCallId: toolCall.toolCallId,
      toolName: toolCall.toolName,
      output: { type: 'json', value: { name: 'Felix' } },
    },
  ],
});

await agent.drive({ session });
```

在 V1 中，继续客户端工具要求调用 `session.suspendTurn()`，通过 `continueFrom` 重新创建会话，并使用 `toolResultContinuations` 调用 `continueStream()` 或 `continueGenerate()`。参见[从 V1 迁移至 V2](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/migrating-from-v1-to-v2/)。

## MCP 服务器 {#mcp-servers}

使用 `HarnessAgent` 顶层的 `mcpServers` 设置直接配置远程 Streamable HTTP MCP 服务器：

```ts
const agent = new HarnessAgent({
  id: 'docs-assistant',
  harness: claudeCode,
  world: createWorld(),
  getSandboxSession,
  mcpServers: {
    context7: {
      url: 'https://mcp.context7.com/mcp',
      headers: {
        Authorization: `Bearer ${process.env.CONTEXT7_API_KEY}`,
      },
    },
  },
});
```

`mcpServers` 中的每一项都以服务器名称为键，并接受：

- `url`：远程 MCP 服务器的 Streamable HTTP 端点。
- `headers`：可选的随 MCP 请求发送的静态 HTTP 请求头。
- `deferLoading`：可选布尔值。为 `true` 时，具备原生工具搜索能力的 Harness（例如 Pi）会延迟将服务器工具暴露给模型，直到通过工具搜索发现这些工具；没有原生工具搜索能力的 Harness 会忽略该标志，并直接暴露工具。

仅支持远程 Streamable HTTP 服务器（不支持 stdio MCP 服务器）。也可在 `prepareCall` 中按轮覆盖 `mcpServers`。

在 V1 中，必须在每个 Harness 适配器的创建函数上分别配置 MCP 服务器（例如 `createClaudeCode({mcpServers})`）。它们现在是 `HarnessAgent` 上统一的顶层设置。参见[从 V1 迁移至 V2](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/migrating-from-v1-to-v2/)。

## 工具筛选 {#tool-filtering}

使用 `HarnessAgent` 上的 `activeTools` 或 `inactiveTools`（或通过 `prepareCall` 按轮设置），控制 Harness 能调用哪些工具。两种设置均接受组合工具集（内置工具与宿主工具）中的工具名称：

```ts
// Allowlist
const agent = new HarnessAgent({
  id: 'weather-only',
  harness: claudeCode,
  world: createWorld(),
  getSandboxSession,
  tools: { weather },
  activeTools: ['weather'],
});
```

```ts
// Denylist
const agent = new HarnessAgent({
  id: 'read-only-assistant',
  harness: claudeCode,
  world: createWorld(),
  getSandboxSession,
  tools: { weather },
  inactiveTools: ['Bash', 'Edit', 'Write'],
});
```

只能传入 `activeTools` 或 `inactiveTools` 其中之一，不能同时传入。禁用的宿主工具会从本轮工具列表中移除；禁用的内置工具则由适配器进行原生筛选（引擎自动拒绝作为纵深防御）。

## 工具执行中的沙箱 {#sandbox-in-tool-execution}

宿主执行的工具通过 `experimental_sandbox` 执行选项接收会话沙箱。该值为受限制的沙箱会话，因此工具可以读写及运行命令，但不能停止沙箱或更改其网络策略：

```ts
const inspectFile = tool({
  description: 'Read a file from the harness workspace.',
  inputSchema: z.object({
    path: z.string(),
  }),
  execute: async ({ path }, { experimental_sandbox }) => {
    return {
      content: await experimental_sandbox?.readTextFile({ path }),
    };
  },
});
```

## 工具审批 {#tool-approvals}

Harness 区分内置工具审批策略和宿主执行工具的审批。

默认情况下，Agent 可以不受限制地使用所有工具，无须用户审批。由于默认 Agent 只能访问沙箱内的文件系统与进程，而这些进程不接收任何真实凭据，因此这一默认策略具有合理性。但是，如果提供了性质敏感的自定义工具，或需要以某种方式限制或控制沙箱访问，`HarnessAgent` 可以通过 `builtinToolApprovalPolicy` 和 `toolApproval` 属性进行细粒度定制。

### 内置工具审批策略 {#built-in-tool-approval-policy}

使用 `builtinToolApprovalPolicy` 控制适配器原生内置工具的审批行为。该属性包含默认的 `status` 与可选的 `fileReads`、`fileEdits` 及 `bashCommands` 类别覆盖：

```ts
const agent = new HarnessAgent({
  id: 'guarded-assistant',
  harness: pi,
  world: createWorld(),
  getSandboxSession,
  builtinToolApprovalPolicy: {
    status: 'user-approval',
    overrides: {
      fileReads: {
        status: 'approved',
        rules: [
          { path: '/**/.env*', status: 'denied' },
          { path: '$HOME/.ssh/**', status: 'denied' },
        ],
      },
      fileEdits: {
        status: 'approved',
        rules: [
          { path: '/**/.env*', status: 'denied' },
          { path: '$HOME/.ssh/**', status: 'denied' },
          { path: '$WORKDIR/AGENTS.md', status: 'user-approval' },
        ],
      },
      bashCommands: {
        status: 'user-approval',
        rules: [
          { exact: ['git', 'status'], status: 'approved' },
          { prefix: ['rm'], status: 'denied' },
        ],
      },
    },
  },
});
```

状态值与 AI SDK 工具审批配置使用的值相同：

- `'not-applicable'`
- `'approved'`
- `'user-approval'`
- `'denied'`

每个类别内的规则按自上而下的顺序求值，最后一条匹配的规则生效。

`fileReads` 和 `fileEdits` **只**适用于专门的内置文件工具（例如 `readFile`、`writeFile`、`editFile`、`patchFiles`、`deleteFile`），绝不适用于 Shell 命令（或 `grep`、`glob` 等搜索工具）。如果将 `bashCommands` 广泛设置为 `'approved'`，或批准可以读取或写入文件的 Shell 命令，就无法针对 Shell 访问强制执行 `fileReads` 和 `fileEdits` 规则。

如果在没有相应类别内置工具的 Harness 上配置类别覆盖（例如 `fileReads`，而该 Harness 只能通过 Shell 命令读取文件），`HarnessAgent` 会在构造时记录警告；若不受支持的覆盖比顶层 `status` 更严格，调用 Agent 时还会抛出错误，以确保不会静默跳过限制规则。

在 V1 中，内置工具使用更有限且现已弃用的 `permissionMode` 属性（`'allow-all'`、`'allow-edits'`、`'allow-reads'`）配置审批。参见[从 V1 迁移至 V2](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/migrating-from-v1-to-v2/)。

### 宿主工具审批 {#host-tool-approvals}

使用 `toolApproval` 配置宿主执行工具的审批：

```ts
const agent = new HarnessAgent({
  id: 'weather-assistant',
  harness: claudeCode,
  world: createWorld(),
  getSandboxSession,
  tools: { weather },
  toolApproval: {
    weather: 'user-approval',
  },
});
```

`toolApproval` 使用与 `builtinToolApprovalPolicy` 相同的 AI SDK 工具审批状态值。不支持直接在工具定义上设置 `needsApproval`；应通过 `toolApproval` 配置审批。

需要审批时，响应会先发出 `tool-approval-request` 片段，然后以 `result.stoppedBy === 'approval'` 结束。可以将包含 `tool-approval-response` 片段的尾部 `tool` 消息传给 `stream()` 或 `generate()` 继续会话（调用 `addToolApprovalResponse` 时 `useChat` 会自动完成这一操作）；在解耦流程中，也可以先调用 `agent.sendToolApprovalResponses({ session, responses })`，再调用 `agent.drive({ session })`。

---

## 延伸阅读 {#ai-sdk-read-more}

- [Harness 适配器](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-adapters/)：了解可用的 AI SDK Harness 适配器。
- [Workflow 工具函数](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/workflow-utilities/)：将 HarnessAgent 轮次作为持久化的 Workflow DevKit 工作流运行。
- [UI](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/ui/)：在 Next.js 中将支持持久化运行的 AI SDK Harness 与 `useChat` 搭配使用。
- [终端 UI](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/terminal-ui/)：将 `@ai-sdk/tui` 与 HarnessAgent 搭配使用。
