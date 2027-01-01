---
title: "experimental_streamTextLowMemory"
slug: "docs/reference/ai-sdk-core/stream-text-low-memory"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/stream-text-low-memory"
sourceHash: "394d5d15185734bb5dbf50e362c1a9a1137e01d49fb0ad4df0b929bf53c4432d"
---

本 API 是实验性的，未来版本中可能发生变化。

当你只消费一次输出，且之后无需读取完整结果时，请使用 `experimental_streamTextLowMemory`。

```ts
import { experimental_streamTextLowMemory } from 'ai';

const result = experimental_streamTextLowMemory({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Describe the history of astronomy.',
});

for await (const delta of result.textStream) {
  process.stdout.write(delta);
}

console.log(await result.totalUsage);
```

## 支持的功能 {#supported-features}

该函数接受与 `streamText` 相同的选项，包括模型设置、提示词和消息、供应商选项、工具、工具审批、`prepareStep`、`stopWhen`、结构化输出、转换操作、重试、超时、取消、回调和遥测。这些功能使用共享执行引擎，并没有独立的工具循环或供应商实现。

工具执行及后续模型调用会接收完整对话历史。生命周期回调和遥测会收到其正常的内容，不会被静默跳过。现有的错误语义同样适用：使用 `onError` 或 `stream` 观察供应商错误；`textStream` 只包含文本增量。

```ts
import { experimental_streamTextLowMemory, isStepCount, tool } from 'ai';
import { z } from 'zod/v4';

const result = experimental_streamTextLowMemory({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'How many characters are in astronomy?',
  tools: {
    countCharacters: tool({
      description: 'Count the Unicode code points in a string.',
      inputSchema: z.object({ text: z.string() }),
      execute: async ({ text }) => Array.from(text).length,
    }),
  },
  stopWhen: isStepCount(3),
});

for await (const part of result.stream) {
  if (part.type === 'text-delta') process.stdout.write(part.text);
  if (part.type === 'tool-result') console.log(part.output);
}
```

## 内存使用 {#memory-usage}

`experimental_streamTextLowMemory` 不会为重放而保存流的副本。对于普通文本流式传输，它也不会为之后的读取而保留完整的生成文本。

此 API 可降低内存占用，并不会设置固定的内存上限。供应商、UI 消息组装以及你自己的代码都仍可能将输出保留在内存中。例如，在应用中将每个数据块追加到一个字符串，仍然会构建完整的回答。

## 返回值 {#return-value}

结果暴露以下成员：

| 成员 | 行为 |
| --- | --- |
| `textStream` | 以异步可迭代对象和可读流的形式提供文本增量。 |
| `stream` / `fullStream` | 所有执行事件，包括工具、推理、错误和结束事件。 |
| `partialOutputStream` | 累积的部分输出。需要显式指定 `output` 选项；若要得到累积文本，请使用 `Output.text()`。 |
| `elementStream` | 输出规范支持时，提供解析后的元素。 |
| `totalUsage` / `usage` | 类似 Promise 的用量元数据，在流结束时兑现。 |
| `finishReason` / `rawFinishReason` | 类似 Promise 的完成元数据。 |
| `consumeStream()` | 不需要其他消费者时，消费并丢弃流。 |
| `toTextStreamResponse()` / `pipeTextStreamToResponse()` | 文本响应辅助函数。 |
| `toUIMessageStream()` / `toUIMessageStreamResponse()` / `pipeUIMessageStreamToResponse()` | UI 消息转换及响应辅助函数，包括其已有回调。 |

请选择**一个**流访问器、响应辅助函数或 `consumeStream()` 调用。第二次尝试取得流时会抛出异常或拒绝。完成后不能重放。自行对返回的可读流调用 `.tee()` 可能会重新引入缓冲。

可以在流式传输开始前、进行中或结束后获取元数据 Promise。它们不会消费流：请先启动消费者，再等待完成元数据。

取消流会拒绝所有尚未完成的结果 Promise，并取消上游流。外部中止信号遵循 `streamText` 的中止行为。

`text`、`content`、`steps`、`finalStep`、`responseMessages` 和 `output` 等最终内容 getter 在类型及运行时对象中都不存在。

如果需要保留的结果或独立的流读取器，请使用普通的 `streamText`，它的行为保持不变。

## 延伸阅读 {#ai-sdk-read-more}

- [embedMany](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/embed-many/)：embedMany 的 API 参考。
- [rerank](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/rerank/)：rerank 的 API 参考。
- [generateImage](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-image/)：generateImage 的 API 参考。
- [streamSpeechTranslation](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-speech-translation/)：streamSpeechTranslation 的 API 参考。
