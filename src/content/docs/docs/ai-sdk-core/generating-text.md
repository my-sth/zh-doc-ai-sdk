---
title: "文本生成"
slug: "docs/ai-sdk-core/generating-text"
original: "https://ai-sdk.dev/docs/ai-sdk-core/generating-text"
sourceHash: "57720aadb0f6a8c9cad9af27df635170d5c91abffcff912976841a5da3c94868"
---

大语言模型（LLM）能够根据提示词生成文本，提示词可以包含指令以及需要处理的信息。例如，可以让模型构思食谱、起草邮件或总结文档。

AI SDK Core 提供两个函数，用于从大语言模型生成文本及以流式方式获取文本：

- [`generateText`](#generatetext)：根据给定的提示词和模型生成文本。
- [`streamText`](#streamtext)：根据给定的提示词和模型流式生成文本。

[工具调用](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)和[结构化数据生成](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-structured-data/)等高级 LLM 功能都建立在文本生成的基础上。

## `generateText` {#generatetext}

可以使用 [`generateText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/) 函数生成文本。此函数很适合需要撰写文本的非交互场景（例如起草邮件或总结网页），以及使用工具的 Agent。

```tsx
import { generateText } from 'ai';

const { text } = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Write a vegetarian lasagna recipe for 4 people.',
});
```

可以使用更[高级的提示词](/zh-doc-ai-sdk/docs/foundations/prompts/)，根据更复杂的指令和内容生成文本：

```tsx
import { generateText } from 'ai';

const { text } = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  instructions:
    'You are a professional writer. ' +
    'You write simple, clear, and concise content.',
  prompt: `Summarize the following article in 3-5 sentences: ${article}`,
});
```

`generateText` 的结果对象包含生成的输出和元数据：

- `result.content`：所有步骤中生成的内容。
- `result.text`：最后一个步骤生成的文本。
- `result.files`：所有步骤生成的文件。
- `result.sources`：所有步骤中作为参考的来源（仅部分模型提供）。
- `result.toolCalls`：所有步骤进行的工具调用。
- `result.toolResults`：所有步骤的工具调用结果。
- `result.finishReason`：模型结束文本生成的原因。
- `result.rawFinishReason`：供应商返回的原始生成结束原因。
- `result.usage`：所有步骤的总用量（针对多步生成）。
- `result.warnings`：模型供应商在所有步骤中发出的警告（例如不支持的设置）。
- `result.steps`：所有步骤的详细信息，可用于获取中间步骤的信息，包括每步的 `performance`。
- `result.finalStep`：最后一步的详细信息，包括 `performance`。
- `result.output`：按照 `output` 规范生成的结构化输出。

每个步骤都包含 `performance`，其中记录了耗时和吞吐量信息：

- `effectiveOutputTokensPerSecond`：有效的每秒输出 token 数，计算公式为 `outputTokens / requestSeconds`。
- `outputTokensPerSecond`：对于流式步骤，首次生成输出块之后的每秒输出 token 数，计算公式为 `outputTokens / outputStreamSeconds`。在 `generateText` 中为 `undefined`。
- `inputTokensPerSecond`：对于流式步骤，首次生成输出块之前的每秒输入 token 数，计算公式为 `inputTokens / ttftSeconds`。在 `generateText` 中为 `undefined`。
- `effectiveTotalTokensPerSecond`：有效的每秒总 token 数，计算公式为 `(inputTokens + outputTokens) / requestSeconds`。
- `stepTimeMs`：该步骤的总耗时，包含语言模型响应时间和工具执行时间，单位为毫秒。
- `responseTimeMs`：等待语言模型响应的时间，单位为毫秒。
- `toolExecutionMs`：该步骤中执行每个客户端工具调用的耗时，单位为毫秒，以工具调用 ID 为键。
- `timeToFirstOutputMs`：对于流式步骤，直到收到第一个生成的输出块所用的时间，单位为毫秒。在 `generateText` 中为 `undefined`。
- `timeBetweenOutputChunksMs`：对于至少包含两个输出块的流式步骤，生成的输出块之间的间隔统计，单位为毫秒。

### 访问响应头与响应体 {#accessing-response-headers--body}

有时需要访问模型供应商的完整响应，例如读取特定供应商的响应头或响应体内容。

可以使用 `finalStep.response` 属性访问原始响应头和响应体：

```ts
import { generateText } from 'ai';

