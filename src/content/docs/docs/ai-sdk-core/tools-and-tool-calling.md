---
title: "工具调用"
slug: "docs/ai-sdk-core/tools-and-tool-calling"
original: "https://ai-sdk.dev/docs/ai-sdk-core/tools-and-tool-calling"
sourceHash: "b9e0beebd688cfc9795dca2462678559a9f10b237e7915d0e3aab8541ac0f5fd"
---

如基础概念中所介绍，[工具](/zh-doc-ai-sdk/docs/foundations/tools/)是可由模型调用以执行特定任务的对象。函数工具和动态工具包含多个核心元素：

- **`description`**：可选的工具描述，可影响工具何时被选中。可以是字符串，也可以是根据工具上下文和实验性沙箱生成描述的函数。
- **`inputSchema`**：定义输入参数的 [Zod schema](/zh-doc-ai-sdk/docs/foundations/tools/#schemas) 或 [JSON Schema](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/json-schema/)。大语言模型会使用这个 schema，同时它也用于校验 LLM 的工具调用。
- **`execute`**：可选的异步函数，接收工具调用的输入，并产生一个类型为 `RESULT`（泛型类型）的值。它是可选的，因为你可能希望将工具调用转发至客户端或队列，而非在同一进程中执行。
- **`strict`**：*（可选，boolean）* 在供应商支持时启用严格工具调用。

可以使用 [`tool`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool/) 辅助函数推断 `execute` 参数的类型。

`generateText` 和 `streamText` 的 `tools` 参数是以工具名称为键、工具为值的对象：

```ts {7-18}
import { z } from 'zod';
import { generateText, tool, isStepCount } from 'ai';

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    weather: tool({
      description: 'Get the weather in a location',
      inputSchema: z.object({
        location: z.string().describe('The location to get the weather for'),
      }),
      execute: async ({ location }) => ({
        location,
        temperature: 72 + Math.floor(Math.random() * 21) - 10,
      }),
    }),
  },
  stopWhen: isStepCount(5),
  prompt: 'What is the weather in San Francisco?',
});
```

当模型使用某个工具时，称之为“工具调用”，工具的输出则称为“工具结果”。

工具调用并不限于文本生成，也可以用它渲染用户界面（生成式 UI）。

## 动态描述 {#dynamic-descriptions}

工具描述可以是固定字符串，也可以是函数。当发送给模型的描述需要取决于当前工具上下文或实验性沙箱（例如租户、项目、环境或工作区）时，请使用函数。

每个生成步骤都会在将工具定义发送给模型之前解析描述函数。该函数接收来自 `toolsContext` 的相应工具 `context` 和当前 `experimental_sandbox`（如果已提供）。如果 `prepareStep` 更新了 `toolsContext` 或 `experimental_sandbox`，下一步将使用这些更新后的值。

```ts {5-16,32-35}
import { generateText, tool } from 'ai';
import { z } from 'zod';

const shell = tool({
  contextSchema: z.object({
    projectName: z.string(),
  }),
  description: ({ context, experimental_sandbox }) =>
    [
      `Run shell commands for the ${context.projectName} project.`,
      experimental_sandbox != null
        ? `Sandbox: ${experimental_sandbox.description}`
        : undefined,
    ]
      .filter(Boolean)
      .join('\n'),
  inputSchema: z.object({
    command: z.string(),
  }),
  execute: async ({ command }, { experimental_sandbox }) => {
    if (!experimental_sandbox) {
      throw new Error('Experimental sandbox is not available');
    }

    return experimental_sandbox.run({ command });
  },
});

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: { shell },
  toolsContext: {
    shell: { projectName: 'web-app' },
  },
  experimental_sandbox,
  prompt: 'List the project files.',
});
```

## 严格模式 {#strict-mode}

启用后，支持严格工具调用的语言模型供应商会将生成的工具调用约束在该供应商支持的 `inputSchema` 子集内。这提高了工具调用的可靠性。

不过，并非所有 schema 或 JSON Schema 关键字都受到严格模式支持，具体取决于供应商。一些供应商会在将 schema 发送给模型之前清理或移除不支持的约束（例如数值范围、`pattern` 或 `propertyNames`），依靠本地 schema 校验执行完整的原始约束。

默认禁用严格模式。可针对每个工具设置 `strict: true` 启用：

```ts
tool({
  description: 'Get the weather in a location',
  inputSchema: z.object({
    location: z.string(),
  }),
  strict: true, // Enable strict validation for this tool
  execute: async ({ location }) => ({
    // ...
  }),
});
```

并非所有供应商或模型都支持严格模式。对于不支持的供应商或模型，此选项会被忽略。不要仅依赖 `strict: true` 作为安全边界或替代本地校验：若要在 `execute` 运行前执行约束，请使用具备校验能力的 schema（如 Zod 或 Standard Schema），或向 [`jsonSchema()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/json-schema/) 传入 `validate`。

## 输入示例 {#input-examples}

可以为工具指定输入示例，帮助模型理解输入数据应该如何组织。如果供应商支持输入示例，当 JSON Schema 本身未能充分描述预期用法，或存在可选值时，输入示例会有所帮助。

```ts
tool({
  description: 'Get the weather in a location',
  inputSchema: z.object({
    location: z.string().describe('The location to get the weather for'),
  }),
  inputExamples: [
    { input: { location: 'San Francisco' } },
    { input: { location: 'London' } },
  ],
  execute: async ({ location }) => {
    // ...
  },
});
```

只有 Anthropic 供应商原生支持工具输入示例。其他供应商会忽略该设置。

## 工具执行审批 {#tool-execution-approval}

默认情况下，具有 `execute` 函数的工具在模型调用时会自动运行。可以在 `generateText`、`streamText` 或 `ToolLoopAgent` 上通过 `toolApproval` 配置审批。

`toolApproval` 可以是：

- 面向所有工具调用的 `GenericToolApprovalFunction`。
- 按工具设置状态和/或 `SingleToolApprovalFunction` 回调的映射（上述任意一种函数均可返回 `undefined`，效果与 `'not-applicable'` 相同）。

`tool()` 定义中较早的 `needsApproval` 属性已弃用。现有代码仍然有效，但新代码应该将审批逻辑迁移到 `toolApproval`。

### 配置 `toolApproval` {#configure-toolapproval}

```ts {4-6}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: { runCommand },
  toolApproval: {
    runCommand: 'user-approval',
  },
  prompt: 'Remove the most recent file in the downloads folder',
});
```

在按工具配置的对象形式中，每个键对应以下四种状态之一，既可以用字符串，也可以用带 `type` 字段的对象：

- `'not-applicable'`：不经过审批流程直接执行工具。这是默认行为。
- `'approved'`：在输出中发出审批请求/响应部分，记录自动批准，然后执行工具。
- `'denied'`：在输出中发出审批请求/响应部分，记录自动拒绝，然后呈现被拒绝的工具输出。
- `'user-approval'`：发出审批请求，等待明确响应。

对象状态还可以包含原因。自动批准及拒绝的原因会在审批响应上发出；手动审批的原因会在审批请求上发出，以便显示给审批者：

```ts
toolApproval: {
  runCommand: {
    type: 'user-approval',
    reason: 'filesystem changes require operator review',
  },
}
```

#### 通用 `toolApproval` 函数 {#generic-toolapproval-function}

将 `GenericToolApprovalFunction` 作为 `toolApproval` 传入，可集中处理所有工具调用。回调接收 `toolCall`、`tools`、`toolsContext`、`messages` 和 `runtimeContext`（与传给 `generateText` 或 `streamText` 的 `runtimeContext` 一致，其类型由 `ToolApprovalConfiguration` 的第二个类型参数指定，默认为 `Context`）。它可以返回 `undefined`，效果与 `'not-applicable'` 相同。

```ts {4-10}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: { runCommand },
  toolApproval: ({
    toolCall,
    tools,
    toolsContext,
    messages,
    runtimeContext,
  }) => {
    if (toolCall.toolName === 'runCommand' && !toolCall.dynamic) {
      // Inspect toolCall.input, cross-tool state, messages, or runtimeContext for policy.
      return 'user-approval';
    }
    return undefined; // or 'not-applicable'
  },
  prompt: 'Remove the most recent file in the downloads folder',
});
```

当需要针对所有工具使用统一策略时，相同模式也适用于 `streamText` 和 [`ToolLoopAgent`](/zh-doc-ai-sdk/docs/agents/building-agents/#tools) 的 `toolApproval`。

如果采用按工具配置的对象，每个键可对应一个 `SingleToolApprovalFunction`，它接收工具输入以及选项 `toolCallId`、`messages`、`toolContext`（与工具执行时的 `context` 结构相同，不含 `abortSignal`）和 `runtimeContext`。返回 `undefined` 的效果与 `'not-applicable'` 相同。

这对于执行敏感操作的工具非常有用，例如执行命令、处理支付、修改数据以及其他可能存在风险的操作。

### 工作原理 {#how-it-works}

当工具需要人工审批时，`generateText` 和 `streamText` 不会暂停执行。它们会结束运行，并在结果内容中返回 `tool-approval-request` 部分。这意味着人工审批流程需要两次模型调用：第一次返回审批请求；第二次（收到审批响应后）执行工具或通知模型审批被拒绝。

人工审批来自 `toolApproval` 返回 `'user-approval'`。若工具应该正常执行，请使用 `'not-applicable'`，从 `GenericToolApprovalFunction` 或 `SingleToolApprovalFunction` 返回 `undefined`，或完全省略该设置。若 `toolApproval` 返回 `'approved'`、`'denied'` 或对应的对象形式，SDK 会在同一次生成中发出审批请求/响应部分，自动记录该决定。为自动批准或拒绝提供 `reason` 时，原因会包含在发出的审批响应中，可以在 UI 中渲染。

人工审批流程如下：

1. 使用 `toolApproval` 调用 `generateText` 或 `streamText`。
2. 模型生成工具调用。
3. 调用在 `result.content` 中返回 `tool-approval-request` 部分。
4. 应用请求审批并收集用户的决定。
5. 在消息数组中添加 `tool-approval-response`。
6. 使用更新后的消息再次调用 `generateText` 或 `streamText`。
7. 若批准，工具执行并返回结果；若拒绝，模型看到拒绝决定并做出相应响应。

### 处理审批请求 {#handling-approval-requests}

调用 `generateText` 或 `streamText` 后，检查 `result.content` 中的 `tool-approval-request` 部分：

```ts
import { type ModelMessage, generateText } from 'ai';

