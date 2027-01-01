---
title: "概述"
slug: "docs/ai-sdk-harnesses/overview"
original: "https://ai-sdk.dev/docs/ai-sdk-harnesses/overview"
sourceHash: "c8de9b6c40bef97c75f0ed3923ba82ff953edd67bc973aa8657bfbe8145a0813"
---

AI SDK 的 Harness 抽象让你能通过统一且支持持久化运行的 AI SDK 接口，运行成熟的 Agent 运行框架。Harness 是完整的 Agent 运行时，例如 Claude Code、Codex 或 Pi。它负责超越单次模型调用的能力：访问工作区、内置编程工具、原生会话状态、上下文压缩、权限流程以及运行时专属配置。Harness 适配器可以在沙箱中运行对应的运行时，但不同适配器的执行环境存在差异；使用之前，请查看适配器的运行位置和安全指导。

AI SDK 的 Harness 抽象与供应商/模型抽象彼此独立。供应商将模型提供给 `generateText` 和 `streamText` 等 AI SDK Core 函数。Harness 则将 Agent 运行时提供给 `HarnessAgent`。

使用 Harness 并不意味着放弃自定义能力。`HarnessAgent` 允许提供自己的指令、Skill、AI SDK 工具、远程 MCP 服务器、审批策略、沙箱初始化钩子和遥测，同时保留每个 Harness 强大而独特的运行时行为。

这两种抽象彼此解耦，但会尽可能使用兼容的基础能力。Harness 的输出被映射到 AI SDK 的流与响应类型，因此能够消费 AI SDK 模型流的界面也可以消费 Harness 流。例如，你可以将 `HarnessAgent` 的 `result.stream` 传给 `toUIMessageStream`，然后使用 `useChat` 进行渲染。API 的设计旨在让 AI SDK 用户感到熟悉，但 Harness 运行时具有不同于底层语言模型的概念。适用时遵循 AI SDK 的配置模式，而运行时的行为有所不同时，配置也会有所区别。

Harness 软件包目前属于**实验性功能**。随着早期 API 的不断完善，未来版本之间可能发生破坏性变更。

## 何时使用 Harness {#when-to-use-a-harness}

如果希望已有的 Agent 运行时来主导任务，可以使用 Harness：

- 能够检查和修改沙箱工作区的编程 Agent。
- 拥有自身内置工具及权限模型的 Agent 运行时。
- 能够跨越 Serverless 超时、进程重启以及审批暂停而保留的持久化多轮会话。
- 需要保留原生 Harness 行为，而非通过工具循环重新实现它的工作流。

如果希望直接控制模型调用、工具循环、模型设置或自定义 Agent 架构，则应使用供应商模型。

## 核心概念 {#core-concepts}

Harness 主要由五部分组成：

- `HarnessAgent`：在应用代码中使用的 AI SDK Agent 实现。
- Harness 适配器：连接到运行时的软件包，例如 `@ai-sdk/harness-claude-code`。
- World：存储与队列后端（例如 `@workflow/world-vercel` 或 `@workflow/world-local`），使会话能够跨请求与后台推进保持持久化。
- 沙箱提供方：Harness 运行于其中的隔离文件系统及进程环境。
- 会话：Harness 运行期间的实时对话和工作区状态。

## 兼容的流 {#compatible-streams}

`HarnessAgent.generate()` 返回 AI SDK 的 `GenerateTextResult`。
`HarnessAgent.stream()` 返回 AI SDK 的 `StreamTextResult`。

这意味着可以消费以下熟悉的字段：

- `result.text`
- `result.fullStream` / `result.textStream`
- `result.steps`
- `result.usage` / `result.totalUsage`
- `result.stoppedBy`

Harness 专属事件会转换为兼容的流片段。文字、推理、工具调用、工具结果、用量及结束原因会尽可能采用相同的 AI SDK 数据结构。

## 持久化模式 {#durable-mode}

与语言模型调用不同，Harness 会话拥有状态。会话承载 Harness 运行时、沙箱、工作目录、原生对话历史及等待处理的审批。

配置了 `world` 后，`HarnessAgent` 原生支持持久化运行。可以传入 `@workflow/world` 所提供的 `World` 接口的任意实现，参见[可用 World 实现列表](https://workflow-sdk.dev/worlds)。会话日志、工具执行产生的效果、审批及流历史都会持久化到该 `world` 中，因此任意进程均可利用可序列化的 ID（`sessionId`、`sandboxId` 与 `runId`）重新连接到会话：

会话日志和轮换后的凭据存储在你的 `world` 中。如果使用的 World 实现默认不加密存储，请务必为它配置加密，以保护静态存储中的会话数据。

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
```

### 非持久化模式 {#non-durable-mode}

如果省略 `world`，`HarnessAgent` 会以非持久化模式运行，并在进程的整个生命周期中将会话状态保存在内存中：

```ts
import { HarnessAgent } from '@ai-sdk/harness/agent';
import { claudeCode } from '@ai-sdk/harness-claude-code';
import {
  createVercelNetworkSandboxSession,
  resumeVercelNetworkSandboxSession,
} from '@ai-sdk/sandbox-vercel';

async function getSandboxSession({ sandboxId }: { sandboxId: string }) {
  try {
    return await resumeVercelNetworkSandboxSession({ sandboxId });
  } catch {
    return createVercelNetworkSandboxSession({ sandboxId });
  }
}

export const agent = new HarnessAgent({
  harness: claudeCode,
  getSandboxSession,
});
```

在非持久化模式下，应用负责导出并持久化会话状态。`HarnessAgent` 在内部使用 `InMemoryWorld`。当 `WORKFLOW_ENCRYPTION_SECRET` 设置为 32 字节的 Base64 密钥时（例如通过 `openssl rand -base64 32` 生成），它会加密存储的载荷以及导出的检查点。只要需要持久化导出的检查点，就强烈推荐设置 `WORKFLOW_ENCRYPTION_SECRET`，且所有导出与恢复检查点的进程都必须共享同一个密钥。关于不使用 `world` 时如何导出与恢复检查点，参见[以非持久化模式运行](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-agent/#running-in-non-durable-mode)。

## 后续步骤 {#next-steps}

- [HarnessAgent](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-agent/)：主要 API。
- [工具](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/tools/)：内置工具、宿主工具、客户端工具、MCP 服务器及审批策略。
- [Skill](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/skills/)：可复用的指令集合。
- [Harness 适配器](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-adapters/)：已实现的运行时。
- [UI](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/ui/)：支持持久化运行的 `useChat` 路由。
- [终端 UI](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/terminal-ui/)：`@ai-sdk/tui`。
- [从 V1 迁移至 V2](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/migrating-from-v1-to-v2/)：适用于升级现有 V1 Harness 代码。
