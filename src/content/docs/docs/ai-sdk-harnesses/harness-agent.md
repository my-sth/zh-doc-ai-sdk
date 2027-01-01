---
title: "HarnessAgent"
slug: "docs/ai-sdk-harnesses/harness-agent"
original: "https://ai-sdk.dev/docs/ai-sdk-harnesses/harness-agent"
sourceHash: "b69477bce4b684c98f474dc78c6de9165aa59d53b8a7132fa7d11ef503e0be84"
---

`HarnessAgent` 是由 Harness 适配器支持、原生具备持久化能力的 AI SDK `Agent` 实现。它的 `generate()` 和 `stream()` 方法返回与 AI SDK 兼容的结果，同时由预先配置的 Harness 运行时跨越请求、超时和进程重启来驱动这些结果。

## 安装 {#installation}

安装核心 Harness 软件包、一个 Harness 适配器、一个沙箱适配器，以及用于持久化存储和后台队列的 World 软件包：

```bash
pnpm add @ai-sdk/harness @ai-sdk/harness-claude-code @ai-sdk/sandbox-vercel @workflow/world-local @workflow/world-vercel
```

## 创建 Agent {#create-an-agent}

为 `HarnessAgent` 配置稳定的 `id`、用于持久化的 `world`，以及通过 `sandboxId` 解析会话沙箱的 `getSandboxSession` 回调：

```ts
import {
  HarnessAgent,
  type HarnessAgentSandboxSessionResolver,
} from '@ai-sdk/harness/agent';
import { claudeCode } from '@ai-sdk/harness-claude-code';
import {
  createVercelNetworkSandboxSession,
  resumeVercelNetworkSandboxSession,
} from '@ai-sdk/sandbox-vercel';
import { createWorld } from '@workflow/world-local';

export const world = createWorld();

export const getSandboxSession: HarnessAgentSandboxSessionResolver = async ({
  sandboxId,
  abortSignal,
  getSandboxTemplate,
}) => {
  try {
    return await resumeVercelNetworkSandboxSession({ sandboxId, abortSignal });
  } catch {
    return createVercelNetworkSandboxSession({
      sandboxId,
      abortSignal,
      template: await getSandboxTemplate(),
    });
  }
};

export const agent = new HarnessAgent({
  id: 'coding-assistant',
  harness: claudeCode,
  world,
  model: 'claude-sonnet-5-5',
  reasoning: 'medium',
  instructions:
    'You are a careful coding assistant. Prefer small changes and explain tradeoffs.',
  getSandboxSession,
});
```

在模块作用域内构造 Agent 并将其导出。与 AI SDK 的 `ToolLoopAgent` 一样，它持有的是配置，而非实时会话。

提供 `world` 后，`id` 用于注册 Agent，使任何进程中的后台推进都能找到并运行它。`getSandboxSession` 会在推进过程需要访问沙箱时按需调用，因此能够跨请求与后台 Worker 自动重新获取沙箱。

请确保已经设置包含沙箱及 Harness 凭据的环境变量（例如 `AI_GATEWAY_API_KEY` 或供应商密钥）。

## 运行一轮 {#run-a-turn}

将 `sandboxId` 传入 `agent.createSession()`；`HarnessAgent` 会通过 `getSandboxSession` 按需解析沙箱：

```ts
const session = await agent.createSession({
  sandboxId: 'my-sandbox',
});

const result = await agent.generate({
  session,
  prompt: 'Create a short TODO.md for this repository.',
});

console.log(result.text);
```

`generate()` 会完整执行这一轮，并返回 `GenerateTextResult`。

使用 `stream()` 获取增量输出：

```ts
const session = await agent.createSession({
  sandboxId: 'my-sandbox',
});

const result = await agent.stream({
  session,
  prompt: 'Create a short TODO.md for this repository.',
});

for await (const part of result.fullStream) {
  if (part.type === 'text-delta') {
    process.stdout.write(part.text);
  }
}
```

### Agent 配置参数 {#agent-configuration-parameters}

