---
title: "生命周期回调"
slug: "docs/ai-sdk-core/lifecycle-callbacks"
original: "https://ai-sdk.dev/docs/ai-sdk-core/lifecycle-callbacks"
sourceHash: "b9620b08336b3cd3b12c33a801ea52ea401afcdbbeb144a2d377143bc64a634f"
---

事件回调允许你在一次 AI SDK 调用中的重要时刻运行自己的代码。可以直接将它们附加到 `generateText`、`streamText`、`embed`、`embedMany`、`rerank`、`experimental_decide` 和 `experimental_extract` 调用中，以观察发生了什么、记录用量、调试多步骤生成及监控工具执行。

需要在调用位置附近实现应用特有逻辑时，这些回调尤其有用：

- 记录请求使用了什么模型、提示词结构及设置。
- 为分析或计费记录 token 用量、延迟、完成原因与警告。
- 了解多步骤工具调用如何从模型响应进入工具执行，再得出最终答案。
- 跟踪工具输入、工具输出、执行耗时以及错误。
- 通过 `runtimeContext` 和 `toolsContext` 附加自己的请求、用户、租户或工作流标识。

如果需要在整个应用中进行自动 OpenTelemetry 插桩，请使用[遥测](/zh-doc-ai-sdk/docs/ai-sdk-core/telemetry/)。如果要针对某一次特定 AI SDK 调用执行自定义代码，请使用事件回调。

## 基本用法 {#basic-usage}

将回调作为选项传递给正在调用的 AI SDK 函数：

```tsx {8-18}
import { generateText } from 'ai';

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'What is the weather in San Francisco?',

  onStart({ callId, modelId }) {
    console.log('Generation started', { callId, modelId });
  },

  onEnd({ callId, usage, finishReason }) {
    console.log('Generation finished', {
      callId,
      finishReason,
      totalTokens: usage.totalTokens,
    });
  },
});
```

回调可以是同步的，也可以是异步的。如果回调抛出错误，该错误会在内部被捕获，AI SDK 调用继续执行。因为回调是生命周期的一部分，应尽量使其快速完成，或者将耗时的工作放入后台系统的队列中。

## 使用场景 {#use-cases}

### 请求日志 {#request-logging}

使用 `onStart` 和 `onEnd`，分别为一次调用的开始和结束记录一条应用日志。各生命周期事件都提供 `callId`，因此可以建立同一请求的不同日志之间的关联。

```tsx {8-23}
import { generateText } from 'ai';

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Write a short product description for a camping mug.',

  onStart({ callId, provider, modelId }) {
    logger.info('ai.request.started', {
      callId,
      provider,
      modelId,
    });
  },

  onEnd({ callId, finishReason, usage, warnings }) {
    logger.info('ai.request.finished', {
      callId,
      finishReason,
      usage,
      warningCount: warnings?.length ?? 0,
    });
  },
});
```

这种模式适合审计日志、内部仪表板以及特定功能的用量跟踪。

### 测量模型性能 {#measuring-model-performance}

`onLanguageModelCallEnd` 在供应商响应完成标准化和解析后运行。对于 `streamText`，该事件还包括流式传输特有的时序数据，例如首次输出所需时间和输出数据块之间的间隔。

```tsx {8-19}
import { streamText } from 'ai';

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Explain partial prerendering in two paragraphs.',

  onLanguageModelCallEnd({
    callId,
    modelId,
    usage,
    performance,
    providerMetadata,
  }) {
    metrics.histogram('ai.model.response_time_ms', performance.responseTimeMs, {
      callId,
      modelId,
    });

    metrics.gauge('ai.model.tokens_per_second', {
      output: performance.outputTokensPerSecond,
      total: performance.effectiveTotalTokensPerSecond,
      tokens: usage.totalTokens,
    });

    logger.info('ai.model.provider_metadata', {
      callId,
      providerMetadata,
    });
  },
});

for await (const textPart of result.textStream) {
  process.stdout.write(textPart);
}
```