const result = await generateText({
  // ...
});

console.log(JSON.stringify(result.finalStep.response.headers, null, 2));
console.log(JSON.stringify(result.finalStep.response.body, null, 2));
```

### `onEnd` 回调 {#onend-callback}

使用 `generateText` 时，可以提供一个在最后一步结束后触发的 `onEnd` 回调（[API 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/#on-end)）。

它包含文本、用量信息、结束原因、消息、步骤、总用量等：

```tsx {7-10}
import { generateText } from 'ai';

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Invent a new holiday and describe its traditions.',
  onEnd({ text, finishReason, usage, responseMessages, steps, totalUsage }) {
    // your own logic, e.g. for saving the chat history or recording usage

    const messages = responseMessages; // messages that were generated
  },
});
```

### 生命周期回调（实验性） {#lifecycle-callbacks-experimental}

实验性回调可能在软件包的增量版本中发生破坏性变更。

`generateText` 提供了多个实验性的生命周期回调，让你能够介入生成过程的不同阶段。这些回调适合日志记录、可观测性、调试和自定义遥测。回调内部抛出的错误会被静默捕获，不会中断生成流程。

```tsx
import { generateText } from 'ai';

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'What is the weather in San Francisco?',
  tools: {
    // ... your tools
  },

  onStart({ modelId }) {
    console.log('Generation started', { modelId });
  },

  onStepStart({ stepNumber, modelId, messages }) {
    console.log(`Step ${stepNumber} starting`, { modelId });
  },

  onLanguageModelCallStart({ modelId, messages }) {
    console.log('Model call starting', {
      modelId,
      messageCount: messages.length,
    });
  },

  onLanguageModelCallEnd({ modelId, finishReason, content }) {
    console.log('Model call finished', {
      modelId,
      finishReason,
      contentParts: content.length,
    });
  },

  onToolExecutionStart({ toolCall }) {
    console.log(`Tool call starting: ${toolCall.toolName}`, {
      toolCallId: toolCall.toolCallId,
    });
  },

  onToolExecutionEnd({ toolCall, toolExecutionMs, toolOutput }) {
    console.log(
      `Tool call finished: ${toolCall.toolName} (${toolExecutionMs}ms)`,
      {
        success: toolOutput.type === 'tool-result',
      },
    );
  },

  onStepEnd({ stepNumber, finishReason, usage, performance }) {
    console.log(`Step ${stepNumber} finished`, {
      finishReason,
      usage,
      performance,
    });
  },
});
```

可用的生命周期回调如下：

- **`onStart`**：`generateText` 操作开始时调用一次，发生在任何 LLM 调用之前。接收模型信息、消息、设置和 `runtimeContext`。
- **`onStepStart`**：每个步骤（LLM 调用）开始前调用。接收步骤编号、模型、即将发送的消息、工具和先前的步骤。
- **`onLanguageModelCallStart`**：供应商模型调用开始前立即调用。适合单独观察模型调用，而不混入后续工具执行。
- **`onLanguageModelCallEnd`**：模型响应完成标准化和解析后，以及任何客户端工具执行开始前调用。接收模型调用的内容部分、用量、结束原因和供应商元数据。
- **`onToolExecutionStart`**：工具的 `execute` 函数运行前立即调用。接收工具调用对象、消息和 `toolContext`。
- **`onToolExecutionEnd`**：工具的 `execute` 函数成功结束或出错后立即调用。接收工具调用对象、`toolExecutionMs` 和 `toolOutput` 可辨识联合类型（`type: 'tool-result'` 配合 `output`，或 `type: 'tool-error'` 配合 `error`）。
- **`onStepEnd`**：每个步骤完成后调用。包含 `stepNumber`（已完成步骤从零开始的索引）。

## `streamText` {#streamtext}

根据模型和提示词的不同，大语言模型（LLM）可能需要长达一分钟才能生成完整响应。对于聊天机器人或实时应用这样的交互场景，用户希望立即得到响应，这种延迟可能无法接受。

AI SDK Core 提供了 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 函数，简化了从大语言模型流式获取文本的过程：

```ts
import { streamText } from 'ai';

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Invent a new holiday and describe its traditions.',
});