const messages: ModelMessage[] = [
  { role: 'user', content: 'Remove the most recent file' },
];
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: { runCommand },
  toolApproval: {
    runCommand: 'user-approval',
  },
  messages,
});

messages.push(...result.responseMessages);

for (const part of result.content) {
  if (part.type === 'tool-approval-request' && !part.isAutomatic) {
    console.log(part.approvalId); // Unique ID for this approval request
    console.log(part.toolCall); // Contains toolName, input, etc.
    console.log(part.reason); // Why this tool call requires approval
  }
}
```

要作出响应，创建 `tool-approval-response` 并将其添加至消息：

```ts
import { type ToolApprovalResponse } from 'ai';

const approvals: ToolApprovalResponse[] = [];

for (const part of result.content) {
  if (part.type === 'tool-approval-request' && !part.isAutomatic) {
    const response: ToolApprovalResponse = {
      type: 'tool-approval-response',
      approvalId: part.approvalId,
      approved: true, // or false to deny
      reason: 'User confirmed the command', // Optional, see below
    };
    approvals.push(response);
  }
}

// add approvals to messages
messages.push({ role: 'tool', content: approvals });
```

然后使用更新后的消息再次调用 `generateText` 或 `streamText`。如果批准，工具将执行；如果拒绝，模型将收到拒绝决定，并可做出相应响应。

可选的 `reason` 会根据决定采用不同的处理方式：

- **拒绝**：原因包含在 `execution-denied` 工具结果中，因此模型可以知道工具调用未执行的原因。
- **批准**（AI SDK 执行的工具）：原因保留在消息的审批响应中（例如用于 UI 渲染或审计日志）。SDK 不会将其包含在模型提示词中，不会修改工具输入，也不会通过专用执行选项暴露它。模型只会看到工具结果。在手动继续调用 `generateText` 和 `streamText` 时，工具的 `execute` 函数可以通过 `options.messages` 获取审批响应。

审批的 `reason` 并不是向已批准工具传递数据的渠道。如果需要用户输入（例如问题的答案或修正后的值），请使用没有 `execute` 函数的工具，改由客户端提供其结果。参见[聊天机器人中的工具使用](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-tool-usage/)。

当工具应该直接执行，且输出不包含任何审批元数据时，请使用 `'not-applicable'`、从审批函数返回 `undefined`，或省略 `toolApproval`。只有希望结果包含带 `isAutomatic: true` 的自动 `tool-approval-request`，随后包含 `tool-approval-response` 时，才使用 `'approved'`、`'denied'` 或对应对象形式。这样可以在不再次询问用户的情况下检查或渲染决定。

当工具执行被拒绝时，可以考虑添加诸如“工具执行未获批准时，不要重试”的系统指令，防止模型再次尝试相同的调用。

供应商执行的工具由供应商端执行，不考虑工具审批设置。`toolApproval`（以及已弃用的 `needsApproval`）仅控制 AI SDK 在本地执行的工具。

### 动态审批 {#dynamic-approval}

可以在按工具配置的 `toolApproval` 对象中提供异步函数，根据工具输入做出审批决定：

```ts
const paymentTool = tool({
  description: 'Process a payment',
  inputSchema: z.object({
    amount: z.number(),
    recipient: z.string(),
  }),
  execute: async ({ amount, recipient }) => {
    return await processPayment(amount, recipient);
  },
});

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    processPayment: paymentTool,
  },
  toolApproval: {
    processPayment: async ({ amount }) =>
      amount > 1000 ? 'user-approval' : undefined,
  },
  prompt: 'Send $1500 to the contractor',
});
```

这个示例中，只有金额超过 1000 美元的交易需要审批。较小金额的交易会自动执行。

如果希望在调用时返回 `'not-applicable'`、`undefined`（等同于 `'not-applicable'`）、`'approved'`、`'denied'` 或 `'user-approval'`，而不是在工具本身上定义默认值，可以在按工具配置的 `toolApproval` 对象中使用 `SingleToolApprovalFunction`。对于自动批准和拒绝，回调也可以返回 `{ type, reason }`，例如 `{ type: 'denied', reason: 'blocked by policy' }`。对于需要完整 `toolCall` 或同时需要多个工具的决定，可将 `GenericToolApprovalFunction` 直接作为 `toolApproval` 传入，而非按工具配置的映射。通用函数同样可以返回 `undefined`。

### 在 useChat 中执行工具审批 {#tool-execution-approval-with-usechat}

使用 `useChat` 时，审批流程通过 UI 状态处理。有关如何在 UI 中通过 `addToolApprovalResponse` 处理审批，请参见[聊天机器人中的工具使用](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-tool-usage/#tool-execution-approval)。

## 多步调用（使用 stopWhen） {#multi-step-calls-using-stopwhen}

通过 `stopWhen` 设置，可以在 `generateText` 和 `streamText` 中启用多步调用。设置 `stopWhen` 后，当模型生成工具调用时，AI SDK 会传入工具结果触发新一轮生成，直到不再有工具调用或达到停止条件。

AI SDK 提供多个内置停止条件：

- `isStepCount(count)`：在指定步骤数后停止（`generateText` 和 `streamText` 默认使用 `isStepCount(1)`）。
- `hasToolCall(...toolNames)`：在调用任意指定工具时停止。
- `isLoopFinished()`：不会触发停止，让循环运行至自然结束。

也可以在数组中组合多个条件，或创建自定义条件。详情见[循环控制](/zh-doc-ai-sdk/docs/agents/loop-control/)。

仅当最后一步包含工具结果时才会评估 `stopWhen` 条件。

默认情况下，使用 `generateText` 或 `streamText` 会触发单次生成。这对于许多可依靠模型训练数据生成响应的使用场景都很适用。但是，提供工具后，模型可以选择生成普通文本响应或生成工具调用。一个步骤包含一次模型生成以及本次生成所请求的所有本地工具的执行。若模型生成了工具调用，模型生成首先结束；本地工具执行完成后，该步骤才结束。

你可能希望在工具执行结束后让模型生成文本，例如结合用户的查询总结工具结果。在许多情况下，你也可能希望模型在同一个响应中使用多个工具。这正是多步调用的用途。

可以像理解人与人的对话一样理解多步调用。提出问题时，如果对方的常识（对应模型的训练数据）中没有所需知识，他可能需要先查找信息（使用工具）才能回答。同样，模型可能需要调用工具获取回答所需的信息，每次生成（工具调用或文本生成）都是一个步骤。

### 示例 {#example}

以下示例包含两个步骤：

1. **步骤 1**
   1. 向模型发送提示词 `'What is the weather in San Francisco?'`。
   2. 模型生成工具调用。
   3. 执行工具调用。
2. **步骤 2**
   1. 将工具结果发送给模型。
   2. 模型结合工具结果生成响应。

```ts {19-20}
import { z } from 'zod';
import { generateText, tool, isStepCount } from 'ai';