- `harness`：要运行的 [Harness 适配器](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-adapters/) 运行时。
- `world` 与 `id`：持久化 World 后端与稳定的 Agent 标识符，参见[可用 World 实现列表](https://workflow-sdk.dev/worlds)。若使用的 World 默认不加密存储，请配置加密以保护静态存储中的会话数据和凭据。
- `getSandboxSession`：根据 `sandboxId` 解析或创建会话沙箱的回调。
- `model`：Harness 运行时使用的模型标识符（默认使用 Harness 的默认模型）。
- `reasoning`：控制 Harness 模型执行多少[推理](#reasoning)。
- `providerOptions`：转发至底层模型请求的额外 AI SDK [供应商选项](#provider-options)。
- `instructions`：Agent 的系统指令。
- `headers`：发送模型请求时附带的额外 HTTP 请求头。
- `auth`：身份验证模式（`'auto'`、`'ai-gateway'`、`'direct'` 或自定义解析器）。
- `skills`：可复用的 [Skill 集合](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/skills/)。
- `tools` 与 `toolsContext`：宿主执行与客户端执行的 [AI SDK 工具](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/tools/)，以及其仅宿主可见的上下文。
- `mcpServers`：远程 Streamable HTTP [MCP 服务器](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/tools/#mcp-servers)。
- `activeTools` / `inactiveTools`：[工具筛选](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/tools/#tool-filtering)的允许列表或拒绝列表。
- `builtinToolApprovalPolicy` 与 `toolApproval`：内置和宿主工具的[审批策略](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/tools/#tool-approvals)。
- `output`：[结构化输出](#generate-structured-output)规范。
- `stopWhen`：在非终止性工具步骤后进行求值的[停止条件](#stop-conditions-stopwhen)。
- `runtimeContext`：向回调与步骤结果公开的仅宿主可见的[运行时上下文](#runtime-context)。
- `callOptionsSchema` 与 `prepareCall`：每轮的[设置覆盖](#change-settings-between-turns)。
- `sandboxConfig`：工作区目录、信任策略及[沙箱生命周期钩子](#prepare-the-sandbox)。
- `telemetry` 与生命周期回调：[可观测性及生命周期钩子](#lifecycle-callbacks-and-telemetry)。

### 推理 {#reasoning}

在 `HarnessAgent` 上设置 `reasoning`，控制底层 Harness 模型的推理强度。它接受与 AI SDK 的 `ToolLoopAgent`、`generateText` 和 `streamText` 相同的顶层取值（参见[推理指南](/zh-doc-ai-sdk/docs/ai-sdk-core/reasoning/)）：

- `'provider-default'`
- `'none'`
- `'minimal'`
- `'low'`
- `'medium'`
- `'high'`
- `'xhigh'`
- `'max'`

对于不支持所提供的具体推理强度值的 Harness 适配器和底层模型，该值会映射为最接近的受支持强度。

### 供应商选项 {#provider-options}

在 `HarnessAgent` 上设置 `providerOptions`（或通过 `prepareCall` 按轮覆盖它），将 AI SDK 特定于供应商的选项转发给底层模型请求，例如 AI Gateway 路由偏好：

```ts
const agent = new HarnessAgent({
  id: 'routed-assistant',
  harness: openCode,
  world: createWorld(),
  getSandboxSession,
  providerOptions: {
    gateway: {
      order: ['anthropic', 'bedrock'],
    },
  },
});
```

只有声明 `capabilities.providerOptions: true` 的 Harness 适配器才支持这一选项；不支持的适配器将抛出 `HarnessCapabilityUnsupportedError`。不匹配的供应商命名空间会被忽略，这与标准 AI SDK 供应商行为一致。

### Harness 选项 {#harness-options}

虽然 `HarnessAgent` 的顶层 `providerOptions` 面向底层模型供应商，但附加在用户消息（在 `generate`、`stream`、`prompt` 或 `steer` 中）或宿主 `tool` 上的 `providerOptions` 会作为 Harness 专属选项传给 Harness 适配器（位于 Harness 的命名空间下，与 `capabilities.providerOptions` 无关）：

```ts
const result = await agent.generate({
  session,
  messages: [
    {
      role: 'user',
      content: 'Reviewer agent: looks good.',
      providerOptions: {
        claudeCode: {
          isSynthetic: true,
          clientComposed: true,
        },
      },
    },
  ],
});
```

适配器会忽略不能识别的命名空间。请查阅各适配器文档，了解支持哪些 Harness 专属选项。

### 图片输入 {#image-inputs}

对于支持图片的 Harness 适配器，可以在最新的用户消息中将图片作为文件片段添加进去。将 `mediaType` 设置为图片的 MIME 类型：

```ts
import { readFileSync } from 'node:fs';

const result = await agent.generate({
  session,
  messages: [
    {
      role: 'user',
      content: [
        {
          type: 'text',
          text: 'Describe the image in one sentence.',
        },
        {
          type: 'file',
          mediaType: 'image/png',
          data: readFileSync('image.png'),
        },
      ],
    },
  ],
});
```

有关图片输入的支持情况，参见[适配器能力表](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-adapters/#adapter-capabilities)。

## 生命周期回调与遥测 {#lifecycle-callbacks-and-telemetry}

在 `HarnessAgent` 构造函数上配置生命周期回调与 `telemetry`，可以观察前台和后台推进过程中的轮次、步骤、模型调用以及工具执行：

```ts
const agent = new HarnessAgent({
  id: 'coding-assistant',
  harness: claudeCode,
  world,
  getSandboxSession,
  tools: { weather },
  telemetry: {
    functionId: 'coding-assistant',
  },
  onStart: event => console.log('turn started', event.callId),
  onStepStart: event => console.log('step started', event.stepNumber),
  onLanguageModelCallStart: event =>
    console.log('model call started', event.modelId),
  onLanguageModelCallEnd: event =>
    console.log('model call ended', event.finishReason),
  onToolExecutionStart: event =>
    console.log('tool started', event.toolCall.toolName),
  onToolExecutionEnd: event => console.log('tool ended', event.toolOutput.type),
  onStepEnd: step => console.log('step ended', step.stepNumber),
  onEnd: event => console.log('turn ended', event.finishReason),
});
```

全局注册的 AI SDK 遥测集成（`registerTelemetry(...)`）会自动启用，除非设置 <code v-pre>telemetry: { isEnabled: false }</code>。跨多个推进阶段或进程的持久化轮次，会在轮次结束时作为单个轮次进行一次报告，并保留原始时间戳。

回调中的错误彼此隔离，不影响 Agent 执行。由于后台推进会根据构造函数重新构造 Agent，因此生命周期回调、`telemetry` 和 `stopWhen` 等无法序列化的选项只能在构造时提供，不能在每次调用 `generate()` 或 `stream()` 时传入。

在 V1 中，生命周期回调也可按次传给 `generate()` 和 `stream()`，而桥接诊断使用现已弃用的 `debug` 以及 `onLog` 设置。参见[从 V1 迁移至 V2](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/migrating-from-v1-to-v2/)。

## 运行时上下文 {#runtime-context}

在 `HarnessAgent` 上设置 `runtimeContext`，让仅宿主可见的应用上下文对每轮均可用，并使用 `prepareCall` 从可序列化的调用 `options` 派生每轮上下文。生命周期回调接收完整上下文，各步骤会暴露 `step.runtimeContext`：

```ts
const agent = new HarnessAgent({
  id: 'coding-assistant',
  harness: claudeCode,
  world,
  getSandboxSession,
  runtimeContext: {
    conversationId: 'conversation-123',
    userId: 'user-456',
  },
  telemetry: {
    includeRuntimeContext: {
      conversationId: true,
    },
  },
  onEnd: ({ runtimeContext }) => {
    console.log(runtimeContext.userId);
  },
});
```

默认情况下，运行时上下文不会包含在遥测中。使用 `telemetry.includeRuntimeContext` 将各顶层属性加入允许列表。

## 生成结构化输出 {#generate-structured-output}

构造 `HarnessAgent` 时设置 `output`，要求每轮生成具有类型的结构化输出。Agent 会将输出规范转换成供 Harness 适配器使用的 JSON Schema，对完成的响应进行验证，并通过 `result.output` 返回解析后的值：

```ts
import { HarnessAgent } from '@ai-sdk/harness/agent';
import { claudeCode } from '@ai-sdk/harness-claude-code';
import { createWorld } from '@workflow/world-local';
import { Output } from 'ai';
import { z } from 'zod';

const agent = new HarnessAgent({
  id: 'recipe-assistant',
  harness: claudeCode,
  world: createWorld(),
  getSandboxSession,
  output: Output.object({
    schema: z.object({
      recipe: z.object({
        name: z.string(),
        ingredients: z.array(
          z.object({
            name: z.string(),
            amount: z.number(),
            unit: z.enum(['oz', 'fl oz', 'cup', 'gallon']),
          }),
        ),
        steps: z.array(z.string()),
      }),
    }),
  }),
});

const session = await agent.createSession({ sandboxId: sandbox.sandboxId });
const result = await agent.generate({
  session,
  prompt: 'Generate a lasagna recipe.',
});
console.dir(result.output, { depth: Infinity });
```

使用 `stream()` 时，通过读取 `result.partialOutputStream` 获取增量解析的值，等待 `result.output` 以取得经验证的最终值。

## 消息与历史 {#messages-and-history}

Harness 会话拥有自身的原生对话历史。传入 `messages` 或消息数组形式的 `prompt` 时，`HarnessAgent` 会将末尾的 `role: 'user'` 消息作为本轮的新输入，不会向 Harness 回放更早的消息。

末尾为 `role: 'tool'` 的消息处理方式不同：`tool-approval-response` 和 `tool-result` 片段会继续生成对应审批请求或客户端工具调用的已暂停轮次。当某轮暂停时（例如由于 `stopWhen`），空数组或末尾不是用户消息的消息数组会自动继续这一已暂停轮次。

这与无状态的模型调用不同，在无状态情况下，应用每次请求都会发送完整的消息历史。在聊天路由中，应持久化并恢复 Harness 会话，而非依赖消息回放。

## 在轮次间改变设置 {#change-settings-between-turns}

使用 `callOptionsSchema` 和 `prepareCall`，基于可序列化的调用 `options` 调整每轮设置。`prepareCall` 可以覆盖：

- `model`
- `reasoning`
- `providerOptions`
- `instructions`
- `skills`
- `mcpServers`
- `activeTools` / `inactiveTools`
- `toolsContext`
- `runtimeContext`
- `prompt` / `messages`

```ts
import { HarnessAgent } from '@ai-sdk/harness/agent';
import { claudeCode } from '@ai-sdk/harness-claude-code';
import { createWorld } from '@workflow/world-local';
import { z } from 'zod';

const agent = new HarnessAgent({
  id: 'multi-profile-assistant',
  harness: claudeCode,
  world: createWorld(),
  getSandboxSession,
  callOptionsSchema: z.object({
    profile: z.enum(['fast', 'deep']),
  }),
  prepareCall: ({ options, ...settings }) => ({
    ...settings,
    model:
      options.profile === 'fast' ? 'claude-haiku-5-5' : 'claude-sonnet-5-5',
    reasoning: options.profile === 'deep' ? 'high' : 'low',
    instructions:
      options.profile === 'deep'
        ? 'Think carefully and verify edge cases.'
        : 'Answer concisely.',
  }),
});

const result = await agent.generate({
  session,
  prompt: 'Summarize the test suite.',
  options: { profile: 'fast' },
});
```

由于持久化轮次在后续推进阶段恢复或读取流时可能再次调用 `prepareCall`，应使其具有确定性，并且可以安全地重复执行。不支持在 `prepareCall` 内覆盖 `tools`；请在构造函数上声明全部宿主工具，并利用 `activeTools` 或 `inactiveTools` 按轮进行切换。

## 停止、暂停和引导 {#stopping-pausing-and-steering}

### 停止条件（`stopWhen`） {#stop-conditions-stopwhen}

在构造函数上配置 `stopWhen`，以便在非终止性工具步骤后暂停轮次（例如实施步骤预算或 Token 预算）：

```ts
import { stepCountIs } from 'ai';

const agent = new HarnessAgent({
  id: 'budgeted-assistant',
  harness: claudeCode,
  world,
  getSandboxSession,
  stopWhen: stepCountIs(5),
});

let result = await agent.generate({
  session,
  prompt: 'Audit all packages for unused exports.',
});

while (result.stoppedBy === 'stop-condition') {
  result = await agent.generate({
    session,
    messages: [],
  });
}
```

触发 `stopWhen` 时，API 响应以 `result.stoppedBy === 'stop-condition'` 结束，但底层轮次仍在会话日志中保持暂停状态。再次使用空的 `messages: []`（或末尾为 `tool`/`assistant` 消息的 `useChat` 历史）调用 `generate()` 或 `stream()`，会自动继续该暂停轮次。

### 细粒度会话控制 {#granular-session-controls}

对于需要在轮次中途引导、排队、暂停、取消或独立进行后台推进的应用，`HarnessAgent` 在 `drive()` 和 `readStream()` 之外还提供了不会主动推进的底层会话控制方法：

- `agent.prompt({ session, prompt, options })`：向会话日志追加提示词（若一轮已经开始运行，则加入队列）。
- `agent.steer({ session, prompt })`：将引导消息插入正在运行或暂停的轮次。
- `agent.pause({ session })` / `agent.continue({ session })`：在下一个安全步骤边界暂停开放轮次，并在稍后继续。
- `agent.cancel({ session })`：取消运行中的轮次。
- `agent.withdraw({ session, submissionId })`：撤回尚未交付的提交。
- `agent.sendToolApprovalResponses({ session, responses })` 与 `agent.sendToolResults({ session, results })`：记录审批决策及客户端工具输出，而不启动推进。
- `agent.drive({ session })`：推进会话的持久化日志。
- `agent.readStream({ session, start })`：从任意进程连接会话的持久化流。

## 恢复持久化会话 {#resuming-durable-sessions}

持久化模式下，会话句柄仅由三个可序列化的字符串组成：`session.sessionId`、`session.sandboxId` 和 `session.runId`。将这些 ID 存入数据库，之后可在任意请求或进程中重新创建句柄：

```ts
const session = await agent.createSession({
  sessionId: saved.sessionId,
  sandboxId: saved.sandboxId,
  runId: saved.runId,
});

const result = await agent.generate({
  session,
  prompt: 'Now add unit tests for the new helper.',
});
```

如果一个轮次仍在后台推进中运行，调用 `agent.readStream({ session })` 可以重新连接到实时流。

在 V1 中，跨请求恢复要求调用 `session.detach()`、`session.stop()` 或 `session.suspendTurn()`，并将 `resumeFrom` 或 `continueFrom` 传入 `createSession()`。持久化会话会自动将状态保存到 `world` 中，不需要手动分离或挂起调用。参见[从 V1 迁移至 V2](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/migrating-from-v1-to-v2/)。

## 准备沙箱 {#prepare-the-sandbox}

使用 `sandboxConfig` 配置工作区目录、仓库配置信任策略以及沙箱生命周期钩子：

```ts
const agent = new HarnessAgent({
  id: 'coding-assistant',
  harness: claudeCode,
  world,
  getSandboxSession,
  sandboxConfig: {
    workDir: 'app',
    bootstrapHash: 'v1',
    onBootstrap: async ({ session, workDir }) => {
      await session.run({
        command: 'pnpm install',
        workingDirectory: workDir,
      });
    },
    onSession: async ({ session, sessionWorkDir }) => {
      await session.run({
        command: 'git status --short',
        workingDirectory: sessionWorkDir,
      });
    },
    trustPolicy: {
      workDirAgentInstructions: false,
      workDirAgentSkills: false,
      workDirHarnessSettings: false,
    },
  },
});
```

- `workDir`：沙箱内的工作目录。
- `onBootstrap` / `bootstrapHash`：每个沙箱运行一次（`bootstrapHash` 改变时重新运行）。
- `onSession`：在第一个轮次开始前，每个会话运行一次。
- `trustPolicy`：控制是否信任 `workDir` 中已提交到仓库的 Agent 指令（`workDirAgentInstructions`）、Skill（`workDirAgentSkills`）或 Harness 专属设置（`workDirHarnessSettings`）（默认均为 `false`）。

### 准备可复用的沙箱 {#prepare-reusable-sandboxes}

为避免每次新建沙箱都重新安装 Harness 二进制文件或运行 `onBootstrap`，创建沙箱时，可以从 `getSandboxSession` 回调传入 `await getSandboxTemplate()`（或在回调之外使用 `await agent.getSandboxTemplate()`）。模板会捕获适配器的启动准备方案以及以 `bootstrapHash` 为键的 `sandboxConfig.onBootstrap` 钩子。

## 设置 {#settings}

| 设置 | 用途 |
| --- | --- |
| `id` | 注册持久化 Agent 时使用的稳定标识符（使用 `world` 时必填）。 |
| `harness` | Harness 适配器实例（例如 `claudeCode`）。 |
| `world` | 持久化 World 后端（例如 `@workflow/world-vercel` 或 `@workflow/world-local`）。 |
| `getSandboxSession` | 根据 `{ sandboxId, abortSignal, getSandboxTemplate }` 解析或创建沙箱会话的回调。 |
| `model` | Harness 运行时使用的模型标识符。 |
| `reasoning` | 推理强度级别（`'low'`、`'medium'`、`'high'` 等）。 |
| `providerOptions` | 转发至模型请求的额外 AI SDK 供应商专属选项。 |
| `instructions` | Agent 的系统指令。 |
| `headers` | 随模型请求发送的额外 HTTP 请求头。 |
| `skills` | 提供给 Harness 的可复用 Skill 集合。 |
| `tools` | 宿主执行的和客户端执行的 AI SDK 工具。 |
| `mcpServers` | 暴露给 Harness 的远程 Streamable HTTP MCP 服务器。 |
| `activeTools` / `inactiveTools` | 活跃的内置工具及宿主工具名称的允许列表或拒绝列表。 |
| `toolsContext` | 仅宿主可见的每个工具的上下文，依据各工具的 `contextSchema` 进行验证。 |
| `runtimeContext` | 向回调与 `StepResult` 暴露的仅宿主可见的运行时上下文。 |
| `callOptionsSchema` / `prepareCall` | 验证可序列化的调用 `options` 并覆盖每轮设置。 |
| `builtinToolApprovalPolicy` | 内置文件读取、文件编辑和 Shell 命令的审批策略。 |
| `toolApproval` | 宿主执行工具的逐工具审批状态。 |
| `output` | 结构化输出规范（`Output.object(...)` 等）。 |
| `stopWhen` | 在非终止性工具步骤后求值的停止条件。 |
| `auth` | 身份验证模式（`'auto'`、`'ai-gateway'`、`'direct'` 或自定义解析器）。 |
| `sandboxConfig` | 工作区目录、信任策略以及沙箱生命周期钩子。 |
| `telemetry` | AI SDK 遥测配置（`TelemetryOptions`）。 |
| `onStart` ... `onEnd` | 构造时的生命周期回调。 |

## 以非持久化模式运行 {#running-in-non-durable-mode}

如果省略 `world`，`HarnessAgent` 将使用 `InMemoryWorld` 以非持久化模式运行，并在进程生命周期内将会话状态存储在内存中。这适合于本地脚本、测试，或由你自行管理持久化的无状态 Serverless 路由。

导出的检查点包含会话存储状态，例如轮换后的 OAuth 凭据。强烈建议将 `WORKFLOW_ENCRYPTION_SECRET` 设置为 32 字节 Base64 密钥（例如 `openssl rand -base64 32`），使 `InMemoryWorld` 能加密静态存储中的会话载荷和导出的检查点。每个导出或恢复检查点的进程必须共享相同的 `WORKFLOW_ENCRYPTION_SECRET` 值。

为了跨请求或进程持久化非持久化模式下的会话，请在一轮结束后调用 `agent.exportCheckpoint()`（在长期运行的进程中传入 `evict: true` 可释放内存状态），保存可 JSON 序列化的检查点，并在下一次请求时将其传给 `agent.createSession({ resumeFrom })`：

```ts
import { HarnessAgent } from '@ai-sdk/harness/agent';
import { claudeCode } from '@ai-sdk/harness-claude-code';
import {
  createVercelNetworkSandboxSession,
  resumeVercelNetworkSandboxSession,
} from '@ai-sdk/sandbox-vercel';

const agent = new HarnessAgent({
  harness: claudeCode,
  getSandboxSession: async ({ sandboxId, abortSignal, getSandboxTemplate }) => {
    try {
      return await resumeVercelNetworkSandboxSession({
        sandboxId,
        abortSignal,
      });
    } catch {
      return createVercelNetworkSandboxSession({
        sandboxId,
        abortSignal,
        template: await getSandboxTemplate(),
      });
    }
  },
});

// First request: create a session, run a turn, and export its checkpoint.
const session = await agent.createSession({
  sandboxId: 'my-sandbox',
});
const first = await agent.generate({
  session,
  prompt: 'Inspect package.json and list the scripts.',
});
console.log(first.text);

const checkpoint = await agent.exportCheckpoint({
  session,
  evict: true,
});
const serialized = JSON.stringify(checkpoint);

// Later request or process: restore the session from the saved checkpoint.
const restored = await agent.createSession({
  sessionId: session.sessionId,
  sandboxId: 'my-sandbox',
  resumeFrom: JSON.parse(serialized),
});
const second = await agent.generate({
  session: restored,
  prompt: 'Now run the test script.',
});
console.log(second.text);
```

## 后续步骤 {#next-steps}

- [工具](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/tools/)：内置工具、宿主工具、客户端工具、MCP 服务器及审批策略。
- [Skill](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/skills/)：可复用的指令集合。
- [UI](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/ui/)：支持持久化运行的 `useChat` Next.js 路由。
- [从 V1 迁移至 V2](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/migrating-from-v1-to-v2/)：适用于从 V1 升级的情况。
