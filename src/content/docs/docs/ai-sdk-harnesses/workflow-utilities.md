---
title: "Workflow 工具函数"
slug: "docs/ai-sdk-harnesses/workflow-utilities"
original: "https://ai-sdk.dev/docs/ai-sdk-harnesses/workflow-utilities"
sourceHash: "99b4bb00a75d9fee5747acce49d2b6bf4d3e0cbd36828211225420267856a60f"
---

**已弃用（仅适用于 `HarnessV1`）：** `@ai-sdk/workflow-harness` 已弃用，且与 `HarnessV2` 适配器不兼容（传入 `HarnessV2` Agent 会抛出错误）。现在，为 `HarnessAgent` 配置 `world`（如 `@workflow/world-vercel` 或 `@workflow/world-local`）后，它就原生支持持久化执行。本页仅保留给仍使用旧版 `HarnessV1` 适配器的应用。参见 [HarnessAgent](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-agent/) 和[从 V1 迁移至 V2](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/migrating-from-v1-to-v2/)。

`@ai-sdk/workflow-harness` 提供辅助工具，用于在[工作流（Workflow）](https://vercel.com/docs/workflow)中运行旧版 `HarnessV1` 的 `HarnessAgent` 轮次。

该包提供可序列化的状态机，以及按时间切片和按语义 Agent 步骤执行轮次的运行器。你需要在自己的 `'use workflow'` 和 `'use step'` 函数中调用对应运行器。

核心 Harness 和工作流文件不依赖特定框架。下方 HTTP 处理器以 Next.js 为例；请根据自己的运行时和 Workflow SDK 集成方式进行调整。如果使用 Next.js，请在按照示例操作之前，确保[已为项目配置 Workflow](https://workflow-sdk.dev/docs/getting-started/next)。

## 安装 {#installation}

```bash
pnpm add @ai-sdk/workflow-harness workflow
```

除了工作流专用的包之外，还需按照 [HarnessAgent](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-agent/) 所示，安装核心 Harness 包、一个 Harness 适配器以及一个沙箱适配器。

## 配置 Harness Agent {#configuring-the-harness-agent}

Agent 基本可以按通常方式配置。使用语义 Agent 步骤时，将 `stopWhen` 设置为 `isStepCount(1)`，使一次 `stream()` 调用完成一个 Agent 步骤。使用时间切片时请省略此配置。

```ts title='harness-workflow/agent.ts' {13-17}
import { HarnessAgent } from '@ai-sdk/harness/agent';
import { claudeCode } from '@ai-sdk/harness-claude-code';
import { isStepCount } from 'ai';

export const agent = new HarnessAgent({
  harness: claudeCode,
  instructions: 'You are a helpful coding assistant.',
  /*
   * Only needed for semantic agent-step workflows.
   * Omit this for time-sliced workflows.
   */
  stopWhen: isStepCount(1),
});
```

## 使用语义 Agent 步骤 {#using-semantic-agent-steps}

语义 Agent 步骤在每个 Agent 步骤后持久化 Harness 轮次。按上方高亮的 `stopWhen` 选项配置共享 Agent，然后在 Workflow step 中调用 `runHarnessAgentStep()`。

### 定义 Agent Step {#defining-the-agent-step}

让 Workflow step 位于独立模块中，并在 step 函数体内动态导入 Agent。这能将 Agent、沙箱适配器和其他 Node.js 依赖排除在工作流 bundle 之外。

```ts title='harness-workflow/agent-step.ts'
import {
  runHarnessAgentStep,
  type HarnessWorkflowState,
} from '@ai-sdk/workflow-harness';

export async function agentStep(
  state: HarnessWorkflowState,
): Promise<HarnessWorkflowState> {
  'use step';

  const { agent } = await import('./agent');
  const {
    createVercelNetworkSandboxSession,
    resumeVercelNetworkSandboxSession,
  } = await import('@ai-sdk/sandbox-vercel');
  const sandboxId = `harness-${state.sessionId}`;
  const isFirstStep = state.resumeFrom == null && state.continueFrom == null;
  const sandboxSession = isFirstStep
    ? await createVercelNetworkSandboxSession({
        sandboxId,
        runtime: 'node24',
        ports: [4000],
        template: await agent.getSandboxTemplate(),
      })
    : await resumeVercelNetworkSandboxSession({ sandboxId });

  return runHarnessAgentStep({
    agent,
    state,
    sandboxSession,
  });
}
```

### 定义语义 Agent 步骤工作流 {#defining-the-semantic-agent-step-workflow}

创建工作流状态，并在 Agent 仍有后续工作时持续调度 `agentStep()`。

```ts title='harness-workflow/workflow.ts'
import { agentStep } from './agent-step';
import {
  createHarnessWorkflowState,
  finalizeHarnessWorkflow,
  type HarnessWorkflowInput,
} from '@ai-sdk/workflow-harness';

export async function agentWorkflow(input: {
  messages: NonNullable<HarnessWorkflowInput['messages']>;
  sessionId: string;
}) {
  'use workflow';

  let state = createHarnessWorkflowState(input);

  do {
    state = await agentStep(state);
  } while (state.status === 'ready_for_next_step');

  return finalizeHarnessWorkflow(state);
}
```

该示例只涵盖工作流执行的基础部分。对于多轮会话，你必须在各次工作流运行之间持久化 Harness 会话的 `resumeFrom` 状态。参见[恢复状态的持久化](#resume-persistence)。

每个 `ready_for_next_step` 结果都携带 `continueFrom`，使下一个 Workflow step 能继续同一未完成的轮次。当轮次完成时，`finalizeHarnessWorkflow()` 返回结果；如果工作流失败，则抛出错误。

### 启动语义 Agent 步骤工作流 {#starting-the-semantic-agent-step-workflow}

从服务端代码启动工作流。下面的 Next.js 路由转换 AI SDK UI 消息、启动 `agentWorkflow()`，然后返回工作流的 AI SDK UI 消息流。传入转换后的消息，让 `HarnessAgent` 能够区分新的用户轮次、工具审批后的续接，以及工具结果后的续接。

```ts title='app/api/harness-workflow/route.ts'
import { agentWorkflow } from '../../../harness-workflow/workflow';
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  type UIMessage,
  type UIMessageChunk,
} from 'ai';
import { start } from 'workflow/api';

export async function POST(request: Request) {
  const body: {
    id?: string;
    messages: UIMessage[];
  } = await request.json();

  if (!body.id) {
    return new Response('Missing chat ID', { status: 400 });
  }

  const messages = await convertToModelMessages(body.messages);
  const run = await start(agentWorkflow, [
    {
      messages,
      sessionId: body.id,
    },
  ]);

  return createUIMessageStreamResponse({
    stream: run.readable as ReadableStream<UIMessageChunk>,
  });
}
```

工作流状态中的 `sessionId` 标识 Harness 会话。Step 在首次创建沙箱之前从它派生 `sandboxId`，并在后续 Step 中使用同一 ID 重新连接。状态不会序列化一个正在运行的沙箱。将 `agent.ts`、`agent-step.ts`、`workflow.ts` 和路由分别放在独立模块中，以免工作流 bundle 包含大量依赖 Node.js 的 Agent、沙箱或框架依赖。

## 使用时间切片 {#using-time-slices}

时间切片在实际时间的边界处持久化长时间运行的 Harness 轮次。省略共享 Agent 中高亮的 `stopWhen` 选项，然后从 Workflow step 调用 `runHarnessAgentTimeSlice()`。该函数默认使用 750 秒的时间预算；传入 `timeSliceSeconds` 可以选择不同的预算。

预算从调用 `runHarnessAgentTimeSlice()` 时开始计算。它包含会话连接沙箱所需的时间，但不包含 Step 在调用之前完成的工作（如恢复沙箱），因此应为这些工作预留时间。

连接过程绝不会被提前截断。如果连接耗时超过预算，该切片会在读取输出之前挂起轮次。时间预算应明显高于通常的连接时间，否则轮次无法取得任何进展。

### 定义时间切片 Step {#defining-the-time-slice-step}

与语义 Agent 步骤一样，将 Workflow step 放在独立模块中。

```ts title='harness-workflow/time-slice-step.ts'
import {
  runHarnessAgentTimeSlice,
  type HarnessWorkflowState,
} from '@ai-sdk/workflow-harness';

export async function timeSliceStep(
  state: HarnessWorkflowState,
): Promise<HarnessWorkflowState> {
  'use step';

  const { agent } = await import('./agent');
  const {
    createVercelNetworkSandboxSession,
    resumeVercelNetworkSandboxSession,
  } = await import('@ai-sdk/sandbox-vercel');
  const sandboxId = `harness-${state.sessionId}`;
  const isFirstStep = state.resumeFrom == null && state.continueFrom == null;
  const sandboxSession = isFirstStep
    ? await createVercelNetworkSandboxSession({
        sandboxId,
        runtime: 'node24',
        ports: [4000],
        template: await agent.getSandboxTemplate(),
      })
    : await resumeVercelNetworkSandboxSession({ sandboxId });

  return runHarnessAgentTimeSlice({
    agent,
    state,
    sandboxSession,
  });
}
```

### 定义时间切片工作流 {#defining-the-time-sliced-workflow}

创建工作流状态，并在 Agent 仍有后续工作时持续调度 `timeSliceStep()`。

```ts title='harness-workflow/workflow.ts'
import { timeSliceStep } from './time-slice-step';
import {
  createHarnessWorkflowState,
  finalizeHarnessWorkflow,
  type HarnessWorkflowInput,
} from '@ai-sdk/workflow-harness';

export async function timeSliceWorkflow(input: {
  messages: NonNullable<HarnessWorkflowInput['messages']>;
  sessionId: string;
}) {
  'use workflow';

  let state = createHarnessWorkflowState(input);

  do {
    state = await timeSliceStep(state);
  } while (state.status === 'ready_for_next_step');

  return finalizeHarnessWorkflow(state);
}
```

这个示例仅涵盖工作流执行的基础部分。对于多轮会话，你必须在各次工作流运行之间持久化 Harness 会话的 `resumeFrom` 状态。参见[恢复状态的持久化](#resume-persistence)。

每个 `ready_for_next_step` 结果都携带 `continueFrom`，使下一个 Workflow step 能继续同一未完成的轮次。当轮次完成时，`finalizeHarnessWorkflow()` 返回结果；如果工作流失败，则抛出错误。

### 启动时间切片工作流 {#starting-the-time-sliced-workflow}

从服务端代码启动工作流。与语义 Agent 步骤一样，传入转换后的消息，让 `HarnessAgent` 能区分新的用户轮次、工具审批后的续接，以及工具结果后的续接。

```ts title='app/api/harness-workflow/route.ts'
import { timeSliceWorkflow } from '../../../harness-workflow/workflow';
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  type UIMessage,
  type UIMessageChunk,
} from 'ai';
import { start } from 'workflow/api';

export async function POST(request: Request) {
  const body: {
    id?: string;
    messages: UIMessage[];
  } = await request.json();

  if (!body.id) {
    return new Response('Missing chat ID', { status: 400 });
  }

  const messages = await convertToModelMessages(body.messages);
  const run = await start(timeSliceWorkflow, [
    {
      messages,
      sessionId: body.id,
    },
  ]);

  return createUIMessageStreamResponse({
    stream: run.readable as ReadableStream<UIMessageChunk>,
  });
}
```

如果使用 Next.js，请通过 `withWorkflow()` 包装配置，使 Workflow SDK 转换 `'use workflow'` 和 `'use step'` 模块。其他框架有各自的 Workflow SDK 配置方式。

```js title='next.config.js'
import { withWorkflow } from 'workflow/next';

const nextConfig = {};

export default withWorkflow(nextConfig);
```

工作流状态中的 `sessionId` 标识 Harness 会话。Step 从它派生 `sandboxId`；否则，必须单独持久化 `sandboxSession.id`，才能在不同 Step 之间重新连接。将 `agent.ts`、`time-slice-step.ts`、`workflow.ts` 和路由分别放在独立模块中，以免工作流 bundle 包含大量依赖 Node.js 的 Agent、沙箱或框架依赖。

`destroyOnFinish` 会销毁 Harness 会话，但绝不会销毁所提供的沙箱。当后续 Step 不再需要重新连接时，调用方可以显式调用网络会话上的 `sandboxSession.destroy()`。绝不能在后续 Step 仍需恢复沙箱的时间切片边界处销毁它。

## 恢复状态的持久化 {#resume-persistence}

在当前工作流运行期间，Workflow 会自动持久化每个 Step 返回的 `HarnessWorkflowState`，其中包括 `continueFrom`。要在不同用户轮次的独立工作流运行之间延续原生 Harness 会话，请按 `sessionId` 持久化不透明的 `resumeFrom` 状态。

对于沙箱桥接适配器，`resumeFrom` 和 `continueFrom` 包含授权重新连接到运行中桥接服务的私钥。Workflow 会将该密钥与 Step 状态一同保存，因此请将 Workflow 存储以及任何恢复状态存储都视为敏感数据。

语义 Agent 步骤和时间切片采用相同的存储实现。本示例使用 Workflow step，因为文件系统访问必须留在工作流函数本身之外。在生产环境中，请使用持久存储而非本地文件。

```ts title='harness-workflow/resume-store.ts'
import type { HarnessV1ResumeSessionState } from '@ai-sdk/harness';
import { safeParseJSON } from '@ai-sdk/provider-utils';

const RESUME_DIR = '.harness-sessions';

function fileName(sessionId: string): string {
  return `${sessionId.replace(/[^a-zA-Z0-9_-]/g, '_')}.json`;
}

export async function loadResumeStep(
  sessionId: string,
): Promise<HarnessV1ResumeSessionState | undefined> {
  'use step';

  const { readFile } = await import('node:fs/promises');
  const { join } = await import('node:path');

  let text: string;
  try {
    text = await readFile(
      join(process.cwd(), RESUME_DIR, fileName(sessionId)),
      'utf8',
    );
  } catch {
    return undefined;
  }

  const parsed = await safeParseJSON({ text });

  return parsed.success
    ? (parsed.value as unknown as HarnessV1ResumeSessionState)
    : undefined;
}

export async function persistResumeStep({
  sessionId,
  resumeState,
}: {
  sessionId: string;
  resumeState: HarnessV1ResumeSessionState | undefined;
}): Promise<void> {
  'use step';

  if (!resumeState) return;

  const { mkdir, writeFile } = await import('node:fs/promises');
  const { join } = await import('node:path');
  const dir = join(process.cwd(), RESUME_DIR);

  await mkdir(dir, { recursive: true });
  await writeFile(join(dir, fileName(sessionId)), JSON.stringify(resumeState));
}
```

创建工作流状态之前加载上一次的 `resumeFrom` 状态，然后在执行循环结束之后持久化更新后的值。两种工作流方案的集成点相同。

### 语义 Agent 步骤工作流 {#semantic-agent-step-workflow}

```ts title='harness-workflow/workflow.ts'
import { agentStep } from './agent-step';
import { loadResumeStep, persistResumeStep } from './resume-store';
import {
  createHarnessWorkflowState,
  finalizeHarnessWorkflow,
  type HarnessWorkflowInput,
} from '@ai-sdk/workflow-harness';

export async function agentWorkflow(input: {
  messages: NonNullable<HarnessWorkflowInput['messages']>;
  sessionId: string;
}) {
  'use workflow';

  const resumeFrom = await loadResumeStep(input.sessionId);
  let state = createHarnessWorkflowState({ ...input, resumeFrom });

  do {
    state = await agentStep(state);
  } while (state.status === 'ready_for_next_step');

  await persistResumeStep({
    sessionId: state.sessionId,
    resumeState: state.resumeFrom,
  });

  return finalizeHarnessWorkflow(state);
}
```

### 时间切片工作流 {#time-sliced-workflow}

```ts title='harness-workflow/workflow.ts'
import { loadResumeStep, persistResumeStep } from './resume-store';
import { timeSliceStep } from './time-slice-step';
import {
  createHarnessWorkflowState,
  finalizeHarnessWorkflow,
  type HarnessWorkflowInput,
} from '@ai-sdk/workflow-harness';

export async function timeSliceWorkflow(input: {
  messages: NonNullable<HarnessWorkflowInput['messages']>;
  sessionId: string;
}) {
  'use workflow';

  const resumeFrom = await loadResumeStep(input.sessionId);
  let state = createHarnessWorkflowState({ ...input, resumeFrom });

  do {
    state = await timeSliceStep(state);
  } while (state.status === 'ready_for_next_step');

  await persistResumeStep({
    sessionId: state.sessionId,
    resumeState: state.resumeFrom,
  });

  return finalizeHarnessWorkflow(state);
}
```

## 相关内容 {#related}

- [HarnessAgent](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-agent/)
- [Harness 适配器](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-adapters/)
- [UI](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/ui/)