const { text, steps } = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    weather: tool({
      description: 'Get the weather in a location',
      inputSchema: z.object({
        location: z.string().describe('The location to get the weather for'),
      }),
      execute: async ({ location }) => ({
        location,
        temperature: 72 + Math.floor(Math.random() * 21) - 10,
      }),
    }),
  },
  stopWhen: isStepCount(5), // stop after a maximum of 5 steps if tools were called
  prompt: 'What is the weather in San Francisco?',
});
```

可以用类似方式使用 `streamText`。

### 步骤 {#steps}

要访问中间工具调用及结果，可以使用结果对象中的 `steps` 属性，或 `streamText` 的 `onEnd` 回调。它包含每个步骤的全部文本、工具调用、工具结果、每步的 `performance` 等。

#### 示例：从所有步骤提取工具结果 {#example-extract-tool-results-from-all-steps}

```ts {4,10-11}
import { generateText } from 'ai';

const { steps } = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  stopWhen: isStepCount(10),
  // ...
});

// extract all tool calls from the steps:
const allToolCalls = steps.flatMap(step => step.toolCalls);
```

### `onStepEnd` 回调 {#onstepend-callback}

使用 `generateText` 或 `streamText` 时，可以提供一个在步骤结束时触发的 `onStepEnd` 回调。此时该步骤的全部文本增量、工具调用和工具结果均已可用。如果包含多个步骤，每个步骤都会触发此回调。

回调接收从零开始的 `stepNumber`，标识刚刚完成的步骤：

```tsx {5-8}
import { generateText } from 'ai';

const result = await generateText({
  // ...
  onStepEnd({
    stepNumber,
    text,
    toolCalls,
    toolResults,
    finishReason,
    usage,
    performance,
  }) {
    console.log(`Step ${stepNumber} finished (${finishReason})`, {
      usage,
      performance,
    });
    // your own logic, e.g. for saving the chat history or recording usage
  },
});
```

### 工具调用的执行并发数 {#tool-call-execution-concurrency}

默认情况下，当模型在一个步骤中生成多个工具调用，`generateText`、`streamText` 和 `ToolLoopAgent` 会并发执行这些调用。将 `toolCallConcurrency` 设置为正整数，可限制同时运行的 SDK 执行的工具调用数量。

如果后续调用需要观察之前调用的副作用，请使用 `toolCallConcurrency: 1`。SDK 会按照模型生成的顺序逐次启动调用：

```ts {5}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools,
  prompt: 'Update the file, then read it.',
  toolCallConcurrency: 1,
});
```

该选项控制 SDK 在本地运行的工具调用的执行。它不会改变模型可能生成的工具调用数量，也不会调度由供应商执行的工具或客户端工具。`parallelToolCalls` 等供应商选项则用于控制模型生成。

当操作被中止时，正在运行的工具会收到中止信号，排队中的工具调用不会启动。流式工具会占用并发槽位，直到产生最终输出或错误。

### 工具执行生命周期回调 {#tool-execution-lifecycle-callbacks}

可以使用 `onToolExecutionStart` 和 `onToolExecutionEnd` 观察工具执行。这些回调在各工具 `execute` 函数运行之前及之后立即调用，让你了解工具执行的耗时、输入、输出和错误：

```tsx {5-14}
import { generateText } from 'ai';

