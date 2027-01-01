---
title: "WorkflowAgent"
slug: "docs/agents/workflow-agent"
original: "https://ai-sdk.dev/docs/agents/workflow-agent"
sourceHash: "60f9874494cd41ff36f43d3631018b4c80f527164b2c97e9ae0ce17748c24955"
---

`@ai-sdk/workflow` 的 `WorkflowAgent` 专为构建在[工作流（Workflow）](https://vercel.com/docs/workflow)中运行的**持久、可恢复 Agent** 而设计。它像 [`ToolLoopAgent`](/zh-doc-ai-sdk/docs/agents/building-agents/) 一样运行工具循环，并增加自动状态持久化、工具 Schema 序列化，以及能够跨越工作流步骤边界的工具审批流程。

## 为什么需要持久 Agent？ {#why-durable-agents}

有关持久执行、恢复保证和可用 Agent 集成的概览，请参阅[持久执行](/zh-doc-ai-sdk/docs/agents/durability/)。

如果想利用 Azure Durable Task Scheduler 为现有 `ToolLoopAgent` 增加持久性，请参阅 [Azure Durable Task](https://ai-sdk.dev/providers/adapters/azure-durable-task)。

标准的 `ToolLoopAgent` 完全在内存中运行，一旦进程崩溃，所有进度都会丢失。对于需要进行多次工具调用的生产级 Agent，这会带来以下问题：

- **状态保存**：长时间运行的 Agent 循环需要跨进程边界持久化状态。
- **可恢复性**：某个步骤失败时，希望从最近的检查点重试，而非从头开始。
- **人工参与（human-in-the-loop）**：需要用户审批的工具必须暂停 Agent，之后再恢复。
- **可观测性**：每个工具调用作为独立的工作流步骤运行，在仪表盘中可见。

`WorkflowAgent` 通过在工作流内运行解决这些问题，每次工具执行都可以作为具有自动重试能力的持久步骤。

## 何时选用 WorkflowAgent 或 ToolLoopAgent？ {#when-to-use-workflowagent-vs-toolloopagent}

| | ToolLoopAgent | WorkflowAgent |
| --- | --- | --- |
| **包** | `ai` | `@ai-sdk/workflow` |
| **运行时** | 内存 | 工作流 |
| **持久性** | 崩溃时丢失 | 重启后保留 |
| **工具重试** | 手动 | 自动（通过工作流步骤） |
| **人工审批** | 内置 | 内置，且能跨暂停保留 |
| **`generate()` 方法** | 支持 | 支持持久非流式模型调用 |
| **`stream()` 方法** | 支持 | 主要 API |
| **流输出** | `streamText` 返回值 | `writable` 参数，写入 `ModelCallStreamPart` |

对于不需要持久性的简单场景，请使用 `ai` 包中的 [`ToolLoopAgent`](/zh-doc-ai-sdk/docs/agents/building-agents/)。

这两个类的选项、回调和结果有所不同。迁移代码前，请阅读[与 ToolLoopAgent 的区别](#differences-from-toolloopagent)。

## 安装 {#installation}

```bash
npm install @ai-sdk/workflow workflow@5
```

`@ai-sdk/workflow` 要求 Workflow 5，以及对等依赖 `ai` 和 `zod`。`workflow` 包提供 Workflow DevKit 运行时（`getWritable`、`'use workflow'`、`'use step'`）。

## 创建 WorkflowAgent {#creating-a-workflowagent}

通过实例化 `WorkflowAgent` 类，传入模型、指令及工具，即可定义 Agent：

```ts
import { WorkflowAgent } from '@ai-sdk/workflow';
import { tool } from 'ai';
import { z } from 'zod';

const agent = new WorkflowAgent({
  model: 'anthropic/claude-sonnet-5.5',
  instructions: 'You are a helpful assistant.',
  tools: {
    weather: tool({
      description: 'Get weather for a location',
      inputSchema: z.object({
        location: z.string(),
      }),
      execute: async ({ location }) => ({
        location,
        temperature: 72,
      }),
    }),
  },
});
```

### 模型解析 {#model-resolution}

`model` 参数接受三种形式：

```ts
// String — AI Gateway model ID
new WorkflowAgent({ model: 'anthropic/claude-sonnet-5.5' });

// Provider instance
import { openai } from '@ai-sdk/openai';
new WorkflowAgent({ model: openai('gpt-6-astra') });

// Step function that creates the model inside the model step
new WorkflowAgent({ model: createModel });
```

每次模型调用都在持久步骤中运行，`WorkflowAgent` 将模型传入该步骤。因此模型实例必须能被工作流运行时序列化。AI SDK 供应商提供的模型实例可以序列化，但 [`wrapLanguageModel()`](/zh-doc-ai-sdk/docs/ai-sdk-core/middleware/) 返回的模型不行，因为其方法通过闭包捕获中间件与被包装的模型。收到这类模型时，`WorkflowAgent` 会在模型调用之前抛出错误。

使用中间件时，请传入创建模型的步骤函数。函数使用 `'use step'` 标记，因此工作流将函数引用传给模型步骤，模型步骤调用它来创建模型：

```ts
import { openai } from '@ai-sdk/openai';
import { wrapLanguageModel } from 'ai';
import { WorkflowAgent } from '@ai-sdk/workflow';
import { loggingMiddleware } from './logging-middleware';

async function createModel() {
  'use step';
  return wrapLanguageModel({
    model: openai('gpt-6-astra'),
    middleware: loggingMiddleware,
  });
}

export async function agentWorkflow(prompt: string) {
  'use workflow';
  const agent = new WorkflowAgent({ model: createModel });
  return agent.generate({ prompt });
}
```

这个函数会在每个模型步骤中运行。`prepareStep` 和 `onStepStart` 等工作流回调收到的 `model` 就是该函数，步骤结果报告它创建的模型对应的供应商和模型 ID。在工作流函数内部声明的步骤函数可以使用该工作流中的变量，这些变量会随函数引用传递给步骤。

## 在工作流中使用 Agent {#using-the-agent-in-a-workflow}

`WorkflowAgent` 被设计为在工作流函数内运行，主要集成要点：

1. 使用 `'use workflow'` 标记函数。
2. 将 `getWritable()` 传给 Agent 的 `stream()` 方法。
3. 从 API 路由启动工作流。

### 端到端示例 {#end-to-end-example}

```ts title="workflow/agent-chat.ts"
import { WorkflowAgent, type ModelCallStreamPart } from '@ai-sdk/workflow';
import { convertToModelMessages, tool, type UIMessage } from 'ai';
import { getWritable } from 'workflow';
import { z } from 'zod';

export async function chat(messages: UIMessage[]) {
  'use workflow';

  const modelMessages = await convertToModelMessages(messages);

  const agent = new WorkflowAgent({
    model: 'anthropic/claude-sonnet-5.5',
    instructions: 'You are a flight booking assistant.',
    tools: {
      searchFlights: tool({
        description: 'Search for available flights',
        inputSchema: z.object({
          origin: z.string(),
          destination: z.string(),
          date: z.string(),
        }),
        execute: searchFlightsStep,
      }),
      bookFlight: tool({
        description: 'Book a specific flight',
        inputSchema: z.object({
          flightId: z.string(),
          passengerName: z.string(),
        }),
        execute: bookFlightStep,
      }),
    },
  });

  const result = await agent.stream({
    messages: modelMessages,
    writable: getWritable<ModelCallStreamPart>(),
  });

  return { messages: result.messages };
}
```

```ts title="app/api/chat/route.ts"
import { createModelCallToUIChunkTransform } from '@ai-sdk/workflow';
import { createUIMessageStreamResponse, type UIMessage } from 'ai';
import { start } from 'workflow/api';
import { chat } from '@/workflow/agent-chat';

export async function POST(request: Request) {
  const { messages }: { messages: UIMessage[] } = await request.json();

  const run = await start(chat, [messages]);

  return createUIMessageStreamResponse({
    stream: run.readable.pipeThrough(createModelCallToUIChunkTransform()),
  });
}
```

### 消息转换 {#message-conversion}

`WorkflowAgent.stream()` 接收 `ModelMessage[]`，而非 `UIMessage[]`。收到客户端（通过 `useChat`）的消息时，请先转换：

```ts
import { convertToModelMessages, type UIMessage } from 'ai';

export async function chat(messages: UIMessage[]) {
  'use workflow';

  const modelMessages = await convertToModelMessages(messages);

  const result = await agent.stream({
    messages: modelMessages,
    // ...
  });
}
```

### 可写流 {#writable-streams}

与消费 `ToolLoopAgent` 返回的流不同，`WorkflowAgent` 会将原始 `ModelCallStreamPart` 数据块写入工作流运行时通过 `getWritable()` 提供的 `writable` 流。在响应边界，使用 `createModelCallToUIChunkTransform()` 将其转换为客户端使用的 `UIMessageChunk` 对象：

```ts
import { createModelCallToUIChunkTransform } from '@ai-sdk/workflow';
import { createUIMessageStreamResponse } from 'ai';

// Convert raw model stream parts → UI message chunks
return createUIMessageStreamResponse({
  stream: run.readable.pipeThrough(createModelCallToUIChunkTransform()),
});
```

一个模型调用步骤可能执行多次。如果某次执行没有报告结果（例如模型调用期间函数实例被终止），工作流运行时会重新执行该步骤，两次执行也可能重叠。每次执行在输出之前写入 `reset-step` 事件，为流的各部分附上 `attemptId`。

转换器转发 `reset-step`，使客户端移除前一次执行产生的部分内容，而且只转发其中一次执行的流内容：最新的执行，或模型步骤返回后 `WorkflowAgent` 在下一条流内容上通过 `commitAttemptId` 指定的执行。

工具结果、步骤边界及 `finish` 数据块由后续运行的步骤（通常是下一个模型步骤）写入，并携带 `writeId`。负责写入的步骤可能执行多次，转换器对每个 `writeId` 仅转发一次。

若不使用转换器，直接读取原始 `ModelCallStreamPart` 流，请应用同样的规则。

### 自定义数据部分 {#custom-data-parts}

若要随模型输出发送应用专属的[数据部分（data parts）](/zh-doc-ai-sdk/docs/ai-sdk-ui/streaming-data/)，可在任意步骤中（工具内外均可）通过 `getWritable()` 向同一工作流流写入 `data-*` 数据块。`createModelCallToUIChunkTransform()` 会原样转发 `data-*` 数据块，使它们实时到达 `useChat`，并在 `WorkflowChatTransport` 重新连接时重放：

```ts
import type { UIMessageChunk } from 'ai';
import { getWritable } from 'workflow';

async function reportProgress(percent: number) {
  'use step';

  const writer = getWritable<UIMessageChunk>().getWriter();
  try {
    await writer.write({
      type: 'data-progress',
      id: 'progress',
      data: { percent },
    });
  } finally {
    writer.releaseLock();
  }
}
```

数据部分不属于模型循环，因此不会出现在 `result.steps` 或 `result.messages` 中。如果希望在存储的聊天历史中保留它们，可在工作流中持久化（例如，从写入数据的步骤返回它们，与本轮消息一起保存），或在客户端持久化组装后的 `UIMessage`。对于不应加入 `message.parts` 的数据部分，设置 `transient: true`。

## 使用 WorkflowChatTransport 实现可恢复流式传输 {#resumable-streaming-with-workflowchattransport}

工作流函数可能超时，也可能因网络故障中断。`WorkflowChatTransport` 是 [`ChatTransport`](/zh-doc-ai-sdk/docs/ai-sdk-ui/transport/) 的一种实现，可以自动处理这些中断：它检测缺少 `finish` 事件的流结束，并重新连接，从中断处恢复。

```tsx title="app/page.tsx"
'use client';

import { useChat } from '@ai-sdk/react';
import { WorkflowChatTransport } from '@ai-sdk/workflow/client';
import { useMemo } from 'react';

export default function Chat() {
  const transport = useMemo(
    () =>
      new WorkflowChatTransport({
        api: '/api/chat',
        maxConsecutiveErrors: 5,
      }),
    [],
  );

  const { messages, sendMessage } = useChat({ transport });

  // ... render chat UI
}
```

该传输机制要求 POST 端点返回 `x-workflow-run-id` 响应头，并在 <code v-pre>{api}/{runId}/stream</code> 提供用于重连的 GET 端点：

```ts title="app/api/chat/route.ts"
import { createModelCallToUIChunkTransform } from '@ai-sdk/workflow';
import { createUIMessageStreamResponse, type UIMessage } from 'ai';
import { start } from 'workflow/api';
import { chat } from '@/workflow/agent-chat';

export async function POST(request: Request) {
  const { messages }: { messages: UIMessage[] } = await request.json();
  const run = await start(chat, [messages]);

  return createUIMessageStreamResponse({
    stream: run.readable.pipeThrough(createModelCallToUIChunkTransform()),
    headers: {
      'x-workflow-run-id': run.runId,
    },
  });
}
```

```ts title="app/api/chat/[runId]/stream/route.ts"
import { createModelCallToUIChunkTransform } from '@ai-sdk/workflow';
import { createUIMessageStreamResponse } from 'ai';
import type { NextRequest } from 'next/server';
import { getRun } from 'workflow/api';

export async function GET(
  request: NextRequest,
  { params }: { params: Promise<{ runId: string }> },
) {
  const { runId } = await params;
  const startIndex = Number(
    new URL(request.url).searchParams.get('startIndex') ?? '0',
  );
  if (!Number.isSafeInteger(startIndex) || startIndex < 0) {
    return Response.json(
      { error: 'startIndex must be a non-negative safe integer' },
      { status: 400 },
    );
  }

  const run = await getRun(runId);
  const readable = run
    .getReadable({ startIndex: 0 })
    .pipeThrough(
      createModelCallToUIChunkTransform({ uiStartIndex: startIndex }),
    );

  return createUIMessageStreamResponse({
    stream: readable,
    headers: {
      'x-workflow-run-id': runId,
    },
  });
}
```

`WorkflowChatTransport` 对 `UIMessageChunk` 对象计数，而持久的 `WorkflowAgent` 流存储的是原始 `ModelCallStreamPart` 对象。如上所示，请从索引 `0` 重放原始流，在 `createModelCallToUIChunkTransform()` 中应用非负 UI 游标。负数起始索引要求持久流已经存储 `UIMessageChunk` 对象，不能用于这种原始流到 UI 的转换。

完整 API 参考见 [`WorkflowChatTransport`](/zh-doc-ai-sdk/docs/reference/ai-sdk-workflow/workflow-chat-transport/)。

## 将工具作为工作流步骤 {#tools-as-workflow-steps}

使用 `'use step'` 标记工具 execute 函数，使它们成为持久工作流步骤。这样每次工具调用都具有：

- **自动重试**：失败的工具调用自动重试（默认尝试 3 次）。
- **持久性**：进程重启后仍保留结果。
- **可观测性**：每次工具调用作为独立步骤出现在工作流仪表盘。

```ts
async function searchFlightsStep(input: {
  origin: string;
  destination: string;
  date: string;
}) {
  'use step';
  const response = await fetch(`https://api.flights.example/search?...`);
  return response.json();
}

async function bookFlightStep(input: {
  flightId: string;
  passengerName: string;
}) {
  'use step';
  const response = await fetch('https://api.flights.example/book', {
    method: 'POST',
    body: JSON.stringify(input),
  });
  return response.json();
}
```

未使用 `'use step'` 标记的工具仍然有效，但作为普通内存函数运行，不具有持久性保证。

### 工具步骤中的对话消息 {#conversation-messages-in-tool-steps}

每个工具在 `execute` 函数的第二个参数中以 `messages` 接收对话。当 `execute` 是一个工作流步骤时，参数会保存为步骤输入，所以每次调用工具都会再次保存整个对话。在长对话或包含大量附件时，这占据运行所存储的大部分内容。

每个步骤或重放批次的工具和回调会共享一个浅冻结的 `messages` 数组。在共享数组上使用 `messages.reverse()` 等原地操作会抛出 `TypeError`。若在 `execute` 内发生，Agent 会报告工具错误。请改用 `[...messages].reverse()`。副本仍共享各消息对象，因此也应将它们视为只读。

如果工具不读取 `messages`，可将 `includeMessagesInToolExecution` 设置为 `false`。工具之后会收到空的 `messages` 数组：

```ts
const agent = new WorkflowAgent({
  model,
  tools,
  includeMessagesInToolExecution: false,
});
```

也可以将配置传给 `generate()` 或 `stream()`，覆盖构造函数中的值。默认值为 `true`。`onToolExecutionStart` 等回调在工作流中运行，始终接收对话。

## 工具审批 {#tool-approval}

人工审批可通过工具定义上的 `needsApproval` 或 Agent 上的 `toolApproval` 配置。`toolApproval` 优先于 `needsApproval`。工具调用需要用户批准时，Agent 暂停，并向可写流发出审批请求。工作流挂起，直到用户批准或拒绝：

```ts
const agent = new WorkflowAgent({
  model: 'anthropic/claude-sonnet-5.5',
  tools: {
    bookFlight: tool({
      description: 'Book a flight',
      inputSchema: z.object({
        flightId: z.string(),
        passengerName: z.string(),
      }),
      needsApproval: true, // Always require approval
      execute: bookFlightStep,
    }),
    cancelBooking: tool({
      description: 'Cancel a booking',
      inputSchema: z.object({ bookingId: z.string() }),
      // Conditional approval based on input
      needsApproval: async input => {
        return input.bookingId.startsWith('VIP-');
      },
      execute: cancelBookingStep,
    }),
  },
});
```

由于工作流具有持久性，审批请求在进程重启后仍然存在；即使用户几小时后才批准，Agent 也能恢复运行。

当审批取决于工具集合、调用或运行时上下文，或工具没有设置 `needsApproval` 时，请使用 `toolApproval`。配置中的函数在工作流上下文中运行，不在持久模型步骤内：

```ts
const agent = new WorkflowAgent({
  model: 'anthropic/claude-sonnet-5.5',
  tools: {
    bookFlight: tool({
      description: 'Book a flight',
      inputSchema: z.object({ flightId: z.string() }),
      execute: bookFlightStep,
    }),
  },
  toolApproval: {
    bookFlight: 'user-approval',
  },
});
```

被配置标记为 `'approved'` 的调用在同一步骤执行。被标记为 `'denied'` 的调用不执行：模型收到 `execution-denied` 工具结果，循环继续。两种决策都不会暂停工作流。`step.content` 通过自动审批请求与审批回复记录这两种决策。与 `ToolLoopAgent` 有两处差别：`step.response.messages` 中的工具消息只包含工具结果，而 `ToolLoopAgent` 还在其中添加审批回复部分；在 `stream()` 中，审批部分在 `step.content` 中位于工具结果之后，而 `ToolLoopAgent` 将其放在工具调用旁。

### 已签名的工具审批 {#signed-tool-approvals}

客户端提供的消息历史可能在重放至工作流之前被修改。对于执行敏感操作的工具，请配置 `experimental_toolApprovalSecret`，对审批请求进行身份验证：

```ts {4}
const agent = new WorkflowAgent({
  model: 'anthropic/claude-sonnet-5.5',
  experimental_toolApprovalSecret: {
    environmentVariable: 'TOOL_APPROVAL_SECRET',
  },
  tools: {
    bookFlight: tool({
      description: 'Book a flight',
      inputSchema: z.object({ flightId: z.string() }),
      needsApproval: true,
      execute: bookFlightStep,
    }),
  },
});
```

Agent 对审批 ID、工具调用 ID、工具名称及已验证的输入进行 HMAC 签名。重放已获批准的消息历史时，签名缺失或无效会阻止工具执行。签名会贯穿持久模型调用流、`createModelCallToUIChunkTransform()`、`addToolApprovalResponse()` 与 `convertToModelMessages()`，并保持不变。

使用至少 32 字节的高熵密钥，并让所有可签发或恢复审批的 Worker 都能访问相同密钥。在使用旧密钥签署的审批尚未完成期间，应保持旧密钥可用；修改密钥会使这些待审批请求失效。

`WorkflowAgent` 只将环境变量名称传入签名和验证步骤。每个步骤从本地环境读取密钥，原始值绝不会包含在步骤参数、持久流部分、回调或遥测事件中。请在每个 Worker 上配置环境变量，不要将密钥值放进 `runtimeContext` 或 `toolsContext`。

也可以向 `agent.stream()` 提供 `experimental_toolApprovalSecret`。调用级的值覆盖构造函数默认值。

## 循环控制 {#loop-control}

`stream()` 不采用默认步骤上限。省略 `stopWhen` 时，它会继续执行，直到模型停止调用工具或满足其他自然终止条件。`generate()` 像 `ToolLoopAgent` 一样默认最多 20 步，并在达到上限时记录相同的警告。

反复调用工具的模型可能进行无限多次模型调用。若需要限制执行时间和成本，请配置明确的终止条件。

控制 Agent 能执行的步骤数量：

```ts
import { isStepCount } from 'ai';

const result = await agent.stream({
  messages,
  stopWhen: isStepCount(10), // Stop after 10 LLM calls
});
```

使用 `stream()` 时，省略 `stopWhen` 已经允许 Agent 继续到工具调用结束。也可使用 `isLoopFinished()` 显式表达该意图，同时移除 `generate()` 默认的 20 步上限：

```ts
import { isLoopFinished } from 'ai';

const result = await agent.stream({
  messages,
  stopWhen: isLoopFinished(),
});
```

对于 `stream()`，`isLoopFinished()` 等价于省略 `stopWhen`。请谨慎使用，因为持续调用工具的模型可能无限期运行并产生高额成本。见 [`isLoopFinished()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/loop-finished/)。

## 结构化输出 {#structured-output}

使用 `Output` 将 Agent 回复解析为带类型的对象：

```ts
import { Output } from '@ai-sdk/workflow';
import { z } from 'zod';

const result = await agent.stream({
  messages,
  output: Output.object({
    schema: z.object({
      sentiment: z.enum(['positive', 'neutral', 'negative']),
      summary: z.string(),
    }),
  }),
});

console.log(result.output); // { sentiment: 'positive', summary: '...' }
```

## 配置选项 {#configuration-options}

`WorkflowAgent` 接受与 `ToolLoopAgent` 相同的生成配置（`temperature`、`maxOutputTokens`、`topP` 等），以及工作流专属选项。

### runtimeContext 和 toolsContext {#runtimecontext-and-toolscontext}

在不将服务端状态放入提示词的情况下，让状态在 Agent 循环中传递。使用以下两项代替之前的 `experimental_context`：

- `runtimeContext` 是共享的 Agent 状态，贯穿 `prepareStep`、生命周期回调和 `onEnd`。将其视为不可变值；需要为当前和后续步骤更新时，从 `prepareStep` 返回新值。
- `toolsContext` 是以工具名称为键的逐工具映射。每个工具的 `execute` 仅通过 `context` 看到自己已验证的条目。声明 `contextSchema` 的工具在执行前根据 Schema 验证对应条目。

```ts title="workflow/agent-chat.ts"
import { WorkflowAgent } from '@ai-sdk/workflow';
import { tool } from 'ai';
import { z } from 'zod';

const agent = new WorkflowAgent({
  model: 'anthropic/claude-sonnet-4-6',
  tools: {
    weather: tool({
      description: 'Get the weather for a city.',
      inputSchema: z.object({ city: z.string() }),
      contextSchema: z.object({
        defaultUnit: z.enum(['celsius', 'fahrenheit']),
      }),
      execute: async ({ city }, { context }) => ({
        city,
        unit: context.defaultUnit,
      }),
    }),
  },

  // Shared agent state — available in `prepareStep`, lifecycle callbacks, and `onEnd`.
  runtimeContext: {
    tenantId: 'tenant_123',
    requestId: 'req_abc',
    plan: 'enterprise',
  },

  // Per-tool context — each tool sees only its own validated entry.
  toolsContext: {
    weather: { defaultUnit: 'celsius' },
  },

  prepareStep: ({ runtimeContext }) => {
    if (runtimeContext.plan === 'enterprise') {
      return { temperature: 0.2 };
    }
    return {};
  },
});
```

`runtimeContext` 和 `toolsContext` 也可以按调用传给 `stream()`，覆盖构造函数级的默认值。

由于 `WorkflowAgent` 在 Workflow 运行时中执行，上下文值可能跨工作流和步骤边界被持久化和重放。确保 `runtimeContext`、`toolsContext` 及 `prepareStep` 返回的任何上下文值均可序列化。使用纯数据，例如字符串、数字、布尔值、数组、普通对象、日期、URL、Map、Set 和其他受 Workflow 支持的结构化数据。不要将函数、类实例、Symbol、`WeakMap`、`WeakSet`、数据库客户端或 SDK 客户端放入上下文。请改为传递标识符或配置数据，并在步骤函数内重新创建不可序列化的资源。

这与在内存中运行、可在单个进程生命周期内携带更丰富 JavaScript 值的 `ToolLoopAgent` 不同。使用 `WorkflowAgent` 时，把上下文视为持久数据可以使工作流重放和步骤执行更加可靠。

### experimental_sandbox {#experimental_sandbox}

工具需要执行环境时，请传入沙箱会话。工具描述、`execute` 函数以及 `prepareStep` 中均可用 `experimental_sandbox` 访问沙箱，并可在 `prepareStep` 中覆盖当前步骤的沙箱：

```ts
const agent = new WorkflowAgent({
  model: 'anthropic/claude-sonnet-5.5',
  tools: {
    shell: tool({
      description: 'Run a shell command in the sandbox.',
      inputSchema: z.object({ command: z.string() }),
      execute: async ({ command }, { experimental_sandbox }) => {
        if (!experimental_sandbox) {
          throw new Error('Sandbox is not available');
        }

        return experimental_sandbox.run({ command });
      },
    }),
  },
  experimental_sandbox: sandbox,
});

await agent.stream({
  messages,
  writable: getWritable(),
  experimental_sandbox: requestSandbox, // Overrides the constructor default.
});
```

`experimental_sandbox` 是实时运行时句柄，并非持久上下文。不要将其存入 `runtimeContext` 或 `toolsContext`。如果工具作为独立的工作流步骤运行，请传递可序列化的沙箱标识符或配置，并在该步骤中重新连接。

### prepareCall {#preparecall}

在 Agent 循环开始前调用一次。可以根据运行时上下文修改模型、指令或其他配置：

```ts
const agent = new WorkflowAgent({
  model: 'anthropic/claude-sonnet-5.5',
  prepareCall: async ({ model, tools, messages }) => {
    return {
      instructions: `Current time: ${new Date().toISOString()}`,
    };
  },
});
```

### prepareStep {#preparestep}

在每一步（大语言模型调用）前调用。用于修改配置、管理上下文或动态注入消息：

```ts
const agent = new WorkflowAgent({
  model: 'anthropic/claude-sonnet-4-6',
  prepareStep: async ({ stepNumber, experimental_sandbox }) => {
    if (stepNumber > 5) {
      return { toolChoice: 'none' }; // Force text response after 5 steps
    }
    if (experimental_sandbox) {
      return { temperature: 0.2 };
    }
    return {};
  },
});
```

与 `ToolLoopAgent` 一样，`prepareStep` 返回的 `model`、`toolChoice`、`activeTools` 或生成配置仅适用于当前步骤。后续步骤恢复使用 Agent 或调用级的值，除非 `prepareStep` 也为其返回覆盖值。返回的 `messages`、`instructions`、`runtimeContext` 和 `toolsContext` 则持续对后续步骤生效。

也可以在 `generate()` 和 `stream()` 中按调用传入 `prepareStep`。`prepareCall` 只能作为构造函数选项。

## 生命周期回调 {#lifecycle-callbacks}

Agent 提供生命周期回调用于日志、可观测性和自定义遥测。所有回调均可在构造函数层面（整个 Agent）或 `stream()` 中（单次调用）定义。两处均提供时，两个回调都会触发（先执行构造函数层面的回调）：

```ts
const agent = new WorkflowAgent({
  model: 'anthropic/claude-sonnet-5.5',

  onStart({ messages }) {
    console.log(`Agent started with ${messages.length} messages`);
  },

  onStepStart({ stepNumber }) {
    console.log(`Step ${stepNumber} starting`);
  },

  onToolExecutionStart({ toolCall }) {
    console.log(`Calling tool: ${toolCall.toolName}`);
  },

  onToolExecutionEnd({ toolCall, success, durationMs }) {
    console.log(`Tool finished: ${toolCall.toolName}`, {
      success,
      durationMs,
    });
  },

  onStepEnd({ usage, finishReason }) {
    console.log('Step done:', { finishReason });
  },

  onEnd({ steps, totalUsage }) {
    console.log(`Completed in ${steps.length} steps`);
  },
});
```

对于具体工具集合，`WorkflowAgentToolExecutionStartEvent` 和 `WorkflowAgentToolExecutionEndEvent` 保留每个工具名称与其输入、上下文和输出类型之间的关系。TypeScript 直接缩窄嵌套的 `toolCall`；若需要按工具名称缩窄与之关联的 `toolContext` 或 `output` 字段，请使用 `Extract` 或用户自定义类型守卫。

工具输入回调（`onInputStart`、`onInputDelta` 和 `onInputAvailable`）也由 `WorkflowAgent` 保留。模型调用在持久步骤内运行，而回调函数留在工作流上下文中，因为任意函数无法跨越步骤边界。因此，`WorkflowAgent` 在模型步骤期间记录回调事件，并在该步骤完成后立即按序重放，且发生在工具执行和步骤生命周期回调之前。它们不会与模型生成并发运行，也不能提供执行中的取消或背压。每个回调收到对应工具经过 `contextSchema` 验证后的 `toolsContext` 条目。

对于高度碎片化的工具输入，`onInputDelta` 的重放数据是持久模型步骤结果的一部分。只有需要每个生成的增量时才配置 `onInputDelta`；否则省略它，以免保留增量重放数据。

已弃用的 `experimental_onStart` 与 `experimental_onStepStart` 名称仍为向后兼容而保留。在同一个构造函数或 `stream()` 调用中同时提供稳定版名称和实验版名称时，使用稳定版回调。

## 类型推断 {#type-inference}

推断 UI 消息类型，以构建类型安全的客户端组件：

```ts
import { WorkflowAgent, InferWorkflowAgentUIMessage } from '@ai-sdk/workflow';

const myAgent = new WorkflowAgent({
  // ... configuration
});

export type MyAgentUIMessage = InferWorkflowAgentUIMessage<typeof myAgent>;
```

## 与 ToolLoopAgent 的区别 {#differences-from-toolloopagent}

`WorkflowAgent` 和 [`ToolLoopAgent`](/zh-doc-ai-sdk/docs/agents/building-agents/) 都运行工具循环，但它们是独立实现，并具有不同 API。`WorkflowAgent` 不实现 [`Agent`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/agent/) 接口，因此不能传给 `createAgentUIStream`、`createAgentUIStreamResponse` 或 `pipeAgentUIStreamToResponse`。为其中一个类编写的代码通常需要修改才能在另一个类上运行。

### 仅 ToolLoopAgent 支持的选项 {#options-that-only-toolloopagent-supports}

TypeScript 会拒绝 `WorkflowAgent` 上的这些选项。若仍传入，例如通过 JavaScript 传入，除表格另有说明外，这些值会被忽略且不报错。

| ToolLoopAgent 选项 | WorkflowAgent 的行为 |
| --- | --- |
| `toolOrder` | 不支持。工具按 `tools` 对象的顺序发送。 |
| `callOptionsSchema` 及 `options` 调用参数 | 不支持。直接将配置传给 `generate()` 或 `stream()`。 |
| `experimental_toolCallers` | 不支持。 |
| `experimental_steering` | 不支持。要在步骤之间添加消息，请从 `prepareStep` 返回 `messages`。 |
| `experimental_transform` | 不支持。创建响应时使用 `pipeThrough()` 转换 `run.readable`。 |
| `onStepError` | 不支持。使用 `onError`。 |
| `onLanguageModelCallStart`、`onLanguageModelCallEnd` | 不支持。 |
| 构造函数中的 `include` | 将 `include` 传给 `generate()`。`stream()` 没有 `include` 选项，也不会在步骤中记录请求数据。使用 `includeRawChunks` 接收原始供应商数据块。 |
| 构造函数中的 `timeout` | 将 `timeout` 传给 `generate()` 或 `stream()`。 |
| `experimental_telemetry` | 使用 `telemetry`。 |
| `experimental_onToolCallStart`、`experimental_onToolCallFinish` | 使用 `onToolExecutionStart` 与 `onToolExecutionEnd`。 |

### 结构不同的选项 {#options-with-a-different-shape}

| 选项 | ToolLoopAgent | WorkflowAgent |
| --- | --- | --- |
| 生成配置、`instructions`、`toolChoice`、`activeTools`、`stopWhen`、`output`、`telemetry`、`prepareStep`、`repairToolCall` | 仅构造函数。使用 `prepareCall` 逐次修改。 | 构造函数，或在 `generate()` 和 `stream()` 中按调用传入。调用级值覆盖构造函数值。 |
| `abortSignal` | 按调用。 | 构造函数或按调用。 |
| `experimental_sandbox` | 按调用。 | 构造函数或按调用。 |
| `timeout` | 数值或对象，可传入构造函数或按调用传入。 | 数值或对象，按调用；对象没有工具超时字段，`stepMs` 仅覆盖模型调用、不含工具执行。见[截止时间、取消与重放](#deadlines-cancellation-and-replay)。 |
| `experimental_toolApprovalSecret` | 密钥，以 `string` 或 `Uint8Array` 表达。 | `{ environmentVariable: string }`，保存密钥的环境变量名。见[已签名的工具审批](#signed-tool-approvals)。 |
| `runtimeContext`、`toolsContext` | 任意 JavaScript 值。 | 可序列化值。见 [runtimeContext 和 toolsContext](#runtimecontext-and-toolscontext)。 |

### 默认步骤上限 {#default-step-limit}

| | `generate()` | `stream()` |
| --- | --- | --- |
| `ToolLoopAgent` | 20 步。达到上限使循环停止时记录警告。 | 20 步。达到上限使循环停止时记录警告。 |
| `WorkflowAgent` | 20 步。达到上限使循环停止时记录警告。 | 无上限。 |

### prepareCall {#preparecall-1}

在 `ToolLoopAgent` 中，`prepareCall` 接收配置、`prompt` 或 `messages` 及带类型的调用 `options`，其返回对象替换调用配置。在 `WorkflowAgent` 中：

- 接收 `messages`，没有 `options`。字符串 `prompt` 会先转换为用户消息。
- 返回的字段合并到调用中。省略的字段保留原值，因此不需要 `({ options, ...rest }) => ({ ...rest })` 模式。
- 不能返回 `tools`。工具在 Agent 创建时已确定。

### prepareStep {#preparestep-1}

- 参数和返回值中的 `messages` 使用供应商提示词格式（`LanguageModelV4Prompt`），并包含系统消息。 `ToolLoopAgent` 使用不包含系统消息的 `ModelMessage[]`。
- 参数没有 `responseMessages`，但可使用 `initialInstructions`、`instructions` 和 `initialMessages`。
- 可以返回 `headers`。它们会覆盖合并到调用的请求头中，请求保留用于标识 Agent 的 `user-agent` 值。`ToolLoopAgent` 的 `prepareStep` 不接受 `headers`。

### 回调 {#callbacks}

回调名称一致，但大多数回调接收的事件对象比 `ToolLoopAgent` 中的更小：

| 回调 | WorkflowAgent 事件字段 |
| --- | --- |
| `onStart` | `model`、`messages`、`runtimeContext`、`toolsContext` |
| `onStepStart` | `stepNumber`、`model`、`messages`、`steps`、`runtimeContext`、`toolsContext` |
| `onToolExecutionStart` | `toolCall`、`stepNumber`、`messages`、`toolContext` |
| `onToolExecutionEnd` | `toolCall`、`stepNumber`、`messages`、`toolContext`、`durationMs`、`success`，以及 `output` 或 `error` |
| `onStepEnd` | 步骤结果，与 `ToolLoopAgent` 相同 |
| `onEnd` | `steps`、`messages`、`text`、`finishReason`、`usage`、`totalUsage`、`output`、`runtimeContext`、`toolsContext` |

`ToolLoopAgent` 事件还携带 `callId`，其 `onToolExecutionEnd` 事件使用 `toolExecutionMs` 与 `toolOutput`，而 `WorkflowAgent` 使用 `durationMs`、`success`、`output` 和 `error`。

回调的运行时机也有所不同：

- 运行失败后，`stream()` 在拒绝之前调用 `onEnd`。`generate()` 和 `ToolLoopAgent` 在运行失败时不调用 `onEnd`。
- `generate()` 和 `stream()` 均调用 `onAbort`，其事件仅有 `steps`。`ToolLoopAgent` 只在 `stream()` 中调用 `onAbort`，携带 `callId`、`reason` 及 `steps`。
- 被中止的 `stream()` 调用以已完成的步骤兑现；被中止的 `generate()` 调用会拒绝。

### 结果 {#results}

`generate()` 返回与 `ToolLoopAgent` 相同的结果类型。如果模型将结构化输出和文本分开返回，`generate()` 仍会解析最后一步的文本。

`stream()` 的工作方式与 `ToolLoopAgent` 不同：

- 当运行完成后兑现一个普通对象，包含 `messages`、`steps`、`toolCalls`、`toolResults`、`finishReason`、`totalUsage` 和 `output`，如果模型流报告错误则还包含 `error`。没有 `StreamTextResult` 的流及 Promise，例如 `textStream`、`fullStream` 或 `text`。流内容写入传入的 `writable`。通过 `result.steps.at(-1)?.text` 读取最终文本。
- `messages` 包含输入消息及其后的生成消息。`ToolLoopAgent` 仅在 `responseMessages` 中返回生成消息。
- `toolCalls` 和 `toolResults` 描述最后一步，而在 `ToolLoopAgent` 中覆盖所有步骤。
- 除非设置 `output` 规范，否则 `output` 为 `undefined`。`ToolLoopAgent` 默认返回生成的文本。
- 如果结构化输出无法解析，`stream()` 调用会拒绝；在 `ToolLoopAgent` 中调用会兑现，只有 `result.output` 拒绝。
- 如果模型调用抛出错误，`stream()` 调用以该错误拒绝；在 `ToolLoopAgent` 中调用会兑现，通过流和 `onError` 报告错误。
- 每个步骤都是普通对象。`request` 为空，模型供应商未发送元数据时 `providerMetadata` 为 `{}`。`generate()` 的步骤与 `ToolLoopAgent` 一致。

### 工具 {#tools}

- 在工具上通过 `needsApproval` 或在 Agent 上通过 `toolApproval` 配置审批。审批请求 ID 采用 `approval-<toolCallId>` 格式；`ToolLoopAgent` 生成随机 ID。
- 如果工具的 `execute` 函数为异步生成器，最后一次 yield 的值是工具结果，与 `ToolLoopAgent` 相同。`ToolLoopAgent` 还会将之前的值报告为初步结果。`WorkflowAgent` 不会将它们发送给 `writable`。
- 不支持工具超时（`timeout` 对象中的 `toolMs` 和 `tools`）。
- `experimental_refineToolInput` 函数在模型步骤返回后的工作流上下文中运行。如果工具没有自己的运行时验证器，`stream()` 写入 `writable` 的 `tool-call` 数据块仍保留未修正的值；供应商执行的工具调用输入也保留未修正的值。

### 请求 {#requests}

请求的 `user-agent` 头携带 `ai-sdk-agent/workflow`。`ToolLoopAgent` 发送 `ai-sdk-agent/tool-loop`。

### 超时 {#timeouts}

- `stepMs` 限制单次模型调用。在 `ToolLoopAgent` 中还覆盖该步骤的工具调用。
- `generate()` 忽略 `firstChunkMs` 和 `chunkMs`。`ToolLoopAgent` 还会为它们记录警告。
- 超时值不是有限数值，或大于 2147483647 时，以 `InvalidArgumentError` 拒绝。负数 `stepMs`、`firstChunkMs`、`chunkMs` 也是如此。`ToolLoopAgent` 不验证这些值。

## 从 DurableAgent 迁移 {#migrating-from-durableagent}

`WorkflowAgent` 取代 Workflow DevKit 的 [`DurableAgent`](https://workflow-sdk.dev/docs/api-reference/workflow-ai/durable-agent)。两者的核心思想相同：在工作流内部运行持久 Agent 循环。不过，`WorkflowAgent` 将该类纳入 AI SDK，强化类型，并提供一等工具审批机制。若当前使用 `DurableAgent`，请按以下步骤迁移。

### 更改导入路径和类名 {#change-the-import-and-class-name}

`DurableAgent` 由 `workflow/ai` 导出。`WorkflowAgent` 及其辅助函数由 `@ai-sdk/workflow` 导出。

```diff
- import { DurableAgent } from 'workflow/ai';
+ import { WorkflowAgent, type ModelCallStreamPart } from '@ai-sdk/workflow';

- const agent = new DurableAgent({
+ const agent = new WorkflowAgent({
    model: 'anthropic/claude-sonnet-5.5',
    instructions: 'You are a helpful assistant.',
    tools: { /* ... */ },
  });
```

在安装 `workflow` 的同时安装新包：

```bash
npm install @ai-sdk/workflow workflow@5
```

### 写入 ModelCallStreamPart，而非 UIMessageChunk {#write-modelcallstreampart-not-uimessagechunk}

`DurableAgent` 将 `UIMessageChunk` 对象直接写入 `getWritable()` 返回的可写流。`WorkflowAgent` 写入更底层的 `ModelCallStreamPart` 结构，并将转换交给响应边界处的转换器。这样，持久流保持供应商的结构，避免将 UI 协议固化在工作流 payload 中。

```diff
  // Inside the workflow
  await agent.stream({
    messages,
-   writable: getWritable<UIMessageChunk>(),
+   writable: getWritable<ModelCallStreamPart>(),
  });
```

```diff
  // Inside the route handler
+ import { createModelCallToUIChunkTransform } from '@ai-sdk/workflow';

  return createUIMessageStreamResponse({
-   stream: run.readable,
+   stream: run.readable.pipeThrough(createModelCallToUIChunkTransform()),
  });
```

### 将 maxSteps 替换为 stopWhen {#replace-maxsteps-with-stopwhen}

`DurableAgent` 直接接受 `maxSteps`。`WorkflowAgent` 使用 AI SDK 共享的 `stopWhen` 条件，因此相同的停止逻辑适用于 `ToolLoopAgent`、`generateText` 和 `streamText`。

```diff
+ import { isStepCount } from 'ai';

  await agent.stream({
    messages,
-   maxSteps: 10,
+   stopWhen: isStepCount(10),
  });
```

完整的停止条件列表见[循环控制](/zh-doc-ai-sdk/docs/agents/loop-control/)。

### 将 experimental_output 替换为 output {#replace-experimental_output-with-output}

```diff
+ import { Output } from '@ai-sdk/workflow';

  await agent.stream({
    messages,
-   experimental_output: Output.object({ schema }),
+   output: Output.object({ schema }),
  });
```

返回值现在位于 `result.output`，以前为 `result.experimental_output`。

### WorkflowAgent：对需人工参与的工具使用 needsApproval {#workflowagent-use-needsapproval-for-human-in-the-loop-tools}

在 `DurableAgent` 中，通过在工具的 `execute` 函数中调用 Hook 来实现工具审批。`WorkflowAgent` 将审批作为工具的一等属性：Agent 发出审批请求，暂停工作流，并在用户回复时自动恢复。

```diff
  bookFlight: tool({
    description: 'Book a flight',
    inputSchema: z.object({ flightId: z.string() }),
+   needsApproval: true,
-   execute: async (input) => {
-     const approved = await waitForApprovalHook(input);
-     if (!approved) throw new Error('Denied');
-     return bookFlightStep(input);
-   },
+   execute: bookFlightStep,
  }),
```

`needsApproval` 也接受异步函数，可以按输入决定是否需要审批（见上文[工具审批](#tool-approval)）。

### 移除 uiMessages / collectUIMessages {#uimessages--collectuimessages-is-gone}

在设置 `collectUIMessages: true` 时，`DurableAgent.stream()` 返回累积的 `uiMessages`。`WorkflowAgent.stream()` 改为在 `result.messages` 中返回 `ModelMessage[]`。

持久化时，请以 `UIMessage[]` 为权威数据源，并在将其传给 Agent 之前调用 [`convertToModelMessages`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/convert-to-model-messages/)。这正是[聊天机器人消息持久化](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-message-persistence/)中描述的模式。没有内置的 `ModelMessage` → `UIMessage` 转换，因此如果将来需要在 UI 中渲染对话，请不要仅持久化 `result.messages`。

```diff
  const result = await agent.stream({
    messages,
    writable: getWritable<ModelCallStreamPart>(),
-   collectUIMessages: true,
  });

- return { uiMessages: result.uiMessages };
+ return { messages: result.messages };
```

### 非流式生成 {#non-streaming-generation}

当不需要流式输出而希望获取完整结果时，使用 `agent.generate()`：

```ts
export async function summarize(modelId: string, text: string) {
  'use workflow';

  const agent = new WorkflowAgent({
    model: modelId,
    instructions: 'Summarize the text briefly.',
  });
  const result = await agent.generate({ prompt: text });
  return { text: result.text, usage: result.usage };
}
```

生成使用供应商的 `doGenerate()` 方法及与流式传输相同的持久工具循环。默认最多 20 步，而 `stream()` 除非设置 `stopWhen`，否则不受限制。生成失败会拒绝；流式模型错误保留既有的 `result.error` 行为。

生成结果沿用 Core 对最终步骤文本以及全步骤内容、工具结果、警告和用量的语义。`responseMessages` 仅包含生成消息。`output` 默认为文本，支持构造函数或按调用设置输出规范。结束回调在完整输出解析之前执行。

在工作流内部使用结果 getter，随后通过 `run.returnValue` 返回选定的可序列化字段。不支持返回整个结果类。有关选项及其余差异见 [generate 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-workflow/workflow-agent/#generate)。

#### 不使用流式输出的审批往返 {#approval-round-trips-without-streaming}

即使未提供可写流，`generate()` 和 `stream()` 都会返回审批请求。对于生成调用，请保留 `result.responseMessages`，向用户展示请求调用的工具与输入，然后将其决策追加到下次调用：

```ts
const pending = await agent.generate({ messages });
// Persist these messages and collect the user's decision outside the workflow.
const continuation = [...messages, ...pending.responseMessages];

// In a later workflow invocation, using the same tool definitions:
const resumed = await agent.generate({
  messages: [
    ...continuation,
    {
      role: 'tool',
      content: [{ type: 'tool-approval-response', approvalId, approved }],
    },
  ],
});
```

使用返回的 `tool-approval-request` 中的 `approvalId` 与用户的 `approved` 决策。存储对话时保留请求签名和原始工具调用输入。两次调用都应使用相同的环境变量引用来配置 `experimental_toolApprovalSecret`。密钥在持久签名和验证步骤内解析。

本地工具仅在审批验证后执行；被拒绝的工具产生 execution-denied 结果。供应商执行的审批转发给供应商。等待 Workflow Hook 的工具也可以在生成期间挂起与恢复。

#### 截止时间、取消与重放 {#deadlines-cancellation-and-replay}

`timeout` 接受毫秒数或对象：

```ts
const result = await agent.stream({
  messages,
  timeout: {
    totalMs: 5 * 60_000,
    stepMs: 60_000,
    firstChunkMs: 15_000,
    chunkMs: 10_000,
  },
});
```

数值与 `totalMs` 含义相同。在工作流内部，它为模型调用设置绝对截止时间。每个模型步骤在分派之前、SDK 重试之前以及供应商返回之后都会检查截止时间。工具挂起并恢复后，仍然使用相同的截止时间。SDK 的 `maxRetries` 管理模型重试；持久模型步骤不会为失败的模型调用再添加一层重试。只有当执行未报告结果时，工作流运行时才重新运行模型步骤，从而再次调用模型。分派之前过期以 `TimeoutError` 拒绝；SDK 重试退避期间过期以 `AbortError` 拒绝。两种情况都不会开始新的重试。

其他值针对一次模型调用，在下一次调用时重新计时：

- `stepMs` 限制整个模型调用：分派、SDK 重试与读取响应，不包括工具执行。
- `firstChunkMs` 限制等待模型调用首次输出的时长，从响应流开始时计时。
- `chunkMs` 限制两次输出之间的等待时长。

`firstChunkMs` 和 `chunkMs` 仅用于 `stream()`。只有生成输出才计入：文件、工具调用以及非空的文本、推理或工具输入增量。响应元数据、开始与结束标记及空增量不会启动或重置这些计时器。

达到任一限制时，模型调用以 `TimeoutError` 中止，运行按照中止场景结束：`stream()` 以已完成步骤兑现，`generate()` 以错误拒绝，两者均调用 `onAbort`。计时器在持久模型步骤内部运行。已经完成的模型步骤不会在重放时被重新计时。

每个值必须为不大于 2147483647 的有限数值，约 24.8 天。负数 `timeout` 或 `totalMs` 表示已经过去的截止时间。其他无效值会在首次模型调用之前以 `InvalidArgumentError` 拒绝。

模型截止时间不会取消等待 Workflow Hook 的工具。运行可以在超过截止时间后继续保持挂起。Hook 恢复后，若截止时间已过，后续模型调用会在分派前失败。要停止挂起的运行，请使用 Workflow 运行时的 `run.cancel()` API。取消不会撤销已发生的外部副作用。

重放时，Workflow 复用已完成的持久模型及工具步骤。请将外部副作用放在步骤函数内部，必要时利用外部服务的幂等机制：重放已完成步骤并不保证中断的尝试产生恰好一次的效果。

生成的文件和结果 getter 可在工作流代码中访问。返回调用方所需的数据，例如：

```ts
return {
  text: result.text,
  files: result.files.map(file => ({
    data: file.uint8Array,
    mediaType: file.mediaType,
  })),
  usage: result.usage,
  responseMessages: result.responseMessages,
};
```

生成结果类本身不是受支持的 `run.returnValue` 结构。除非使用 `include` 显式启用，否则请求体、响应体会被省略；可用的响应头、时间戳、ID 和供应商元数据会被保留。Workflow 使用其现有回调结构与准备规则，报告模型响应耗时，而非完整工具或步骤耗时。它不实现 ToolLoopAgent 的 `callOptionsSchema` 抽象，也不实现 Core 的实时流读取器和 HTTP 响应辅助函数。

### 将 experimental_context 替换为 runtimeContext 和 toolsContext {#replace-experimental_context-with-runtimecontext-and-toolscontext}

`WorkflowAgent` 不再接受 `experimental_context`。将值拆分为共享 Agent 状态（`runtimeContext`）和逐工具状态（`toolsContext`）；每个工具的 `execute` 随后只以 `context` 接收自己已验证的条目。完整结构详见 [runtimeContext 和 toolsContext](#runtimecontext-and-toolscontext)。

```diff
  const agent = new WorkflowAgent({
    model: 'anthropic/claude-sonnet-5.5',
    tools: { weather: weatherTool },
-   experimental_context: { tenantId: 'tenant_123', apiKey: 'sk-...' },
+   runtimeContext: { tenantId: 'tenant_123' },
+   toolsContext: { weather: { apiKey: 'sk-...' } },
  });
```

### 其他选项 {#everything-else}

其他选项沿用相同名称：`prepareStep`、`onStart`、`onStepStart`、`onStepEnd`、`onEnd`、`onError`、`toolChoice`、`activeTools`、`timeout`、`repairToolCall`、`experimental_sandbox`，以及常用的生成配置（`temperature`、`maxOutputTokens`、`topP` 等）。`WorkflowAgent` 还额外加入 `prepareCall`（在循环前运行一次）及上文介绍的 `onToolExecutionStart` / `onToolExecutionEnd` 生命周期回调。已弃用的 `experimental_onStart` 与 `experimental_onStepStart` 别名仍为向后兼容保留。

## 后续步骤 {#next-steps}

- [WorkflowAgent API 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-workflow/workflow-agent/)：详细的参数文档。
- [WorkflowChatTransport API 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-workflow/workflow-chat-transport/)：流重连选项。
- [构建 Agent](/zh-doc-ai-sdk/docs/agents/building-agents/)：内存中的 `ToolLoopAgent` 替代方案。
- [循环控制](/zh-doc-ai-sdk/docs/agents/loop-control/)：高级停止条件。

## 工具执行并发度 {#tool-execution-concurrency}

设置 `toolCallConcurrency` 可限制在一个步骤内同时执行多少个本地工具调用。当调用必须按模型顺序串行执行时，使用 `1`：

```ts
const agent = new WorkflowAgent({
  model,
  tools,
  toolCallConcurrency: 1,
});
```

这一限制适用于 `generate()` 和 `stream()`，包括从消息历史恢复的已批准工具调用。它必须是正整数。默认情况下，新本地调用并发执行，而从历史恢复的已批准调用最多同时执行 16 个。供应商执行的工具不受并发配置影响。还可以从 `prepareCall` 返回这一配置，或传给 `generate()`、`stream()`。显式调用选项优先于 `prepareCall`，后者优先于构造函数默认值。

一次恢复执行的最后一条 tool 消息最多包含 1,000 个工具审批回复，其中包括批准、拒绝、重复及供应商执行的回复。超过此限制时，`generate()` 和 `stream()` 都会以 `InvalidArgumentError` 拒绝，发生在评估审批、执行工具或调用模型之前。即使显式设置 `toolCallConcurrency`，这一限制也适用。

重放期间中止时，排队的工具不会执行。正在执行的调用全部结束后，`onAbort` 运行一次。`generate()` 以中止原因为错误拒绝，`stream()` 则返回对话，并为跳过的调用提供取消结果。

## 延伸阅读 {#ai-sdk-read-more}

- [聊天平台](/zh-doc-ai-sdk/docs/agents/chat-platforms/)：使用 Chat SDK 在 Slack、Microsoft Teams、Discord 等聊天平台运行 AI SDK Agent。
- [eve](/zh-doc-ai-sdk/docs/agents/eve/)：使用基于 AI SDK 的开源 Agent 框架 eve，构建面向持久长时间任务的生产级 Agent。
- [概述](/zh-doc-ai-sdk/docs/agents/overview/)：了解如何使用 AI SDK 构建 Agent。
- [构建 Agent](/zh-doc-ai-sdk/docs/agents/building-agents/)：通过 ToolLoopAgent 创建 Agent 的完整指南。