如果想专门测量供应商的工作，使用模型调用事件。如果想获得包含 SDK 管理的工作（例如本地工具执行）在内的耗时，使用步骤事件。

### 调试多步骤工具调用 {#debugging-multi-step-tool-calls}

使用 `generateText` 或 `streamText` 配合工具时，用户的一次请求可以包含多次模型调用。每次模型调用构成一个步骤。模型可能在某一步调用工具，收到工具结果，然后在下一步生成最终答案。

```tsx {17-31}
import { generateText, isStepCount, tool } from 'ai';
import { z } from 'zod';

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  stopWhen: isStepCount(5),
  prompt: 'What is the weather in San Francisco?',
  tools: {
    weather: tool({
      description: 'Get the weather in a location',
      inputSchema: z.object({ location: z.string() }),
      execute: async ({ location }) => getWeather(location),
    }),
  },

  onStepStart({ stepNumber, messages, steps }) {
    console.log(`Step ${stepNumber} started`, {
      messageCount: messages.length,
      previousSteps: steps.length,
    });
  },

  onStepEnd({ stepNumber, finishReason, toolCalls, usage, performance }) {
    console.log(`Step ${stepNumber} finished`, {
      finishReason,
      toolCalls: toolCalls.map(toolCall => toolCall.toolName),
      totalTokens: usage.totalTokens,
      stepTimeMs: performance.stepTimeMs,
    });
  },
});
```

这有助于回答下面的问题：

- 模型调用了工具，还是直接回答？
- 这次请求经历了多少步骤？
- 哪个步骤使用的 token 最多？
- 时间主要花在模型响应，还是本地工具执行上？

### 监控工具执行 {#monitoring-tool-execution}

工具执行回调围绕工具的 `execute` 函数运行，可用于记录工具使用情况、延迟、成功结果和工具错误。

```tsx {19-36}
import { generateText, tool } from 'ai';
import { z } from 'zod';

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Find flights from SFO to JFK tomorrow morning.',
  tools: {
    searchFlights: tool({
      description: 'Search available flights',
      inputSchema: z.object({
        origin: z.string(),
        destination: z.string(),
      }),
      execute: async input => searchFlights(input),
    }),
  },

  onToolExecutionStart({ callId, toolCall }) {
    logger.info('ai.tool.started', {
      callId,
      toolCallId: toolCall.toolCallId,
      toolName: toolCall.toolName,
      input: toolCall.input,
    });
  },

  onToolExecutionEnd({ callId, toolCall, toolExecutionMs, toolOutput }) {
    logger.info('ai.tool.finished', {
      callId,
      toolCallId: toolCall.toolCallId,
      toolName: toolCall.toolName,
      durationMs: toolExecutionMs,
      success: toolOutput.type === 'tool-result',
    });
  },
});
```

`toolOutput` 是一个可辨识联合类型（discriminated union）。当 `toolOutput.type` 为 `'tool-result'` 时，输出可以从 `toolOutput.output` 获取；当其为 `'tool-error'` 时，错误可以从 `toolOutput.error` 获取。

### 观察嵌入与重排序 {#observing-embeddings-and-reranking}

嵌入和重排序的回调更为简单：它们在操作前后提供 `onStart` 和 `onEnd` 回调。这对检索流程很有用，可以了解执行嵌入的频率、嵌入了多少个值，以及重排序如何改变结果集合。

```tsx {10-24,32-37}
import { embedMany, rerank } from 'ai';
import { cohere } from '@ai-sdk/cohere';

const values = ['sunny day at the beach', 'rainy afternoon in the city'];

const { embeddings } = await embedMany({
  model: 'openai/text-embedding-3-small',
  values,

  onStart({ callId, operationId, modelId, value }) {
    logger.info('ai.embedding.started', {
      callId,
      operationId,
      modelId,
      valueCount: Array.isArray(value) ? value.length : 1,
    });
  },

  onEnd({ callId, usage }) {
    logger.info('ai.embedding.finished', {
      callId,
      tokens: usage.tokens,
    });
  },
});

const { ranking } = await rerank({
  model: cohere.reranking('rerank-v5.0-pro'),
  documents: values,
  query: 'talk about rain',

  onEnd({ callId, ranking }) {
    logger.info('ai.rerank.finished', {
      callId,
      topResult: ranking[0],
    });
  },
});
```

