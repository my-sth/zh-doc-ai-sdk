---
title: "pruneMessages"
slug: "docs/reference/ai-sdk-ui/prune-messages"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-ui/prune-messages"
sourceHash: "c4d4a57c375ba28f6550b957276f0d5aa0ddd1d3307a9a91245b5c50bd139a24"
---

`pruneMessages` 函数用于裁剪或过滤 `ModelMessage` 对象数组。它适用于在发送给 LLM 之前缩减消息上下文（节省 token）、移除中间推理，或裁剪工具调用和空消息。

对前置上下文进行编辑后，OpenAI Responses 模型可能会丢弃推理项。因此，裁剪更早的历史消息可能增加推理工作量。还应保留承载具有特定位置的配置更新的空系统消息；`emptyMessages: 'remove'` 会将它们移除。参见[跨轮次保留推理](https://ai-sdk.dev/providers/ai-sdk-providers/openai#preserving-reasoning-across-turns)。

```ts title="app/api/chat/route.ts"
import {
  createUIMessageStreamResponse,
  pruneMessages,
  streamText,
  toUIMessageStream,
} from 'ai';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const prunedMessages = pruneMessages({
    messages,
    reasoning: 'before-last-message',
    toolCalls: 'before-last-2-messages',
    emptyMessages: 'remove',
  });

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: prunedMessages,
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

## 导入 {#import}

```
import { pruneMessages } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `messages` (`ModelMessage[]`): 待裁剪的 ModelMessage 对象数组。
- `reasoning` (`'all' | 'before-last-message' | 'none'`): 如何移除助手消息中的推理内容。默认值："none"。
- `toolCalls` (``'all' | 'before-last-message' | `before-last-${number}-messages` | 'none' | Array<{ type: 'all' | 'before-last-message' | `before-last-${number}-messages`; tools?: string[] }>``): 如何裁剪工具调用、结果和审批内容。可指定策略字符串，或提供数组以进行逐工具的细粒度控制。默认值：[]（空数组，等同于 "none"）。
- `emptyMessages` (`'keep' | 'remove'`): 是否保留或移除裁剪后内容为空的消息。默认值："remove"。

### 返回值 {#returns}

一个根据所提供的选项裁剪后的 [`ModelMessage`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/model-message/) 对象数组。

- `ModelMessage[]` (`Array`): 裁剪后的 ModelMessage 对象列表。

## 用法示例 {#example-usage}

```ts
import { pruneMessages } from 'ai';

const pruned = pruneMessages({
  messages,
  reasoning: 'all', // Remove all reasoning parts
  toolCalls: 'before-last-message', // Remove tool calls except those in the last message
});
```

## 裁剪选项 {#pruning-options}

- **reasoning：** 移除助手消息中的推理片段。使用 `'all'` 移除所有推理，使用 `'before-last-message'` 保留最后一条消息中的推理，或使用 `'none'` 保留全部推理。
- **toolCalls：** 裁剪助手/工具消息中的 tool-call、tool-result 和 tool-approval chunk。默认为空数组（不裁剪）。选项包括：
  - `'all'`：裁剪所有此类内容。
  - `'before-last-message'`：裁剪最后一条消息之外的内容。
  - `'before-last-N-messages'`：裁剪最后 N 条消息之外的内容。
  - `'none'`：不裁剪。
  - 或提供数组以进行逐工具的细粒度控制，例如 `[{ type: 'before-last-message', tools: ['search', 'calculator'] }]`，仅裁剪特定工具。
- **emptyMessages：** 设置为 `'remove'`（默认值），排除裁剪后没有内容的消息。

> **提示**：`pruneMessages` 通常用于在将上下文窗口发送给 LLM 之前减少消息/token 数量，尤其是在一系列工具调用与审批之后。

有关高级用法以及全部可能的消息片段列表，请参见 [`ModelMessage`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/model-message/) 和 [`pruneMessages` 实现](https://github.com/vercel/ai/blob/main/packages/ai/src/generate-text/prune-messages.ts)。

## 延伸阅读 {#ai-sdk-read-more}

- [createUIMessageStreamResponse](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/create-ui-message-stream-response/)：createUIMessageStreamResponse 的 API 参考。
- [pipeUIMessageStreamToResponse](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/pipe-ui-message-stream-to-response/)：了解如何使用 pipeUIMessageStreamToResponse 辅助函数将流式数据通过管道传输到 ServerResponse 对象。
- [readUIMessageStream](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/read-ui-message-stream/)：readUIMessageStream 的 API 参考。
- [InferUITools](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/infer-ui-tools/)：InferUITools 的 API 参考。