// example: use textStream as an async iterable
for await (const textPart of result.textStream) {
  console.log(textPart);
}
```

`result.textStream` 既是 `ReadableStream`，也是 `AsyncIterable`。

`streamText` 会立即开始流式输出，并抑制错误以防止服务器崩溃。使用 `onError` 回调记录错误。

可以单独使用 `streamText`，也可以与 [AI SDK UI](https://ai-sdk.dev/examples/next-pages/basics/streaming-text-generation) 或 [AI SDK RSC](https://ai-sdk.dev/examples/next-app/basics/streaming-text-generation) 配合使用。

可将 `result.stream` 传给多个独立的辅助函数，更方便地与 [AI SDK UI](https://ai-sdk.dev/docs/ai-sdk-ui) 集成：

- `createUIMessageStreamResponse({ stream: toUIMessageStream({ stream: result.stream }) })`：创建 UI Message 流式 HTTP 响应（包含工具调用等），可用于 Next.js App Router API 路由。
- `pipeUIMessageStreamToResponse({ stream: toUIMessageStream({ stream: result.stream }), response })`：将 UI Message 流的增量输出写入类似 Node.js 响应的对象。
- `createTextStreamResponse({ stream: toTextStream({ stream: result.stream }) })`：创建简单的文本流 HTTP 响应。
- `pipeTextStreamToResponse({ stream: toTextStream({ stream: result.stream }), response })`：将文本增量输出写入类似 Node.js 响应的对象。

`streamText` 使用背压（backpressure）机制，仅在有需求时生成 token。需要消费该流，它才能完成。

它还提供多个在流结束时兑现的 Promise：

- `result.content`：所有步骤生成的内容。
- `result.text`：最后一步生成的文本。
- `result.finalStep`：最后一步的详细信息，包括该步骤的 `performance`。
- `result.files`：模型在所有步骤中生成的文件。
- `result.sources`：所有步骤中作为参考的来源（仅部分模型提供）。
- `result.toolCalls`：所有步骤已执行的工具调用。
- `result.toolResults`：所有步骤生成的工具结果。
- `result.finishReason`：模型结束文本生成的原因。
- `result.rawFinishReason`：供应商返回的原始生成结束原因。
- `result.usage`：所有步骤总用量（针对多步生成）。
- `result.totalUsage`：已弃用，请改用 `result.usage`。
- `result.warnings`：模型供应商在所有步骤中发出的警告（例如不支持的设置）。
- `result.steps`：所有步骤的详细信息，可用于获取中间步骤的信息，包括每步的 `performance`。

对于 `streamText`，当某一步收到首个生成输出块时设置 `timeToFirstOutputMs`。收到至少两个输出块时，`timeBetweenOutputChunksMs` 包含 `min`、`p10`、`median`、`avg`、`p90` 和 `max`。

### `onError` 回调 {#onerror-callback}

`streamText` 会立即开始流式输出，使得无需等待模型便能发送数据。错误会成为流的一部分，而不是被抛出，从而防止服务器等发生崩溃。

要记录错误，可以提供一个在错误发生时触发的 `onError` 回调。

```tsx {7-9}
import { streamText } from 'ai';

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Invent a new holiday and describe its traditions.',
  onError({ error }) {
    console.error(error); // your error logging logic here
  },
});
```

### `onChunk` 回调 {#onchunk-callback}

使用 `streamText` 时，可以提供 `onChunk` 回调，在流的每个数据块到达时触发。

它接收来自 `stream` 的所有流部分类型，包括：

- `start`
- `steering-message`
- `start-step`
- `reset-step`
- `text-start`
- `text-delta`
- `text-end`
- `reasoning-start`
- `reasoning-delta`
- `reasoning-end`
- `custom`
- `source`
- `file`
- `reasoning-file`
- `tool-call`
- `tool-input-start`
- `tool-input-delta`
- `tool-input-end`
- `tool-result`
- `tool-error`
- `tool-output-denied`
- `tool-approval-request`
- `tool-approval-response`
- `finish-step`
- `finish`
- `abort`
- `error`
- `raw`

```tsx {7-12}
import { streamText } from 'ai';

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Invent a new holiday and describe its traditions.',
  onChunk({ chunk }) {
    // implement your own logic here, e.g.:
    if (chunk.type === 'text-delta') {
      console.log(chunk.text);
    }
  },
});
```

### `onEnd` 回调 {#onend-callback-1}

使用 `streamText` 时，可以提供一个在流结束时触发的 `onEnd` 回调（[API 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/#on-end)）。

它包含文本、用量信息、结束原因、消息、步骤、总用量等：

```tsx {7-10}
import { streamText } from 'ai';

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Invent a new holiday and describe its traditions.',
  onEnd({ text, finishReason, usage, responseMessages, steps, totalUsage }) {
    // your own logic, e.g. for saving the chat history or recording usage

    const messages = responseMessages; // messages that were generated
  },
});
```

### 生命周期回调（实验性） {#lifecycle-callbacks-experimental-1}

实验性回调可能在软件包的增量版本中发生破坏性变更。

`streamText` 提供多个实验性的生命周期回调，让你能够介入流式处理过程的不同阶段。这些回调适用于日志记录、可观测性、调试和自定义遥测。回调内部抛出的错误会被静默捕获，不会中断流式处理流程。

```tsx
import { streamText } from 'ai';

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'What is the weather in San Francisco?',
  tools: {
    // ... your tools
  },

  onStart({ modelId, instructions, messages }) {
    console.log('Streaming started', { modelId });
  },

  onStepStart({ stepNumber, modelId, messages }) {
    console.log(`Step ${stepNumber} starting`, { modelId });
  },

  onLanguageModelCallStart({ modelId, messages }) {
    console.log('Model call starting', {
      modelId,
      messageCount: messages.length,
    });
  },

  onLanguageModelCallEnd({ modelId, finishReason, content }) {
    console.log('Model call finished', {
      modelId,
      finishReason,
      contentParts: content.length,
    });
  },

  onToolExecutionStart({ toolCall }) {
    console.log(`Tool call starting: ${toolCall.toolName}`, {
      toolCallId: toolCall.toolCallId,
    });
  },

  onToolExecutionEnd({ toolCall, toolExecutionMs, toolOutput }) {
    console.log(
      `Tool call finished: ${toolCall.toolName} (${toolExecutionMs}ms)`,
      {
        success: toolOutput.type === 'tool-result',
      },
    );
  },

  onStepEnd({ finishReason, usage }) {
    console.log('Step finished', { finishReason, usage });
  },
});
```

可用的生命周期回调如下：

- **`onStart`**：`streamText` 操作开始时调用一次，发生在任何 LLM 调用之前。接收模型信息、消息、设置和 `runtimeContext`。
- **`onStepStart`**：每一步（LLM 调用）之前调用。接收步骤编号、模型、即将发送的消息、工具和先前的步骤。
- **`onLanguageModelCallStart`**：供应商模型调用开始前立即调用。适合单独观察模型调用，而不混入后续工具执行。
- **`onLanguageModelCallEnd`**：模型响应完成标准化和解析后，以及任何客户端工具执行开始前调用。接收模型调用的内容部分、用量、结束原因和供应商元数据。
- **`onToolExecutionStart`**：工具的 `execute` 函数运行前立即调用。接收工具调用对象、消息和 `toolContext`。
- **`onToolExecutionEnd`**：工具的 `execute` 函数成功结束或出错后立即调用。接收工具调用对象、`toolExecutionMs` 和 `toolOutput` 可辨识联合类型（`type: 'tool-result'` 配合 `output`，或 `type: 'tool-error'` 配合 `error`）。
- **`onStepEnd`**：每个步骤完成后调用。接收结束原因、用量以及其他步骤详情。

### `stream` 属性 {#stream-property}

可以通过 `stream` 属性读取包含所有事件的流。当希望实现自己的 UI 或以不同方式处理流时，这很有用。

以下是如何使用 `stream` 属性的示例：

```tsx
import { streamText } from 'ai';
import { z } from 'zod';

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    cityAttractions: {
      inputSchema: z.object({ city: z.string() }),
      execute: async ({ city }) => ({
        attractions: ['attraction1', 'attraction2', 'attraction3'],
      }),
    },
  },
  prompt: 'What are some San Francisco tourist attractions?',
});

