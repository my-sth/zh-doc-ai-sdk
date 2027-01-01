---
title: "子 Agent"
slug: "docs/agents/subagents"
original: "https://ai-sdk.dev/docs/agents/subagents"
sourceHash: "5e96b7be601b9eeefc4984b143a3ff4bf42b8a4071e314c79ed54ba698a2ac11"
---

子 Agent 是可由父 Agent 调用的 Agent。父 Agent 通过工具委托工作，子 Agent 自主执行，随后返回结果。

## 工作原理 {#how-it-works}

1. **定义子 Agent**，具有自己的模型、指令和工具。
2. **创建调用子 Agent 的工具**，供主 Agent 使用。
3. **子 Agent 在自己的上下文窗口中独立运行**。
4. **返回结果**（可选择将执行进度流式发送至 UI）。
5. 使用 `toModelOutput` 生成摘要，**控制模型可见的内容**。

## 何时使用子 Agent {#when-to-use-subagents}

子 Agent 会增加延迟和复杂度。只有收益超过成本时才使用：

| 适合使用子 Agent | 不适合使用子 Agent |
| --- | --- |
| 任务需要探索大量 token | 任务简单且明确 |
| 需要并行开展独立研究 | 顺序处理即可 |
| 上下文可能超出模型限制 | 上下文规模可控 |
| 希望按能力隔离工具访问权限 | 所有工具可以安全共存 |

## 为什么使用子 Agent？ {#why-use-subagents}

### 分担上下文密集型任务 {#offloading-context-heavy-tasks}

有些任务需要探索大量信息，例如读取文件、搜索代码库或研究主题。若直接在主 Agent 中执行，很快就会消耗大量上下文，使 Agent 随时间推移越来越难以保持连贯。

借助子 Agent，你可以：

- 启动一个专用 Agent，消耗数十万 token。
- 让它只返回聚焦于关键信息的摘要（例如 1,000 token）。
- 保持主 Agent 的上下文简洁、连贯。

子 Agent 承担繁重工作，主 Agent 则专注于编排。

### 并行处理独立工作 {#parallelizing-independent-work}

对于探索代码库之类的任务，可以派出多个子 Agent 同时研究不同区域。每个子 Agent 返回摘要，主 Agent 综合这些发现，而无需承担所有探索过程的上下文成本。

### 专业化编排 {#specialized-orchestration}

另一种较少见但同样合理的模式是让主 Agent 只负责编排，将工作交给不同类型的专业子 Agent。例如：

- 使用只读工具研究代码库的探索型子 Agent。
- 拥有文件编辑工具的编码型子 Agent。
- 拥有特定平台或 API 工具的集成型子 Agent。

这样的职责划分很清晰，不过，卸载上下文与并行处理是更常见的使用动机。

## 不使用流式输出的基础子 Agent {#basic-subagent-without-streaming}

最简单的子 Agent 模式不需要特殊机制：主 Agent 拥有一个工具，在其 `execute` 函数中调用另一个 Agent。

```ts
import { ToolLoopAgent, tool } from 'ai';
import { z } from 'zod';

// Define a subagent for research tasks
const researchSubagent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: `You are a research agent.
Summarize your findings in your final response.`,
  tools: {
    read: readFileTool, // defined elsewhere
    search: searchTool, // defined elsewhere
  },
});

// Create a tool that delegates to the subagent
const researchTool = tool({
  description: 'Research a topic or question in depth.',
  inputSchema: z.object({
    task: z.string().describe('The research task to complete'),
  }),
  execute: async ({ task }, { abortSignal }) => {
    const result = await researchSubagent.generate({
      prompt: task,
      abortSignal,
    });
    return result.text;
  },
});

// Main agent uses the research tool
const mainAgent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: 'You are a helpful assistant that can delegate research tasks.',
  tools: {
    research: researchTool,
  },
});
```

如果不需要在 UI 中展示子 Agent 的工作进度，这种方式就足够了。工具调用会等待子 Agent 完成，然后返回最终文本回复。

### 处理取消操作 {#handling-cancellation}

用户取消请求时，`abortSignal` 会传递给子 Agent。务必继续传递这个信号，以确保资源得到清理：

```ts
execute: async ({ task }, { abortSignal }) => {
  const result = await researchSubagent.generate({
    prompt: task,
    abortSignal, // Cancels subagent if main request is aborted
  });
  return result.text;
},
```

如果中止信号，子 Agent 会停止执行并抛出 `AbortError`。主 Agent 的工具执行失败，从而停止主循环。

