---
title: "错误处理"
slug: "docs/ai-sdk-core/error-handling"
original: "https://ai-sdk.dev/docs/ai-sdk-core/error-handling"
sourceHash: "038c7e9eadedabf3ff80d19ae525d09873ec450dc605089b275a8441e3001a1a"
---

## 处理普通错误 {#handling-regular-errors}

普通错误会被抛出，可以使用 `try/catch` 代码块处理。

```ts {4,9-11}
import { generateText } from 'ai';

try {
  const { text } = await generateText({
    model: "anthropic/claude-sonnet-5.5",
    prompt: 'Write a vegetarian lasagna recipe for 4 people.',
  });
} catch (error) {
  // handle error
}
```

有关可能抛出的不同错误类型的更多信息，参见[错误类型](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/)。

## 处理流式错误（简单流） {#handling-streaming-errors-simple-streams}

在不支持错误数据块的流中发生错误时，错误会以普通错误的形式抛出。可以使用 `try/catch` 代码块处理这些错误。

```ts {4,13-15}
import { streamText } from 'ai';

try {
  const { textStream } = streamText({
    model: "anthropic/claude-sonnet-5.5",
    prompt: 'Write a vegetarian lasagna recipe for 4 people.',
  });

  for await (const textPart of textStream) {
    process.stdout.write(textPart);
  }
} catch (error) {
  // handle error
}
```

## 处理流式错误（支持 error 的流） {#handling-streaming-errors-streaming-with-error-support}

`stream` 的结果支持错误片段。可以像处理其他片段一样处理它们。建议同时添加 try-catch 代码块，以处理流式传输之外发生的错误。

```ts {14-22}
import { StreamProviderError, streamText } from 'ai';

try {
  const { stream } = streamText({
    model: "anthropic/claude-sonnet-5.5",
    prompt: 'Write a vegetarian lasagna recipe for 4 people.',
  });

  for await (const part of stream) {
    switch (part.type) {
      // ... handle other part types

      case 'error': {
        const error = part.error;

        if (StreamProviderError.isInstance(error)) {
          console.error(error.message, {
            type: error.type,
            code: error.code,
            statusCode: error.statusCode,
            isRetryable: error.isRetryable,
          });
        }
        break;
      }

      case 'abort': {
        // handle stream abort
        break;
      }

      case 'tool-error': {
        const error = part.error;
        // handle error
        break;
      }
    }
  }
} catch (error) {
  // handle error
}
```

## 流式传输开始后重试供应商错误 {#retrying-provider-errors-after-streaming-starts}

`maxRetries` 会重试模型调用启动时发生的失败，也会重试响应流在本次尝试尚未产生任何输出时报告的可重试供应商错误，例如 OpenAI 在 `response.in_progress` 之后返回 `server_is_overloaded` 事件。这两类重试共用同一个次数预算与退避计划，因此一次模型调用最多进行 `maxRetries + 1` 次尝试。显式使用 `streamRetries` 或通过 `onError` 重试会开启一份新的预算。要重试响应流已经开始产生输出后收到的、格式正确的供应商错误事件，请设置 `streamRetries`：

```ts {7}
import { streamText } from 'ai';

const { textStream } = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Write a vegetarian lasagna recipe for 4 people.',
  streamRetries: 2,
});

for await (const textPart of textStream) {
  process.stdout.write(textPart);
}
```

流重试只会以相同的累积对话和生成上下文重新运行失败的模型步骤。之前已完成的步骤及其中的工具调用和工具结果不会重放。失败尝试中的工具输入、工具调用、审批请求、工具回调和客户端工具执行都将被丢弃。只有一次尝试成功到达模型调用结束状态之后，它们才会对外暴露或执行。