const result = await generateText({
  // ... model, tools, prompt
  onToolExecutionStart({ toolCall }) {
    console.log(`Calling tool: ${toolCall.toolName}`, {
      toolCallId: toolCall.toolCallId,
      input: toolCall.input,
    });
  },
  onToolExecutionEnd({ toolCall, toolExecutionMs, toolOutput }) {
    if (toolOutput.type === 'tool-error') {
      console.error(
        `Tool ${toolCall.toolName} failed after ${toolExecutionMs}ms:`,
        toolOutput.error,
      );
    } else {
      console.log(
        `Tool ${toolCall.toolName} completed in ${toolExecutionMs}ms`,
        {
          output: toolOutput.output,
        },
      );
    }
  },
});
```

这些回调中抛出的错误会被静默捕获，不会中断生成流程。

### `prepareStep` 回调 {#preparestep-callback}

`prepareStep` 回调在某个步骤开始之前调用。

调用时传入以下参数：

- `model`：传给 `generateText` 的模型。
- `stopWhen`：传给 `generateText` 的停止条件。
- `stepNumber`：正在执行的步骤编号。
- `steps`：截至当前已执行的步骤。
- `instructions`：当前步骤将发送给模型的指令。如果 `prepareStep` 返回覆盖的 `instructions`，这些指令将作为后续步骤的默认指令继续使用。
- `initialInstructions`：传给 `generateText` 或 `streamText` 的指令。
- `messages`：当前步骤将发送给模型的消息。将其视为循环的当前消息状态。如果 `prepareStep` 返回覆盖的 `messages`，这些消息将作为后续步骤的基础继续使用。
- `initialMessages`：传给 `generateText` 或 `streamText` 的消息。
- `responseMessages`：截至当前累计的 assistant/tool 响应消息，包括首个模型步骤之前对输入消息中已批准工具调用执行所产生的任何工具结果。
- `runtimeContext`：通过 `runtimeContext` 设置传入的运行时上下文。
- `toolsContext`：通过 `toolsContext` 设置传入的按工具配置的上下文映射。
- `experimental_sandbox`：通过 `experimental_sandbox` 设置传入的实验性沙箱。

可以利用它为特定步骤提供不同的设置，包括修改输入消息。

```tsx {5-7}
import { generateText } from 'ai';

const result = await generateText({
  // ...
  prepareStep: async ({ model, stepNumber, steps, messages }) => {
    if (stepNumber === 0) {
      return {
        // use a different model for this step:
        model: modelForThisParticularStep,
        // force a tool choice for this step:
        toolChoice: { type: 'tool', toolName: 'tool1' },
        // limit the tools that are available for this step:
        activeTools: ['tool1'],
      };
    }

    // when nothing is returned, the default settings are used
  },
});
```

如果返回 `instructions`，该指令将一直沿用至后续步骤，直到 `prepareStep` 再次返回 `instructions` 或 `system` 覆盖。需要恢复最初调用的顶层指令或与其比较时，使用 `initialInstructions`。

#### 为较长的 Agent 循环修改消息 {#message-modification-for-longer-agentic-loops}

在较长的 Agent 循环中，可以利用 `messages` 参数修改后续步骤使用的消息状态。这对于上下文压缩尤其有用，并且由你决定何时进行压缩。

`messages` 参数包含当前步骤的消息。默认情况下，是 `initialMessages` 后接累计的 `responseMessages`。如果先前的 `prepareStep` 返回了 `messages`，后续步骤会使用这些持久延续的消息，再加上上一轮的响应消息。

需要原始输入消息时，使用 `initialMessages`；需要截至当前模型产生的独立 assistant/tool 响应消息时，使用 `responseMessages`。

`pruneMessages` 辅助函数提供了内置机制，可以删除选定的消息或消息部分。想采用简单压缩策略时，可以在 `prepareStep` 中使用它。

对于 OpenAI Responses 模型，编辑较早的历史记录可能导致后续推理被丢弃。裁剪较早的消息或工具结果会改变这段历史。在供应商支持的情况下，优先采用供应商的压缩功能，保留在特定位置插入的配置更新，包括空的 system 消息。参见[跨轮次保留推理内容](https://ai-sdk.dev/providers/ai-sdk-providers/openai#preserving-reasoning-across-turns)。

```tsx
import { generateText, pruneMessages, type ModelMessage } from 'ai';

const COMPACTION_THRESHOLD = 100_000;

const estimateTokens = (messages: ModelMessage[]) => {
  return JSON.stringify(messages).length / 4;
};

const result = await generateText({
  // ...
  prepareStep: ({ messages }) => {
    if (estimateTokens(messages) > COMPACTION_THRESHOLD) {
      return {
        messages: pruneMessages({
          messages,
          reasoning: 'all',
          toolCalls: 'before-last-3-messages',
          emptyMessages: 'remove',
        }),
      };
    }
  },
});
```

此示例使用估算的 token 阈值，也可以使用任意触发条件。关键行为是：返回 `messages` 会修改后续步骤的消息状态。

返回的消息变更会跨步骤持续生效。如果你希望根据原始输入和独立的响应消息推导每一步的消息，而不是使用持续保留的消息状态，请每次都根据 `initialMessages` 和 `responseMessages` 重新构建：

```tsx
prepareStep: ({ initialMessages, responseMessages, stepNumber }) => {
  if (stepNumber > 0) {
    return {
      messages: [...initialMessages, ...responseMessages.slice(-10)],
    };
  }
},
```

#### 通过供应商选项配置步骤 {#provider-options-for-step-configuration}

可以在 `prepareStep` 中使用 `providerOptions` 为每个步骤传入供应商特定的配置。这对于 Anthropic 的代码执行容器持久化等功能很有用：

```tsx
import { forwardAnthropicContainerIdFromLastStep } from '@ai-sdk/anthropic';

// Propagate container ID from previous step for code execution continuity
prepareStep: forwardAnthropicContainerIdFromLastStep,
```

## 响应消息 {#response-messages}

将生成的 assistant 和 tool 消息加入会话历史是常见的任务，尤其是在使用多步工具调用时。

`generateText` 和 `streamText` 都有 `responseMessages` 属性，可用于将 assistant 和 tool 消息加入会话历史。`streamText` 的 `onEnd` 回调中也能获取它。

`responseMessages` 属性包含本次调用所累计的响应消息，以 `ModelMessage` 对象数组的形式提供，可以将它们添加到会话历史中：

```ts
import { generateText, ModelMessage } from 'ai';

