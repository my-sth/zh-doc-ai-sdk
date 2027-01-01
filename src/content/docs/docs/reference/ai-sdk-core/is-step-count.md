---
title: "isStepCount"
slug: "docs/reference/ai-sdk-core/is-step-count"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/is-step-count"
sourceHash: "ed67c91948061c0ccc005e3a4ac2784aeb89f244d25f3eb393576a91c3839224"
---

创建一个停止条件，当已完成的步骤数等于指定数量时触发停止。

此函数与 `generateText` 和 `streamText` 的 `stopWhen` 配合使用，根据已经执行的步骤数控制工具调用循环何时停止。

```ts
import { generateText, isStepCount } from 'ai';

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    // your tools
  },
  // Stop after 5 steps
  stopWhen: isStepCount(5),
});
```

## 导入 {#import}

```
import { isStepCount } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `stepCount` (`number`)：触发停止条件所需的已完成步骤数。

### 返回值 {#returns}

一个 `StopCondition` 函数，当已完成的步骤数等于指定数量时返回 `true`。该函数可用于 `generateText` 和 `streamText` 的 `stopWhen` 参数。

## 示例 {#examples}

### 基本用法 {#basic-usage}

执行 3 个步骤后停止：

```ts
import { generateText, isStepCount } from 'ai';

const result = await generateText({
  model: yourModel,
  tools: yourTools,
  stopWhen: isStepCount(3),
});
```

### 与其他条件组合 {#combining-with-other-conditions}

可以在数组中组合多个停止条件：

```ts
import { generateText, isStepCount, hasToolCall } from 'ai';

const result = await generateText({
  model: yourModel,
  tools: yourTools,
  // Stop after 10 steps OR when finalAnswer tool is called
  stopWhen: [isStepCount(10), hasToolCall('finalAnswer')],
});
```

## 另请参阅 {#see-also}

- [`hasToolCall()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/has-tool-call/)
- [`generateText()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/)
- [`streamText()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/)
