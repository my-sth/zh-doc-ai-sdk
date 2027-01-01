---
title: "配置调用选项"
slug: "docs/agents/configuring-call-options"
original: "https://ai-sdk.dev/docs/agents/configuring-call-options"
sourceHash: "6615064a329cfd238ff2f92ecabc74471f6cc5cd56a78aaadfebd75c8084342a"
---

调用选项允许向 Agent 传递类型安全的结构化输入。使用它们可以根据每次具体请求，动态修改 Agent 的任意设置。

## 为什么使用调用选项？ {#why-use-call-options}

当需要 Agent 根据运行时输入改变行为时：

- **添加动态上下文**：将检索到的文档、用户偏好或会话数据注入提示词。
- **动态选择模型**：根据请求复杂程度选择更快或能力更强的模型。
- **按请求配置工具**：将用户位置传给搜索工具，或者调整工具的行为。
- **自定义供应商选项**：设置推理强度、temperature 或其他特定于供应商的设置。

如果没有调用选项，就需要创建多个 Agent，或在 Agent 外部处理配置逻辑。

## 工作原理 {#how-it-works}

通过三个步骤定义调用选项：

1. **定义 Schema**：使用 `callOptionsSchema` 指定所接受的输入。
2. **使用 `prepareCall` 配置**：根据这些输入修改 Agent 设置。
3. **在运行时传递选项**：调用 `generate()` 或 `stream()` 时提供选项。

## 基础示例 {#basic-example}

在运行时将用户上下文添加到 Agent 的提示词中：

```ts
import { ToolLoopAgent } from 'ai';
import { z } from 'zod';

const supportAgent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  callOptionsSchema: z.object({
    userId: z.string(),
    accountType: z.enum(['free', 'pro', 'enterprise']),
  }),
  instructions: 'You are a helpful customer support agent.',
  prepareCall: ({ options, ...settings }) => ({
    ...settings,
    instructions:
      settings.instructions +
      `\nUser context:
- Account type: ${options.accountType}
- User ID: ${options.userId}

Adjust your response based on the user's account level.`,
  }),
});

// Call the agent with specific user context
const result = await supportAgent.generate({
  prompt: 'How do I upgrade my account?',
  options: {
    userId: 'user_123',
    accountType: 'free',
  },
});
```

现在 `options` 参数是必填的，并且会接受类型检查。如果不提供它或传递了错误的类型，TypeScript 会报错。

## 修改 Agent 设置 {#modifying-agent-settings}

使用 `prepareCall` 修改任意 Agent 设置。返回的对象会替换调用设置，因此应通过展开运算符保留传入的设置，并仅覆盖想要更改的部分。

### 动态选择模型 {#dynamic-model-selection}

根据请求特征选择模型：

```ts
import { ToolLoopAgent } from 'ai';
import { z } from 'zod';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5", // Default model
  callOptionsSchema: z.object({
    complexity: z.enum(['simple', 'complex']),
  }),
  prepareCall: ({ options, ...settings }) => ({
    ...settings,
    model:
      options.complexity === 'simple'
        ? 'openai/gpt-6-luna'
        : 'openai/gpt-6-astra',
  }),
});

// Use faster model for simple queries
await agent.generate({
  prompt: 'What is 2+2?',
  options: { complexity: 'simple' },
});

// Use more capable model for complex reasoning
await agent.generate({
  prompt: 'Explain quantum entanglement',
  options: { complexity: 'complex' },
});
```

### 动态配置工具 {#dynamic-tool-configuration}

根据运行时输入配置工具：

```ts
import { openai } from '@ai-sdk/openai';
import { ToolLoopAgent } from 'ai';
import { z } from 'zod';

const newsAgent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  callOptionsSchema: z.object({
    userCity: z.string().optional(),
    userRegion: z.string().optional(),
  }),
  tools: {
    web_search: openai.tools.webSearch(),
  },
  prepareCall: ({ options, ...settings }) => ({
    ...settings,
    tools: {
      web_search: openai.tools.webSearch({
        searchContextSize: 'low',
        userLocation: {
          type: 'approximate',
          city: options.userCity,
          region: options.userRegion,
          country: 'US',
        },
      }),
    },
  }),
});