为避免后续消息中出现工具调用不完整的错误，可以使用带 `ignoreIncompleteToolCalls` 选项的 `convertToModelMessages`：

```ts
import { convertToModelMessages } from 'ai';

const modelMessages = await convertToModelMessages(messages, {
  ignoreIncompleteToolCalls: true,
});
```

它会过滤掉没有对应结果的工具调用。更多内容见 [convertToModelMessages](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/convert-to-model-messages/) API 参考。

## 流式展示子 Agent 进度 {#streaming-subagent-progress}

如果希望在子 Agent 工作时展示逐步更新的进度，请使用[**初步工具结果**](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/#preliminary-tool-results)。此模式使用生成器函数向 UI 发送部分更新。

### 初步工具结果的工作方式 {#how-preliminary-tool-results-work}

将 `execute` 函数从普通函数改为异步生成器（`async function*`）。每个 `yield` 都会向前端发送一条初步结果：

```ts
execute: async function* ({ /* input */ }) {
  // ... do work ...
  yield partialResult;
  // ... do more work ...
  yield updatedResult;
}
```

### 构建完整消息 {#building-the-complete-message}

每次 `yield` 都会完全**替换**之前的输出（不是追加）。因此，你需要将子 Agent 的回复逐步累积为一条不断增长的完整消息。

`readUIMessageStream` 工具函数负责完成这项工作。它读取流中的每个数据块，构建一个不断增长的 `UIMessage`，其中包含截至当前已收到的所有部分：

```ts
import { readUIMessageStream, toUIMessageStream, tool } from 'ai';
import { z } from 'zod';

const researchTool = tool({
  description: 'Research a topic or question in depth.',
  inputSchema: z.object({
    task: z.string().describe('The research task to complete'),
  }),
  execute: async function* ({ task }, { abortSignal }) {
    // Start the subagent with streaming
    const result = await researchSubagent.stream({
      prompt: task,
      abortSignal,
    });

    // Each iteration yields a complete, accumulated UIMessage
    for await (const message of readUIMessageStream({
      stream: toUIMessageStream({ stream: result.stream }),
    })) {
      yield message;
    }
  },
});
```

每次产出的 `message` 都是完整的 `UIMessage`，其中包含子 Agent 到当前为止的全部部分（文本、工具调用、工具结果）。前端只需用每条新消息替换当前展示的内容。

## 控制模型可见的内容 {#controlling-what-the-model-sees}

子 Agent 的上下文管理优势体现在这里：包含子 Agent 全部工作的完整 `UIMessage` 被存入消息历史并呈现在 UI 中。与此同时，可以通过 `toModelOutput` 控制主 Agent 的模型实际看到的内容。

### 工作原理 {#how-it-works-1}

`toModelOutput` 函数将工具输出映射为发送给模型的 token：

```ts
const researchTool = tool({
  description: 'Research a topic or question in depth.',
  inputSchema: z.object({
    task: z.string().describe('The research task to complete'),
  }),
  execute: async function* ({ task }, { abortSignal }) {
    const result = await researchSubagent.stream({
      prompt: task,
      abortSignal,
    });

    for await (const message of readUIMessageStream({
      stream: toUIMessageStream({ stream: result.stream }),
    })) {
      yield message;
    }
  },
  toModelOutput: ({ output: message }) => {
    // Extract just the final text as a summary
    const lastTextPart = message?.parts.findLast(p => p.type === 'text');
    return {
      type: 'text',
      value: lastTextPart?.text ?? 'Task completed.',
    };
  },
});
```

采用这种配置后：

- **用户看到**：完整的子 Agent 执行过程，包括每次工具调用和所有中间步骤。
- **模型看到**：只有最终摘要文本。

子 Agent 在探索和推理中可能消耗 100,000 token，但主 Agent 只消耗摘要所需的 token。这样主 Agent 就能保持连贯和专注。

### 为子 Agent 编写摘要指令 {#write-subagent-instructions-for-summarization}

要让 `toModelOutput` 提取有用的摘要，子 Agent 必须生成摘要。请添加类似下面的明确指令：

```ts
const researchSubagent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: `You are a research agent. Complete the task autonomously.

IMPORTANT: When you have finished, write a clear summary of your findings as your final response.
This summary will be returned to the main agent, so include all relevant information.`,
  tools: {
    read: readFileTool,
    search: searchTool,
  },
});
```

如果没有这类指令，子 Agent 可能不会给出全面的摘要，只回复“Done”，导致 `toModelOutput` 无法提取有用信息。

## 在 UI 中渲染子 Agent（使用 useChat） {#rendering-subagents-in-the-ui-with-usechat}

若要展示流式执行进度，请检查工具部分的 `state` 与 `preliminary` 标志。

### 工具部分状态 {#tool-part-states}

| 状态 | 含义 |
| --- | --- |
| `input-streaming` | 正在生成工具输入 |
| `input-available` | 工具已准备好执行 |
| `output-available` | 工具已产生输出（检查 `preliminary`） |
| `output-error` | 工具执行失败 |

### 区分流式更新与执行完成 {#detecting-streaming-vs-complete}

```tsx
const hasOutput = part.state === 'output-available';
const isStreaming = hasOutput && part.preliminary === true;
const isComplete = hasOutput && !part.preliminary;
```

### 子 Agent 输出的类型安全 {#type-safety-for-subagent-output}

将类型与 Agent 一起导出，以便在 UI 组件中使用：

```ts title="lib/agents.ts"
import { ToolLoopAgent, InferAgentUIMessage } from 'ai';

export const mainAgent = new ToolLoopAgent({
  // ... configuration with researchTool
});

// Export the main agent message type for the chat UI
export type MainAgentMessage = InferAgentUIMessage<typeof mainAgent>;
```

### 渲染消息与子 Agent 输出 {#render-messages-and-subagent-output}

此示例使用前面定义的类型，同时渲染主 Agent 的消息和子 Agent 的流式输出：

```tsx
'use client';

import { useChat } from '@ai-sdk/react';
import type { MainAgentMessage } from '@/lib/agents';

export function Chat() {
  const { messages } = useChat<MainAgentMessage>();

  return (
    <div>
      {messages.map(message =>
        message.parts.map((part, i) => {
          switch (part.type) {
            case 'text':
              return <p key={i}>{part.text}</p>;
            case 'tool-research':
              return (
                <div>
                  {part.state !== 'input-streaming' && (
                    <div>Research: {part.input.task}</div>
                  )}
                  {part.state === 'output-available' && (
                    <div>
                      {part.output.parts.map((nestedPart, i) => {
                        switch (nestedPart.type) {
                          case 'text':
                            return <p key={i}>{nestedPart.text}</p>;
                          default:
                            return null;
                        }
                      })}
                    </div>
                  )}
                </div>
              );
            default:
              return null;
          }
        }),
      )}
    </div>
  );
}
```

## 注意事项 {#caveats}

### 子 Agent 内不支持工具审批 {#no-tool-approvals-in-subagents}

子 Agent 的工具不能使用 `toolApproval` 等审批流程（或已弃用的 `needsApproval`）。所有工具都必须自动执行，无需用户确认。

### 子 Agent 上下文相互隔离 {#subagent-context-is-isolated}

每次调用子 Agent 都会使用全新的上下文窗口。这是子 Agent 的关键优势之一：它们不会继承主 Agent 已积累的上下文，因此可以深入探索而不让主对话膨胀。

如果需要让子 Agent 访问对话历史，工具的 execute 函数中可以与 `abortSignal` 一样取得 `messages`：

```ts
execute: async ({ task }, { abortSignal, messages }) => {
  const result = await researchSubagent.generate({
    messages: [
      ...messages, // The main agent's conversation history
      { role: 'user', content: task }, // The specific task for this invocation
    ],
    abortSignal,
  });
  return result.text;
},
```

谨慎使用这一方式，因为传入完整历史会抵消上下文隔离的部分收益。

### 流式输出增加复杂度 {#streaming-adds-complexity}

基础模式（不使用流式输出）更容易实现和调试。仅在需要向 UI 展示实时进度时添加流式输出。

## 延伸阅读 {#ai-sdk-read-more}

- [持久性](/zh-doc-ai-sdk/docs/agents/durability/)：在故障、长时间等待和客户端断开连接时保留 Agent 执行进度。
- [WorkflowAgent](/zh-doc-ai-sdk/docs/agents/workflow-agent/)：使用 `@ai-sdk/workflow` 中的 WorkflowAgent 构建持久、可恢复的 Agent。
- [终端 UI](/zh-doc-ai-sdk/docs/agents/terminal-ui/)：在交互式终端 UI 中运行 AI SDK Agent。
- [聊天平台](/zh-doc-ai-sdk/docs/agents/chat-platforms/)：使用 Chat SDK 在 Slack、Microsoft Teams、Discord 等聊天平台运行 AI SDK Agent。
