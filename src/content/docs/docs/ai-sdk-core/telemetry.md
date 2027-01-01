---
title: "遥测"
slug: "docs/ai-sdk-core/telemetry"
original: "https://ai-sdk.dev/docs/ai-sdk-core/telemetry"
sourceHash: "3e993a0e4bb19a555839f9386ec8de22db1c3c21563927645c6c07e4c33b73ac"
---

<span id="telemetry"></span>

AI SDK 使用 [OpenTelemetry](https://opentelemetry.io/) 收集遥测数据。OpenTelemetry 是一个开源可观测性框架，旨在提供用于收集遥测数据的标准化插桩机制。

查看 [AI SDK 可观测性集成](https://ai-sdk.dev/providers/observability)，了解为 AI SDK 应用提供监控和链路追踪的供应商。

## 启用遥测 {#enabling-telemetry}

### 第一步：注册 OpenTelemetry 集成 {#step-1-register-the-opentelemetry-integration}

收集 OpenTelemetry 数据需要 `@ai-sdk/otel` 包。安装此包，并在应用启动时注册一次集成：

```bash
pnpm install @ai-sdk/otel
```

```ts
import { registerTelemetry } from 'ai';
import { OpenTelemetry } from '@ai-sdk/otel';

registerTelemetry(new OpenTelemetry());
```

#### Next.js {#nextjs}

对于 Next.js 应用，在项目根目录中创建 `instrumentation.ts` 文件，并在设置 OpenTelemetry provider 的同时注册 AI SDK 遥测集成：

```ts title="instrumentation.ts"
import { registerOTel } from '@vercel/otel';
import { registerTelemetry } from 'ai';
import { OpenTelemetry } from '@ai-sdk/otel';

export function register() {
  registerOTel({
    serviceName: 'my-ai-app',
  });

  registerTelemetry(new OpenTelemetry());
}
```

有关在 Next.js 中设置 OpenTelemetry 的详细信息，参见 [Next.js OpenTelemetry 指南](https://nextjs.org/docs/app/building-your-application/optimizing/open-telemetry)。

对于不使用 Next.js 的 Node.js 应用，请在入口文件的顶层注册集成。

### 第二步：启用遥测 {#step-2-enabling-telemetry}

注册遥测集成后，受支持的 AI SDK 调用默认会发出遥测事件。这包括文本与对象生成、嵌入、重排序、语音生成，以及非流式与流式语音转录。仍然可以传入 `telemetry` 来附加元数据（例如 `functionId`）或为某次特定调用禁用遥测：

```ts {4-6}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Write a short story about a cat.',
  telemetry: {
    functionId: `story-agent`,
  },
});
```

默认会记录输入和输出。可以将 `recordInputs` 和 `recordOutputs` 选项设为 `false` 来禁用它们。

出于隐私、数据传输和性能等原因，禁用输入和输出记录可能很有用。例如，如果输入包含敏感信息，可能希望禁用输入记录。

这些设置会在生命周期事件到达遥测集成和 Node.js 的 `ai:telemetry` 订阅者之前过滤内容。如果任一记录选项被禁用，原始供应商请求/响应体及供应商元数据会被省略。在此情况下，原始追踪 Span 结果也会被省略，因为它可能同时包含输入和输出。追踪 Span 错误使用通用失败消息。文件下载错误发送时始终会脱敏文件 URL，因为 URL 可能是指向私有文件的签名链接。应用生命周期回调及返回结果仍保留完整内容。

无论是否启用记录，OpenAI Code Interpreter 和 shell 的域密钥，以及 MCP 授权和请求头值，都会在工具定义和对象请求/响应体到达遥测集成或追踪 Channel 订阅者前被脱敏。脱敏仅作用于供遥测使用的副本；供应商请求和应用结果保留原始值。OpenAI 供应商提供这些规则，因此请同时更新 `@ai-sdk/openai` 和 `ai`，以使用这一保护措施。旧版本供应商不提供这些遥测专用视图。

对于 `generateSpeech`，输入遥测包含源文本，输出遥测包含所生成音频的字节长度、媒体类型和格式。对于 `transcribe` 和 `streamTranscription`，遥测包含输入音频的字节长度、媒体类型及输出转录文本。遥测事件绝不会包含原始音频。流式转录在音频流已被消费并且转录完成时报告最终字节长度。

自定义集成通过 `onStart` 和 `onEnd` 接收稳定的 `generateSpeech` 和 `transcribe` 操作。流式转录通过仍处于实验阶段的 `experimental_onStreamTranscriptionStart` 和 `experimental_onStreamTranscriptionEnd` 回调报告生命周期；这三种操作的失败都通过 `onError` 报告。

包装或委托给另一个集成的集成必须显式转发实验性的流式转录回调。仅转发稳定的 `onStart` 和 `onEnd` 回调无法观测 `streamTranscription`。

内置 OpenTelemetry 集成默认记录供应商报告的数值用量，并保留各自报告的单位。新版集成使用 `gen_ai.usage.characters`、`gen_ai.usage.seconds` 和 `gen_ai.usage.input_tokens` 等属性；`LegacyOpenTelemetry` 使用相应的 `ai.usage.*` 属性。供应商原生用量对象仍可在回调中获取，也可以启用 `usage: true`，将其作为补充属性 `ai.response.usage` 记录。

### 供应商端点 {#provider-endpoints}

对于已完成的语言模型调用，供应商可以报告已知的 HTTP 请求端点。`OpenTelemetry` 会在 `chat` Span 上将主机记录为 `server.address`，将端口记录为 `server.port`。这包括默认端口（HTTPS 为 443，HTTP 为 80），并且在禁用输入输出记录时也有效。

OpenAI Chat 会为 `generateText` 和 `streamText` 报告这些信息，包括自定义的 `baseURL` 设置。Azure Chat 和 Bedrock Mantle Chat 复用此适配器，也会报告已配置的端点。其他供应商在报告端点之前不会设置这些属性；不会根据供应商或模型名称推断目标地址，包括中间服务后方未知的后端。

模型调用结束事件中可选的 `request.url` 仅包含 HTTP origin。遥测事件发出前会移除凭据、路径、查询参数和 fragment。OpenTelemetry 属性仅包含主机和端口。

### 退出遥测 {#opting-out}

遥测默认启用，可选择退出。要禁用某次特定调用的遥测，将 `isEnabled` 设为 `false`：

```ts
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Write a short story about a cat.',
  telemetry: { isEnabled: false },
});
```

不通过 `registerTelemetry()` 注册集成，会阻止事件传给全局注册的集成，但不会禁用单次调用级别的集成或 Node.js 追踪 Channel 订阅者。若要禁用某次调用的遥测事件（包括追踪 Channel 事件），请传入 `telemetry: { isEnabled: false }`。如果希望整个应用退出遥测，请为每次调用设置这一选项。

## 遥测元数据 {#telemetry-metadata}

可以提供 `functionId` 标识遥测数据对应的函数，并提供 `runtimeContext` 在遥测数据中包含额外信息。有关更广泛的上下文模型，请参见[运行时与工具上下文](/zh-doc-ai-sdk/docs/ai-sdk-core/runtime-and-tool-context/)。

```ts {4-10}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Write a short story about a cat.',
  runtimeContext: {
    userId: 'user_123',
    requestId: 'req_abc',
  },
  telemetry: {
    functionId: 'my-awesome-function',
  },
});
```

### 将运行时上下文纳入遥测 {#runtime-context-telemetry-inclusion}

`runtimeContext` 可能包含在应用内部有用、但不应发送给遥测供应商的值，例如用户标识、租户 ID 或凭据。使用 `telemetry.includeRuntimeContext` 标记应纳入遥测的 `runtimeContext` 顶层属性：

```ts {8-10}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Write a short story about a cat.',
  runtimeContext: {
    userId: 'user_123',
    requestId: 'req_abc',
  },
  telemetry: {
    includeRuntimeContext: {
      requestId: true,
    },
  },
});
```

在此示例中，遥测集成收到的 `runtimeContext` 为 `{ requestId: 'req_abc' }`。设为 `false` 或省略的属性会被排除。如果省略 `telemetry.includeRuntimeContext`，就不会包含任何运行时上下文属性。`generateText`、`streamText`、`ToolLoopAgent`、`embed`、`embedMany`、`rerank` 和 `experimental_decide` 支持 `telemetry.includeRuntimeContext`。

`telemetry.includeRuntimeContext` 只过滤传给遥测集成的内容，包括 OpenTelemetry 集成。生命周期回调和返回结果仍会收到完整的 `runtimeContext`。

### 工具上下文 {#tool-context}

工具专属上下文也可能包含执行期间有用、但不应发送给遥测供应商的值，例如 API 密钥或访问令牌。使用 `telemetry.includeToolsContext`，将工具 `context` 中选定的顶层属性纳入遥测：

```ts {16-20,23-28}
const weatherTool = tool({
  inputSchema: z.object({
    location: z.string(),
  }),
  contextSchema: z.object({
    weatherApiKey: z.string(),
    defaultUnit: z.enum(['celsius', 'fahrenheit']),
  }),
  execute: async ({ location }, { context }) =>
    fetchWeather(location, context.weatherApiKey, context.defaultUnit),
});

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: { weather: weatherTool },
  toolsContext: {
    weather: {
      weatherApiKey: 'weather-123',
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

在此示例中，遥测集成收到的 `toolsContext.weather` 和工具执行遥测事件的 `toolContext` 都是 `{ defaultUnit: 'fahrenheit' }`。设为 `false` 或省略的属性会被排除。如果省略 `telemetry.includeToolsContext`，不会包含任何工具上下文属性。`generateText`、`streamText` 和 `ToolLoopAgent` 支持 `telemetry.includeToolsContext`。

`telemetry.includeToolsContext` 只过滤传给遥测集成的内容，包括 OpenTelemetry 集成。工具执行、生命周期回调及返回结果仍会收到完整的工具上下文。有关工具执行上下文与遥测事件上下文的区别，参见[运行时与工具上下文](/zh-doc-ai-sdk/docs/ai-sdk-core/runtime-and-tool-context/)。

## 智能体 Span 名称 {#agent-span-names}

`agentSpanName` 控制文本/对象生成的根 Span 名称。字符串 `'modelId'`（默认值）和 `'functionId'` 分别选择一种命名策略，生成 `invoke_agent {modelId}` 或 `invoke_agent {telemetry.functionId}`：

```ts
registerTelemetry(new OpenTelemetry({ agentSpanName: 'functionId' }));
// With telemetry: { functionId: 'travel-planner' }, the span is:
// invoke_agent travel-planner
```

如果希望使用字面意义上的自定义名称，可以使用返回完整 Span 名称的回调函数：

```ts
registerTelemetry(new OpenTelemetry({ agentSpanName: () => 'my-custom-span' }));
```

回调接收 `{ modelId, functionId }`，用于动态命名。如果回调返回 `undefined` 或抛出异常，则使用默认名称。`'functionId'` 策略在没有 `functionId` 时也会回退到 `modelId`。子 Span 的名称和属性保持不变。

## 自定义 Tracer {#custom-tracer}

如果希望追踪使用的 `TracerProvider` 不是 `@opentelemetry/api` 单例提供的那个，则可向 `OpenTelemetry` 构造函数传入自定义 `Tracer`：

```ts {6-8}
import { registerTelemetry } from 'ai';
import { OpenTelemetry } from '@ai-sdk/otel';

const tracerProvider = new NodeTracerProvider();
registerTelemetry(
  new OpenTelemetry({
    tracer: tracerProvider.getTracer('gen_ai'),
  }),
);
```

## 持久化 WorkflowAgent 运行 {#durable-workflowagent-runs}

持久化 `WorkflowAgent` 运行（`@ai-sdk/workflow`）中的步骤可以在不同进程中执行。若要将运行报告为一棵 `invoke_agent` Span 树，请使用同一个 `OpenTelemetryIdGenerator` 实例作为 tracer provider 的 ID 生成器和采样器，并将其传给全局注册的 `OpenTelemetry` 集成：

```ts
import { OpenTelemetry, OpenTelemetryIdGenerator } from '@ai-sdk/otel';
import { NodeSDK } from '@opentelemetry/sdk-node';
import { registerTelemetry } from 'ai';

const durable = new OpenTelemetryIdGenerator();
new NodeSDK({ idGenerator: durable, sampler: durable }).start();
registerTelemetry(new OpenTelemetry({ durable }));
```

模型调用由各自的持久化步骤实时报告，因此由供应商调用启动的 Span（例如自动插桩的 HTTP Span）会嵌套在各自的 `chat` Span 下面。根 Span、步骤 Span 和工具 Span 会在运行结束或暂停时（例如等待工具审批）出现，使用原始事件时间戳。在遵循 `recordInputs` 和 `recordOutputs` 设置的前提下，根 Span 包含运行提示词和最终输出。

运行中的第一个模型步骤会捕获活跃的父级 Trace，并且只作出一次运行采样决策。该上下文将传递给后续步骤，保留 Trace ID、采样决策和 Trace 状态。桥接器默认采用启用根 Trace 的基于父级的采样方式。要使用其他采样器，通过 `new OpenTelemetryIdGenerator({ sampler: yourSampler })` 传入，并保持桥接器作为 provider 的采样器。不相关的 Span 使用随机 ID 及已配置的采样器。

在每个执行工作流步骤的进程中安装此配置，确保集成的注册顺序一致。没有桥接器时，`OpenTelemetry` 会保留每个模型操作的实时 Trace。其他全局注册的遥测集成在运行结束或暂停时接收记录的运行生命周期事件。

## 遥测集成 {#telemetry-integrations}

遥测集成允许你接入生成生命周期，构建自定义可观测性能力，包括日志、分析、DevTools 或其他监控系统。无需在每次调用中逐个设置回调，只需实现一次 `Telemetry` 并全局注册它，或者通过 `telemetry.integrations` 传入它。

`@ai-sdk/otel` 提供的 `OpenTelemetry` 和 `LegacyOpenTelemetry` 是收集 OpenTelemetry Span 的内置集成（参见前文[启用遥测](#enabling-telemetry)）。

### 全局注册集成 {#registering-integrations-globally}

使用 `registerTelemetry` 一次性注册适用于所有 AI SDK 调用的集成：

```ts
import { registerTelemetry } from 'ai';
import { OpenTelemetry } from '@ai-sdk/otel';

registerTelemetry(new OpenTelemetry());
```

还可以通过传入额外参数，在一次调用中注册多个集成。它们都会收到相同的生命周期事件：

```ts
import { registerTelemetry } from 'ai';
import { OpenTelemetry } from '@ai-sdk/otel';
import { DevToolsTelemetry } from '@ai-sdk/devtools';

registerTelemetry(new OpenTelemetry(), DevToolsTelemetry());
```

### 单次调用级别的集成 {#per-call-integrations}

也可以向单次 `generateText` 或 `streamText` 调用传入一个或多个集成。提供单次调用级别的集成时，它们会取代该次调用的全局注册集成：

```ts {6-8}
import { streamText } from 'ai';
import { DevToolsTelemetry } from '@ai-sdk/devtools';

const result = streamText({
  model: openai('gpt-6-astra'),
  prompt: 'Hello!',
  telemetry: {
    integrations: [DevToolsTelemetry()],
  },
});
```

可以组合多个集成，它们都会收到相同的生命周期事件：

```ts
telemetry: {
  integrations: [DevToolsTelemetry(), customLogger()],
},
```

集成内部的错误会被捕获，不会破坏生成流程。

### 追踪 Channel {#tracing-channel}

在 Node.js 中，AI SDK 的遥测生命周期与执行事件也会在 `ai:telemetry` [追踪 Channel](https://nodejs.org/api/diagnostics_channel.html#diagnostics_channeltracingchannelnameorchannels) 上追踪。这使可观测性供应商无须用户单独注册遥测集成，即可订阅 AI SDK 遥测事件，并在供应商调用和工具执行之间绑定异步上下文。

```ts
import { tracingChannel } from 'node:diagnostics_channel';
import {
  AI_SDK_TELEMETRY_TRACING_CHANNEL,
  type InferTelemetryEvent,
  type TelemetryTracingChannelMessage,
} from 'ai';

tracingChannel(AI_SDK_TELEMETRY_TRACING_CHANNEL).subscribe({
  start(message) {
    const telemetryMessage = message as TelemetryTracingChannelMessage<
      InferTelemetryEvent<unknown>
    >;

    if (
      telemetryMessage.type === 'generateText' ||
      telemetryMessage.type === 'streamText'
    ) {
      console.log('AI SDK version:', telemetryMessage.event.aiVersion);
      // Inspect telemetryMessage.event and forward it to your provider.
    }
  },
});
```

追踪 Channel 事件遵循与其他遥测集成相同的单次调用设置。将 `telemetry: { isEnabled: false }` 设为调用选项会同时禁用该次调用的已注册集成和追踪 Channel 事件。

### 构建自定义集成 {#building-a-custom-integration}

实现 `ai` 包中的 `Telemetry` 接口。所有方法都是可选的，只需实现你关心的生命周期事件：

```ts
import type { Telemetry } from 'ai';

class MyIntegration implements Telemetry {
  async onStart(event) {
    console.log('Generation started:', event.modelId);
  }

  async onStepEnd(event) {
    console.log(
      `Step ${event.stepNumber} done:`,
      event.usage.totalTokens,
      'tokens',
    );
  }

  async onToolExecutionEnd(event) {
    if (event.toolOutput.type === 'tool-result') {
      console.log(
        `Tool "${event.toolCall.toolName}" took ${event.toolExecutionMs}ms`,
      );
    } else {
      console.error(
        `Tool "${event.toolCall.toolName}" failed:`,
        event.toolOutput.error,
      );
    }
  }

  async onEnd(event) {
    console.log('Done. Total tokens:', event.usage.totalTokens);
  }

  async onAbort(event) {
    console.log('Stream aborted after', event.steps.length, 'finished steps');
  }

  async onError(event) {
    console.error('Generation failed:', event.callId, event.error);
  }
}

export function myIntegration(): Telemetry {
  return new MyIntegration();
}
```

对于持久化工作流，集成通常会在运行结束后接收已记录的事件。事件可以包含 `timestamp`（Unix 毫秒），应用其作为 Span 起止时间，而非当前时间。能够跨进程重建 Trace 的集成可以实现实验性 `experimental_durable.captureContext(event)` 钩子。它会在运行的第一个模型步骤中、任何模型调用之前运行（或者在运行于第一个模型步骤之前就结束时，在报告步骤中运行），并返回可序列化的 `DurableTelemetryContext`。随后实时模型启动事件会通过 `event.durableContext` 携带这一上下文，其 `phase: 'live'`；记录的操作启动事件携带的上下文为 `phase: 'replay'`。此类集成应跳过重放的模型事件，以避免重复 Span。返回 `undefined` 则选择各模型操作的实时事件，不向该集成延迟重放事件。

### 可用的生命周期方法 {#available-lifecycle-methods}

- `onStart`（`(event: GenerateTextStartEvent) => void | PromiseLike<void>`）：生成操作开始时、任何 LLM 调用前触发。
- `onStepStart`（`(event: GenerateTextStepStartEvent) => void | PromiseLike<void>`）：步骤（LLM 调用）开始时、供应商调用前触发。
- `onLanguageModelCallStart`（`(event: LanguageModelCallStartEvent) => void | PromiseLike<void>`）：供应商模型调用开始前立即触发。适用于仅记录模型的 Span 或日志。
- `onLanguageModelCallEnd`（`(event: LanguageModelCallEndEvent) => void | PromiseLike<void>`）：模型响应规范化和解析完成后、任何客户端工具执行开始之前触发。如果可以获取，会包含供应商专属元数据。
- `onToolExecutionStart`（`(event: ToolExecutionStartEvent) => void | PromiseLike<void>`）：即将执行工具的 execute 函数时触发。
- `onToolExecutionEnd`（`(event: ToolExecutionEndEvent) => void | PromiseLike<void>`）：工具的 execute 函数完成或出错时触发。
- `onStepEnd`（`(event: GenerateTextStepEndEvent) => void | PromiseLike<void>`）：步骤（LLM 调用）完成时触发。
- `onStepError`（`(event: GenerateTextStepErrorEvent) => void | PromiseLike<void>`）：已启动的步骤尚未产生步骤结果便失败时触发。使用此方法关闭步骤级 Span。随后调用通过 `onError` 结束。
- `onEmbedEnd`（`(event: EmbeddingModelCallEndEvent) => void | PromiseLike<void>`）：单次嵌入模型调用完成时触发。
- `onRerankEnd`（`(event: RerankingModelCallEndEvent) => void | PromiseLike<void>`）：单次重排序模型调用完成时触发。
- `experimental_onDecideStart`（`(event: Experimental_DecideStartEvent) => void | PromiseLike<void>`）：实验性决策操作开始时触发。
- `experimental_onDecisionModelCallStart`（`(event: Experimental_DecisionModelCallStartEvent) => void | PromiseLike<void>`）：逻辑上的决策模型调用开始时触发。调用包含所有供应商重试。
- `experimental_onDecisionModelCallEnd`（`(event: Experimental_DecisionModelCallEndEvent) => void | PromiseLike<void>`）：逻辑上的决策模型调用（包括所有重试）完成时触发。
- `experimental_onDecideEnd`（`(event: Experimental_DecideEndEvent) => void | PromiseLike<void>`）：实验性决策操作完成时触发。
- `experimental_onExtractStart`（`(event: Experimental_ExtractStartEvent) => void | PromiseLike<void>`）：实验性提取操作开始时触发。
- `experimental_onExtractionModelCallStart`（`(event: Experimental_ExtractionModelCallStartEvent) => void | PromiseLike<void>`）：逻辑上的提取模型调用开始时触发。调用包含所有供应商重试。
- `experimental_onExtractionModelCallEnd`（`(event: Experimental_ExtractionModelCallEndEvent) => void | PromiseLike<void>`）：逻辑上的提取模型调用（包括所有重试）完成时触发。
- `experimental_onExtractEnd`（`(event: Experimental_ExtractEndEvent) => void | PromiseLike<void>`）：实验性提取操作完成时触发。
- `onEnd`（`(event: GenerateTextEndEvent) => void | PromiseLike<void>`）：整个生成操作完成（所有步骤都已完成）时触发。
- `onAbort`（`(event: GenerateTextAbortEvent) => void | PromiseLike<void>`）：流式文本生成操作在完成前中止时触发。
- `onError`（`(event: { callId: string; error: unknown }) => void | PromiseLike<void>`）：发生无法恢复的错误时触发。事件标识该操作，并包含抛出的值。

实验性决策和提取事件使用上面的 `experimental_*` 回调。它们不包含在稳定的 `onStart` 和 `onEnd` 事件联合类型中。

每个方法的事件类型与相应的[生命周期回调](/zh-doc-ai-sdk/docs/ai-sdk-core/lifecycle-callbacks/)一致。请查看生命周期回调文档，以获取每个事件属性的完整参考。

## 收集的数据 {#collected-data}

`@ai-sdk/otel` 包提供两种集成，分别发出不同格式的 Span。`OpenTelemetry` 遵循 [OpenTelemetry GenAI 语义约定](https://opentelemetry.io/docs/specs/semconv/gen-ai/)，是推荐的集成。`LegacyOpenTelemetry` 集成发出旧版 AI SDK 专属 Span。

### GenAI 语义约定 {#genai-semantic-conventions}

`OpenTelemetry` 发出的 Span 遵循 [OpenTelemetry GenAI 语义约定](https://opentelemetry.io/docs/specs/semconv/gen-ai/)。默认属性使用 `gen_ai.*` 前缀。供应商名称映射为广为人知的值（例如 `openai`、`anthropic`、`gcp.vertex_ai`）。

#### 推理耗时指标 {#inference-duration-metric}

对于 `generateText` 和 `streamText`，`OpenTelemetry` 还遵循开发中的 GenAI 语义约定，记录以秒为单位的 [`gen_ai.client.inference.duration`](https://github.com/open-telemetry/semantic-conventions-genai/blob/3fe84604a581b3d50dd5b4bd29383b462d2a5018/docs/gen-ai/client-inference.md#metric-gen_aiclientinferenceduration) 直方图。配置一个全局 OpenTelemetry `MeterProvider`，为其设置指标读取器与导出器，以收集此指标。仅有 `TracerProvider` 不会导出指标。

每次语言模型调用产生一个观测值，包括失败或被取消的调用。流式调用记录完整响应时长。在包含多个模型调用的工作流中，每次调用都会单独记录，不包括本地工具执行时间。被重试的模型流的每次尝试都有独立观测值，包括未收到结束数据块就关闭的失败尝试。

该直方图包含以下属性：

- `gen_ai.operation.name`：`"chat"`
- `gen_ai.provider.name`：规范化后的供应商名称。
- `gen_ai.request.model`：请求的模型 ID。
- `gen_ai.response.model`：响应的模型 ID（若可获取）。
- `error.type`：抛出错误时为错误名称，取消时为 `"AbortError"`，调用以错误结束原因或未知错误结束时为 `"_OTHER"`。

推荐的默认桶边界为 `[0.01, 0.02, 0.04, 0.08, 0.16, 0.32, 0.64, 1.28, 2.56, 5.12, 10.24, 20.48, 40.96, 81.92]` 秒。OpenTelemetry SDK 的配置可以覆盖聚合方式和桶边界。

将 `telemetry.isEnabled` 设置为 `false` 会禁用该次调用的这些指标。将 `recordInputs` 或 `recordOutputs` 设置为 `false` 不会禁用耗时指标。`LegacyOpenTelemetry` 集成不会发出此直方图。

#### generateText / streamText {#generatetext--streamtext}

对于 `generateText` 和 `streamText`，集成记录四类 Span：

- **`invoke_agent {modelId}`**（默认根 Span 名称，`INTERNAL`）：涵盖完整操作，包括全部步骤及工具调用。使用 [`agentSpanName`](#agent-span-names) 自定义名称。

  初始属性：

  - `gen_ai.operation.name`：`"invoke_agent"`
  - `gen_ai.provider.name`：供应商（如 `"openai"`、`"anthropic"`）。
  - `gen_ai.request.model`：请求的模型 ID。
  - `gen_ai.agent.name`：遥测设置中的 `functionId`。
  - `gen_ai.system_instructions`：采用片段 JSON 数组格式的系统指令（启用 `recordInputs` 时）。
  - `gen_ai.input.messages`：采用 [GenAI SemConv 消息格式](#genai-message-format) 的输入消息（启用 `recordInputs` 时）。
  - `gen_ai.request.temperature`：temperature 设置。
  - `gen_ai.request.max_tokens`：最大输出 token 数。
  - `gen_ai.request.top_p`：topP 设置。
  - `gen_ai.request.top_k`：topK 设置。
  - `gen_ai.request.frequency_penalty`：频率惩罚。
  - `gen_ai.request.presence_penalty`：存在惩罚。
  - `gen_ai.request.stop_sequences`：停止序列。
  - `gen_ai.request.seed`：种子值。

  结束时设置的属性：

  - `gen_ai.response.finish_reasons`：结束原因数组（如 `["stop"]`、`["tool_call"]`）。
  - `gen_ai.usage.input_tokens`：使用的输入 token 数。
  - `gen_ai.usage.output_tokens`：使用的输出 token 数。
  - `gen_ai.usage.cache_read.input_tokens`：读取的缓存输入 token 数。
  - `gen_ai.usage.cache_creation.input_tokens`：创建的缓存输入 token 数。
  - `gen_ai.output.messages`：采用 [GenAI SemConv 消息格式](#genai-message-format) 的输出（启用 `recordOutputs` 时）。

- **`step {n}`**（步骤 Span，`INTERNAL`）：每个步骤一个 Span，嵌套在根 Span 下。`n` 是从 1 开始的步骤编号。它包含该步骤的模型调用和工具 Span。

  初始属性：

  - `gen_ai.operation.name`：`"agent_step"`

  `agent_step` 是 AI SDK 自定义的操作名称，不是 OpenTelemetry GenAI 的已知操作。它表示编排步骤，而嵌套的 `chat` Span 表示模型调用。

- **`chat {modelId}`**（模型调用 Span，`CLIENT`）：每次 LLM 供应商调用对应一个 Span，嵌套在步骤 Span 下。

  初始属性：

  - `gen_ai.operation.name`：`"chat"`
  - `gen_ai.provider.name`：供应商。
  - `gen_ai.request.model`：请求的模型 ID。
  - `gen_ai.request.temperature`、`gen_ai.request.max_tokens`、`gen_ai.request.top_p`、`gen_ai.request.top_k`、`gen_ai.request.frequency_penalty`、`gen_ai.request.presence_penalty`、`gen_ai.request.stop_sequences`：请求参数。
  - `gen_ai.system_instructions`：独立于聊天历史提供的指令，采用片段 JSON 数组格式（启用 `recordInputs` 时）。
  - `gen_ai.input.messages`：采用 [GenAI SemConv 消息格式](#genai-message-format) 的提示消息，包含聊天历史中的系统消息并保持其原始顺序（启用 `recordInputs` 时）。
  - `gen_ai.tool.definitions`：序列化为 JSON 字符串的工具定义（启用 `recordInputs` 时）。

  结束时设置的属性：

  - `gen_ai.response.finish_reasons`：结束原因数组。
  - `gen_ai.response.id`：供应商返回的响应 ID。
  - `gen_ai.response.model`：生成响应的模型（可能与请求的模型不同）。
  - `gen_ai.usage.input_tokens`：该步骤使用的输入 token 数。
  - `gen_ai.usage.output_tokens`：该步骤使用的输出 token 数。
  - `gen_ai.usage.cache_read.input_tokens`：读取的缓存输入 token 数。
  - `gen_ai.usage.cache_creation.input_tokens`：创建的缓存输入 token 数。
  - `gen_ai.client.operation.duration`：供应商调用耗时，以秒为单位。
  - `gen_ai.client.operation.time_to_first_chunk`：到达首个流式输出数据块的时间，以秒为单位（仅流式调用）。
  - `gen_ai.client.operation.time_per_output_chunk`：流式输出数据块之间的平均间隔，以秒为单位（仅有多个输出数据块的流式调用）。
  - `gen_ai.output.messages`：采用 [GenAI SemConv 消息格式](#genai-message-format) 的输出（启用 `recordOutputs` 时）。

- **`execute_tool {toolName}`**（工具 Span，`INTERNAL`）：每次工具执行对应一个 Span，嵌套在步骤 Span 下。有关细节，参见 [GenAI 工具调用 Span](#genai-tool-call-spans)。

#### 已弃用的对象 API（generateObject / streamObject） {#deprecated-object-apis-generateobject--streamobject}

`generateObject` 和 `streamObject` 已弃用。请改用具有 `output` 属性的 `generateText` 和 `streamText`。

已弃用的对象 API 与 `generateText` / `streamText` 发出相同的 Span，但没有 `step {n}` Span，`chat {modelId}` Span 直接嵌套在根 Span 下。根 Span 还包含以下属性：

- `gen_ai.output.type`：`"json"`

`chat {modelId}` Span 也包含 `gen_ai.output.type: "json"`，而 `gen_ai.output.messages` 则将生成的对象作为文本片段包含进去。

#### embed / embedMany {#embed--embedmany}

对于 `embed` 和 `embedMany`，集成记录 `CLIENT` 类型的 Span：

- **`embeddings {modelId}`**（根 Span）：涵盖完整嵌入操作。

  初始属性：

  - `gen_ai.operation.name`：`"embeddings"`
  - `gen_ai.provider.name`：供应商。
  - `gen_ai.request.model`：请求的模型 ID。

- **`embeddings {modelId}`**（内部 Span）：每次供应商请求一个 Span，嵌套在根 Span 下。`embed` 创建一个内部 Span。`embedMany` 为每次供应商批量调用创建一个内部 Span。

  初始属性：

  - `gen_ai.operation.name`：`"embeddings"`
  - `gen_ai.provider.name`：供应商。
  - `gen_ai.request.model`：模型 ID。

  结束时设置的属性：

  - `gen_ai.usage.input_tokens`：使用的 token 数。

用量仅记录在内部供应商请求 Span 上。对于 `embedMany`，将各内部 Span 的用量相加即可得到该操作的总用量。

#### rerank {#rerank}

对于 `rerank`，集成记录 `CLIENT` 类型的 Span：

- **`rerank {modelId}`**（根 Span）：涵盖完整重排序操作。

  初始属性：

  - `gen_ai.operation.name`：`"rerank"`
  - `gen_ai.provider.name`：供应商。
  - `gen_ai.request.model`：请求的模型 ID。

- **`rerank {modelId}`**（内部 Span）：每次供应商重排序调用对应一个 Span，嵌套在根 Span 下。

  初始属性：

  - `gen_ai.operation.name`：`"rerank"`
  - `gen_ai.provider.name`：供应商。
  - `gen_ai.request.model`：模型 ID。

#### generateSpeech / transcribe / streamTranscription {#generatespeech--transcribe--streamtranscription}

每次调用记录一个名为 `{operationId} {modelId}` 的 `CLIENT` Span，其中 `operationId` 为 `ai.generateSpeech`、`ai.transcribe` 或 `ai.streamTranscribe`。

- `gen_ai.output.type`：语音生成为 `"speech"`，语音转录为 `"text"`。
- `gen_ai.request.stream`：流式语音转录为 `true`，其他情况为 `false`。
- `gen_ai.input.messages`：语音生成的输入文本作为含有文本片段的用户消息记录（启用 `recordInputs` 时）。
- `gen_ai.output.messages`：已完成的转录文本作为含有文本片段的助手消息记录（启用 `recordOutputs` 时）。流式转录在完成时记录一次。

已有的 `ai.request.text` 和 `ai.response.text` 属性也会保留。音频字节长度、媒体类型和输出格式仍位于 `ai.request.audio.*` 和 `ai.response.audio.*` 属性中，并遵循对应的输入/输出记录控制。由于不会捕获原始音频，语音转录输入和语音生成输出不会在消息属性中填入音频内容或占位音频片段。

#### experimental_decide {#experimental_decide}

对于 `experimental_decide`，集成记录两个 `CLIENT` 类型的 Span：表示整个操作的 **`decide {modelId}`** 根 Span，以及用于决策模型工作的 **`decide {modelId}`** 子 Span（包含重试）。两者都包含供应商和请求的模型，并设置 `gen_ai.operation.name: "decide"`。Token 用量记录在子 Span 上。启用决策属性时，两个 Span 上都会记录答案，使操作 Span 包含其输出。

`decide` 是 AI SDK 自定义的操作名称，而非 OpenTelemetry GenAI 的已知操作。当没有已知的值描述该操作时，OpenTelemetry 允许自定义操作名称。

OpenTelemetry 的 `gen_ai.evaluation.result` 事件描述对 GenAI 输出质量或其他特征进行评估的结果。相比之下，`experimental_decide` 可以使用任意 JSON 状态进行分类、路由、打分和类似任务。因此，该集成不会发出 `gen_ai.evaluation.result` 事件。

决策状态、问题和答案也没有适用的 GenAI 语义约定属性。启用 `experimental_decision` 补充选项，可以将其记录为 AI SDK 专属的 `ai.decision.*` 属性。

#### experimental_extract {#experimental_extract}

对于 `experimental_extract`，集成记录两个 `CLIENT` 类型的 Span：表示整个操作的 **`extract {modelId}`** 根 Span，以及用于提取模型工作的 **`extract {modelId}`** 子 Span（包含重试）。两者都包含供应商和请求的模型，并设置 `gen_ai.operation.name: "extract"`。Token 用量记录在子 Span 上。启用提取属性时，两个 Span 上都会记录答案，使操作 Span 包含其输出。

与 `decide` 相同，`extract` 是 AI SDK 自定义的操作名称。提取状态、字段、参考日期和答案没有适用的 GenAI 语义约定属性。启用 `experimental_extraction` 补充选项，可以将其记录为 AI SDK 专属的 `ai.extraction.*` 属性。请求头及供应商选项可能包含凭据，因此提取操作不会将这些内容发送给遥测集成或 `ai:telemetry` 订阅者，提取 Span 也不会记录请求头。提取状态中的文件 URL 和供应商文件引用都将被替换为 `[redacted]`，并且提取 Span 不记录可能包含 OCR 文本等文档内容的供应商元数据。

#### GenAI Span 详情 {#genai-span-details}

##### GenAI 消息格式 {#genai-message-format}

`gen_ai.input.messages` 和 `gen_ai.output.messages` 属性遵循 [OpenTelemetry GenAI 语义约定的消息格式](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-spans/)。消息是由对象构成的 JSON 数组，每个对象拥有一个 `role` 和一个 `parts` 数组。每个片段有一个 `type` 及对应类型的专属字段：

- `text`：`{ type: "text", content: "..." }`
- `reasoning`：`{ type: "reasoning", content: "..." }`
- `tool_call`：`{ type: "tool_call", id: "...", name: "...", arguments: ... }`
- `tool_call_response`：`{ type: "tool_call_response", id: "...", response: ... }`
- `blob`：`{ type: "blob", modality: "image"|"video"|"audio", mime_type: "...", content: "..." }`（base64 编码）
- `uri`：`{ type: "uri", modality: "image"|"video"|"audio", mime_type: "...", uri: "..." }`（基于 URL 的文件）

输出消息还包含 `finish_reason` 字段（例如 `"stop"`、`"tool_call"`、`"length"`、`"content_filter"`）。

包含 Anthropic 上下文压缩摘要的文本片段保留文本片段形态，并附加一个标记：`{ type: "text", content: "...", providerMetadata: { anthropic: { type: "compaction" } } }`。该标记只携带供应商及类型判别值，让 Trace 消费方可以将摘要与普通助手回复区分开，而不会暴露签名、缓存控制或其他供应商元数据。标记既记录在产生它的输出中，也记录在后续步骤的输入中。

通过 `instructions`（或已弃用的 `system` 选项）提供的指令会单独记录在 `gen_ai.system_instructions` 中，格式为 `{ type: "text", content: "..." }` 片段的 JSON 数组。通过 `allowSystemInMessages` 作为聊天历史提供的系统消息保留在 `gen_ai.input.messages` 的原始位置。

##### GenAI 工具调用 Span {#genai-tool-call-spans}

工具调用 Span（`execute_tool {toolName}`）嵌套在步骤 Span 下，包含：

- `gen_ai.operation.name`：`"execute_tool"`
- `gen_ai.tool.name`：工具名称。
- `gen_ai.tool.call.id`：工具调用 ID。
- `gen_ai.tool.type`：`"function"`
- `gen_ai.tool.call.arguments`：输入参数（JSON 字符串，启用 `recordInputs` 时）。
- `gen_ai.execute_tool.duration`：工具执行耗时，以秒为单位。
- `gen_ai.tool.call.result`：输出结果（JSON 字符串，启用 `recordOutputs` 时）。仅在工具调用成功时设置。

### 自定义 OpenTelemetry Span 属性 {#custom-opentelemetry-span-attributes}

使用 `enrichSpan` 向 `OpenTelemetry` 集成创建的 Span 添加自定义属性。当可观测性后端需要不属于 AI SDK 自有语义的供应商专属属性时，这很有用。

```ts
import { registerTelemetry } from 'ai';
import { OpenTelemetry } from '@ai-sdk/otel';

registerTelemetry(
  new OpenTelemetry({
    enrichSpan: ({ spanType, operationId, callId, runtimeContext }) => {
      return {
        ...getCustomAttributes(runtimeContext, spanType),
        'my_app.operation_id': operationId,
        'my_app.call_id': callId,
      };
    },
  }),
);
```

每个 Span 创建时都会运行回调，接收：

- `spanType`：正在创建的 Span 的类型（`operation`、`step`、`languageModel`、`tool`、`embedding`、`reranking`、`experimental_decision` 或 `experimental_extraction`）。
- `operationId`：当前调用的 AI SDK 操作 ID，例如 `ai.generateText` 或 `ai.streamText`。
- `callId`：当前 AI SDK 调用的唯一 ID。
- `runtimeContext`：经过遥测过滤的运行时上下文，适用于文本生成、嵌入、重排序、决策和提取 Span。文本生成 Span 也反映 `prepareStep` 中的更新。

自定义属性与 Span 上的 AI SDK 属性合并。如果自定义属性使用了相同的键，AI SDK 自有的属性优先。

在遥测集成接收 `runtimeContext` 之前，会应用 `telemetry.includeRuntimeContext`。因此，自定义 Span 增强只能接收显式设为 `true` 的运行时上下文顶层属性。如果省略该选项，则不会包含任何运行时上下文属性。

嵌入与重排序操作可以和文本生成共享同一个运行时上下文，以将它们的 Span 归属到同一个应用请求：

```ts
await embed({
  model: 'openai/text-embedding-3-small',
  value: 'sunny day at the beach',
  runtimeContext: {
    requestId: 'req_abc',
    userId: 'user_123',
  },
  telemetry: {
    includeRuntimeContext: { requestId: true },
  },
});
```

全局注册的 `OpenTelemetry({ enrichSpan })` 集成会为操作 Span 及其嵌入模型 Span 接收 `{ requestId: 'req_abc' }`。`embedMany` 的每个数据块，以及 `rerank` 的操作 Span 与模型 Span 也同样如此。`onStart` 和 `onEnd` 回调会接收完整上下文。

### OpenTelemetry Span 上补充的 AI SDK 属性 {#supplemental-ai-sdk-attributes-on-opentelemetry-spans}

GenAI 语义约定涵盖核心模型、提示词、响应、工具调用和用量数据。对于 GenAI 语义未表示的数据，可以选择启用额外的 AI SDK 专属属性：

```ts
import { registerTelemetry } from 'ai';
import { OpenTelemetry } from '@ai-sdk/otel';

registerTelemetry(
  new OpenTelemetry({
    usage: true,
    providerMetadata: true,
    runtimeContext: true,
  }),
);
```

这不会额外创建 `ai.generateText`、`ai.generateText.doGenerate` 或 `ai.toolCall` 等 AI SDK 专属 Span。而是只在 `OpenTelemetry` 发出的 Span 中添加已选择的补充属性，例如默认根 Span `invoke_agent {modelId}`、`step {n}`、`chat {modelId}` 和 `execute_tool {toolName}`。

所有补充属性默认禁用，仅启用想要收集的数据：

```ts
registerTelemetry(
  new OpenTelemetry({
    usage: true,
    providerMetadata: true,
    embedding: true,
    reranking: true,
    experimental_decision: true,
    experimental_extraction: true,
    runtimeContext: true,
    headers: true,
    toolChoice: true,
    schema: true,
  }),
);
```

可用选项如下：

- `usage`：GenAI 用量属性未覆盖的详细用量属性，例如未缓存输入 token 以及输出文本/推理 token 详情。
- `providerMetadata`：操作、步骤和模型调用 Span 上的 `ai.response.providerMetadata`。
- `embedding`：嵌入输入和输出。
- `reranking`：重排序输入文档及排序输出。
- `experimental_decision`：实验性决策状态、问题和答案。
- `experimental_extraction`：实验性提取状态、字段、参考日期和答案。
- `runtimeContext`：`ai.settings.context.*`。
- `headers`：`ai.request.headers.*`。
- `toolChoice`：`ai.prompt.toolChoice`。
- `schema`：对象生成 Schema 和输出模式属性。

补充输入输出属性仍然遵循 `recordInputs` 和 `recordOutputs` 遥测选项。

### 旧版 AI SDK Span（LegacyOpenTelemetry） {#legacy-ai-sdk-spans-legacyopentelemetry}

`LegacyOpenTelemetry` 集成发出的 Span 使用以 `ai.*` 为前缀的 AI SDK 专属属性。这是旧版格式。建议考虑迁移至 `OpenTelemetry`，以提高与可观测性平台的兼容性。

#### generateText 函数 {#generatetext-function}

`generateText` 记录三类 Span：

- `ai.generateText`（Span）：覆盖整个 generateText 调用。它包含一个或多个 `ai.generateText.doGenerate` Span。包含[基本 LLM Span 信息](#basic-llm-span-information)及以下属性：
  - `operation.name`：`ai.generateText` 及通过 `telemetry.functionId` 设置的 functionId。
  - `ai.operationId`：`"ai.generateText"`
  - `ai.prompt`：调用 `generateText` 时使用的提示词。
  - `ai.response.text`：生成的文本。
  - `ai.response.toolCalls`：生成期间执行的工具调用（JSON 字符串）。
  - `ai.response.finishReason`：生成结束的原因。
  - `ai.settings.maxOutputTokens`：设置的最大输出 token 数。

- `ai.generateText.doGenerate`（Span）：一次供应商 doGenerate 调用。它可以包含 `ai.toolCall` Span。包含 [LLM 调用 Span 信息](#call-llm-span-information)及以下属性：
  - `operation.name`：`ai.generateText.doGenerate` 及通过 `telemetry.functionId` 设置的 functionId。
  - `ai.operationId`：`"ai.generateText.doGenerate"`
  - `ai.prompt.messages`：传给供应商的消息。
  - `ai.prompt.tools`：序列化为字符串的工具定义数组。序列化的工具可以为 `function` 或 `provider` 类型。函数工具包含 `FunctionTool` 和 `DynamicTool` 定义，具有 `name`、可选的 `description` 和 `inputSchema`（JSON Schema）。供应商工具包含 `ProviderDefinedTool` 和 `ProviderExecutedTool` 定义，具有 `name`、`id` 和 `args`（Record）。
  - `ai.prompt.toolChoice`：序列化为字符串的工具选择设置（JSON）。包含 `type` 属性（`auto`、`none`、`required`、`tool`）；若类型为 `tool`，则包含表示具体工具的 `toolName` 属性。
  - `ai.response.text`：生成的文本。
  - `ai.response.toolCalls`：生成期间执行的工具调用（JSON 字符串）。
  - `ai.response.finishReason`：生成结束的原因。

- `ai.toolCall`（Span）：generateText 调用过程中执行的工具调用。详见[旧版工具调用 Span](#legacy-tool-call-spans)。

#### streamText 函数 {#streamtext-function}

`streamText` 记录三类 Span 和两类事件：

- `ai.streamText`（Span）：覆盖整个 streamText 调用。它包含一个 `ai.streamText.doStream` Span。包含[基本 LLM Span 信息](#basic-llm-span-information)及以下属性：
  - `operation.name`：`ai.streamText` 及通过 `telemetry.functionId` 设置的 functionId。
  - `ai.operationId`：`"ai.streamText"`
  - `ai.prompt`：调用 `streamText` 时使用的提示词。
  - `ai.response.text`：生成的文本。
  - `ai.response.toolCalls`：生成期间执行的工具调用（JSON 字符串）。
  - `ai.response.finishReason`：生成结束的原因。
  - `ai.settings.maxOutputTokens`：设置的最大输出 token 数。

- `ai.streamText.doStream`（Span）：一次供应商 doStream 调用。此 Span 包含一个 `ai.stream.firstChunk` 事件及 `ai.toolCall` Span。包含 [LLM 调用 Span 信息](#call-llm-span-information)及以下属性：
  - `operation.name`：`ai.streamText.doStream` 及通过 `telemetry.functionId` 设置的 functionId。
  - `ai.operationId`：`"ai.streamText.doStream"`
  - `ai.prompt.messages`：传给供应商的消息。
  - `ai.prompt.tools`：序列化为字符串的工具定义数组。序列化的工具可以为 `function` 或 `provider` 类型。函数工具包含 `FunctionTool` 和 `DynamicTool` 定义，具有 `name`、可选的 `description` 和 `inputSchema`（JSON Schema）。供应商工具包含 `ProviderDefinedTool` 和 `ProviderExecutedTool` 定义，具有 `name`、`id` 和 `args`（Record）。
  - `ai.prompt.toolChoice`：序列化为字符串的工具选择设置（JSON）。包含 `type` 属性（`auto`、`none`、`required`、`tool`）；若类型为 `tool`，则包含表示具体工具的 `toolName` 属性。
  - `ai.response.text`：生成的文本。
  - `ai.response.toolCalls`：生成期间执行的工具调用（JSON 字符串）。
  - `ai.response.msToFirstChunk`：接收首个数据块所需时间，以毫秒为单位。
  - `ai.response.msToFinish`：接收 LLM 流结束片段所需时间，以毫秒为单位。
  - `ai.response.avgCompletionTokensPerSecond`：每秒平均完成 token 数。
  - `ai.response.finishReason`：生成结束的原因。

- `ai.toolCall`（Span）：streamText 调用过程中执行的工具调用。详见[旧版工具调用 Span](#legacy-tool-call-spans)。

- `ai.stream.firstChunk`（事件）：收到流的第一个数据块时发出。
  - `ai.response.msToFirstChunk`：接收首个数据块所需时间。

- `ai.stream.finish`（事件）：收到 LLM 流的结束片段时发出。

#### 已弃用的对象 API {#deprecated-object-apis}

`generateObject` 和 `streamObject` 已弃用。请改用具有 `output` 属性的 `generateText` 和 `streamText`。

如果仍在使用已弃用的对象 API，将看到旧版 Span 名称：

- `generateObject`：`ai.generateObject`、`ai.generateObject.doGenerate`
- `streamObject`：`ai.streamObject`、`ai.streamObject.doStream`、`ai.stream.firstChunk`

旧版对象 Span 包含与其他 LLM Span 相同的核心元数据，以及对象专属属性，如 `ai.schema.*`、`ai.response.object` 和 `ai.settings.output`。

#### embed 函数 {#embed-function}

`embed` 记录两类 Span：

- `ai.embed`（Span）：覆盖整个 embed 调用。包含一个 `ai.embed.doEmbed` Span。包含[基本嵌入 Span 信息](#basic-embedding-span-information)及以下属性：
  - `operation.name`：`ai.embed` 及通过 `telemetry.functionId` 设置的 functionId。
  - `ai.operationId`：`"ai.embed"`
  - `ai.value`：传给 `embed` 函数的值。
  - `ai.embedding`：序列化为 JSON 字符串的嵌入向量。

- `ai.embed.doEmbed`（Span）：一次供应商 doEmbed 调用。包含[基本嵌入 Span 信息](#basic-embedding-span-information)及以下属性：
  - `operation.name`：`ai.embed.doEmbed` 及通过 `telemetry.functionId` 设置的 functionId。
  - `ai.operationId`：`"ai.embed.doEmbed"`
  - `ai.values`：传给供应商的值（数组）。
  - `ai.embeddings`：序列化为 JSON 字符串的嵌入向量数组。

#### embedMany 函数 {#embedmany-function}

`embedMany` 记录两类 Span：

- `ai.embedMany`（Span）：覆盖整个 embedMany 调用。包含一个或多个 `ai.embedMany.doEmbed` Span。包含[基本嵌入 Span 信息](#basic-embedding-span-information)及以下属性：
  - `operation.name`：`ai.embedMany` 及通过 `telemetry.functionId` 设置的 functionId。
  - `ai.operationId`：`"ai.embedMany"`
  - `ai.values`：传给 `embedMany` 函数的值。
  - `ai.embeddings`：序列化为 JSON 字符串的嵌入向量数组。

- `ai.embedMany.doEmbed`（Span）：一次供应商 doEmbed 调用。包含[基本嵌入 Span 信息](#basic-embedding-span-information)及以下属性：
  - `operation.name`：`ai.embedMany.doEmbed` 及通过 `telemetry.functionId` 设置的 functionId。
  - `ai.operationId`：`"ai.embedMany.doEmbed"`
  - `ai.values`：发送给供应商的值。
  - `ai.embeddings`：每个值对应的、序列化为 JSON 字符串的嵌入向量数组。

#### 旧版 Span 详情 {#legacy-span-details}

##### 基本 LLM Span 信息 {#basic-llm-span-information}

许多使用 LLM 的 Span（`ai.generateText`、`ai.generateText.doGenerate`、`ai.streamText`、`ai.streamText.doStream`）包含以下属性：

- `resource.name`：通过 `telemetry.functionId` 设置的 functionId。
- `ai.model.id`：模型 ID。
- `ai.model.provider`：模型供应商。
- `ai.request.headers.*`：通过 `headers` 传入的请求头。
- `ai.response.providerMetadata`：生成响应返回的供应商专属元数据。
- `ai.settings.maxRetries`：设置的最大重试次数。
- `ai.telemetry.functionId`：通过 `telemetry.functionId` 设置的 functionId。
- `ai.settings.runtimeContext.*`：通过 `runtimeContext` 选项传入的运行时上下文；配置 `telemetry.includeRuntimeContext` 时，仅包含该选项标记的顶层属性。
- `ai.usage.completionTokens`：使用的完成 token 数。
- `ai.usage.promptTokens`：使用的提示 token 数。

##### LLM 调用 Span 信息 {#call-llm-span-information}

对应单次 LLM 调用的 Span（`ai.generateText.doGenerate`、`ai.streamText.doStream`）包含[基本 LLM Span 信息](#basic-llm-span-information)及以下属性：

- `ai.response.model`：用于生成响应的模型。如果供应商支持别名，可能与请求的模型不同。
- `ai.response.id`：响应 ID。如果能够获取，则使用供应商提供的 ID。
- `ai.response.timestamp`：响应时间戳。如果能够获取，则使用供应商提供的时间戳。
- [GenAI 操作语义约定](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-spans/)
  - `gen_ai.system`：使用的供应商。
  - `gen_ai.request.model`：请求的模型。
  - `gen_ai.request.temperature`：设置的 temperature。
  - `gen_ai.request.max_tokens`：设置的最大 token 数。
  - `gen_ai.request.frequency_penalty`：设置的频率惩罚。
  - `gen_ai.request.presence_penalty`：设置的存在惩罚。
  - `gen_ai.request.top_k`：设置的 topK 参数值。
  - `gen_ai.request.top_p`：设置的 topP 参数值。
  - `gen_ai.request.stop_sequences`：停止序列。
  - `gen_ai.response.finish_reasons`：供应商返回的结束原因。
  - `gen_ai.response.model`：用于生成响应的模型。如果供应商支持别名，可能与请求的模型不同。
  - `gen_ai.response.id`：响应 ID。如果能够获取，则使用供应商提供的 ID。
  - `gen_ai.usage.input_tokens`：使用的提示 token 数。
  - `gen_ai.usage.output_tokens`：使用的完成 token 数。

##### 基本嵌入 Span 信息 {#basic-embedding-span-information}

许多使用嵌入模型的 Span（`ai.embed`、`ai.embed.doEmbed`、`ai.embedMany`、`ai.embedMany.doEmbed`）包含以下属性：

- `ai.model.id`：模型 ID。
- `ai.model.provider`：模型供应商。
- `ai.request.headers.*`：通过 `headers` 传入的请求头。
- `ai.settings.maxRetries`：设置的最大重试次数。
- `ai.telemetry.functionId`：通过 `telemetry.functionId` 设置的 functionId。
- `ai.settings.runtimeContext.*`：通过 `runtimeContext` 选项传入的运行时上下文。
- `ai.usage.tokens`：使用的 token 数。
- `resource.name`：通过 `telemetry.functionId` 设置的 functionId。

##### 旧版工具调用 Span {#legacy-tool-call-spans}

工具调用 Span（`ai.toolCall`）包含以下属性：

- `operation.name`：`"ai.toolCall"`
- `ai.operationId`：`"ai.toolCall"`
- `ai.toolCall.name`：工具名称。
- `ai.toolCall.id`：工具调用 ID。
- `ai.toolCall.args`：工具调用的输入参数。
- `ai.toolCall.result`：工具调用的输出结果。只有工具调用成功且结果可序列化时才可获取。

## 延伸阅读 {#ai-sdk-read-more}

- [生命周期回调](/zh-doc-ai-sdk/docs/ai-sdk-core/lifecycle-callbacks/)：观察 generateText、streamText、embed、embedMany、rerank、experimental_decide 和 experimental_extract 调用中的 AI SDK 生命周期事件。
- [概述](/zh-doc-ai-sdk/docs/ai-sdk-core/overview/)：AI SDK Core 概述。
- [生成文本](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-text/)：学习如何使用 AI SDK 生成文本。
- [生成结构化数据](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-structured-data/)：学习如何使用 AI SDK 生成结构化数据。
