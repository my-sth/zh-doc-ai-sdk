---
title: "createUIMessageStream"
slug: "docs/reference/ai-sdk-ui/create-ui-message-stream"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-ui/create-ui-message-stream"
sourceHash: "c6ab87c27488fa792f4a096c460cac7eeee30900e0beb33f4284ce835ad0ad08"
---

`createUIMessageStream` 函数允许创建 UI 消息的可读流，并具有消息合并、错误处理和结束回调等高级功能。

## 导入 {#import}

```
import { createUIMessageStream } from "ai"
```

## 示例 {#example}

```tsx
const existingMessages: UIMessage[] = [
  /* ... */
];

const stream = createUIMessageStream({
  async execute({ writer }) {
    // The outer stream owns the assistant message lifecycle.
    writer.write({ type: 'start' });

    // Start a text message
    // Note: The id must be consistent across text-start, text-delta, and text-end steps
    // This allows the system to correctly identify they belong to the same text block
    writer.write({
      type: 'text-start',
      id: 'example-text',
    });

    // Write a message chunk
    writer.write({
      type: 'text-delta',
      id: 'example-text',
      delta: 'Hello',
    });

    // End the text message
    writer.write({
      type: 'text-end',
      id: 'example-text',
    });

    // Merge another stream from streamText
    const result = streamText({
      model: "anthropic/claude-sonnet-5.5",
      prompt: 'Write a haiku about AI',
    });

    writer.merge(
      toUIMessageStream({
        stream: result.stream,
        sendStart: false,
        onEnd: ({ outcome }) => {
          // The composer decides that the model stream outcome is also the
          // aggregate stream outcome.
          writer.setOutcome(outcome);
        },
      }),
    );
  },
  onError: error =>
    `Custom error: ${error instanceof Error ? error.message : String(error)}`,
  originalMessages: existingMessages,
  onEnd: ({ messages, isContinuation, outcome, responseMessage }) => {
    console.log('Stream ended with messages:', messages);
    console.log('Stream outcome:', outcome.status);
  },
});
```

`setOutcome` 记录组合器的策略，但不会写入 chunk 或关闭流。通过 `setOutcome` 声明的第一个结果会被保留，但致命的执行失败、合并失败、错误处理失败或下游处理失败，会使最终的 `onEnd` 结果变为 `failed`。单个 `error` chunk 本身不会改变结果。合并多个子流时，请汇总它们的结果并调用一次 `setOutcome`。

## API 签名 {#api-signature}

### 参数 {#parameters}

- `execute` (`(options: { writer: UIMessageStreamWriterWithOutcome }) => Promise<void> | void`): 接收 writer 实例的函数，可以使用它将 UI 消息 chunk 写入流。
  - `UIMessageStreamWriterWithOutcome`
    - `write` (`(part: UIMessageChunk) => void`): 将 UI 消息 chunk 写入流。
    - `merge` (`(stream: ReadableStream<UIMessageChunk>) => void`): 将另一个 UI 消息流的内容合并到此流中。
    - `setOutcome` (`(outcome: UIMessageStreamOutcome) => void`): 声明组合流在操作层级的结果。通过此方法声明的第一个结果会被保留，而致命的执行失败、合并失败、错误处理失败或下游处理失败会覆盖声明。支持的状态为 'completed'、'failed'、'aborted' 和 'unknown'。声明结果不会写入 chunk 或关闭流。
    - `onError` (`(error: unknown) => string`): 流 writer 使用的错误处理器，用于处理被合并流中的错误。
- `onError` (`(error: unknown) => string`): 处理错误并返回错误消息字符串的函数。默认返回 `"An error occurred."`，使服务端错误详情不会发送给客户端。
- `originalMessages` (`UIMessage[] | undefined`): 原始消息。如果提供，则视为持久化模式，并为响应消息提供消息 ID。
- `onEnd` (`(options: { messages: UIMessage[]; isContinuation: boolean; isAborted: boolean; isCancelled?: true; outcome: UIMessageStreamOutcome; responseMessage: UIMessage; finishReason?: FinishReason }) => PromiseLike<void> | void`): 流结束时调用的回调函数。
  - `EndOptions`
    - `messages` (`UIMessage[]`): 更新后的 UI 消息列表。
    - `isContinuation` (`boolean`): 指示响应消息是原始消息列表中最后一条消息的延续，还是新创建的消息。
    - `isAborted` (`boolean`): 指示流是否已中止。
    - `isCancelled` (`true | undefined`): 消费者在声明结果之前取消流（例如客户端断开连接）时，此字段存在且为 true。
    - `outcome` (`UIMessageStreamOutcome = { status: 'completed' } | { status: 'failed'; error?: unknown } | { status: 'aborted' } | { status: 'unknown' }`): 流在操作层级的结果。除非发生致命的流处理失败，否则它反映流所有者的声明；它独立于模型结束原因和单个错误 chunk。消费者在声明结果前取消时，该结果保持 'unknown'；检查 isCancelled，以区分该情况和未声明结果的正常关闭。
    - `responseMessage` (`UIMessage`): 作为响应发送给客户端的消息（如果扩展了原始消息，则包括该原始消息）。
    - `finishReason` (`FinishReason | undefined`): 生成结束的原因。取值之一：'stop'、'length'、'content-filter'、'tool-calls'、'error'、'interrupted' 或 'other'。
- `onFinish` (`(options: { messages: UIMessage[]; isContinuation: boolean; isAborted: boolean; isCancelled?: true; outcome: UIMessageStreamOutcome; responseMessage: UIMessage; finishReason?: FinishReason }) => PromiseLike<void> | void`): `onEnd` 的已弃用别名。
- `generateId` (`IdGenerator | undefined`): 用于为消息生成唯一 ID 的函数。如果未提供，则使用默认 ID 生成器。

### 返回值 {#returns}

`ReadableStream<UIMessageChunk>`

发出 UI 消息 chunk 的可读流。该流会自动处理错误传播、多个流的合并，以及所有操作完成后的正确清理。

## 延伸阅读 {#ai-sdk-read-more}

- [pipeUIMessageStreamToResponse](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/pipe-ui-message-stream-to-response/)：了解如何使用 pipeUIMessageStreamToResponse 辅助函数将流式数据通过管道传输到 ServerResponse 对象。
- [readUIMessageStream](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/read-ui-message-stream/)：readUIMessageStream 的 API 参考。
- [InferUITools](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/infer-ui-tools/)：InferUITools 的 API 参考。
- [InferUITool](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/infer-ui-tool/)：InferUITool 的 API 参考。