for await (const part of result.stream) {
  switch (part.type) {
    case 'start': {
      // handle start of stream
      break;
    }
    case 'start-step': {
      // handle start of step
      break;
    }
    case 'reset-step': {
      // discard parts from the current step before replacement output arrives
      break;
    }
    case 'text-start': {
      // handle text start
      break;
    }
    case 'text-delta': {
      // handle text delta here
      break;
    }
    case 'text-end': {
      // handle text end
      break;
    }
    case 'reasoning-start': {
      // handle reasoning start
      break;
    }
    case 'reasoning-delta': {
      // handle reasoning delta here
      break;
    }
    case 'reasoning-end': {
      // handle reasoning end
      break;
    }
    case 'source': {
      // handle source here
      break;
    }
    case 'file': {
      // handle file here
      break;
    }
    case 'tool-call': {
      switch (part.toolName) {
        case 'cityAttractions': {
          // handle tool call here
          break;
        }
      }
      break;
    }
    case 'tool-input-start': {
      // handle tool input start
      break;
    }
    case 'tool-input-delta': {
      // handle tool input delta
      break;
    }
    case 'tool-input-end': {
      // handle tool input end
      break;
    }
    case 'tool-result': {
      switch (part.toolName) {
        case 'cityAttractions': {
          // handle tool result here
          break;
        }
      }
      break;
    }
    case 'tool-error': {
      // handle tool error
      break;
    }
    case 'finish-step': {
      // handle finish step
      break;
    }
    case 'finish': {
      // handle finish here
      break;
    }
    case 'error': {
      // handle error here
      break;
    }
    case 'raw': {
      // handle raw value
      break;
    }
  }
}
```

### 流转换 {#stream-transformation}

可以使用 `experimental_transform` 选项转换流。例如，用于过滤、修改或平滑文本流。

在调用回调和兑现 Promise 之前会应用这些转换。例如，若有一个将所有文本转换为大写的转换函数，`onEnd` 回调会收到转换后的文本。

#### 平滑流 {#smoothing-streams}

AI SDK Core 提供 [`smoothStream` 函数](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/smooth-stream/)，用于平滑文本和推理内容的流式输出。

```tsx {6}
import { smoothStream, streamText } from 'ai';