const messages: ModelMessage[] = [
  // ...
];

const { responseMessages } = await generateText({
  // ...
  messages,
});

// add the response messages to your conversation history:
messages.push(...responseMessages); // streamText: ...(await result.responseMessages)
```

## 动态工具 {#dynamic-tools}

AI SDK Core 支持动态工具，适用于工具 schema 在编译时未知的场景。例如：

- 没有 schema 的 MCP（模型上下文协议）工具。
- 运行时定义的用户函数。
- 从外部来源加载的工具。

### 使用 dynamicTool {#using-dynamictool}

`dynamicTool` 辅助函数创建输入和输出类型未知的工具：

```ts
import { dynamicTool } from 'ai';
import { z } from 'zod';

const customTool = dynamicTool({
  description: 'Execute a custom function',
  inputSchema: z.object({}),
  execute: async input => {
    // input is typed as 'unknown'
    // You need to validate/cast it at runtime
    const { action, parameters } = input as any;

    // Execute your dynamic logic
    return { result: `Executed ${action}` };
  },
});
```

### 类型安全的处理 {#type-safe-handling}

同时使用静态和动态工具时，可以用 `dynamic` 标记做类型收窄：

```ts
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    // Static tool with known types
    weather: weatherTool,
    // Dynamic tool
    custom: dynamicTool({
      /* ... */
    }),
  },
  onStepEnd: ({ toolCalls, toolResults }) => {
    // Type-safe iteration
    for (const toolCall of toolCalls) {
      if (toolCall.dynamic) {
        // Dynamic tool: input is 'unknown'
        console.log('Dynamic:', toolCall.toolName, toolCall.input);
        continue;
      }

      // Static tool: full type inference
      switch (toolCall.toolName) {
        case 'weather':
          console.log(toolCall.input.location); // typed as string
          break;
      }
    }
  },
});
```

## 初步工具结果 {#preliminary-tool-results}

可以返回一个包含多个结果的 `AsyncIterable`。在这种情况下，可迭代对象的最后一个值是最终工具结果。

例如，可以结合生成器函数，在工具执行期间流式输出状态信息：

```ts
tool({
  description: 'Get the current weather.',
  inputSchema: z.object({
    location: z.string(),
  }),
  async *execute({ location }) {
    yield {
      status: 'loading' as const,
      text: `Getting weather for ${location}`,
      weather: undefined,
    };

    await new Promise(resolve => setTimeout(resolve, 3000));

    const temperature = 72 + Math.floor(Math.random() * 21) - 10;

    yield {
      status: 'success' as const,
      text: `The weather in ${location} is ${temperature}°F`,
      temperature,
    };
  },
});
```

## 工具选择 {#tool-choice}

可以使用 `toolChoice` 设置影响何时选择工具。它支持以下设置：

- `auto`（默认）：模型可以自主选择是否调用工具，以及调用哪些工具。
- `required`：模型必须调用工具，可以自行选择调用哪个。
- `none`：模型不得调用工具。
- `{ type: 'tool', toolName: string (typed) }`：模型必须调用指定工具。

当 `toolChoice` 为 `'none'` 时，即使模型返回工具调用，SDK 也会阻止本地工具执行。此类响应会产生 [`ToolChoiceViolationError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-choice-violation-error/)。使用 `streamText` 时，工具部分不会进入流，因此客户端工具也不会调用。被拒绝的工具调用会跳过调用修复和输入细化过程。

```ts {19}
import { z } from 'zod';
import { generateText, tool } from 'ai';

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    weather: tool({
      description: 'Get the weather in a location',
      inputSchema: z.object({
        location: z.string().describe('The location to get the weather for'),
      }),
      execute: async ({ location }) => ({
        location,
        temperature: 72 + Math.floor(Math.random() * 21) - 10,
      }),
    }),
  },
  toolChoice: 'required', // force the model to call a tool
  prompt: 'What is the weather in San Francisco?',
});
```

## 工具执行选项 {#tool-execution-options}

工具被调用时，会以第二个参数接收附加选项。

### 工具调用 ID {#tool-call-id}

工具调用的 ID 被转发给工具执行过程。例如，在通过流数据发送与工具调用相关的信息时可以使用它。

```ts {15-21}
import {
  streamText,
  tool,
  createUIMessageStream,
  createUIMessageStreamResponse,
  toUIMessageStream,
} from 'ai';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const stream = createUIMessageStream({
    execute: ({ writer }) => {
      const result = streamText({
        // ...
        messages,
        tools: {
          myTool: tool({
            // ...
            execute: async (args, { toolCallId }) => {
              // return e.g. custom status for tool call
              writer.write({
                type: 'data-tool-status',
                id: toolCallId,
                data: {
                  name: 'myTool',
                  status: 'in-progress',
                },
              });
              // ...
            },
          }),
        },
      });

      writer.merge(toUIMessageStream({ stream: result.stream }));
    },
  });

  return createUIMessageStreamResponse({ stream });
}
```

### 消息 {#messages}

为了获得包含工具调用的响应而发送给语言模型的消息，会转发给工具执行过程。可以在 `execute` 函数的第二个参数中访问它们。在多步调用中，消息包含先前所有步骤的文本、工具调用和工具结果。

```ts {8-9}
import { generateText, tool } from 'ai';

const result = await generateText({
  // ...
  tools: {
    myTool: tool({
      // ...
      execute: async (args, { messages }) => {
        // use the message history in e.g. calls to other language models
        return { ... };
      },
    }),
  },
});
```

### 中止信号 {#abort-signals}

`generateText` 和 `streamText` 的中止信号会转发给工具执行过程。可以在 `execute` 函数的第二个参数中访问它们，例如中止长时间运行的计算，或将它们传给工具中的 fetch 调用。

