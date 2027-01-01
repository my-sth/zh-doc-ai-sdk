---
title: "isLoopFinished"
slug: "docs/reference/ai-sdk-core/loop-finished"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/loop-finished"
sourceHash: "57f88d4da40c06012862b2f51cbafd4ca74ed17a918378d49613e1c2474e79b3"
---

创建一个永不触发的停止条件，让 Agent 循环运行直至自然结束（即模型停止调用工具）。

默认情况下，`ToolLoopAgent` 使用 `isStepCount(20)` 作为安全措施，防止失控循环造成过多的 API 调用和费用。如果你确信 Agent 会自然结束，或者不太担心费用，`isLoopFinished()` 可以移除该限制，让 Agent 持续运行，直到模型真正完成任务。

```ts
import { ToolLoopAgent, isLoopFinished } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    // your tools
  },
  stopWhen: isLoopFinished(),
});

const result = await agent.generate({
  prompt: 'Analyze this dataset and create a summary report',
});
```

## 导入 {#import}

```
import { isLoopFinished } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

此函数不接受任何参数。

### 返回值 {#returns}

一个始终返回 `false` 的 `StopCondition` 函数，意味着它永远不会触发停止条件。Agent 循环仅在满足自然终止条件时停止：

- 模型停止调用工具；或
- 调用了没有 `execute` 函数的工具；或
- 某次工具调用需要审批。

## 示例 {#examples}

### 基本用法 {#basic-usage}

让 Agent 持续运行直到完成：

```ts
import { ToolLoopAgent, isLoopFinished } from 'ai';

const agent = new ToolLoopAgent({
  model: yourModel,
  tools: yourTools,
  stopWhen: isLoopFinished(),
});
```

### 与其他条件组合 {#combining-with-other-conditions}

可以将 `isLoopFinished()` 与其他条件组合。由于 `isLoopFinished()` 永不触发，其他条件仍然有效：

```ts
import { ToolLoopAgent, isLoopFinished, hasToolCall } from 'ai';

const agent = new ToolLoopAgent({
  model: yourModel,
  tools: yourTools,
  stopWhen: [isLoopFinished(), hasToolCall('finalAnswer')],
});
```

实际上，在这种情境下这样做意义不大，因为可以直接省略 `isLoopFinished()`。

## 另请参阅 {#see-also}

- [`isStepCount()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/is-step-count/)
- [`hasToolCall()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/has-tool-call/)
- [`ToolLoopAgent`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool-loop-agent/)