## 生成生命周期 {#generation-lifecycle}

`generateText` 和 `streamText` 的生命周期最为丰富，因为它们可能涉及提示词、模型调用、工具调用以及多个步骤。

典型的单步骤生成按照以下顺序运行：

1. `onStart`
2. `onStepStart`
3. `onLanguageModelCallStart`
4. `onLanguageModelCallEnd`
5. `onStepEnd`
6. `onEnd`

包含本地工具执行的多步骤生成通常按照以下顺序运行：

1. `onStart`
2. `onStepStart`
3. `onLanguageModelCallStart`
4. `onLanguageModelCallEnd`
5. `onToolExecutionStart`
6. `onToolExecutionEnd`
7. `onStepEnd`
8. 重复步骤回调，直至满足停止条件
9. `onEnd`

`onStepStart` 和 `onStepEnd` 描述完整的步骤。`onLanguageModelCallStart` 和 `onLanguageModelCallEnd` 仅描述该步骤中的模型调用。当步骤包含本地工具执行时，这一区别非常重要：步骤耗时可能比模型响应耗时更长。

如果某个已开始的步骤在产生步骤结果之前失败，将调用 `onStepError` 而不是 `onStepEnd`。当供应商调用抛出错误或被拒绝，或者模型流在未产生输出的情况下结束时，就会发生这种情况。供应商发出的 `error` 数据块不会使整个步骤失败：该步骤仍以 `onStepEnd` 结束，并带有 `finishReason: 'error'`。

中止和超时在不同函数中会以不同方式结束步骤。在 `generateText` 和 `agent.generate()` 中，它们会以 `onStepError` 结束步骤。其 `error` 为中止或超时错误，或者将该错误作为 `cause` 的供应商错误。在 `streamText` 和 `agent.stream()` 中，它们会以 `onAbort` 结束步骤。

## 运行时与工具上下文 {#runtime-and-tool-context}

生成与步骤生命周期回调接收流经此次调用的完整 `runtimeContext` 和 `toolsContext` 值。工具执行回调接收正在执行的工具所对应的、限定作用域的 `toolContext`。因此，可以使用回调附加应用上下文，而无须修改提示词或工具输入。

```tsx {8-24,26-39}
import { generateText, tool } from 'ai';
import { z } from 'zod';

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Check the order status.',
  runtimeContext: {
    requestId: 'req_123',
    tenantId: 'tenant_abc',
  },
  tools: {
    getOrderStatus: tool({
      inputSchema: z.object({ orderId: z.string() }),
      contextSchema: z.object({ region: z.string() }),
      execute: async ({ orderId }, { context }) =>
        getOrderStatus(orderId, context.region),
    }),
  },
  toolsContext: {
    getOrderStatus: {
      region: 'us-east-1',
    },
  },

  onStart({ callId, runtimeContext }) {
    logger.info('ai.request.started', {
      callId,
      requestId: runtimeContext.requestId,
      tenantId: runtimeContext.tenantId,
    });
  },

  onToolExecutionStart({ toolCall, toolContext }) {
    logger.info('ai.tool.started', {
      toolName: toolCall.toolName,
      region: toolContext.region,
    });
  },
});
```

遥测集成可以在导出前筛选 `runtimeContext` 和 `toolsContext`。生成与步骤回调接收完整上下文对象，工具执行回调接收特定工具的上下文。请注意不要通过回调记录密钥或敏感用户数据。

## 可用回调 {#available-callbacks}

### `generateText` 和 `streamText` {#generatetext-and-streamtext}