```ts {7,12,15}
import { z } from 'zod';
import { generateText, tool } from 'ai';

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  abortSignal: myAbortSignal, // signal that will be forwarded to tools
  tools: {
    weather: tool({
      description: 'Get the weather in a location',
      inputSchema: z.object({ location: z.string() }),
      execute: async ({ location }, { abortSignal }) => {
        return fetch(
          `https://api.weatherapi.com/v1/current.json?q=${location}`,
          { signal: abortSignal }, // forward the abort signal to fetch
        );
      },
    }),
  },
  prompt: 'What is the weather in San Francisco?',
});
```

### 实验性沙箱 {#experimental-sandbox}

当工具需要在执行环境中运行命令或代码时，将 `experimental_sandbox` 传给 `generateText`、`streamText` 或 `ToolLoopAgent` 调用。实验性沙箱可用于工具描述函数，也可在工具的 `execute` 函数的第二个参数中获得。

此 API 为实验性功能，可能在补丁版本中发生变化。传入实验性沙箱并不会将工具本身置于沙箱中。

工具代码仍然在应用所在环境运行。只有工具显式委托给实验性沙箱的操作（如 `experimental_sandbox.run(...)`）才会在实验性沙箱环境中运行。

```ts {7-15,21}
import { generateText, tool } from 'ai';
import { z } from 'zod';

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    shell: tool({
      inputSchema: z.object({
        command: z.string(),
        workingDirectory: z.string().optional(),
      }),
      execute: async (
        { command, workingDirectory },
        { abortSignal, experimental_sandbox },
      ) => {
        if (!experimental_sandbox) {
          throw new Error('Experimental sandbox is not available');
        }

        return experimental_sandbox.run({
          command,
          workingDirectory,
          abortSignal,
        });
      },
    }),
  },
  experimental_sandbox,
  prompt: 'List the files in the project.',
});
```

实验性沙箱的描述不会自动添加至模型提示词。如果模型需要了解根目录、暴露的端口或公共主机名等细节，请在系统提示词、指令、用户可见上下文或工具描述函数中包含 `experimental_sandbox.description`。

`run` 还接收可选的 `workingDirectory`、`env` 和 `abortSignal`。当工具需要在不同于实验性沙箱实现默认工作目录的目录下运行命令时，使用 `workingDirectory`。使用 `env` 为命令设置环境变量。转发工具执行选项中的 `abortSignal`，使实验性沙箱在整体操作被中止或超时时能够取消命令。

AI SDK 会转发你的实验性沙箱对象，但不会为你创建沙箱或提供隔离。

`Experimental_SandboxSession` 接口只是一份契约。它的隔离保证取决于你的实现或实验性沙箱供应商。使用指定工作目录的 `child_process.exec` 本地实现不构成安全边界，因为命令仍能够访问目录之外的路径。对于不可信的命令或由用户指导的编码 Agent，请使用真正的隔离供应商、限制可用命令、设置命令超时，并针对敏感操作将实验性沙箱与[工具审批](#tool-execution-approval)结合使用。

### 运行时上下文 {#runtime-context}

可以通过 `runtimeContext` 设置，在 `generateText` 或 `streamText` 中传入任意运行时上下文。该运行时上下文可以在 `prepareStep` 中使用。

为了避免与提示词上下文或检索上下文混淆，文档将此功能称为运行时上下文。

对于租户信息、功能开关、会话数据或其他需要影响步骤准备但不应嵌入提示词的服务端状态等值，这非常有用。

工具执行上下文现在独立存在。如果工具需要 API Key 等服务端值，可以通过以工具名称为键的 `toolsContext` 传入。每个工具随后只会根据自身的 `contextSchema` 接收自己的类型化 `context` 值。

关于完整的心智模型、示例、生命周期细节，以及如何在提示词上下文、运行时上下文和工具上下文中选择，请参见[运行时与工具上下文](/zh-doc-ai-sdk/docs/ai-sdk-core/runtime-and-tool-context/)。

### 工具上下文遥测 {#tool-context-telemetry}

工具上下文通常包含 API Key、访问令牌或内部标识符等服务端值。使用 `telemetry.includeToolsContext` 将选定的顶层上下文属性包含在遥测集成中：

```ts {24-30}
const weatherTool = tool({
  description: 'Get the weather in a location',
  inputSchema: z.object({
    location: z.string(),
  }),
  contextSchema: z.object({
    weatherApiKey: z.string(),
    defaultUnit: z.enum(['celsius', 'fahrenheit']),
  }),
  execute: async ({ location }, { context }) => {
    return fetchWeather({
      location,
      apiKey: context.weatherApiKey,
      unit: context.defaultUnit,
    });
  },
});

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: { weather: weatherTool },
  toolsContext: {
    weather: {
      weatherApiKey: process.env.WEATHER_API_KEY,
      defaultUnit: 'fahrenheit',
    },
  },
  prompt: 'What is the weather in San Francisco?',
  telemetry: {
    includeToolsContext: {
      weather: {
        defaultUnit: true,
      },
    },
  },
});
```

遥测集成收到的 `weather` 工具上下文形式为 `{ defaultUnit: 'fahrenheit' }`。设置为 `false` 或省略的属性会被排除。如果省略 `telemetry.includeToolsContext`，则不会包含任何工具上下文属性。

`telemetry.includeToolsContext` 仅过滤遥测集成。工具执行、生命周期回调以及返回结果仍然会接收完整的类型化工具上下文。工具上下文如何在执行与遥测中传递，参见[运行时与工具上下文](/zh-doc-ai-sdk/docs/ai-sdk-core/runtime-and-tool-context/)。

## 工具输入生命周期 Hook {#tool-input-lifecycle-hooks}

提供以下工具输入生命周期 Hook：

- **`onInputStart`**：模型开始生成工具调用的输入（参数）时调用。
- **`onInputDelta`**：输入流式传输过程中，每个文本数据块都会调用。
- **`onInputAvailable`**：完整输入已可用并通过校验时调用。

`onInputStart` 始终在 `onInputAvailable` 之前调用，包括使用 `generateText` 时。`onInputDelta` 仅在流式传输环境（使用 `streamText` 时）调用。

### 示例 {#example-1}

```ts {16-24}
import { streamText, tool } from 'ai';
import { z } from 'zod';

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    getWeather: tool({
      description: 'Get the weather in a location',
      inputSchema: z.object({
        location: z.string().describe('The location to get the weather for'),
      }),
      execute: async ({ location }) => ({
        temperature: 72 + Math.floor(Math.random() * 21) - 10,
      }),
      onInputStart: () => {
        console.log('Tool call starting');
      },
      onInputDelta: ({ inputTextDelta }) => {
        console.log('Received input chunk:', inputTextDelta);
      },
      onInputAvailable: ({ input }) => {
        console.log('Complete input:', input);
      },
    }),
  },
  prompt: 'What is the weather in San Francisco?',
});
```

## 类型 {#types}

将代码模块化通常需要定义类型，以确保类型安全和可复用性。为此，AI SDK 提供了多种用于工具、工具调用和工具结果的辅助类型。

在与 `streamText` 或 `generateText` 没有直接关系的代码中，可以利用它们为变量、函数参数和返回值提供强类型。

每个工具调用根据调用的工具被标注为 `ToolCall<NAME extends string, ARGS>`。类似地，工具结果的类型为 `ToolResult<NAME extends string, ARGS, RESULT>`。

`streamText` 和 `generateText` 中的工具定义为 `ToolSet`。类型推断辅助类型 `TypedToolCall<TOOLS extends ToolSet>` 和 `TypedToolResult<TOOLS extends ToolSet>` 可用于从工具中提取工具调用与工具结果的类型。

```ts {18-19,23-24}
import { TypedToolCall, TypedToolResult, generateText, tool } from 'ai';
import { z } from 'zod';