格式正确的供应商错误事件会被规范化为 [`StreamProviderError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-stream-provider-error/) 实例。同一个实例会传给 `onError`；如果没有请求恢复或重试次数用尽，也会作为完整流中的 `error` 片段传出。决定是否请求恢复时，请使用它的 `isRetryable` 元数据。

重试仍然属于同一个逻辑步骤。`onStepStart` 在该步骤中只运行一次。`onLanguageModelCallStart` 会在每次供应商调用尝试时运行，而 `onLanguageModelCallEnd` 仅在尝试顺利到达模型调用结束状态时运行。

在每次自动流重试或由回调发起的流重试之前，`streamText` 会按指数退避等待（2 秒、4 秒，依此类推）。如果供应商发送合理的 `retry-after-ms` 或 `retry-after` 响应头（小于 60 秒），则使用该延迟。中止调用或取消流会结束等待，不再调用供应商。

还可以在 `onError` 中动态决定。显式设置 `streamRetries` 以启用流恢复；如果仅允许回调发起一次重试，则将其设为 `0`：

```ts {7-12}
const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Write a vegetarian lasagna recipe for 4 people.',
  streamRetries: 0,
  onError: ({ error }) => {
    if (isTransientProviderError(error)) {
      return { retry: true };
    }
  },
});
```

由回调发起的恢复在每个逻辑步骤中最多重试一次。配置自动重试后，自动重试预算耗尽时，`onError` 还可以请求一次额外重试。因此，每个步骤的恢复调用总次数上限为 `streamRetries + 1`。

省略 `streamRetries` 时，会禁用显式流重试行为，已有的仅用于日志记录的 `onError` 回调仍保留工具的增量流式传输行为。`maxRetries` 仍会重试任何输出产生前到达的供应商错误，而且这些重试优先执行：除非 `maxRetries` 为 `0`，否则 `onError` 只有在最多 `maxRetries` 次退避等待之后才会收到这样的错误。`onError` 返回除 `{ retry: true }` 外的值时仍遵循之前的行为，并且不请求恢复。已恢复的供应商错误事件不会作为最终的 `error` 片段发出。

供应商错误发生前已经发出的非工具输出不能撤回。因此，重试的模型步骤可能会向消费方的流中追加重复或不同的部分文本、推理内容、文件或来源。恢复后的输出开始之前，会先结束尚处于打开状态的文本和推理片段，避免 UI 消费方将它们一直保留在流式传输状态。失败尝试的输出不会计入恢复后的步骤结果、结构化输出解析、响应消息和后续模型步骤。最终请求及响应的元数据来自恢复成功的尝试。重试也会增加延迟，可能带来额外的供应商用量和费用。

失败尝试隔离可以阻止 AI SDK 客户端工具执行，但无法撤销供应商执行的工具已经完成的工作。在供应商侧工作完成后重试步骤，可能会重复执行这些工作或再次产生费用。对供应商执行的副作用，请采用幂等性控制。

## 处理流中止 {#handling-stream-aborts}

当流被中止时（例如点击聊天的停止按钮），你可能希望执行清理操作，比如更新 UI 中存储的消息。使用 `onAbort` 回调处理这些情况。

流通过 `AbortSignal` 中止时，会调用 `onAbort` 回调，但不会调用 `onEnd`。这保证你仍能适当地更新 UI 状态。

```ts {6-10}
import { streamText } from 'ai';

const { textStream } = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Write a vegetarian lasagna recipe for 4 people.',
  onAbort: ({ steps }) => {
    // Update stored messages or perform cleanup
    console.log('Stream aborted after', steps.length, 'steps');
  },
  onEnd: ({ steps, totalUsage }) => {
    // This is called on normal completion
    console.log('Stream completed normally');
  },
});

for await (const textPart of textStream) {
  process.stdout.write(textPart);
}
```

`onAbort` 回调接收到：

- `steps`：中止前所有已完成步骤的数组。

也可以直接在流中处理中止事件：

```ts {11-14}
import { streamText } from 'ai';

const { stream } = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Write a vegetarian lasagna recipe for 4 people.',
});

for await (const chunk of stream) {
  switch (chunk.type) {
    case 'abort': {
      // Handle abort directly in stream
      console.log('Stream was aborted');
      break;
    }
    // ... handle other part types
  }
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [遥测](/zh-doc-ai-sdk/docs/ai-sdk-core/telemetry/)：在 AI SDK Core 中使用 OpenTelemetry。
- [DevTools](/zh-doc-ai-sdk/docs/ai-sdk-core/devtools/)：使用 DevTools 调试和检查 AI SDK 应用。
- [生命周期回调](/zh-doc-ai-sdk/docs/ai-sdk-core/lifecycle-callbacks/)：观察 generateText、streamText、embed、embedMany、rerank、experimental_decide 和 experimental_extract 调用中的 AI SDK 生命周期事件。
- [概述](/zh-doc-ai-sdk/docs/ai-sdk-core/overview/)：AI SDK Core 概述。
