---
title: "循环控制"
slug: "docs/agents/loop-control"
original: "https://ai-sdk.dev/docs/agents/loop-control"
sourceHash: "63ccf1abd4640e488bc5fe51f23df9a5869f72fa403e426c58ef763c6e185285"
---

你既可以控制 Agent 循环的执行流程，也可以控制每个步骤使用的设置。循环持续进行，直到：

- 返回工具调用之外的结束原因，或者
- 被调用的工具没有 execute 函数，或者
- 工具调用需要审批，或者
- 满足停止条件。

如果模型完成回复时存在等待处理的[引导消息（steering message）](#steering)，循环会继续执行一个步骤。对于[排队消息](#queueing-messages)也是如此，除非回复被截断。

AI SDK 通过两个参数提供内置的循环控制：`stopWhen` 用于定义停止条件，`prepareStep` 用于在步骤之间修改设置（模型、工具、消息等）。

## 循环停止的原因 {#why-the-loop-stopped}

`stoppedBy` 告知你循环是由上述哪个原因结束的。它位于 `generateText` 和 `streamText` 的结果中、`onEnd` 回调中，以及流式输出的最后一个 `finish` part 中：

```ts
import { ToolLoopAgent, isStepCount } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    // your tools here
  },
  stopWhen: isStepCount(5),
});

const result = await agent.generate({
  prompt: 'Analyze this dataset and create a summary report',
});

if (result.stoppedBy === 'stop-condition') {
  // the step limit ended the loop before the model finished
}
```

- `model`：模型结束，且没有继续循环所需的工具调用。`finishReason` 会说明最后一次调用如何结束，例如 `stop` 或 `length`。
- `stop-condition`：满足了某个停止条件，例如 `isStepCount(5)`。
- `tool-without-execute`：某个工具调用需要等待没有 `execute` 函数的工具返回结果。
- `approval`：某次工具调用需要[审批](/zh-doc-ai-sdk/docs/agents/tool-approvals/)。

`finishReason` 仅描述最后一次模型调用。因此，如果循环因为达到 `isStepCount(5)` 而停止，仍然会返回 `tool-calls`。`stoppedBy` 可以区分这些情况。`WorkflowAgent` 和 `HarnessAgent` 暂时不提供这一信息。

## 停止条件 {#stop-conditions}

当最后一个步骤包含工具结果时，`stopWhen` 参数控制何时停止执行。默认情况下，`ToolLoopAgent` 使用 `isStepCount(20)` 在 20 个步骤之后停止。这一默认值是一种安全措施，避免失控的循环引发过多 API 调用和费用。

如果这一默认限制终止了原本还能继续的工具循环，SDK 会记录警告，并提供配置 `stopWhen` 的指引。请显式设置 `stopWhen` 来选择限制，即使你仍想使用 `isStepCount(20)`。显式停止条件不会产生该警告。

`WorkflowAgent.stream()` 不应用默认步骤限制。它会一直执行，直到模型停止调用工具或满足其他自然终止条件。如果需要限制模型调用次数，可以配置显式条件，例如 `isStepCount(20)`。`WorkflowAgent.generate()` 默认在 20 个步骤之后停止，并记录同样的警告。详细信息请参阅 [WorkflowAgent 循环控制](/zh-doc-ai-sdk/docs/agents/workflow-agent/#loop-control)。

如果提供了 `stopWhen`，Agent 会在工具调用后持续执行，直到满足停止条件。当条件为数组时，满足其中任意一个条件就会停止执行。

### 使用内置条件 {#use-built-in-conditions}

AI SDK 提供了若干内置的停止条件：

- `isStepCount(count)`：在指定数量的步骤之后停止。
- `hasToolCall(...toolNames)`：调用指定工具中的任意一个时停止。
- `isLoopFinished()`：永不触发，让循环运行至 Agent 自然完成。

### 运行至指定的最大步骤数 {#run-up-to-a-maximum-number-of-steps}

```ts
import { ToolLoopAgent, isStepCount } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    // your tools
  },
  stopWhen: isStepCount(50), // Increase ToolLoopAgent's default from 20 to 50.
});

const result = await agent.generate({
  prompt: 'Analyze this dataset and create a summary report',
});
```

### 运行至完成 {#run-until-finished}

如果想让 `ToolLoopAgent` 一直运行到模型自然停止工具调用，可以使用 `isLoopFinished()`。它会移除默认的步骤限制：

```ts
import { ToolLoopAgent, isLoopFinished } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    // your tools
  },
  stopWhen: isLoopFinished(), // No maximum step limit.
});

const result = await agent.generate({
  prompt: 'Analyze this dataset and create a summary report',
});
```

谨慎使用 `isLoopFinished()`。如果没有步骤限制，而模型持续调用工具，Agent 可能无限运行或产生大量费用。

### 组合多个条件 {#combine-multiple-conditions}

组合多个停止条件，满足任意一个就停止循环：

```ts
import { ToolLoopAgent, isStepCount, hasToolCall } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    // your tools
  },
  stopWhen: [
    isStepCount(20), // Maximum 20 steps
    hasToolCall('someTool', 'done'), // Stop after calling either tool
  ],
});

const result = await agent.generate({
  prompt: 'Research and analyze the topic',
});
```

### 创建自定义条件 {#create-custom-conditions}

针对特定需求构建自定义停止条件：

```ts
import { ToolLoopAgent, StopCondition, ToolSet } from 'ai';

const tools = {
  // your tools
} satisfies ToolSet;

const hasAnswer: StopCondition<typeof tools> = ({ steps }) => {
  // Stop when the model generates text containing "ANSWER:"
  return steps.some(step => step.text?.includes('ANSWER:')) ?? false;
};

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools,
  stopWhen: hasAnswer,
});

const result = await agent.generate({
  prompt: 'Find the answer and respond with "ANSWER: [your answer]"',
});
```

自定义条件会接收所有步骤的信息：

```ts
const budgetExceeded: StopCondition<typeof tools> = ({ steps }) => {
  const totalUsage = steps.reduce(
    (acc, step) => ({
      inputTokens: acc.inputTokens + (step.usage?.inputTokens ?? 0),
      outputTokens: acc.outputTokens + (step.usage?.outputTokens ?? 0),
    }),
    { inputTokens: 0, outputTokens: 0 },
  );

  const costEstimate =
    (totalUsage.inputTokens * 0.01 + totalUsage.outputTokens * 0.03) / 1000;
  return costEstimate > 0.5; // Stop if cost exceeds $0.50
};
```

## 准备步骤（prepareStep） {#prepare-step}

`prepareStep` 回调在循环中的每个步骤开始前运行。如果不返回任何变更，默认使用最初的设置。利用它可以修改设置、管理上下文，或者根据执行历史实现动态行为。

它接收当前步骤的 `messages`，以及用于区分初始输入与前面步骤累积的助手消息、工具消息的 `initialMessages` 和 `responseMessages`。将 `messages` 视为循环当前的消息状态：如果返回覆盖后的 `messages`，该覆盖值将与已完成各个步骤的响应消息一起，持续作为后续步骤的基础。

### 动态模型选择 {#dynamic-model-selection}

根据步骤的需求切换模型：

```ts
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: 'openai/gpt-6-luna', // Default model
  tools: {
    // your tools
  },
  prepareStep: async ({ stepNumber, messages }) => {
    // Use a stronger model for complex reasoning after initial steps
    if (stepNumber > 2 && messages.length > 10) {
      return {
        model: "anthropic/claude-sonnet-5.5",
      };
    }
    // Continue with default settings
    return {};
  },
});

const result = await agent.generate({
  prompt: '...',
});
```

### 模型调用设置 {#model-call-settings}

针对单个步骤覆盖与模型供应商无关的调用设置。如果工具调用步骤需要比最终回复更具确定性的采样，这会很有用：

```ts
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  temperature: 0.7,
  tools: {
    // your tools
  },
  prepareStep: async ({ stepNumber }) => {
    if (stepNumber === 0) {
      return {
        temperature: 0,
        maxOutputTokens: 300,
      };
    }

    return {};
  },
});

const result = await agent.generate({
  prompt: '...',
});
```

`prepareStep` 可以覆盖 `maxOutputTokens`、`temperature`、`topP`、`topK`、`presencePenalty`、`frequencyPenalty`、`stopSequences`、`seed` 和 `reasoning`。这些覆盖值仅对当前步骤生效。当省略设置或将其设置为 `undefined` 时，该步骤使用顶层值。已经明确提供的假值，例如 `temperature: 0`、`seed: 0` 和空的 `stopSequences` 数组，都会保留。

### 上下文管理 {#context-management}

长时间运行的 Agent 可能累积大量工具结果、推理 part 和助手消息。使用 `prepareStep` 修改后续步骤使用的消息状态。这有助于进行上下文压缩，而你可以决定何时压缩。

`messages` 的值包含当前步骤将要发送的消息。从 `prepareStep` 返回覆盖后的 `messages` 时，修改过的列表成为后续步骤的基础。随着循环继续，新生成的助手消息和工具响应消息会追加进去。如果需要从各个独立部分重建一个步骤，而不是使用持续保存的消息状态，可以使用 `initialMessages` 获取原始输入，使用 `responseMessages` 获取迄今累积的模型与工具响应消息。

`pruneMessages` 辅助函数提供了内置的消息裁剪方式。当需要简单的压缩策略时，可以在 `prepareStep` 中使用它。

```ts
import { ToolLoopAgent, pruneMessages, type ModelMessage } from 'ai';

const COMPACTION_THRESHOLD = 100_000;

const estimateTokens = (messages: ModelMessage[]) => {
  return JSON.stringify(messages).length / 4;
};

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    // your tools
  },
  prepareStep: async ({ messages }) => {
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

const result = await agent.generate({
  prompt: '...',
});
```

上面的 token 估算器刻意保持简单，仅演示了判断何时压缩的一种方式。关键在于 `prepareStep` 能够返回新的 `messages` 数组，而这个数组将成为后续步骤的消息状态。相同模式也适用于 `generateText` 和 `streamText`。

### 工具选择 {#tool-selection}

控制每个步骤可使用哪些工具：

```ts
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    search: searchTool,
    analyze: analyzeTool,
    summarize: summarizeTool,
  },
  prepareStep: async ({ stepNumber, steps }) => {
    // Search phase (steps 0-2)
    if (stepNumber <= 2) {
      return {
        activeTools: ['search'],
        toolChoice: 'required',
      };
    }

    // Analysis phase (steps 3-5)
    if (stepNumber <= 5) {
      return {
        activeTools: ['analyze'],
      };
    }

    // Summary phase (step 6+)
    return {
      activeTools: ['summarize'],
      toolChoice: 'required',
    };
  },
});

const result = await agent.generate({
  prompt: '...',
});
```

也可以强制使用某个特定工具：

```ts
prepareStep: async ({ stepNumber }) => {
  if (stepNumber === 0) {
    // Force the search tool to be used first
    return {
      toolChoice: { type: 'tool', toolName: 'search' },
    };
  }

  if (stepNumber === 5) {
    // Force the summarize tool after analysis
    return {
      toolChoice: { type: 'tool', toolName: 'summarize' },
    };
  }

  return {};
};
```

### 修改消息 {#message-modification}

在将消息发送给模型之前进行转换。返回的消息会传递给后续步骤，因此后续的 `messages` 值既包含转换后的消息，又包含已完成步骤产生的助手及工具响应消息：

```ts
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    // your tools
  },
  prepareStep: async ({ messages, stepNumber }) => {
    // Summarize tool results to reduce token usage
    const processedMessages = messages.map(msg => {
      if (msg.role === 'tool' && msg.content.length > 1000) {
        return {
          ...msg,
          content: summarizeToolResult(msg.content),
        };
      }
      return msg;
    });

    return { messages: processedMessages };
  },
});

const result = await agent.generate({
  prompt: '...',
});
```

### 选择实验性沙箱 {#experimental-sandbox-selection}

切换单个步骤中用于工具执行的实验性沙箱：

```ts
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    runCommand,
  },
  experimental_sandbox: defaultSandbox,
  prepareStep: async ({ stepNumber }) => {
    if (stepNumber === 0) {
      return {
        experimental_sandbox: setupSandbox,
      };
    }

    return {};
  },
});

const result = await agent.generate({
  prompt: '...',
});
```

与 `runtimeContext` 和 `toolsContext` 不同，`prepareStep` 返回的实验性沙箱仅适用于该步骤内的工具执行。后续步骤会使用顶层的 `experimental_sandbox`，除非它们返回自己的实验性沙箱覆盖值。

## 运行中引导（Steering） {#steering}

Steering 是一项实验性特性。

Steering 可以向正在运行的循环添加一条用户消息。当 Agent 仍在工作时，如果用户发来纠正信息或后续要求，就可以使用它。消息会在下一步骤的边界加入，也就是当前步骤及其工具调用结束之后，因此不会打断正在运行的工具。

通过 `experimental_createSteering()` 创建一个 steering 对象，使用 `experimental_steering` 选项传入，并在循环运行期间调用 `steer()`：

```ts
import { experimental_createSteering, isStepCount, streamText } from 'ai';

const steering = experimental_createSteering();

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  tools: { weather },
  stopWhen: isStepCount(10),
  prompt: 'What is the weather in Paris?',
  experimental_steering: steering,
});

// e.g. when the user sends another message while the agent is running:
const outcome = await steering.steer('I meant Paris, Texas.');
```

Steering 同样适用于 `generateText` 和 `ToolLoopAgent`，因为你在调用开始之前就创建了 steering 对象：

```ts
const steering = experimental_createSteering();

const run = agent.generate({
  prompt: 'What is the weather in Paris?',
  experimental_steering: steering,
});

await steering.steer('I meant Paris, Texas.');

const result = await run;
```

### 引导消息如何送达 {#how-steering-messages-are-delivered}

- 消息按发送顺序添加，每条消息都是独立的用户消息。
- 如果模型完成回复时存在等待消息，循环将再执行一个步骤。
- 停止条件仍然生效。`generateText` 和 `streamText` 默认一个步骤后停止，因此应设置 `stopWhen` 才能对它们进行引导。Agent 默认最多运行 20 个步骤。
- 循环启动前发送的消息会被加入第一个步骤。
- `prepareStep` 与 `onStepStart` 会将引导消息作为 `messages` 的一部分接收。
- 一个 steering 对象只能用于一次调用。每次调用都应通过 `experimental_createSteering()` 创建新的对象。
- 对于 Agent，`ToolLoopAgent` 支持 steering。当 `createAgentUIStream` 接收到 steering 对象但使用其他 Agent 时，将会抛出错误。

`messages` 已经在正确的位置包含引导消息。如果 `prepareStep` 返回基于其他字段（例如 `initialMessages` 与 `responseMessages`）重新构建的 `messages` 覆盖值，引导消息会被丢弃，而 `steer()` 会报告未送达，原因为 `removed-by-prepare-step`。应当基于 `messages` 构建覆盖值，或者按顺序重新加回每一步的引导消息。

```ts
prepareStep: ({ initialMessages, steps, experimental_steeringMessages }) => ({
  messages: [
    ...initialMessages,
    ...steps.flatMap(step => [
      ...(step.experimental_steeringMessages ?? []),
      ...step.response.messages,
    ]),
    // steering messages for the current step:
    ...(experimental_steeringMessages ?? []),
  ],
}),
```

### 中断当前模型调用 {#interrupting-the-current-model-call}

默认情况下，引导消息会等待当前步骤结束。当模型还没有产生任何输出时，传入 `interrupt: true` 可以提前结束当前模型调用。例如，用户纠正：“停一下，换成另一个文件”：

```ts
steering.steer('Stop, use the other file.', { interrupt: true });
```

- 当模型调用尚未产生文本、推理、工具输入或工具调用时，将会取消该次调用，并在同一个步骤中带上新消息重新发起。步骤保留原先的步骤序号，不计入停止条件。
- `generateText` 一次性接收模型调用的全部输出，因此在返回之前都可以取消调用。即使回复即将完成，也会弃用该回复。
- 如果已经开始输出，或工具正在运行，消息将在下一步骤边界加入，与其他引导消息相同。运行中的工具不会被打断。停止条件仍适用于下一步骤：默认一个步骤限制下，消息不会送达，`steer()` 报告的原因为 `stop-condition`。
- `prepareStep` 会针对新的模型调用再次运行，并从 `experimental_steeringMessages` 接收该消息。它获取的 `instructions`、`runtimeContext` 和 `toolsContext` 与该步骤第一次调用时相同。
- `onStepStart` 在每个步骤的首次模型调用前仅调用一次，因此其 `messages` 不包含中断消息。`onLanguageModelCallStart` 会为新的模型调用再次触发，但已取消调用不会触发 `onLanguageModelCallEnd`。
- `streamText` 会关闭已取消调用的文本与推理 part，并在新输出之前流式发送 `steering-message` part。如果某个 part 在收到任何内容前关闭，它仍会作为空的文本或推理 part 保留在 UI 消息中。
- 已取消的模型调用仍可能由供应商计费，但不会计入 `usage` 与 `totalUsage`。

停止条件与用量统计并不能限制中断次数。每次中断都会在同一执行步骤中额外发起一次模型调用，因此 `isStepCount` 这样的停止条件不会计入中断，而 `totalUsage` 也不包含已取消的调用。如果用户可以发送中断消息，应限制单次调用可接受的数量，并设置 `timeout`。即便重做步骤，步骤超时与总超时仍会继续计时。

### 消息排队 {#queueing-messages}

`steer()` 会改变 Agent 正在做的事。如果后续要求应等到 Agent 当前任务结束后再执行，请使用 `queue()`：

```ts
const steering = experimental_createSteering();

const resultPromise = agent.generate({
  prompt: 'Refactor the auth module.',
  experimental_steering: steering,
});

// while the agent is working:
steering.queue('Then add tests for it.');
steering.queue('Then update the readme.');

const result = await resultPromise;
```

排队消息会在模型完成当前任务后添加，也就是模型提供不包含工具调用的最终回答时。随后循环带着这条消息继续执行，因此 Agent 会逐个完成队列中的任务：

- 排队消息按入队顺序加入，每个任务处理一条消息。
- 等待中的引导消息优先添加；排队消息等待下一个任务结束。
- 循环开始前加入队列的消息会等到模型回答提示词之后。
- 被截断的回复（结束原因为 `length` 或 `content-filter`）并不代表任务完成，因此循环会结束，排队消息将被报告为未送达。
- 停止条件仍然生效。如果循环尚未处理到某条排队消息，它将被报告为未送达，因此可以把它作为新消息再次发送。
- 与引导消息一样，排队消息保存在 `experimental_steeringMessages` 中，`queue()` 的 Promise 以与 `steer()` 相同的结果完成。

### 处理结果 {#handling-the-outcome}

`steer()` 的 Promise 会以消息的处理结果完成，永远不会拒绝：

```ts
const outcome = await steering.steer('I meant Paris, Texas.', {
  id: messageId,
});

if (outcome.type === 'delivered') {
  console.log(`added to step ${outcome.stepNumber}`);
} else {
  // the message was not added, e.g. send it as a new message instead:
  console.log(outcome.reason, outcome.message);
}
```

如果在 `prepareStep` 之后，该消息包含在发送给模型的消息中，即视为送达。如果循环在下一个步骤边界前结束，或 `prepareStep` 删除了该消息，则视为未送达。`prepareStep` 可以复制消息、将文本转换成文本 part，或者为其 part 添加供应商选项，这仍然计为送达。但是，`prepareStep` 改变消息文本会被视为移除。因此，时间戳之类的详细信息应该在发送消息之前添加。`reason` 为下列值之一：

- `finished`：循环在消息被添加之前结束。
- `removed-by-prepare-step`：`prepareStep` 返回的消息不包含它。
- `stop-condition`：某个停止条件结束了循环。
- `waiting-for-tool-results`：循环结束以等待工具结果，例如[工具审批](/zh-doc-ai-sdk/docs/agents/tool-approvals/)。
- `aborted`：循环被中止。
- `error`：循环执行失败。

循环结束后发送的消息不会送达，其原因与循环结束原因相同，例如中止后的 `aborted`。

传入 `id` 可以确保重试安全。使用相同 `id` 再次发送消息会返回首次发送的结果。

### 保存引导消息 {#saving-steering-messages}

引导消息不属于 `responseMessages`。每个步骤会在 `experimental_steeringMessages` 中列出加入该步骤的引导消息，因此可以按顺序重建完整对话：

```ts
const messages = [
  ...initialMessages,
  ...result.steps.flatMap(step => [
    ...(step.experimental_steeringMessages ?? []),
    ...step.response.messages,
  ]),
];
```

### 在 UI 中展示引导消息 {#showing-steering-messages-in-the-ui}

当引导消息或排队消息被添加到运行中时，`streamText` 会流式输出一个 `steering-message` part。它位于接收到消息的那个步骤的 `start-step` part 之前：

```ts
for await (const part of result.fullStream) {
  if (part.type === 'steering-message') {
    console.log(part.id, part.message, part.stepNumber);
  }
}
```

`toUIMessageStream()` 将其发送给客户端，而 `useChat` 在助手消息的该位置插入一个 `steering-message` part。将它像用户消息一样渲染：

```tsx
{
  message.parts.map((part, index) => {
    switch (part.type) {
      case 'steering-message':
        return (
          <div key={index} className="user-message">
            {part.parts.map(content =>
              content.type === 'text' ? content.text : null,
            )}
          </div>
        );
      // ...
    }
  });
}
```

`convertToModelMessages` 会将该 part 重新转换为两个步骤之间的用户消息，因此已保存的对话会让引导消息保持模型实际看到的顺序。将 UI 消息的 id 传递给 `steer()` 或 `queue()`，使该 part 与用户发送的消息相匹配。

## 访问步骤信息 {#access-step-information}

`stopWhen` 与 `prepareStep` 都会接收详细的当前执行信息：

```ts
prepareStep: async ({
  model, // Current model configuration
  stepNumber, // Current step number (0-indexed)
  steps, // All previous steps with their results
  messages, // Messages to be sent to the model
}) => {
  // Access previous tool calls and results
  const previousToolCalls = steps.flatMap(step => step.toolCalls);
  const previousResults = steps.flatMap(step => step.toolResults);

  // Make decisions based on execution history
  if (previousToolCalls.some(call => call.toolName === 'dataAnalysis')) {
    return {
      toolChoice: { type: 'tool', toolName: 'reportGenerator' },
    };
  }

  return {};
},
```

## 强制工具调用 {#forced-tool-calling}

可以将 `toolChoice: 'required'` 与一个没有 `execute` 函数的 `done` 工具组合，强制 Agent 始终使用工具。这种模式可确保 Agent 在每一步都使用工具，且仅在它显式发出完成信号时停止。

```ts
import { ToolLoopAgent, tool } from 'ai';
import { z } from 'zod';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    search: searchTool,
    analyze: analyzeTool,
    done: tool({
      description: 'Signal that you have finished your work',
      inputSchema: z.object({
        answer: z.string().describe('The final answer'),
      }),
      // No execute function - stops the agent when called
    }),
  },
  toolChoice: 'required', // Force tool calls at every step
});

const result = await agent.generate({
  prompt: 'Research and analyze this topic, then provide your answer.',
});

// extract answer from done tool call
const toolCall = result.staticToolCalls[0]; // tool call from final step
if (toolCall?.toolName === 'done') {
  console.log(toolCall.input.answer);
}
```

该模式的关键点：

- **`toolChoice: 'required'`**：强制模型每个步骤都调用工具，而不是直接生成文本，从而确保 Agent 遵循结构化工作流。
- **没有 `execute` 的 `done` 工具**：没有 `execute` 函数的工具充当终止信号。当 Agent 调用这个工具时，由于没有函数可执行，循环会停止。
- **访问结果**：最终答案位于 `result.staticToolCalls`，其中包含未执行的工具调用。

如果希望 Agent 总是使用特定工具进行操作（例如执行代码或检索数据），而不是尝试直接回答，这种模式很有用。

## 手动循环控制 {#manual-loop-control}

在需要完全掌控 Agent 循环的场景下，可以使用 AI SDK Core 函数（`generateText` 和 `streamText`）实现自己的循环管理，而不是使用 `stopWhen` 和 `prepareStep`。对于复杂工作流，这种方式能够提供最大的灵活性。

### 实现手动循环 {#implementing-a-manual-loop}

当需要完全控制执行过程时，构建自己的 Agent 循环：

```ts
import { generateText, ModelMessage } from 'ai';

const messages: ModelMessage[] = [{ role: 'user', content: '...' }];

let step = 0;
const maxSteps = 10;

while (step < maxSteps) {
  const result = await generateText({
    model: "anthropic/claude-sonnet-5.5",
    messages,
    tools: {
      // your tools here
    },
  });

  messages.push(...result.responseMessages);

  if (result.text) {
    break; // Stop when model generates text
  }

  step++;
}
```

这种手动方式能让你完全控制：

- 消息历史管理。
- 逐步决策。
- 自定义停止条件。
- 动态工具与模型选择。
- 错误处理与恢复。

[在 cookbook 中进一步了解手动 Agent 循环](https://ai-sdk.dev/cookbook/node/manual-agent-loop)。

## 延伸阅读 {#ai-sdk-read-more}

- [记忆](/zh-doc-ai-sdk/docs/agents/memory/)：利用供应商定义的工具、记忆供应商或自定义工具为 Agent 添加持久记忆。
- [基于策略的工具审批](/zh-doc-ai-sdk/docs/agents/policy-tool-approvals/)：利用 `@ai-sdk/policy-opa` 和 Open Policy Agent 编写工具授权规则。
- [子 Agent](/zh-doc-ai-sdk/docs/agents/subagents/)：将上下文密集的任务委托给专业子 Agent，让主 Agent 保持专注。
- [工具审批](/zh-doc-ai-sdk/docs/agents/tool-approvals/)：为 ToolLoopAgent 工具添加手动和自动审批流程。