const myToolSet = {
  firstTool: tool({
    description: 'Greets the user',
    inputSchema: z.object({ name: z.string() }),
    execute: async ({ name }) => `Hello, ${name}!`,
  }),
  secondTool: tool({
    description: 'Tells the user their age',
    inputSchema: z.object({ age: z.number() }),
    execute: async ({ age }) => `You are ${age} years old!`,
  }),
};

type MyToolCall = TypedToolCall<typeof myToolSet>;
type MyToolResult = TypedToolResult<typeof myToolSet>;

async function generateSomething(prompt: string): Promise<{
  text: string;
  toolCalls: Array<MyToolCall>; // typed tool calls
  toolResults: Array<MyToolResult>; // typed tool results
}> {
  return generateText({
    model: "anthropic/claude-sonnet-5.5",
    tools: myToolSet,
    prompt,
  });
}
```

## 错误处理 {#handling-errors}

AI SDK 有四种与工具调用相关的错误：

- [`NoSuchToolError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-tool-error/)：模型尝试调用未在 tools 对象中定义的工具。
- [`InvalidToolInputError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-input-error/)：模型以不符合工具输入 schema 的输入调用工具。
- [`ToolCallRepairError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-call-repair-error/)：修复工具调用时发生的错误。
- [`ToolChoiceViolationError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-choice-violation-error/)：`generateText` 响应不符合必选或指定工具的选择要求。

工具执行失败时（工具的 `execute` 函数抛出的错误），AI SDK 将错误添加为 `tool-error` 内容部分，以支持多步场景中 LLM 自动多轮往返。

### `generateText` {#generatetext}

`generateText` 会针对工具 schema 校验问题及其他错误抛出异常，可以使用 `try`/`catch` 块处理。工具执行错误会作为 `tool-error` 部分出现在结果步骤中：

```ts
try {
  const result = await generateText({
    //...
  });
} catch (error) {
  if (NoSuchToolError.isInstance(error)) {
    // handle the no such tool error
  } else if (InvalidToolInputError.isInstance(error)) {
    // handle the invalid tool inputs error
  } else {
    // handle other errors
  }
}
```

可以从结果步骤中获得工具执行错误：

```ts
const { steps } = await generateText({
  // ...
});

// check for tool errors in the steps
const toolErrors = steps.flatMap(step =>
  step.content.filter(part => part.type === 'tool-error'),
);

toolErrors.forEach(toolError => {
  console.log('Tool error:', toolError.error);
  console.log('Tool name:', toolError.toolName);
  console.log('Tool input:', toolError.input);
});
```

### `streamText` {#streamtext}

`streamText` 将错误作为 `stream` 结果的一部分发送。工具执行错误以 `tool-error` 部分出现，其他错误以 `error` 部分出现。

使用 `toUIMessageStream` 时，可以提供 `onError` 函数，从错误部分提取错误消息并作为流式响应的一部分转发：

```ts
const result = streamText({
  // ...
});

return createUIMessageStreamResponse({
  stream: toUIMessageStream({
    stream: result.stream,
    onError: error => {
      if (NoSuchToolError.isInstance(error)) {
        return 'The model tried to call a unknown tool.';
      } else if (InvalidToolInputError.isInstance(error)) {
        return 'The model called a tool with invalid inputs.';
      } else {
        return 'An unknown error occurred.';
      }
    },
  }),
});
```

## 工具调用修复 {#tool-call-repair}

语言模型有时无法生成有效的工具调用，尤其是在输入 schema 复杂或模型规模较小时。

如果使用多个步骤，失败的工具调用会在下一步发送回 LLM，让它有机会进行修复。但是，你可能希望控制无效工具调用的修复方式，不需要通过额外步骤污染消息历史。

可以使用 `repairToolCall` 函数，通过自定义函数尝试修复工具调用。

可以采用不同策略修复工具调用：

- 使用支持结构化输出的模型生成输入。
- 将消息、指令和工具 schema 发送给更强的模型，由它生成输入。
- 根据所调用的工具提供更具体的修复指令。

### 示例：使用支持结构化输出的模型修复 {#example-use-a-model-with-structured-outputs-for-repair}

```ts
import { openai } from '@ai-sdk/openai';
import { generateText, NoSuchToolError, Output, tool } from 'ai';

const result = await generateText({
  model,
  tools,
  prompt,

  repairToolCall: async ({ toolCall, tools, inputSchema, error }) => {
    if (NoSuchToolError.isInstance(error)) {
      return null; // do not attempt to fix invalid tool names
    }

    const tool = tools[toolCall.toolName as keyof typeof tools];

    const { output: repairedArgs } = await generateText({
      model: "anthropic/claude-sonnet-5.5",
      output: Output.object({ schema: tool.inputSchema }),
      prompt: [
        `The model tried to call the tool "${toolCall.toolName}"` +
          ` with the following inputs:`,
        JSON.stringify(toolCall.input),
        `The tool accepts the following schema:`,
        JSON.stringify(await inputSchema({ toolName: toolCall.toolName })),
        'Please fix the inputs.',
      ].join('\n'),
    });

    return { ...toolCall, input: JSON.stringify(repairedArgs) };
  },
});
```

### 示例：使用重新询问策略修复 {#example-use-the-re-ask-strategy-for-repair}

```ts
import { openai } from '@ai-sdk/openai';
import { generateText, NoSuchToolError, tool } from 'ai';

const result = await generateText({
  model,
  tools,
  prompt,

  repairToolCall: async ({
    toolCall,
    tools,
    error,
    messages,
    instructions,
  }) => {
    const result = await generateText({
      model,
      instructions,
      messages: [
        ...messages,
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
          role: 'tool' as const,
          content: [
            {
              type: 'tool-result',
              toolCallId: toolCall.toolCallId,
              toolName: toolCall.toolName,
              output: error.message,
            },
          ],
        },
      ],
      tools,
    });

    const newToolCall = result.toolCalls.find(
      newToolCall => newToolCall.toolName === toolCall.toolName,
    );

    return newToolCall != null
      ? {
          type: 'tool-call' as const,
          toolCallId: toolCall.toolCallId,
          toolName: toolCall.toolName,
          input: JSON.stringify(newToolCall.input),
        }
      : null;
  },
});
```

## 活跃工具 {#active-tools}

语言模型一次只能处理数量有限的工具，具体限制取决于模型。为了能够对大量工具使用静态类型，同时限制模型可用的工具，AI SDK 提供了 `activeTools` 属性。

它是当前活跃的工具名称数组。默认值为 `undefined`，全部工具均为活跃状态。

```ts {8}
import { openai } from '@ai-sdk/openai';
import { generateText } from 'ai';