- `onStart`（`(event: GenerateTextStartEvent) => void | Promise<void>`）：生成操作开始时调用一次，位于所有模型调用之前。
- `onStepStart`（`(event: GenerateTextStepStartEvent) => void | Promise<void>`）：每个生成步骤开始之前调用。每个步骤代表一次模型调用及其周围由 SDK 管理的工作。
- `onLanguageModelCallStart`（`(event: LanguageModelCallStartEvent) => void | Promise<void>`）：供应商模型调用即将开始时调用，作用范围仅限模型工作。
- `onLanguageModelCallEnd`（`(event: LanguageModelCallEndEvent) => void | Promise<void>`）：模型响应标准化与解析完成后调用，位于本地工具开始执行之前。
- `onToolExecutionStart`（`(event: ToolExecutionStartEvent) => void | Promise<void>`）：本地工具的 `execute` 函数运行前调用。
- `onToolExecutionEnd`（`(event: ToolExecutionEndEvent) => void | Promise<void>`）：本地工具的 `execute` 函数执行成功或出现错误后调用。
- `onStepEnd`（`(event: GenerateTextStepEndEvent) => void | Promise<void>`）：每个生成步骤完成后调用。接收步骤结果，包括用量和性能。
- `onStepError`（`(event: GenerateTextStepErrorEvent) => void | Promise<void>`）：某个已开始的步骤在产生步骤结果之前失败时调用，即供应商调用抛出错误或被拒绝，或者模型流未产生输出就结束。接收失败步骤的 `onStepStart` 事件以及 `error`。在 `generateText` 中，中止或超时也会调用此回调。在 `streamText` 中，中止和超时改为调用 `onAbort`。
- `onEnd`（`(event: GenerateTextEndEvent) => void | Promise<void>`）：完整生成完成后调用一次。接收最终输出及所有步骤的汇总用量。

`onStepFinish` 已弃用。新代码请使用 `onStepEnd`。

### `embed` 和 `embedMany` {#embed-and-embedmany}

- `onStart`（`(event: EmbedStartEvent) => void | Promise<void>`）：嵌入操作开始时调用，位于嵌入模型被调用之前。
- `onEnd`（`(event: EmbedEndEvent) => void | Promise<void>`）：嵌入操作完成时调用，位于嵌入模型返回之后。

### `rerank` {#rerank}

- `onStart`（`(event: RerankStartEvent) => void | Promise<void>`）：重排序操作开始时调用，位于重排序模型被调用之前。
- `onEnd`（`(event: RerankEndEvent) => void | Promise<void>`）：重排序操作完成时调用，位于重排序模型返回之后。

### `experimental_decide` {#experimental_decide}

- `onStart`（`(event: Experimental_DecideStartEvent) => void | Promise<void>`）：决策操作开始时调用，位于决策模型被调用之前。
- `onEnd`（`(event: Experimental_DecideEndEvent) => void | Promise<void>`）：决策操作成功完成时调用。

### `experimental_extract` {#experimental_extract}

- `onStart`（`(event: Experimental_ExtractStartEvent) => void | Promise<void>`）：提取操作开始时调用，位于提取模型被调用之前。
- `onEnd`（`(event: Experimental_ExtractEndEvent) => void | Promise<void>`）：提取操作成功完成时调用。

## 事件数据参考 {#event-data-reference}

确切的事件数据取决于回调。下方列出你最常使用的字段。

### 文本生成事件 {#text-generation-events}

#### onStart {#onstart}

在任何模型调用之前调用一次。

