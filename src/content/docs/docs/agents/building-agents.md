---
title: "构建 Agent"
slug: "docs/agents/building-agents"
original: "https://ai-sdk.dev/docs/agents/building-agents"
sourceHash: "1aa9c1f3ccae336e7dcfd07aeb20860fc5e04f560a817914e207763fac450373"
---

ToolLoopAgent 提供了一种结构化方式，将 LLM 配置、工具和行为封装成可复用的构件。它为你管理 Agent 循环，使 LLM 可以依次多次调用工具来完成复杂任务。只需定义一次 Agent，就能在整个应用中使用。

## 为什么使用 ToolLoopAgent 类？ {#why-use-the-toolloopagent-class}

构建 AI 应用时，你经常需要：

- **复用配置**：应用的不同部分使用相同的模型设置、工具和提示词。
- **保持一致性**：确保整个代码库中的行为和能力一致。
- **简化 API 路由**：减少端点中的样板代码。
- **类型安全**：为 Agent 的工具和输出提供完整的 TypeScript 支持。

ToolLoopAgent 类提供了一个集中定义 Agent 行为的位置。

## 创建 Agent {#creating-an-agent}

使用所需的配置实例化 ToolLoopAgent 类，即可定义 Agent：

```ts
import { ToolLoopAgent } from 'ai';

const myAgent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: 'You are a helpful assistant.',
  tools: {
    // Your tools here
  },
});
```

## 配置选项 {#configuration-options}

ToolLoopAgent 接受与 `generateText` 和 `streamText` 相同的全部设置。可以配置以下内容：

### 模型与系统指令 {#model-and-system-instructions}

```ts
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: 'You are an expert software engineer.',
});
```

### 工具 {#tools}

提供 Agent 可以用来完成任务的工具：

```ts
import { ToolLoopAgent, tool } from 'ai';
import { z } from 'zod';

const codeAgent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    runCode: tool({
      description: 'Execute Python code',
      inputSchema: z.object({
        code: z.string(),
      }),
      execute: async ({ code }) => {
        // Execute code and return result
        return { output: 'Code executed successfully' };
      },
    }),
  },
});
```

### 上下文与 Agent 状态 {#context-and-agent-state}

使用 `runtimeContext` 作为 Agent 共享的运行时状态。它贯穿 Agent 循环，可在 `prepareStep`、生命周期回调和最终结果中访问。如果工具需要凭证、限定范围的权限或默认设置等服务端值，通过 `toolsContext` 传入，并在工具的 `contextSchema` 中声明这些值。

在 `ToolLoopAgent` 构造函数中设置 `runtimeContext` 与 `toolsContext`。

```ts
import { ToolLoopAgent, tool } from 'ai';
import { z } from 'zod';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    searchTickets: tool({
      description: 'Search support tickets',
      inputSchema: z.object({
        query: z.string(),
      }),
      contextSchema: z.object({
        apiKey: z.string(),
        accountId: z.string(),
      }),
      execute: async ({ query }, { context }) =>
        searchTickets(query, context.accountId, context.apiKey),
    }),
  },
  runtimeContext: {
    requestId: 'req_abc',
    escalated: false,
  },
  toolsContext: {
    searchTickets: {
      apiKey: process.env.SUPPORT_API_KEY!,
      accountId: 'acct_123',
    },
  },
  prepareStep: async ({ runtimeContext }) => {
    if (runtimeContext.escalated) {
      return { temperature: 0.1 };
    }

    return {};
  },
});

const result = await agent.generate({
  prompt: 'Find open billing tickets for this account.',
});
```

对于每次调用都会变化的上下文，请使用 `callOptionsSchema` 和 `prepareCall`。参阅[配置调用选项](/zh-doc-ai-sdk/docs/agents/configuring-call-options/)。

`prepareStep` 返回的模型调用设置（例如 `temperature`）只对当前步骤生效。后续步骤会使用 Agent 的顶层设置，除非再次返回覆盖值。

完整模型，包括敏感上下文的过滤与各个上下文值的可用位置，请参阅[运行时与工具上下文](/zh-doc-ai-sdk/docs/ai-sdk-core/runtime-and-tool-context/)。

### 使用实验性沙箱的工具 {#tools-that-use-experimental-sandboxes}

