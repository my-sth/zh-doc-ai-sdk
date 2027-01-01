---
title: "从 V1 迁移至 V2"
slug: "docs/ai-sdk-harnesses/migrating-from-v1-to-v2"
original: "https://ai-sdk.dev/docs/ai-sdk-harnesses/migrating-from-v1-to-v2"
sourceHash: "aae50733437141e14f81bd7b2959afeaad4dab5210318ae576ff4fbf3c62c1e3"
---

`HarnessAgent` V2 使用由 World（`@workflow/world-vercel` 或 `@workflow/world-local`）支持的原生持久化执行，替代 V1 的会话模型。此外，沙箱内的 Harness 适配器不再使用桥接层进行宿主与沙箱之间的通信。

在底层，Harness 适配器规范已全面更换，由 `HarnessV2` 规范取代 `HarnessV1`。不过，面向使用者的 API 大体保持向后兼容，因此只需做少量调整。本指南涵盖从 V1 迁移至 V2 时面向使用者的所有变化。当你从之前实现 `HarnessV1` 的 Harness 适配器切换至实现 `HarnessV2` 的新版适配器时，这些变化与你相关。详情请参见 [Harness 适配器](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-adapters/)。

始终同时升级 `@ai-sdk/harness` 和你的 Harness 适配器包（例如 `pnpm add @ai-sdk/harness@latest @ai-sdk/harness-claude-code@latest`）。不支持将 `HarnessV2` 适配器与旧版 `@ai-sdk/harness` 1.x 搭配使用。

## 原生持久化执行取代 `@ai-sdk/workflow-harness` 和手动分离 {#native-durability-replaces-ai-sdkworkflow-harness-and-manual-detach}

在 V1 中，持久化执行需要使用 `@ai-sdk/workflow-harness` 包装 `HarnessAgent`，或者手动调用 `session.detach()`、`session.stop()` 和 `session.suspendTurn()`，以持久化不透明的 `resumeFrom` / `continueFrom` 数据块。

在 V2 中，这只需向 `new HarnessAgent({ id, harness, world, getSandboxSession })` 传入 `world` 和稳定的 `id` 即可。`@ai-sdk/workflow-harness` 已弃用，**不支持** `HarnessV2` 适配器（如果传入 `HarnessV2` Agent，就会抛出错误）。相反，`HarnessAgent` 围绕其 `World` 契约构建，原生支持持久化执行。

现有 V1 会话（由 V1 持久化的 `resumeFrom` / `continueFrom` 状态）与 V2 不兼容，也无法通过 `HarnessV2` 适配器恢复；请完成或丢弃已存储的 V1 会话，并在升级后启动新会话。

会话状态会自动持久化到 `world` 中。要跨请求恢复一个持久化会话，请保存 `{ sessionId, sandboxId, runId }` 并调用 `agent.createSession({ sessionId, sandboxId, runId })`。

在 Next.js 中，使用来自 `@ai-sdk/harness/next` 的 `withDurableHarnessAgent` 包装 `next.config.ts`，以暴露后台队列处理器路由。

如果有意不使用 `world`（非持久化内存模式），请将 `session.detach()` 替换为 `agent.exportCheckpoint({ session, evict: true })`，以得到可供保存的会话状态。将检查点传入 `agent.createSession({ sandboxId, resumeFrom })`，即可在另一个进程中继续会话。

## 通过 `getSandboxSession` 解析沙箱 {#resolve-sandboxes-via-getsandboxsession}

在 V1 中，你向 `agent.createSession({ sandboxSession })` 传入 `sandboxSession`。

在 V2 中，`HarnessAgent` 构造函数**必须**提供 `getSandboxSession`（即使同时向 `createSession()` 传入现有 `sandboxSession`）。它按 `sandboxId` 恢复现有沙箱，或者在沙箱尚不存在时创建它，使前台请求和后台推进任务都可以按需解析沙箱。

向 `agent.createSession({ sandboxId })` 传入 `sandboxId`。也可以继续传入一个已经实例化的 `sandboxSession`，但该实例仅在同一进程内使用。对于持久化后台推进任务，只会保存它的 `sandboxId`，以便在另一进程中复用同一个沙箱。

`HarnessV2` 适配器不再需要桥接端口，因此创建沙箱时可以省略 `ports: [4000]` 等开放端口声明。如果预先准备了可复用的沙箱快照，仍然可以使用 `agent.getSandboxTemplate()`。

```ts
// Before (V1)
const sandboxSession = await createVercelNetworkSandboxSession({
  runtime: 'node24',
  ports: [4000],
  template: await agent.getSandboxTemplate(),
});
const session = await agent.createSession({ sandboxSession });

// After (V2)
const agent = new HarnessAgent({
  id: 'coding-assistant',
  harness: claudeCode,
  world: createWorld(),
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
        runtime: 'node24',
        template: await getSandboxTemplate(),
      });
    }
  },
});
const session = await agent.createSession({ sandboxId: 'my-sandbox' });
```

## 内置工具审批：`builtinToolApprovalPolicy` 取代 `permissionMode` {#built-in-tool-approvals-builtintoolapprovalpolicy-replaces-permissionmode}

在 V1 中，内置工具审批使用 `permissionMode`（`'allow-all'`、`'allow-edits'`、`'allow-reads'`）。