- `callId`（`string`）：此次生成调用的唯一标识。
- `operationId`（`string`）：操作类型，例如 `'ai.generateText'` 或 `'ai.streamText'`。
- `provider`（`string`）：解析后的模型对应的供应商标识。
- `modelId`（`string`）：解析后的模型标识。
- `messages`（`Array<ModelMessage>`）：此次生成的消息。
- `instructions`（`Instructions | undefined`）：提供给模型的指令。
- `tools`（`ToolSet | undefined`）：此次生成可使用的工具。
- `toolChoice`（`ToolChoice | undefined`）：此次生成的工具选择策略。
- `activeTools`（`ActiveTools<TOOLS>`）：限制模型可调用的工具。
- `maxRetries`（`number`）：请求失败后的最大重试次数。
- `timeout`（`TimeoutConfiguration | undefined`）：此次生成的超时配置。
- `headers`（`Record<string, string | undefined> | undefined`）：随请求发送的额外 HTTP 请求头。
- `providerOptions`（`ProviderOptions | undefined`）：供应商特定选项。
- `runtimeContext`（`CONTEXT`）：此次生成用户自定义的运行时上下文。
- `toolsContext`（`InferToolSetContext<TOOLS>`）：通过 `toolsContext` 传入的逐工具上下文映射。

#### onStepStart {#onstepstart}

在每个步骤开始前调用。

- `callId`（`string`）：此次生成调用的唯一标识。
- `stepNumber`（`number`）：当前步骤从零开始的索引。
- `provider`（`string`）：解析后的模型对应的供应商标识。
- `modelId`（`string`）：解析后的模型标识。
- `messages`（`Array<ModelMessage>`）：此步骤将发送给模型的消息。
- `tools`（`ToolSet | undefined`）：此次生成可使用的工具。
- `activeTools`（`ActiveTools<TOOLS>`）：限制该步骤可使用的工具。
- `steps`（`ReadonlyArray<StepResult>`）：先前各步骤的结果，第一步为空。
- `providerOptions`（`ProviderOptions | undefined`）：此步骤的供应商特定选项。
- `runtimeContext`（`CONTEXT`）：此步骤的运行时上下文。可在步骤之间通过 `prepareStep` 更新。
- `toolsContext`（`InferToolSetContext<TOOLS>`）：此步骤逐工具的上下文映射。可在步骤之间通过 `prepareStep` 更新。

#### onLanguageModelCallStart {#onlanguagemodelcallstart}

在供应商模型调用即将开始时调用。

- `callId`（`string`）：此次生成调用的唯一标识。
- `provider`（`string`）：此次模型调用的供应商标识。
- `modelId`（`string`）：此次模型调用的模型标识。
- `instructions`（`Instructions | undefined`）：将发送给模型的指令。
- `messages`（`Array<ModelMessage>`）：将发送给模型的消息。
- `tools`（`ReadonlyArray<Record<string, unknown>> | undefined`）：已为模型调用准备的工具定义（若存在）。

#### onLanguageModelCallEnd {#onlanguagemodelcallend}

在供应商响应完成标准化和解析后、本地工具开始执行之前调用。

- `callId`（`string`）：此次生成调用的唯一标识。
- `provider`（`string`）：此次模型调用的供应商标识。
- `modelId`（`string`）：供应商为此次模型调用返回的模型标识。
- `finishReason`（`FinishReason`）：模型调用结束的统一原因。
- `usage`（`LanguageModelUsage`）：模型调用报告的 token 用量。
- `content`（`ReadonlyArray<ContentPart<TOOLS>>`）：此次模型调用生成的内容部分。
- `responseId`（`string`）：供应商为此次模型调用返回的响应 ID。
- `providerMetadata`（`ProviderMetadata | undefined`）：供应商特定的模型调用元数据（当供应商返回时）。
- `performance`（`LanguageModelCallPerformance`）：时序与吞吐量指标，包括响应时间、每秒 token 数与流式传输时序（如果可用）。

#### onToolExecutionStart {#ontoolexecutionstart}

在本地工具的 `execute` 函数运行前调用。

- `callId`（`string`）：此次生成调用的唯一标识。
- `toolCall`（`TypedToolCall`）：即将执行的工具调用，包含 `toolCallId`、`toolName` 和 `input`。
- `messages`（`Array<ModelMessage>`）：为了发起包含此次工具调用的响应而发送给模型的消息。不包含系统提示词，也不包含带有此次工具调用的助手响应。
- `toolContext`（`InferToolContext<TOOLS[toolName]>`）：此次工具调用对应的特定工具上下文对象。