当 Agent 工具需要命令或代码执行环境时，传入 `experimental_sandbox`。实验性沙箱是每次调用单独传递的值，因此可以提供给 `generate()`、`stream()` 或调用 Agent 的 UI 流辅助函数。

```ts {13,19-23,31}
const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: 'You are a coding assistant. Use the shell tool when needed.',
  tools: {
    shell: tool({
      description: 'Execute shell commands in the experimental sandbox.',
      inputSchema: z.object({
        command: z.string(),
        workingDirectory: z.string().optional(),
      }),
      execute: async (
        { command, workingDirectory },
        { abortSignal, experimental_sandbox },
      ) => {
        if (!experimental_sandbox) {
          throw new Error('Experimental sandbox is not available');
        }

        return experimental_sandbox.run({
          command,
          workingDirectory,
          abortSignal,
        });
      },
    }),
  },
});

const result = await agent.generate({
  prompt: `Run the tests.\n\nSandbox:\n${experimental_sandbox.description}`,
  experimental_sandbox,
});
```

实验性沙箱的描述不会自动添加到模型提示词中。当模型需要了解环境详情时，应将其包含在提示词或指令中。传入实验性沙箱并不意味着工具本身会在沙箱中运行；工具必须显式将操作委托给实验性沙箱。更多详情请参阅[工具调用中的实验性沙箱章节](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/#experimental-sandbox)。

也可以要求工具执行前先获得审批。在 `ToolLoopAgent` 上使用 `toolApproval` 配置审批：

```ts
const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    runCode: tool({
      description: 'Execute Python code',
      inputSchema: z.object({
        code: z.string(),
      }),
      execute: async ({ code }) => ({ output: code }),
    }),
  },
  toolApproval: {
    runCode: 'user-approval',
  },
});
```

有关手动审批、自动批准与拒绝、动态策略函数以及 `useChat` 集成，请参阅[工具审批](/zh-doc-ai-sdk/docs/agents/tool-approvals/)。

### 循环控制 {#loop-control}

默认情况下，Agent 最多运行 20 个步骤（`stopWhen: isStepCount(20)`）。在每个步骤中，模型生成文本或调用工具。如果生成文本，Agent 就会完成；如果调用工具，AI SDK 就会执行该工具。

可以采用不同的 `stopWhen` 配置允许更多步骤。每次工具执行结束后，Agent 会触发一次新的生成，模型可以调用另一个工具或生成文本：

```ts
import { ToolLoopAgent, isStepCount } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  stopWhen: isStepCount(50), // Increase default from 20 to 50.
});
```

每个步骤对应一次生成（结果为文本或工具调用）。循环持续进行，直到：

- 返回工具调用之外的结束原因，或者
- 被调用的工具没有 execute 函数，或者
- 工具调用需要审批，或者
- 满足停止条件。

可以组合多个条件：

```ts
import { ToolLoopAgent, isStepCount } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  stopWhen: [
    isStepCount(20), // Maximum 20 steps
    yourCustomCondition(), // Custom logic for when to stop
  ],
});
```

进一步了解[循环控制与停止条件](/zh-doc-ai-sdk/docs/agents/loop-control/)。

### 工具选择 {#tool-choice}

控制 Agent 如何使用工具：

```ts
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    // your tools here
  },
  toolChoice: 'required', // Force tool use
  // or toolChoice: 'none' to disable tools
  // or toolChoice: 'auto' (default) to let the model decide
});
```

也可以强制使用某个特定工具：

```ts
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    weather: weatherTool,
    cityAttractions: attractionsTool,
  },
  toolChoice: {
    type: 'tool',
    toolName: 'weather', // Force the weather tool to be used
  },
});
```

### 结构化输出 {#structured-output}

定义结构化输出的 Schema：

```ts
import { ToolLoopAgent, Output } from 'ai';
import { z } from 'zod';

const analysisAgent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  output: Output.object({
    schema: z.object({
      sentiment: z.enum(['positive', 'neutral', 'negative']),
      summary: z.string(),
      keyPoints: z.array(z.string()),
    }),
  }),
});

const { output } = await analysisAgent.generate({
  prompt: 'Analyze customer feedback from the last quarter',
});
```

## 使用系统指令定义 Agent 行为 {#define-agent-behavior-with-system-instructions}

系统指令定义 Agent 的行为、个性和约束。它们为所有交互建立上下文，指导 Agent 如何响应用户查询并使用工具。

### 基础系统指令 {#basic-system-instructions}

设定 Agent 的角色与专业领域：

```ts
const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions:
    'You are an expert data analyst. You provide clear insights from complex data.',
});
```

### 详细的行为指令 {#detailed-behavioral-instructions}

为 Agent 行为提供具体指引：

```ts
const codeReviewAgent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: `You are a senior software engineer conducting code reviews.

  Your approach:
  - Focus on security vulnerabilities first
  - Identify performance bottlenecks
  - Suggest improvements for readability and maintainability
  - Be constructive and educational in your feedback
  - Always explain why something is an issue and how to fix it`,
});
```

### 限制 Agent 行为 {#constrain-agent-behavior}

设定边界并确保行为一致：

```ts
const customerSupportAgent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: `You are a customer support specialist for an e-commerce platform.

  Rules:
  - Never make promises about refunds without checking the policy
  - Always be empathetic and professional
  - If you don't know something, say so and offer to escalate
  - Keep responses concise and actionable
  - Never share internal company information`,
  tools: {
    checkOrderStatus,
    lookupPolicy,
    createTicket,
  },
});
```

### 工具使用指令 {#tool-usage-instructions}

指导 Agent 如何使用可用工具：

```ts
const researchAgent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: `You are a research assistant with access to search and document tools.

  When researching:
  1. Always start with a broad search to understand the topic
  2. Use document analysis for detailed information
  3. Cross-reference multiple sources before drawing conclusions
  4. Cite your sources when presenting information
  5. If information conflicts, present both viewpoints`,
  tools: {
    webSearch,
    analyzeDocument,
    extractQuotes,
  },
});
```

### 格式与风格指令 {#format-and-style-instructions}

控制输出格式和沟通风格：

```ts
const technicalWriterAgent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: `You are a technical documentation writer.

  Writing style:
  - Use clear, simple language
  - Avoid jargon unless necessary
  - Structure information with headers and bullet points
  - Include code examples where relevant
  - Write in second person ("you" instead of "the user")

  Always format responses in Markdown.`,
});
```

## 使用 Agent {#using-an-agent}

定义好 Agent 后，可以通过三种方式使用它：

### 生成文本 {#generate-text}

使用 `generate()` 进行一次性文本生成：

```ts
const result = await myAgent.generate({
  prompt: 'What is the weather like?',
});

console.log(result.text);
```

### 流式生成文本 {#stream-text}

使用 `stream()` 实现流式回复：

```ts
const result = await myAgent.stream({
  prompt: 'Tell me a story',
});

for await (const chunk of result.textStream) {
  console.log(chunk);
}
```

### 响应 UI 消息 {#respond-to-ui-messages}

使用 `createAgentUIStreamResponse()` 为客户端应用创建 API 响应：

```ts
// In your API route (e.g., app/api/chat/route.ts)
import { createAgentUIStreamResponse } from 'ai';

export async function POST(request: Request) {
  const { messages } = await request.json();

  return createAgentUIStreamResponse({
    agent: myAgent,
    uiMessages: messages,
  });
}
```

### 生命周期回调 {#lifecycle-callbacks}

Agent 提供了生命周期回调，你可以在 Agent 执行的各个阶段接入自定义逻辑。这对于日志记录、可观测性、调试和自定义遥测非常有用。

```ts
const result = await myAgent.generate({
  prompt: 'Research and summarize the latest AI trends',

  onStart({ modelId }) {
    console.log('Agent started', { modelId });
  },

  onStepStart({ stepNumber, modelId }) {
    console.log(`Step ${stepNumber} starting`, { modelId });
  },

  onToolExecutionStart({ toolCall }) {
    console.log(`Tool call starting: ${toolCall.toolName}`);
  },

  onToolExecutionEnd({ toolCall, toolExecutionMs, toolOutput }) {
    console.log(
      `Tool call finished: ${toolCall.toolName} (${toolExecutionMs}ms)`,
      {
        success: toolOutput.type === 'tool-result',
      },
    );
  },

  onStepEnd({ stepNumber, usage, performance, finishReason, toolCalls }) {
    console.log(`Step ${stepNumber} completed:`, {
      inputTokens: usage.inputTokens,
      outputTokens: usage.outputTokens,
      outputTokensPerSecond: performance.effectiveOutputTokensPerSecond,
      stepTimeMs: performance.stepTimeMs,
      finishReason,
      toolsUsed: toolCalls?.map(tc => tc.toolName),
    });
  },

  onEnd({ usage, steps }) {
    console.log('Agent finished:', {
      totalSteps: steps.length,
      totalTokens: usage.totalTokens,
    });
  },
});
```

可使用的生命周期回调如下：

- **`onStart`**：Agent 操作开始时调用一次，发生在任何 LLM 调用之前。接收模型信息、消息、设置及 `runtimeContext`。
- **`onStepStart`**：在每个步骤（LLM 调用）开始前调用。接收步骤序号、模型、即将发送的消息、工具和之前的步骤。
- **`onToolExecutionStart`**：在工具的 `execute` 函数执行前立即调用。接收工具调用对象、消息和 `toolContext`。
- **`onToolExecutionEnd`**：工具的 `execute` 函数完成或发生错误后立即调用。接收工具调用、`toolExecutionMs` 和一个可辨识联合类型的 `toolOutput`（带有 `output` 的 `type: 'tool-result'`，或带有 `error` 的 `type: 'tool-error'`）。
- **`onStepEnd`**：每个步骤结束后调用。接收步骤结果，包括用量、性能、结束原因和工具调用。
- **`onEnd`**：全部步骤结束且响应完整时调用。接收所有步骤的结果、总用量和 `runtimeContext`。

完整的事件数据参考请参阅[生命周期回调](/zh-doc-ai-sdk/docs/ai-sdk-core/lifecycle-callbacks/)。`ToolLoopAgent` 对 `onStart`、`onStepStart`、`onToolExecutionStart`、`onToolExecutionEnd`、`onStepEnd` 和 `onEnd` 使用同一套生成生命周期事件类型。

#### 构造函数回调与方法调用回调 {#constructor-vs-method-callbacks}

所有生命周期回调均可在构造函数中定义，实现 Agent 级别的追踪，也可在 `generate()` / `stream()` 调用时定义，实现单次调用的追踪，或者两者同时定义。如果同时提供两者，两个回调都会调用（先调用构造函数回调，再调用方法回调）：

```ts
const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  onStepEnd: async ({ stepNumber, usage }) => {
    // Agent-wide logging
    console.log(`Agent step ${stepNumber}:`, usage.totalTokens);
  },
});

// Method-level callback runs after constructor callback
const result = await agent.generate({
  prompt: 'Hello',
  onStepEnd: async ({ stepNumber, usage }) => {
    // Per-call tracking (e.g., for billing)
    await trackUsage(stepNumber, usage);
  },
});
```

## 端到端类型安全 {#end-to-end-type-safety}

可以推断 Agent 的 `UIMessage` 类型：

```ts
import { ToolLoopAgent, InferAgentUIMessage } from 'ai';

const myAgent = new ToolLoopAgent({
  // ... configuration
});

// Infer the UIMessage type for UI components or persistence
export type MyAgentUIMessage = InferAgentUIMessage<typeof myAgent>;
```

在客户端组件中，将这个类型与 `useChat` 配合使用：

```tsx title="components/chat.tsx"
'use client';

import { useChat } from '@ai-sdk/react';
import type { MyAgentUIMessage } from '@/agent/my-agent';

export function Chat() {
  const { messages } = useChat<MyAgentUIMessage>();
  // Full type safety for your messages and tools
}
```

## 后续步骤 {#next-steps}

现在你已经了解如何构建 Agent，接下来可以：

- 探索[工作流模式](/zh-doc-ai-sdk/docs/agents/workflows/)，了解使用 Core 函数的结构化模式。
- 学习[循环控制](/zh-doc-ai-sdk/docs/agents/loop-control/)，进行高级执行控制。
- 查看[手动循环示例](https://ai-sdk.dev/cookbook/node/manual-agent-loop)，实现自定义工作流。