在 V2 中，`permissionMode` 已弃用（传入它会记录警告；除非已设置 `builtinToolApprovalPolicy`，否则会映射到默认策略）。请迁移至 `builtinToolApprovalPolicy`，它支持按类别设置默认值，以及路径或命令规则：

```ts
// Before (V1)
new HarnessAgent({
  harness: pi,
  permissionMode: 'allow-edits',
});

// After (V2)
new HarnessAgent({
  id: 'coding-assistant',
  harness: pi,
  world: createWorld(),
  getSandboxSession,
  builtinToolApprovalPolicy: {
    status: 'user-approval',
    overrides: {
      fileReads: {
        status: 'user-approval',
        rules: [{ path: '$WORKDIR/**', status: 'approved' }],
      },
      fileEdits: {
        status: 'user-approval',
        rules: [
          { path: '$WORKDIR/**', status: 'approved' },
          { path: '/**/AGENTS.md', status: 'user-approval' },
          { path: '/**/.agents/**', status: 'user-approval' },
        ],
      },
    },
  },
});
```

对于由宿主执行的工具，请在 `HarnessAgent` 上通过 `toolApproval` 配置审批，而不是在各工具定义中设置 `needsApproval`。

## 适配器选项迁移至 `HarnessAgent` {#adapter-options-moved-to-harnessagent}

之前传入各适配器创建函数的一些选项，现在在 `new HarnessAgent(...)` 上具有统一的顶层对应选项：

| 适配器 | V1 创建函数选项 | V2 `HarnessAgent` 选项 |
| --- | --- | --- |
| 所有适配器 | `auth` | `auth`（`'auto'`、`'ai-gateway'`、`'direct'`、`'login'` 或 `{ mode, env, provider, readHostUserCredentials }`） |
| 所有适配器 | `mcpServers` | `mcpServers`（远程 Streamable HTTP 服务器） |
| Claude Code | `thinking` / `effort` | `reasoning` |
| Codex | `reasoningEffort` | `reasoning` |
| fx | `effort`、`headers` | `reasoning`、`headers` |
| OpenCode | `reasoningVariant`、`provider` | `reasoning`、`auth: { provider }` |
| Pi | `thinkingLevel` | `reasoning` |

对于 `auth`，如果之前直接传入环境变量记录，例如 `auth: { ANTHROPIC_API_KEY: key }`，现在请将其包裹在 `auth: { env: { ANTHROPIC_API_KEY: key } }` 中。

## 内置工具名称与 `canonicalTool` 元数据 {#built-in-tool-names-and-canonicaltool-metadata}

在 V2 中，内置工具始终使用真实的原生工具名称，而不是经过重命名的跨 Harness 别名。跨 Harness 的通用工具映射（例如文件读取、文件编辑以及 Shell 命令）现在通过 `toolMetadata.canonicalTool` 暴露。

这主要影响 UI 中内置工具调用和结果的渲染：应检查 `canonicalTool` 元数据（或 Harness 的原生工具名称），而不是假设 V1 中重命名的通用工具名称仍然存在。

## 仅在构造函数中接收不可序列化设置 {#constructor-only-unserializable-settings}

由于持久化后台推进任务会在任意进程中从构造函数重新构建 `HarnessAgent`，不可序列化的选项只允许传入 `new HarnessAgent(...)`，而 `generate()`、`stream()`、`prompt()` 和 `createSession()` 会拒绝这些选项：

- 将每次调用的生命周期回调（`onStart`、`onStepStart`、……、`onEnd`）、`telemetry` 和 `stopWhen` 移至 `HarnessAgent` 的构造函数。
- 不要向 `createSession()` 传入 `toolsContext` 或 `runtimeContext`；应在 `prepareCall` 内从可序列化的 `call.options` 派生每个轮次的值。
- 不要在 `prepareCall` 中覆盖 `tools`；在构造函数中声明全部宿主工具，然后使用 `activeTools` 或 `inactiveTools` 在每个轮次控制其启用状态。

## 继续客户端工具及 `stopWhen` 切片 {#continuing-client-tools-and-stopwhen-slices}

在 V1 中，继续已挂起的轮次需要调用 `session.suspendTurn()`、使用 `continueFrom`，并调用 `agent.continueStream()` / `agent.continueGenerate()`。

在 V2 中：

- 检查 `result.stoppedBy`（`'tool-without-execute'`、`'approval'`、`'stop-condition'` 或 `'model'`）。
- 使用 `generate()` / `stream()` 时：
  - 对于客户端工具，传入一个包含 `tool-result` 片段的尾部 `tool` 消息（或者使用 `useChat` 的 `addToolOutput()` + `sendMessage()`）。
  - 对于 `stopWhen` 或暂停的轮次，调用 `generate({ session, messages: [] })` / `stream({ session, messages: [] })`（或使用 `useChat` 的 `sendMessage()`）。
- 使用细粒度 API 时，可调用 `agent.sendToolResults({ session, results })`、`agent.sendToolApprovalResponses({ session, responses })` 和 `agent.continue({ session })`，随后调用 `agent.drive({ session })`。

## 可观测性 {#observability}

`debug` 和 `onLog` 已弃用，会发出弃用警告。请使用 AI SDK 的 `telemetry` 设置（或通过 `registerTelemetry(...)` 全局注册的集成，例如 `@ai-sdk/otel` 或 `@vercel/agent-runs/ai-sdk`）。

## 相关内容 {#related}

- [HarnessAgent](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-agent/)
- [工具](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/tools/)
- [Harness 适配器](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-adapters/)