#### onToolExecutionEnd {#ontoolexecutionend}

在本地工具的 `execute` 函数完成或出现错误后调用。

- `callId`（`string`）：此次生成调用的唯一标识。
- `toolCall`（`TypedToolCall`）：已完成的工具调用。
- `toolExecutionMs`（`number`）：工具调用的执行时间，单位为毫秒。
- `messages`（`Array<ModelMessage>`）：为了发起包含此次工具调用的响应而发送给模型的消息。不包含系统提示词，也不包含带有此次工具调用的助手响应。
- `toolContext`（`InferToolContext<TOOLS[toolName]>`）：此次已完成工具调用对应的特定工具上下文对象。
- `toolOutput`（`{ type: 'tool-result'; output: unknown } | { type: 'tool-error'; error: unknown }`）：表示成功的工具结果或工具错误的可辨识联合类型。

#### onStepEnd {#onstepend}

每个步骤完成后调用。事件本身即为该步骤的完整 `StepResult`。

- `callId`（`string`）：此次生成调用的唯一标识。
- `stepNumber`（`number`）：已完成步骤从零开始的索引。
- `model`（`{ provider: string; modelId: string }`）：生成此步骤的模型信息。
- `content`（`Array<ContentPart>`）：此步骤生成的内容。
- `text`（`string`）：此步骤生成的文本。
- `toolCalls`（`Array<TypedToolCall>`）：此步骤发起的工具调用。
- `toolResults`（`Array<TypedToolResult>`）：此步骤产生的工具结果。
- `finishReason`（`FinishReason`）：此步骤结束的统一原因。
- `usage`（`LanguageModelUsage`）：此步骤的 token 用量。
- `performance`（`StepResultPerformance`）：此步骤的时序和吞吐量指标，包括模型响应时间和工具执行时间。
- `warnings`（`CallWarning[] | undefined`）：来自模型供应商的警告。
- `request`（`LanguageModelRequestMetadata`）：请求元数据，在提供时包含请求体和请求消息。
- `response`（`LanguageModelResponseMetadata`）：响应元数据，在提供时包含响应头、响应体和消息。
- `runtimeContext`（`CONTEXT`）：此步骤的运行时上下文。
- `toolsContext`（`InferToolSetContext<TOOLS>`）：此步骤逐工具的上下文映射。

#### onEnd {#onend}

完整生成结束时调用一次。

