---
title: "上下文压缩"
slug: "docs/ai-sdk-core/compaction"
original: "https://ai-sdk.dev/docs/ai-sdk-core/compaction"
sourceHash: "6b84a71bc780384694d057027df1484db345408be789077252f675ce8c14696b"
---

长期对话与多步骤工具循环会不断增长，最终超出模型的上下文限制。AI SDK Core 并未将你限制在某个单一、庞大的压缩算法中，而是为 `ModelMessage[]` 提供了小巧、可组合且类型安全的辅助函数。这些函数可以自然地用于 `prepareStep`（适用于 `generateText`、`streamText` 和 `ToolLoopAgent`），也可用于工具循环之外的自定义 Agent Harness。

每个消息辅助函数都是基于 `M extends ModelMessage` 的泛型，因此存储消息上附加的自定义字段都能得到保留，无需类型断言。

## 跟踪请求的 Token 使用量 {#tracking-request-token-usage}

`tokenUsage()` 汇总跨请求和步骤的供应商实际报告的输入及输出 Token 消耗，不进行启发式估算：

- `usage.onStepEnd` 可以直接接入 `generateText`、`streamText` 或 `ToolLoopAgent`。
- `usage.record(res.usage, meta?)` 记录任意模型调用的使用量（包括独立的压缩/摘要调用，或 `ToolLoopAgent` 之外的自定义循环）。
- `usage.last` 暴露最近一次请求的实际使用量（例如，可使用 `usage.last?.inputTokens` 决定何时压缩）。
- `usage.records` 和 `usage.totals` 分别暴露逐请求消耗和累计消耗（包括缓存读取/写入和推理 Token）。
- `usage.toJSON()` 和 `tokenUsage({ snapshot })` 可以跨对话轮次或持久会话保存已记录的使用量。

```ts
import { ToolLoopAgent, tokenUsage } from 'ai';

const usage = tokenUsage();

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools,
  onStepEnd: usage.onStepEnd,
  prepareStep: ({ messages }) => {
    if ((usage.last?.inputTokens ?? 0) < 100_000) return;
    // Compact `messages` once actual provider input tokens cross your threshold...
  },
});
```

## 摘要消息 {#summary-messages}

反复执行压缩时，需要识别历史记录中已有的摘要消息，并将其折叠进新摘要，而不是叠加多个摘要，或维护脆弱的、基于索引的旁路检查点。

- `createSummaryMessage(content)` 创建一个以 `summary: true` 标记的 `user` 消息。
- `markSummaryMessage(message)` 将任意 `ModelMessage` 的 `summary` 设置为 `true`（保留自定义字段和 `providerOptions`，例如提示词缓存控制选项）。绝不会将 `summary` 发送给模型供应商。
- `isSummaryMessage(message)` 检查消息是否带有 `summary: true`。
- `extractSummary(messages)` 返回 `{ summary, summaryIndex, messages }`，将最近一条已标记的摘要与剩余消息分离。

```ts
import { createSummaryMessage, extractSummary, generateText } from 'ai';

const { summary: previousSummary, messages: conversation } =
  extractSummary(history);

const { text } = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  instructions: 'Update the conversation summary concisely.',
  messages: [
    ...(previousSummary ? [previousSummary] : []),
    ...conversation,
    { role: 'user', content: 'Produce the updated summary.' },
  ],
});

const nextSummary = createSummaryMessage(text);
```

## 沿消息交换边界拆分历史记录 {#splitting-history-along-exchange-boundaries}

直接使用 `messages.slice(-n)` 切片，可能在 assistant 的 `tool-call` 和其对应的 `tool-result`（或 `tool-approval-request` / `tool-approval-response`）之间截断消息，从而导致供应商 API 报错。

- `groupMessageExchanges(messages)` 将消息无损地分组为不可再分的原子交换（`'system'`、`'custom'`、`'user'`、`'assistant'`、`'tool-exchange'`）。
- `splitMessages(options)` 沿原子交换的边界，将 `messages` 拆分为 `{ system, custom, older, recent }`，可依据末尾交换的数量（`keepRecentExchanges`），或 Token 预算（`maxRecentTokens` 加上调用方提供的 `countTokens` 函数）。
  - 开头的 `system` 消息，以及开头仅包含 `custom` 内容的 assistant 消息（`custom`，例如 OpenAI 或 Anthropic 的原生压缩条目）会保留在各自的前缀中，确保文本摘要永远不会放在它们之前。
  - `keepCurrentTurn`（默认 `true`）确保活跃的用户轮次完整保留在 `recent` 中。

```ts
import { splitMessages } from 'ai';

const { system, custom, older, recent } = splitMessages({
  messages,
  keepRecentExchanges: 4,
  keepCurrentTurn: true,
});
```

## 转换工具结果 {#transforming-tool-results}

`pruneMessages` 会删除整个工具调用及结果，而 `mapToolResults` 则允许你缩减、脱敏或将过大的 `tool-result` 输出替换为外部存储引用，同时保持工具交换的完整性。

- 返回 `undefined`（或不返回值）会使内容部分保持不变，并保留原始消息对象的引用。
- `exchangesFromEnd` 对最近一次工具结果交换为 `0`，前一次为 `1`，依此类推。
- `role` 将客户端 `'tool'` 结果与供应商执行的 `'assistant'` 工具结果区分开来。