const result = streamText({
  model,
  prompt,
  experimental_transform: smoothStream(),
});
```

#### 自定义转换 {#custom-transformations}

也可以实现自定义转换。转换函数接收模型可用的工具，并返回用于转换流的函数。工具可以是泛型的，也可以限制为你正在使用的工具。

以下示例展示如何实现将所有文本转换为大写的自定义转换：

```ts
import { streamText, type TextStreamPart, type ToolSet } from 'ai';

const upperCaseTransform =
  <TOOLS extends ToolSet>() =>
  (options: { tools: TOOLS; stopStream: () => void }) =>
    new TransformStream<TextStreamPart<TOOLS>, TextStreamPart<TOOLS>>({
      transform(chunk, controller) {
        controller.enqueue(
          // for text-delta chunks, convert the text to uppercase:
          chunk.type === 'text-delta'
            ? { ...chunk, text: chunk.text.toUpperCase() }
            : chunk,
        );
      },
    });
```

也可以使用 `stopStream` 函数停止流。例如，当模型违背约束（如生成不当内容）时，可以用它停止流。

调用 `stopStream` 时，务必模拟 `finish-step` 和 `finish` 事件，以确保返回结构正确的流，并调用所有回调。

```ts
import { streamText, type TextStreamPart, type ToolSet } from 'ai';

