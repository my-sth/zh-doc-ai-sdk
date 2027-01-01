---
title: "createAgentUIStream"
slug: "docs/reference/ai-sdk-core/create-agent-ui-stream"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/create-agent-ui-stream"
sourceHash: "264a9eae75b101ea112ae229a2b100242ad5cb5c11c0b0dbe1be42a3b4effd37"
---

`createAgentUIStream` 函数执行一个 [Agent](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/agent/)，接收一组 UI 消息，并通过异步可迭代对象将 Agent 的输出以 UI 消息分块的形式流式传递。借助它，你可以在自己的运行时中实时、增量地渲染 AI 助手的输出，同时完整访问工具调用、中间推理过程和交互式 UI 功能，非常适合构建由 Agent 驱动的聊天 API、仪表盘或机器人。

## 导入 {#import}

```
import { createAgentUIStream } from "ai"
```

## 用法 {#usage}

```ts
import { ToolLoopAgent, createAgentUIStream } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: 'You are a helpful assistant.',
  tools: { weather: weatherTool, calculator: calculatorTool },
});

export async function* streamAgent(
  uiMessages: unknown[],
  abortSignal?: AbortSignal,
) {
  const stream = await createAgentUIStream({
    agent,
    uiMessages,
    abortSignal,
    // experimental_sandbox, // optional: pass an experimental sandbox through to tool execution
    // ...other options (see below)
  });

  for await (const chunk of stream) {
    yield chunk; // Each chunk is a UI message output from the agent.
  }
}
```

## 参数 {#parameters}

- `agent`（`Agent`）：要运行的 Agent。必须定义其 `tools` 并实现 `.stream({ prompt, ... })`。
- `uiMessages`（`unknown[]`）：输入的 UI 消息对象数组（例如用户消息、助手消息或聊天历史）。这些消息会经过校验，再转换为适合 Agent 使用的格式。
- `convertDataPart`（`(part: DataUIPart) => TextPart | FilePart | undefined`）：将自定义 UI 数据部分转换为模型使用的文本部分或文件部分。省略此回调或返回 undefined 时，数据部分会被忽略。
- `abortSignal`（`AbortSignal`）：可选的中止信号，用于提前取消流（例如客户端断开连接时）。
- `timeout`（`number | { totalMs?: number }`）：超时时间，单位为毫秒。可指定一个数字，或者包含 totalMs 属性的对象。调用超过指定时间即会中止。可与 abortSignal 一起使用。
- `experimental_sandbox`（`Experimental_SandboxSession`）：可选的实验性沙箱环境，透传给工具执行过程。工具可以通过执行上下文访问它。
- `options`（`CALL_OPTIONS`）：可选的 Agent 调用选项，只有 Agent 需要额外配置时才需要提供（参见 Agent 的泛型参数）。
- `experimental_transform`（`StreamTextTransform | StreamTextTransform[]`）：可选的 Agent 输出流转换操作（实验性）。
- `onStepEnd`（`GenerateTextOnStepEndCallback`）：每个 Agent 步骤（LLM 调用或工具调用）完成后调用的回调，适用于跟踪 Token 用量、各步骤性能或记录中间步骤。
- `onStepFinish`（`GenerateTextOnStepFinishCallback`）：已弃用。请改用 `onStepEnd`。只有未提供 `onStepEnd` 时才会回退到此别名。
- `onUIMessageStepEnd`（`UIMessageStreamOnStepEndCallback`）：每个 UI 消息步骤组装完成后调用的回调。它接收 `messages`、`isContinuation` 和截至当前已累积的 `responseMessage`，因此适用于持久化中间 UI 消息状态。
- `...UIMessageStreamOptions`（`UIMessageStreamOptions`）：用于控制 UI 消息流的其他选项，包括消息 ID、元数据、最终回调、来源和推理内容。

## 返回值 {#returns}

一个 `Promise<AsyncIterableStream<UIMessageChunk>>`，其中每个产出的分块都是 Agent 输出的一部分 UI 消息（参见 [`UIMessage`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/ui-message/)）。你可以通过任意异步迭代循环消费它，也可以将其导入流式 HTTP 响应、套接字或其他接收端。

## 示例 {#example}

