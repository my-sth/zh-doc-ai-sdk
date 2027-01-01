---
title: "存储消息时提示词缓存未命中"
slug: "docs/troubleshooting/prompt-cache-misses-with-stored-messages"
original: "https://ai-sdk.dev/docs/troubleshooting/prompt-cache-misses-with-stored-messages"
sourceHash: "8a88da5d1ce3dc3a2b54994a34eca0aa737a0522cfa5f58dd9357700d5791996"
---

## 问题 {#issue}

应用将每一轮对话的消息存储在数据库中，并在下一轮加载为历史记录。提示词缓存可以在一轮对话的步骤之间正常工作，但上一轮包含工具调用时，下一轮的第一次请求从缓存读取的 Token 数比预期少。

可以在 `usage.inputTokenDetails.cacheReadTokens` 中查看此现象。不会抛出错误。

## 原因 {#cause}

OpenAI 和 Anthropic 等供应商仅在请求的开头部分与先前请求完全相同时，才会读取提示词缓存。当相同数据以不同文本发送时，从第一个差异处开始就无法命中缓存。

工具调用输入和 JSON 工具结果都是对象，某些存储系统不会保留对象键的顺序：

- Postgres 的 `jsonb` 不保留对象键的顺序（[PostgreSQL 文档](https://www.postgresql.org/docs/current/datatype-json.html)）。
- DynamoDB map 是一种无序的名称-值对集合（[DynamoDB 文档](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.NamingRulesDataTypes.html#HowItWorks.DataTypes.Document.Map)）。

通过这种存储系统写入再读出后，工具调用或工具结果中的键可能以另一种顺序返回。AI SDK 按你传入消息所具有的键顺序发送消息，因此请求文本发生变化。例如，对于发送到 OpenAI Responses API 的请求：

```text
turn 1: "arguments":"{\"query\":\"stackable mugs\",\"limit\":2}"
turn 2: "arguments":"{\"limit\":2,\"query\":\"stackable mugs\"}"
```

从数据角度来看，消息是相等的，因此很难发现这一问题：比较消息时看不出差异，多数追踪工具也会将它们显示为相等。

## 解决方案 {#solution}

### 1. 使用保留键顺序的类型存储消息 {#store-messages-in-a-type-that-keeps-the-key-order}

使用能够按写入时的形式存储 JSON 文本的列类型或属性类型。在 Postgres 中，使用 `json` 或 `text` 而非 `jsonb`。在 DynamoDB 中，将序列化后的消息存储为字符串而不是 map。

这是首选方案，因为模型能看到原始键顺序下的工具调用和结果。

在 Postgres 中，你仍然可以使用 `jsonb` 为消息建立索引和进行查询。例如，如果 `messages.body` 是 `json` 类型的列，为 `body::jsonb` 创建[表达式索引](https://www.postgresql.org/docs/current/indexes-expressional.html)：

```sql
CREATE INDEX messages_body_idx ON messages USING gin ((body::jsonb));

SELECT body FROM messages WHERE body::jsonb @> '{"role":"tool"}';
```

在过滤条件中使用类型转换，并在加载对话时读取原始 `body` 列。将现有的 `jsonb` 值重新转换为 `json` 并不能恢复原始键顺序。

### 2. 在发送请求前对键排序 {#sort-the-keys-before-the-request-is-sent}

如果不能改变消息存储方式，可以在[语言模型中间件](/zh-doc-ai-sdk/docs/ai-sdk-core/middleware/)中对键进行排序。对每个请求应用该处理，包括首次将工具调用或结果发送回模型时。

对工具调用输入排序可能改变得到的回答。模型可能复制此前调用的顺序，并在[完成 `steps` 之前就写入 `result`](https://github.com/vercel/ai/issues/25698#issuecomment-7360200729)。即使使用 `strict: true`，[一位 Anthropic 用户报告过字段值不正确的问题](https://github.com/vercel/ai/issues/25698#issuecomment-7426888762)，当时历史记录中的键顺序与 Schema 不一致。

对输入排序也可能降低同一轮对话各个步骤间的缓存命中率。[OpenAI 可以在模型生成工具调用时缓存它](https://github.com/vercel/ai/issues/25698#issuecomment-7355683577)。如果下一步骤以不同的顺序将参数发回，OpenAI 无法复用那些已缓存的 Token。

下面的示例同时对工具调用输入和 JSON 工具结果排序。如果已保留工具调用输入的顺序，省略 `message.role === 'assistant'` 代码块即可，仅对结果排序。如果输入键的顺序也发生变化，只对结果排序无法防止缓存未命中。

```ts title="sort-tool-json-keys-middleware.ts"
import type { LanguageModelMiddleware } from 'ai';

function sortKeys<T>(value: T): T {
  if (Array.isArray(value)) {
    return value.map(sortKeys) as T;
  }

  if (value === null || typeof value !== 'object') {
    return value;
  }

  return Object.fromEntries(
    Object.keys(value)
      .sort()
      .map(key => [key, sortKeys((value as Record<string, unknown>)[key])]),
  ) as T;
}

export function sortToolJsonKeysMiddleware(): LanguageModelMiddleware {
  return {
    specificationVersion: 'v4',
    transformParams: async ({ params }) => ({
      ...params,
      prompt: params.prompt.map(message => {
        if (message.role === 'assistant') {
          return {
            ...message,
            content: message.content.map(part =>
              part.type === 'tool-call' && typeof part.input === 'object'
                ? { ...part, input: sortKeys(part.input) }
                : part,
            ),
          };
        }

        if (message.role === 'tool') {
          return {
            ...message,
            content: message.content.map(part =>
              part.type === 'tool-result' &&
              (part.output.type === 'json' || part.output.type === 'error-json')
                ? {
                    ...part,
                    output: {
                      ...part.output,
                      value: sortKeys(part.output.value),
                    },
                  }
                : part,
            ),
          };
        }

        return message;
      }),
    }),
  };
}
```

使用该中间件包裹模型：

```ts
import { openai } from '@ai-sdk/openai';
import { wrapLanguageModel } from 'ai';
import { sortToolJsonKeysMiddleware } from './sort-tool-json-keys-middleware';

const model = wrapLanguageModel({
  model: openai('gpt-6-luna'),
  middleware: sortToolJsonKeysMiddleware(),
});
```

如果在进行中的对话里添加该中间件，则第一次请求可能会在键顺序变化的位置发生缓存未命中。

## 查找提示词发生变化的位置 {#finding-where-the-prompt-changes}

要确认键顺序是导致问题的原因，请比较上一轮对话的最后一次请求和下一轮对话的第一次请求。`include` 选项会将每个步骤的请求体保留在结果中：

```ts
import { generateText, stepCountIs } from 'ai';

const result = await generateText({
  model,
  tools,
  messages,
  stopWhen: stepCountIs(5),
  include: { requestBody: true },
});

// the first and the last request that this turn sent to the provider
const firstRequestBody = result.steps[0]?.request.body;
const lastRequestBody = result.steps.at(-1)?.request.body;
```

将 `lastRequestBody` 保留到下一轮，并与该轮的 `firstRequestBody` 进行比较：

```ts
// Returns the text around the first character where two request bodies differ.
function firstDifference(previous: unknown, next: unknown) {
  const a = JSON.stringify(previous) ?? '';
  const b = JSON.stringify(next) ?? '';

  let index = 0;
  while (index < a.length && a[index] === b[index]) {
    index++;
  }

  return {
    previous: a.slice(Math.max(0, index - 40), index + 60),
    next: b.slice(Math.max(0, index - 40), index + 60),
  };
}

console.log(firstDifference(lastRequestBodyOfPreviousTurn, firstRequestBody));
```

历史记录保持完整时，两个请求体的第一个差异出现在新一轮消息开始的位置。如果键顺序发生变化，第一个差异则会出现在上一轮的工具调用或工具结果内部，如上面的示例所示。

## 进一步了解 {#learn-more}

[GitHub Issue #25698](https://github.com/vercel/ai/issues/25698) 讨论了这个行为和键排序的取舍，其中包含可运行的复现示例。