```ts
import { mapToolResults } from 'ai';

const trimmed = mapToolResults(messages, ({ output, exchangesFromEnd }) => {
  if (
    exchangesFromEnd > 2 &&
    output.type === 'text' &&
    output.value.length > 2_000
  ) {
    return {
      type: 'text',
      value: `${output.value.slice(0, 2_000)}\n...[truncated]`,
    };
  }
});
```

## 校验改写后的历史记录 {#validating-rewritten-history}

每当用户代码或自定义压缩策略改写 `ModelMessage[]` 时，一些隐蔽的问题（孤立的工具结果、丢失的待处理工具调用或空消息）原本可能直到请求时才表现为不明确的 HTTP 400 错误。

`validateModelMessages` 同步检查：

- 消息和内容部分的 schema，以及空消息 / 空的改写结果。
- `tool-call` / `tool-result` 配对、工具名称一致性，以及重复项。
- `tool-approval-request` / `tool-approval-response` 配对。
- 跨改写保留待处理的客户端工具调用（`previousMessages`）。

```ts
import { validateModelMessages } from 'ai';

const checked = validateModelMessages({
  messages: compacted,
  previousMessages: messages,
});

if (!checked.valid) {
  throw new Error(
    checked.issues.map(issue => `[${issue.code}] ${issue.message}`).join('\n'),
  );
}
```

## 将这些功能组合起来 {#putting-it-together}

这五个基础能力都可在 `prepareStep` 内自然组合，也可用于 `ToolLoopAgent` 之外的任何自定义 Agent 循环：

```ts
import {
  ToolLoopAgent,
  createSummaryMessage,
  extractSummary,
  generateText,
  mapToolResults,
  splitMessages,
  tokenUsage,
  validateModelMessages,
} from 'ai';

const usage = tokenUsage();

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools,
  onStepEnd: usage.onStepEnd,
  prepareStep: async ({ messages }) => {
    const trimmed = mapToolResults(messages, ({ output, exchangesFromEnd }) => {
      if (
        exchangesFromEnd > 2 &&
        output.type === 'text' &&
        output.value.length > 2_000
      ) {
        return {
          type: 'text',
          value: `${output.value.slice(0, 2_000)}\n...[truncated]`,
        };
      }
    });

    if ((usage.last?.inputTokens ?? 0) < 100_000) {
      return { messages: trimmed };
    }

    const { system, custom, older, recent } = splitMessages({
      messages: trimmed,
      keepRecentExchanges: 4,
      keepCurrentTurn: true,
    });
    if (older.length === 0) return { messages: trimmed };

    const { summary: previousSummary, messages: toSummarize } =
      extractSummary(older);
    const summaryResult = await generateText({
      model: __SUMMARY_MODEL__,
      instructions: 'Summarize the conversation concisely.',
      messages: [
        ...(previousSummary ? [previousSummary] : []),
        ...toSummarize,
        { role: 'user', content: 'Update the conversation summary.' },
      ],
    });
    usage.record(summaryResult.usage, { label: 'compaction' });

    const next = [
      ...system,
      ...custom,
      createSummaryMessage(summaryResult.text),
      ...recent,
    ];
    const checked = validateModelMessages({
      messages: next,
      previousMessages: messages,
    });
    if (!checked.valid) {
      throw new Error(checked.issues.map(i => i.message).join('; '));
    }

    return { messages: checked.messages };
  },
});
```

## 提示词缓存与 OpenAI 的 `store: true` {#prompt-caching-and-openai-store-true}

- **提示词缓存：** 在压缩前后，`tools` 与 `system`/`instructions` 的缓存保持预热状态（保持 `toolOrder` 稳定）。将 `older` 替换为摘要会使消息前缀失效一次，并将 `[summary, ...recent]` 确立为后续步骤的新缓存前缀。为避免每一步都破坏缓存，优先在大型工具结果到达时修剪它们（`exchangesFromEnd === 0`），或仅在跨越压缩阈值时进行修剪。
- **OpenAI Responses（`store: true`）：** 客户端执行的工具调用和结果以内联方式发送（而非作为 `item_reference`），因此 `mapToolResults` 能与 `store: true` 自然配合。保留在 `recent` 中的 assistant 消息仍保有 `itemId` 引用；`splitMessages` 将开头的 OpenAI `custom` 压缩条目保留在任何文本摘要之前。如果通过 `previousResponseId` 或 `conversation` 串联请求，切换到客户端压缩的历史记录时，请去掉 `previousResponseId`（或者使用 OpenAI 的服务端压缩）。

## 延伸阅读 {#ai-sdk-read-more}

- [推理](/zh-doc-ai-sdk/docs/ai-sdk-core/reasoning/)：了解如何通过顶层 reasoning 参数控制不同供应商的推理行为。
- [嵌入](/zh-doc-ai-sdk/docs/ai-sdk-core/embeddings/)：了解如何使用 AI SDK 对值进行嵌入。
- [重排序](/zh-doc-ai-sdk/docs/ai-sdk-core/reranking/)：了解如何使用 AI SDK 对文档进行重排序。
- [决策](/zh-doc-ai-sdk/docs/ai-sdk-core/decisions/)：根据共享 state 决定 Choice、Score 和 Boolean 问题的答案。