```ts
import { createAgentUIStream } from 'ai';

const controller = new AbortController();

const stream = await createAgentUIStream({
  agent,
  uiMessages: [{ role: 'user', content: 'What is the weather in SF today?' }],
  abortSignal: controller.signal,
  // experimental_sandbox, // optional
  sendStart: true,
  // ...other UIMessageStreamOptions
});

for await (const chunk of stream) {
  // Each chunk is a UI message update — stream it to your client, dashboard, logs, etc.
  console.log(chunk);
}

// Call controller.abort() to cancel the agent operation early.
```

## 在每个步骤后持久化 UI 消息 {#persisting-the-ui-message-after-each-step}

当你需要在 Agent 的每个步骤完成后获取累积的 [`UIMessage`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/ui-message/) 时，请使用 `onUIMessageStepEnd`：

```ts
const stream = await createAgentUIStream({
  agent,
  uiMessages,
  generateMessageId: () => crypto.randomUUID(),
  onUIMessageStepEnd: async ({ messages, responseMessage, isContinuation }) => {
    await upsertConversation({
      messages,
      responseMessage,
      isContinuation,
    });
  },
  onEnd: async ({ responseMessage }) => {
    // Save final metadata and any partial message when the stream ends.
    await upsertMessage(responseMessage);
  },
});

for await (const chunk of stream) {
  // Consume or forward the stream so the callback can run.
}
```

`onStepEnd` 和 `onUIMessageStepEnd` 服务于不同的层次。`onStepEnd` 接收底层生成步骤的结果，包括用量、结束原因和工具调用详情。`onUIMessageStepEnd` 则在该步骤转换为 UI 消息的各个部分后运行，并接收截至当前累积的响应消息。

该回调在消费 UI 流的过程中运行，并且流会等待回调完成，然后才继续传递 `finish-step` 分块。这会延迟 UI 流的交付，但并不能保证下一次模型调用尚未开始。如果回调抛出异常，错误将传递给 `onError`，流仍会继续。请使用幂等的写入操作，因为每次回调获得的都是同一条响应消息不断增长的快照。UI 消息可能包含模型输出、推理内容、工具输入和工具输出，因此应采用与最终会话持久化相同的访问控制和敏感数据处理措施。

## 工作原理 {#how-it-works}

1. **UI 消息校验：** 根据 Agent 的 `tools` 定义对输入的 `uiMessages` 数组进行校验和标准化。任何无效消息都会导致错误。
2. **转换为模型消息：** 将校验通过的 UI 消息转换为 Agent 所需的模型消息格式。
3. **Agent 流式执行：** 调用 Agent 的 `.stream({ prompt, ... })` 方法，传入转换后的模型消息、可选调用选项、中止信号、experimental_sandbox 和实验性转换操作。
4. **构建 UI 消息流：** 将结果流转换为由 UI 消息分块组成的流式异步可迭代对象，供你消费。

## 注意事项 {#notes}

- Agent **必须**实现 `.stream({ prompt, ... })` 方法，并定义其支持的 `tools` 属性。
- 该工具函数返回异步可迭代对象，以提供最大的流式处理灵活性。对于 HTTP 响应，请参见 [`createAgentUIStreamResponse`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-agent-ui-stream-response/)（Web）或 [`pipeAgentUIStreamToResponse`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/pipe-agent-ui-stream-to-response/)（Node.js）。
- 参数名是 `uiMessages`，**而不是** `messages`。
- 可以通过 `UIMessageStreamOptions` 提供高级选项（例如包含来源或消息元数据）。
- 使用 `onUIMessageStepEnd` 持久化每个步骤的 UI 消息。使用 `onStepEnd` 获取底层生成遥测数据和步骤详情。
- 要取消流，请通过 `abortSignal` 参数传入一个 [`AbortSignal`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal)。
- 当 Agent 的工具在执行期间需要实验性沙箱环境时，请传入 `experimental_sandbox`。

## 另请参阅 {#see-also}

- [`Agent`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/agent/)
- [`ToolLoopAgent`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool-loop-agent/)
- [`UIMessage`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/ui-message/)
- [`createAgentUIStreamResponse`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-agent-ui-stream-response/)
- [`pipeAgentUIStreamToResponse`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/pipe-agent-ui-stream-to-response/)