await newsAgent.generate({
  prompt: 'What are the top local news stories?',
  options: {
    userCity: 'San Francisco',
    userRegion: 'California',
  },
});
```

### 特定于供应商的选项 {#provider-specific-options}

动态配置供应商设置：

```ts
import { OpenAILanguageModelResponsesOptions } from '@ai-sdk/openai';
import { ToolLoopAgent } from 'ai';
import { z } from 'zod';

const agent = new ToolLoopAgent({
  model: 'openai/gpt-6-astra',
  callOptionsSchema: z.object({
    taskDifficulty: z.enum(['low', 'medium', 'high']),
  }),
  prepareCall: ({ options, ...settings }) => ({
    ...settings,
    providerOptions: {
      openai: {
        reasoningEffort: options.taskDifficulty,
      } satisfies OpenAILanguageModelResponsesOptions,
    },
  }),
});

await agent.generate({
  prompt: 'Analyze this complex scenario...',
  options: { taskDifficulty: 'high' },
});
```

## 高级模式 {#advanced-patterns}

### 检索增强生成（RAG） {#retrieval-augmented-generation-rag}

获取相关上下文并将其注入提示词：

```ts
import { ToolLoopAgent } from 'ai';
import { z } from 'zod';

const ragAgent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  callOptionsSchema: z.object({
    query: z.string(),
  }),
  prepareCall: async ({ options, ...settings }) => {
    // Fetch relevant documents (this can be async)
    const documents = await vectorSearch(options.query);

    return {
      ...settings,
      instructions: `Answer questions using the following context:

${documents.map(doc => doc.content).join('\n\n')}`,
    };
  },
});

await ragAgent.generate({
  prompt: 'What is our refund policy?',
  options: { query: 'refund policy' },
});
```

`prepareCall` 可以是异步函数，因此可以在配置 Agent 之前获取数据。

### 组合多项修改 {#combining-multiple-modifications}

同时修改多个设置：

```ts
import { ToolLoopAgent } from 'ai';
import { z } from 'zod';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  callOptionsSchema: z.object({
    userRole: z.enum(['admin', 'user']),
    urgency: z.enum(['low', 'high']),
  }),
  tools: {
    readDatabase: readDatabaseTool,
    writeDatabase: writeDatabaseTool,
  },
  prepareCall: ({ options, ...settings }) => ({
    ...settings,
    // Upgrade model for urgent requests
    model: options.urgency === 'high' ? "anthropic/claude-sonnet-5.5" : settings.model,
    // Limit tools based on user role
    activeTools:
      options.userRole === 'admin'
        ? ['readDatabase', 'writeDatabase']
        : ['readDatabase'],
    // Adjust instructions
    instructions: `You are a ${options.userRole} assistant.
${options.userRole === 'admin' ? 'You have full database access.' : 'You have read-only access.'}`,
  }),
});

await agent.generate({
  prompt: 'Update the user record',
  options: {
    userRole: 'admin',
    urgency: 'high',
  },
});
```

## 与 createAgentUIStreamResponse 一起使用 {#using-with-createagentuistreamresponse}

通过 API 路由向 Agent 传递调用选项：

```ts title="app/api/chat/route.ts"
import { createAgentUIStreamResponse } from 'ai';
import { myAgent } from '@/ai/agents/my-agent';

export async function POST(request: Request) {
  const { messages, userId, accountType } = await request.json();

  return createAgentUIStreamResponse({
    agent: myAgent,
    messages,
    options: {
      userId,
      accountType,
    },
  });
}
```

## 后续步骤 {#next-steps}

- 了解[循环控制](/zh-doc-ai-sdk/docs/agents/loop-control/)，进行执行管理。
- 探索[工作流模式](/zh-doc-ai-sdk/docs/agents/workflows/)，处理复杂的多步骤流程。
