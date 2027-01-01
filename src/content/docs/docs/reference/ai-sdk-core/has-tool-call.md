---
title: "hasToolCall"
slug: "docs/reference/ai-sdk-core/has-tool-call"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/has-tool-call"
sourceHash: "d9a1a9b9bbd9282fa2a1a16c25ae3882e36a88c29e4efcf2ce2d6c779963cdc4"
---

创建一个停止条件：当最近一步调用了任意指定的工具时，停止执行。

此函数与 `generateText` 和 `streamText` 中的 `stopWhen` 配合使用，根据是否调用了指定工具之一，控制工具调用循环何时停止。

```ts
import { generateText, hasToolCall } from 'ai';

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    weather: weatherTool,
    finalAnswer: finalAnswerTool,
  },
  // Stop when the finalAnswer tool is called
  stopWhen: hasToolCall('finalAnswer'),
});
```

## 导入 {#import}

```
import { hasToolCall } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `...toolNames` (`string[]`): 一个或多个工具名称。当最近一步调用了其中任意一个工具时，停止条件就会触发。

### 返回值 {#returns}

一个 `StopCondition` 函数，当最近一步调用了任意指定的工具时，返回 `true`。该函数可以与 `generateText` 和 `streamText` 中的 `stopWhen` 参数配合使用。

## 示例 {#examples}

### 基本用法 {#basic-usage}

当特定工具被调用时停止：

```ts
import { generateText, hasToolCall } from 'ai';

const result = await generateText({
  model: yourModel,
  tools: {
    submitAnswer: submitAnswerTool,
    search: searchTool,
  },
  stopWhen: hasToolCall('submitAnswer'),
});
```

### 匹配多个工具 {#match-multiple-tools}

当最近一步调用了多个指定工具中的任意一个时停止：

```ts
import { generateText, hasToolCall } from 'ai';

const result = await generateText({
  model: yourModel,
  tools: {
    weather: weatherTool,
    search: searchTool,
    finalAnswer: finalAnswerTool,
  },
  stopWhen: hasToolCall('weather', 'finalAnswer'),
});
```

### 与其他条件组合 {#combining-with-other-conditions}

可以在数组中组合多个停止条件：

```ts
import { generateText, hasToolCall, isStepCount } from 'ai';

const result = await generateText({
  model: yourModel,
  tools: {
    weather: weatherTool,
    search: searchTool,
    finalAnswer: finalAnswerTool,
  },
  // Stop when weather tool is called OR finalAnswer is called OR after 5 steps
  stopWhen: [
    hasToolCall('weather'),
    hasToolCall('finalAnswer'),
    isStepCount(5),
  ],
});
```

### Agent 模式 {#agent-pattern}

这种常见模式用于让 Agent 持续运行，直到给出最终答案：

```ts
import { generateText, hasToolCall } from 'ai';

const result = await generateText({
  model: yourModel,
  tools: {
    search: searchTool,
    calculate: calculateTool,
    finalAnswer: {
      description: 'Provide the final answer to the user',
      inputSchema: z.object({
        answer: z.string(),
      }),
      execute: async ({ answer }) => answer,
    },
  },
  stopWhen: hasToolCall('finalAnswer'),
});
```

## 另请参阅 {#see-also}

- [`isStepCount()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/is-step-count/)
- [`generateText()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/)
- [`streamText()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/)