const { text } = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: myToolSet,
  activeTools: ['firstTool'],
});
```

## 工具顺序 {#tool-order}

一些供应商将工具定义包含在请求的缓存部分中。如果其他方面相似的请求之间这些定义的顺序发生变化，供应商可能无法有效复用缓存的前缀。

需要稳定的供应商请求结构以便缓存或调试时，使用 `toolOrder`。列表可以只包含部分工具：`toolOrder` 中列出的工具按照该顺序首先发送，剩余工具随后按字母顺序发送。工具名称的类型来自 `tools` 对象。

```ts {7}
import { generateText } from 'ai';

const { text } = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: myToolSet,
  toolOrder: ['search', 'readFile'],
  prompt: 'Summarize the latest project notes.',
});
```

`toolOrder` 仅控制发送给供应商的工具定义顺序，不会强制模型调用工具。使用 [`toolChoice`](#tool-choice) 控制工具选择，使用 [`activeTools`](#active-tools) 限制可用工具。同时提供 `activeTools` 和 `toolOrder` 时，`activeTools` 先过滤可用工具，然后 `toolOrder` 对剩余工具排序。

## 多模态工具结果 {#multi-modal-tool-results}

多模态工具结果是实验性功能，受到 Anthropic、OpenAI 和 Google（Gemini 3 模型）的支持。

对于 Google Generative AI，使用 base64 内联数据文件部分（`{ type: 'file', mediaType, data: { type: 'data', data } }`），或在 URL 形式的文件部分使用 base64 `data:` URL（`{ type: 'file', mediaType, data: { type: 'url', url: new URL('data:...') } }`）。工具结果的 URL 部分不支持远程 HTTP(S) URL。

[Google Vertex 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex#tool-result-files)对于 Gemini 3 及后续模型支持的图片和文档 MIME 类型，还支持直接引用 `gs://` 工具结果文件。它会下载 HTTP(S) 工具结果 URL，并将其内容以内联数据发送。

工具返回的文件 URL 是不可信的输入。供应商在 Node.js 上下载文件时，要验证 DNS 结果，可将 `guarded-fetch` 传输层作为供应商的 `fetch` 选项。参见[安全地获取 URL](/zh-doc-ai-sdk/docs/advanced/secure-url-fetching/)。

要将截图等多模态工具结果发送回模型，必须先将它们转换为特定格式。

AI SDK Core 的工具具备可选的 `toModelOutput` 函数，可以将工具结果转换为内容部分。

以下是将截图转换为内容部分的示例：

```ts {23-38}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    computer: anthropic.tools.computer_20241022({
      // ...
      async execute({ action, coordinate, text }) {
        switch (action) {
          case 'screenshot': {
            return {
              type: 'file',
              mediaType: 'image',
              data: fs
                .readFileSync('./data/screenshot-editor.png')
                .toString('base64'),
            };
          }
          default: {
            return `executed ${action}`;
          }
        }
      },

      // map to tool result content for LLM consumption:
      toModelOutput({ output }) {
        return {
          type: 'content',
          value:
            typeof output === 'string'
              ? [{ type: 'text', text: output }]
              : [
                  {
                    type: 'file',
                    mediaType: 'image/png',
                    data: { type: 'data', data: output.data },
                  },
                ],
        };
      },
    }),
  },
  // ...
});
```

## 提取工具 {#extracting-tools}

当工具数量开始增多时，你可能希望将它们提取到独立文件中。`tool` 辅助函数至关重要，因为它可以确保正确的类型推断。

以下是提取后的工具示例：

```ts title="tools/weather-tool.ts" {1,4-5}
import { tool } from 'ai';
import { z } from 'zod';

// the `tool` helper function ensures correct type inference:
export const weatherTool = tool({
  description: 'Get the weather in a location',
  inputSchema: z.object({
    location: z.string().describe('The location to get the weather for'),
  }),
  execute: async ({ location }) => ({
    location,
    temperature: 72 + Math.floor(Math.random() * 21) - 10,
  }),
});
```

## MCP 工具 {#mcp-tools}

AI SDK 支持连接到模型上下文协议（MCP）服务器，以使用它们的工具。MCP 使 AI 应用能够通过标准化接口发现并使用不同服务的工具。

有关 MCP 工具的详细信息（包括初始化、传输选项和使用模式），请参阅 [MCP 工具文档](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-tools/)。

### AI SDK 工具与 MCP 工具对比 {#ai-sdk-tools-vs-mcp-tools}

在多数情况下，生产应用应自行定义 AI SDK 工具，它们能提供完全的控制权、类型安全以及最佳性能。MCP 工具最适用于快速开发迭代以及用户提供自有工具的场景。

| 方面 | AI SDK 工具 | MCP 工具 |
| --- | --- | --- |
| **类型安全** | 端到端完整静态类型 | 运行时动态发现 |
| **执行** | 与请求处于同一进程（低延迟） | 独立服务器（网络开销） |
| **提示词控制** | 完全控制描述和 schema | 由 MCP 服务器所有者控制 |
| **Schema 控制** | 自行定义并针对模型优化 | 由 MCP 服务器所有者控制 |
| **版本管理** | 完全掌握更新情况 | 可以独立更新（版本不一致风险） |
| **身份认证** | 同一进程，无需附加认证 | 独立服务器引入附加认证复杂度 |
| **最适合** | 需要控制权和性能的生产应用 | 开发迭代、用户自带工具 |

## 示例 {#examples}

通过以下使用不同框架的示例了解工具的实际应用：

- [在 Node.js 中使用工具](https://ai-sdk.dev/cookbook/node/call-tools)
- [在 Next.js 中使用 Route Handlers 调用工具](https://ai-sdk.dev/cookbook/next/call-tools)
- [在 Node.js 中使用 MCP 工具](https://ai-sdk.dev/cookbook/node/mcp-tools)

## 延伸阅读 {#ai-sdk-read-more}

- [MCP Apps](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-apps/)：了解如何连接 MCP Apps，并使用 AI SDK 渲染交互式工具 UI。
- [MCP 事件](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-events/)：理解 MCP Webhook 事件契约及 AI SDK 用于订阅、验证和接收事件的 API。
- [运行时与工具上下文](/zh-doc-ai-sdk/docs/ai-sdk-core/runtime-and-tool-context/)：了解运行时上下文、工具上下文和遥测上下文过滤如何协同工作。
- [Code Mode](/zh-doc-ai-sdk/docs/ai-sdk-core/code-mode/)：让模型使用沙箱中的 JavaScript 和 TypeScript 编排 AI SDK 工具。