- `callId`（`string`）：此次生成调用的唯一标识。
- `steps`（`Array<StepResult>`）：生成过程中所有步骤的结果。
- `finalStep`（`StepResult`）：最后一步，是 `steps.at(-1)` 的快捷方式。
- `responseMessages`（`Array<ResponseMessage>`）：调用期间生成的响应消息。
- `content`（`Array<ContentPart>`）：所有步骤生成的内容。
- `text`（`string`）：最后一步生成的文本。
- `toolCalls`（`Array<TypedToolCall>`）：所有步骤发起的工具调用。
- `toolResults`（`Array<TypedToolResult>`）：所有步骤产生的工具结果。
- `finishReason`（`FinishReason`）：最后一步结束的统一原因。
- `stoppedBy`（`'model' | 'stop-condition' | 'tool-without-execute' | 'approval' | undefined`）：循环停止的原因。不同于 `finishReason`，它描述整个循环，而不是最后一次模型调用。参见[循环控制](/zh-doc-ai-sdk/docs/agents/loop-control/#why-the-loop-stopped)。
- `usage`（`LanguageModelUsage`）：所有步骤汇总的 token 用量。
- `warnings`（`CallWarning[] | undefined`）：所有步骤中来自模型供应商的警告。


### 嵌入事件 {#embedding-events}

`embed` 与 `embedMany` 共享相同的事件接口。使用 `operationId` 区分 `'ai.embed'` 与 `'ai.embedMany'`。对于 `embed`，`value` 是单个字符串；对于 `embedMany`，`value` 是字符串数组。

#### onStart {#onstart-1}

- `callId`（`string`）：此次嵌入调用的唯一标识。
- `operationId`（`string`）：操作类型，例如 `'ai.embed'` 或 `'ai.embedMany'`。
- `provider`（`string`）：嵌入模型的供应商标识。
- `modelId`（`string`）：嵌入模型标识。
- `value`（`string | Array<string>`）：正在进行嵌入的一个或多个值。
- `maxRetries`（`number`）：请求失败后的最大重试次数。
- `headers`（`Record<string, string | undefined> | undefined`）：随请求发送的额外 HTTP 请求头。
- `providerOptions`（`ProviderOptions | undefined`）：供应商特定选项。

#### onEnd {#onend-1}

- `callId`（`string`）：此次嵌入调用的唯一标识。
- `operationId`（`string`）：操作类型，例如 `'ai.embed'` 或 `'ai.embedMany'`。
- `provider`（`string`）：嵌入模型的供应商标识。
- `modelId`（`string`）：嵌入模型标识。
- `value`（`string | Array<string>`）：已完成嵌入的一个或多个值。
- `embedding`（`Embedding | Array<Embedding>`）：得到的单个或多个嵌入向量。
- `usage`（`EmbeddingModelUsage`）：此次嵌入操作的 token 用量。
- `warnings`（`Array<Warning>`）：来自嵌入模型的警告。
- `providerMetadata`（`ProviderMetadata | undefined`）：可选的供应商特定元数据。
- `response`（`{ headers?: Record<string, string>; body?: unknown } | Array<{ headers?: Record<string, string>; body?: unknown } | undefined> | undefined`）：响应数据。对于 `embedMany`，可以是每一批数据各对应一个响应。

### 重排序事件 {#rerank-events}

#### onStart {#onstart-2}

- `callId`（`string`）：此次重排序调用的唯一标识。
- `operationId`（`string`）：操作类型 `'ai.rerank'`。
- `provider`（`string`）：重排序模型的供应商标识。
- `modelId`（`string`）：重排序模型标识。
- `documents`（`Array<JSONObject | string>`）：正在进行重排序的文档。
- `query`（`string`）：用于对文档进行重排序的查询。
- `topN`（`number | undefined`）：要返回的排名靠前的文档数量。
- `maxRetries`（`number`）：请求失败后的最大重试次数。
- `headers`（`Record<string, string | undefined> | undefined`）：随请求发送的额外 HTTP 请求头。
- `providerOptions`（`ProviderOptions | undefined`）：供应商特定选项。

#### onEnd {#onend-2}

- `callId`（`string`）：此次重排序调用的唯一标识。
- `operationId`（`string`）：操作类型 `'ai.rerank'`。
- `provider`（`string`）：重排序模型的供应商标识。
- `modelId`（`string`）：重排序模型标识。
- `documents`（`Array<JSONObject | string>`）：已完成重排序的文档。
- `query`（`string`）：用于对文档进行重排序的查询。
- `ranking`（`Array<{ originalIndex: number; score: number; document: JSONObject | string }>`）：按相关性分数降序排列的重排序结果。
- `warnings`（`Array<Warning>`）：来自重排序模型的警告。
- `providerMetadata`（`ProviderMetadata | undefined`）：可选的供应商特定元数据。
- `response`（`{ id?: string; timestamp: Date; modelId: string; headers?: Record<string, string>; body?: unknown }`）：响应数据，包括响应头和响应体。

### 决策事件 {#decision-events}

决策回调属于实验性功能。其导出的类型为 `Experimental_DecideStartEvent` 和 `Experimental_DecideEndEvent`。

#### onStart {#onstart-3}

- `callId`（`string`）：此次决策调用的唯一标识。
- `operationId`（`'ai.decide'`）：决策操作标识。
- `runtimeContext`（`RUNTIME_CONTEXT`）：完整的用户自定义运行时上下文。
- `provider`（`string`）：决策模型的供应商标识。
- `modelId`（`string`）：决策模型标识。
- `state`（`string | object | array`）：用于作出决策的共享状态。
- `questions`（`Readonly<Record<string, Experimental_DecisionQuestion>>`）：需要依据共享状态作出判断的问题。
- `maxRetries`（`number`）：模型调用的最大重试次数。
- `headers`（`Record<string, string> | undefined`）：随请求发送的额外 HTTP 请求头。
- `providerOptions`（`ProviderOptions`）：供应商特定选项。

#### onEnd {#onend-3}

包含 `onStart` 的全部字段，此外还包含：

- `answers`（`Record<string, Experimental_DecisionAnswer>`）：每个问题 ID 恰好对应一个带类型的答案。
- `usage`（`{ inputTokens: number | undefined; outputTokens: number | undefined; totalTokens: number | undefined }`）：此次决策操作的 token 用量。
- `warnings`（`Array<Warning>`）：来自决策模型的警告。
- `rounding`（`{ probabilityDecimals?: number; scoreDecimals?: number } | undefined`）：由供应商声明的概率与分数的小数精度。
- `providerMetadata`（`ProviderMetadata | undefined`）：可选的供应商特定元数据。
- `response`（`{ id?: string; timestamp: Date; modelId: string; headers?: Record<string, string>; body?: unknown }`）：响应元数据，包含解析后的模型和时间戳。

### 提取事件 {#extraction-events}

提取回调属于实验性功能。其导出的类型为 `Experimental_ExtractStartEvent` 和 `Experimental_ExtractEndEvent`。

#### onStart {#onstart-4}

- `callId`（`string`）：此次提取调用的唯一标识。
- `operationId`（`'ai.extract'`）：提取操作标识。
- `runtimeContext`（`RUNTIME_CONTEXT`）：完整的用户自定义运行时上下文。
- `provider`（`string`）：提取模型的供应商标识。
- `modelId`（`string`）：提取模型标识。
- `state`（`string | object | array`）：用于提取字段值的共享状态。
- `fields`（`Readonly<Record<string, Experimental_ExtractionField>>`）：要从共享状态中提取的字段。
- `referenceDate`（`string | undefined`）：形如 YYYY-MM-DD 的日期，用来确定相对日期以及不含年份的日期。
- `maxRetries`（`number`）：模型调用的最大重试次数。
- `headers`（`Record<string, string> | undefined`）：随请求发送的额外 HTTP 请求头。
- `providerOptions`（`ProviderOptions`）：供应商特定选项。

#### onEnd {#onend-4}

包含 `onStart` 的全部字段，此外还包含：

- `answers`（`Record<string, Experimental_ExtractionAnswer>`）：每个字段 ID 恰好对应一个带类型的答案。
- `usage`（`{ inputTokens: number | undefined; outputTokens: number | undefined; totalTokens: number | undefined }`）：此次提取操作的 token 用量。
- `warnings`（`Array<Warning>`）：来自提取模型的警告。
- `providerMetadata`（`ProviderMetadata | undefined`）：可选的供应商特定元数据。
- `response`（`{ id?: string; timestamp: Date; modelId: string; headers?: Record<string, string>; body?: unknown }`）：响应元数据，包含解析后的模型和时间戳。

## 延伸阅读 {#ai-sdk-read-more}

- [概述](/zh-doc-ai-sdk/docs/ai-sdk-core/overview/)：AI SDK Core 的整体概览。
- [生成文本](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-text/)：了解如何使用 AI SDK 生成文本。
- [生成结构化数据](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-structured-data/)：了解如何使用 AI SDK 生成结构化数据。
- [工具调用](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)：了解 AI SDK Core 的工具调用与多步骤调用（使用 `stopWhen`）。