const stopWordTransform =
  <TOOLS extends ToolSet>() =>
  ({ stopStream }: { stopStream: () => void }) =>
    new TransformStream<TextStreamPart<TOOLS>, TextStreamPart<TOOLS>>({
      // note: this is a simplified transformation for testing;
      // in a real-world version more there would need to be
      // stream buffering and scanning to correctly emit prior text
      // and to detect all STOP occurrences.
      transform(chunk, controller) {
        if (chunk.type !== 'text-delta') {
          controller.enqueue(chunk);
          return;
        }

        if (chunk.text.includes('STOP')) {
          // stop the stream
          stopStream();

          // simulate the finish-step event
          controller.enqueue({
            type: 'finish-step',
            finishReason: 'stop',
            rawFinishReason: 'stop',
            usage: {
              inputTokens: undefined,
              inputTokenDetails: {
                cacheReadTokens: undefined,
                cacheWriteTokens: undefined,
                noCacheTokens: undefined,
              },
              outputTokens: undefined,
              outputTokenDetails: {
                reasoningTokens: undefined,
                textTokens: undefined,
              },
              totalTokens: undefined,
            },
            performance: {
              effectiveOutputTokensPerSecond: 0,
              outputTokensPerSecond: undefined,
              inputTokensPerSecond: undefined,
              effectiveTotalTokensPerSecond: 0,
              stepTimeMs: 0,
              responseTimeMs: 0,
              toolExecutionMs: {},
              timeToFirstOutputMs: undefined,
            },
            response: {
              id: 'response-id',
              modelId: 'mock-model-id',
              timestamp: new Date(0),
            },
            providerMetadata: undefined,
          });

          // simulate the finish event
          controller.enqueue({
            type: 'finish',
            finishReason: 'stop',
            rawFinishReason: 'stop',
            totalUsage: {
              inputTokens: undefined,
              inputTokenDetails: {
                cacheReadTokens: undefined,
                cacheWriteTokens: undefined,
                noCacheTokens: undefined,
              },
              outputTokens: undefined,
              outputTokenDetails: {
                reasoningTokens: undefined,
                textTokens: undefined,
              },
              totalTokens: undefined,
            },
          });

          return;
        }

        controller.enqueue(chunk);
      },
    });
```

#### 多个转换 {#multiple-transformations}

也可以提供多个转换，它们会按照传入的顺序应用。

```tsx {4}
const result = streamText({
  model,
  prompt,
  experimental_transform: [firstTransform, secondTransform],
});
```

## 来源 {#sources}

一些供应商（如 [Perplexity](https://ai-sdk.dev/providers/ai-sdk-providers/perplexity#sources) 和 [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google#sources)）会在响应中包含来源。

来源可以引用 URL 或文档，可以通过结果的 `sources` 属性访问。对于 OpenAI Responses 和 Anthropic 网页搜索，sources 包含检索到的参考资源，其数量可能多于模型实际在回答中引用的资源。OpenAI 文件搜索结果也会在 API 返回这些结果时作为文档来源提供。如果检索数据不可用，为保持兼容性，从引用中提取的参考资源仍作为来源提供。

每个 `url` 来源都包含如下属性：

- `id`：来源的 ID。
- `url`：来源的 URL。
- `title`：可选的来源标题。
- `providerMetadata`：来源的供应商元数据。

使用 `generateText` 时，可以通过 `sources` 属性访问来源：

```ts
const result = await generateText({
  model: 'google/gemini-4-hydrogen',
  tools: {
    google_search: google.tools.googleSearch({}),
  },
  prompt: 'List the top 5 San Francisco news from the past week.',
});

for (const source of result.sources) {
  if (source.sourceType === 'url') {
    console.log('ID:', source.id);
    console.log('Title:', source.title);
    console.log('URL:', source.url);
    console.log('Provider metadata:', source.providerMetadata);
    console.log();
  }
}
```

使用 `streamText` 时，可以通过 `stream` 属性访问来源：

```tsx
const result = streamText({
  model: 'google/gemini-4-hydrogen',
  tools: {
    google_search: google.tools.googleSearch({}),
  },
  prompt: 'List the top 5 San Francisco news from the past week.',
});

for await (const part of result.stream) {
  if (part.type === 'source' && part.sourceType === 'url') {
    console.log('ID:', part.id);
    console.log('Title:', part.title);
    console.log('URL:', part.url);
    console.log('Provider metadata:', part.providerMetadata);
    console.log();
  }
}
```

也可以通过 `result.sources` Promise 获取来源。

### 引用 {#citations}

OpenAI Responses 和 Anthropic 会在每个 `text` 内容部分附加可选的 `citations` 数组。引用是支撑该文本的参考资源，与完整检索来源集合相互独立。使用 citations 渲染行内引用，使用 `result.sources` 列出检索来源。

每个 `Citation`（从 `ai` 导出）包含：

- `source`：URL 或文档来源，若有标题也会包含。其 ID 标识所引用的资源，不一定与 `result.sources` 中的 ID 匹配。
- `startIndex` 和 `endIndex`：供应商可选提供的、在所属生成文本中的偏移量；末端不包含。不同供应商可能使用不同的字符索引约定。SDK 保留原始偏移量。
- `citedText`：来源中可选的支撑段落。这是源文本，而非生成答案中的偏移量。

行内渲染时，请使用所属文本部分内的偏移量，并遵循供应商的字符索引约定。JavaScript 的 `slice()` 使用 UTF-16 代码单元，因此当文本包含 emoji 或其他基本多文种平面之外的字符时，可能需要转换供应商偏移量。如果偏移量缺失或无法可靠解释，请将引用渲染在所属文本块旁，而不要猜测其范围。

`citedText` 和供应商特有的文档位置用于标识来源中的支撑证据，而不用于定位生成答案中的论述。保留来源 URL 中的查询参数及 fragment，因为它们可能标识特定版本、页面或段落。多个引用可以在生成文本的不同位置引用相同来源。

Anthropic 提供支撑段落和文档位置，而非输出文本偏移量。供应商特有的位置详细信息仍保留在供应商元数据中。OpenAI 文件搜索引用的 `index` 值保留在供应商元数据中，不会被解释为输出文本范围。

```ts
for (const part of result.content) {
  if (part.type === 'text') {
    for (const citation of part.citations ?? []) {
      console.log(citation.source, citation.startIndex, citation.endIndex);
    }
  }
}
```

对于 `streamText`，可以在 `text-end` 事件中获取与文本块 `id` 关联的引用，也可以在已完成的 `result.content` 的文本部分中获取。经过 `toUIMessageStream` 转换后，它们仍然以 `TextUIPart.citations` 形式保留，即使禁用了来源事件。引用回退来源事件可能在供应商流末尾到达，此时 SDK 才知道是否存在检索数据。

```ts
for await (const part of result.stream) {
  if (part.type === 'text-end') {
    console.log(part.id, part.citations);
  }
}
```

原始 OpenAI annotations 和 Anthropic citations 仍保存在文本供应商元数据中。其他供应商可能省略 `citations`；字段缺失并不意味着它们的 sources 是完整检索集合。

## 示例 {#examples}

可以在以下使用不同框架的示例中了解 `generateText` 和 `streamText` 的实际应用：

### `generateText` {#generatetext-1}

- [在 Node.js 中生成文本](https://ai-sdk.dev/examples/node/generating-text/generate-text)
- [在 Next.js 中使用 Route Handlers 生成文本（AI SDK UI）](https://ai-sdk.dev/examples/next-pages/basics/generating-text)
- [在 Next.js 中使用 Server Actions 生成文本（AI SDK RSC）](https://ai-sdk.dev/examples/next-app/basics/generating-text)

### `streamText` {#streamtext-1}

- [在 Node.js 中流式生成文本](https://ai-sdk.dev/examples/node/generating-text/stream-text)
- [在 Next.js 中使用 Route Handlers 流式生成文本（AI SDK UI）](https://ai-sdk.dev/examples/next-pages/basics/streaming-text-generation)
- [在 Next.js 中使用 Server Actions 流式生成文本（AI SDK RSC）](https://ai-sdk.dev/examples/next-app/basics/streaming-text-generation)

## 延伸阅读 {#ai-sdk-read-more}

- [工具调用](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)：了解 AI SDK Core 的工具调用和多步调用（使用 stopWhen）。
- [模型上下文协议（MCP）](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-tools/)：了解如何连接 MCP 服务器并使用 AI SDK Core 调用其工具。
- [MCP Apps](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-apps/)：了解如何连接 MCP Apps，并使用 AI SDK 渲染交互式工具 UI。
- [MCP 事件](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-events/)：理解 MCP Webhook 事件契约及 AI SDK 用于订阅、验证和接收事件的 API。
