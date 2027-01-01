---
title: "记忆"
slug: "docs/agents/memory"
original: "https://ai-sdk.dev/docs/agents/memory"
sourceHash: "c31e9c221e4f7c88a5c3b2dd45a59362a93f0525ef6a045d648677db216c1524"
---

记忆让 Agent 能够保存信息，并在之后回忆这些信息。没有记忆时，每次对话都会从零开始；有了记忆，Agent 就能随时间积累上下文，回顾先前的交互，并适应用户。

## 三种方案 {#three-approaches}

使用 AI SDK 可通过三种方式为 Agent 添加记忆，各有取舍：

| 方案 | 实现成本 | 灵活性 | 供应商锁定 |
| --- | --- | --- | --- |
| [供应商定义的工具](#provider-defined-tools) | 低 | 中 | 是 |
| [记忆供应商](#memory-providers) | 低 | 低 | 取决于记忆供应商 |
| [自定义工具](#custom-tool) | 高 | 高 | 否 |

## 供应商定义的工具 {#provider-defined-tools}

[供应商定义的工具](/zh-doc-ai-sdk/docs/foundations/tools/#types-of-tools)由模型供应商指定工具的 `inputSchema` 和 `description`，由你提供 `execute` 函数。模型经过了使用这些工具的训练，因此表现可能优于自定义工具。

### Anthropic 记忆工具 {#anthropic-memory-tool}

[Anthropic Memory Tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) 为 Claude 提供了管理 `/memories` 目录的结构化接口。Claude 在开始任务之前读取记忆，在工作时创建和更新文件，并在后续对话中引用这些文件。

```ts
import { anthropic } from '@ai-sdk/anthropic';
import { ToolLoopAgent } from 'ai';

const memory = anthropic.tools.memory_20250818({
  execute: async action => {
    // `action` contains `command`, `path`, and other fields
    // depending on the command (view, create, str_replace,
    // insert, delete, rename).
    // Implement your storage backend here.
    // Return the result as a string.
  },
});

const agent = new ToolLoopAgent({
  model: 'anthropic/claude-haiku-5.5',
  tools: { memory },
});

const result = await agent.generate({
  prompt: 'Remember that my favorite editor is Neovim',
});
```

工具接收结构化命令（`view`、`create`、`str_replace`、`insert`、`delete`、`rename`），每条命令都有一个限定在 `/memories` 内的 `path`。你的 `execute` 函数将这些操作映射到存储后端（文件系统、数据库或其他任何持久化层）。

**何时使用**：你希望以最小实现成本获得记忆能力，并且已在使用 Anthropic 模型。代价是供应商锁定，因为此工具仅适用于 Claude。

## 记忆供应商 {#memory-providers}

另一种方式是使用内置记忆能力的供应商。这些供应商对外部记忆服务进行封装，并通过 AI SDK 的标准接口暴露能力。记忆的存储、检索和注入都是透明进行的，你不需要自行定义任何工具。

### Letta {#letta}

[Letta](https://letta.com) 为 Agent 提供持久的长期记忆。你可以在 Letta 平台（云端或自托管）创建 Agent，在那里配置记忆，再使用 AI SDK 供应商与之交互。Letta 的 Agent 运行时负责管理记忆（核心记忆、归档记忆、回忆）。

```bash
pnpm add @letta-ai/vercel-ai-sdk-provider
```

```ts
import { lettaCloud } from '@letta-ai/vercel-ai-sdk-provider';
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: lettaCloud(),
  providerOptions: {
    letta: {
      agent: { id: 'your-agent-id' },
    },
  },
});

const result = await agent.generate({
  prompt: 'Remember that my favorite editor is Neovim',
});
```

你也可以将 Letta 内置的记忆工具与自定义工具一起使用：

```ts
import { lettaCloud } from '@letta-ai/vercel-ai-sdk-provider';
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: lettaCloud(),
  tools: {
    core_memory_append: lettaCloud.tool('core_memory_append'),
    memory_insert: lettaCloud.tool('memory_insert'),
    memory_replace: lettaCloud.tool('memory_replace'),
  },
  providerOptions: {
    letta: {
      agent: { id: 'your-agent-id' },
    },
  },
});

const stream = agent.stream({
  prompt: 'What do you remember about me?',
});
```

完整的安装与配置方法见 [Letta 供应商文档](https://ai-sdk.dev/providers/community-providers/letta)。

### Mem0 {#mem0}

[Mem0](https://mem0.ai) 在任意受支持的大语言模型供应商之上添加记忆层。它自动从对话中提取并保存记忆，为未来的提示词检索相关记忆。

```bash
pnpm add @mem0/vercel-ai-provider
```

```ts
import { createMem0 } from '@mem0/vercel-ai-provider';
import { ToolLoopAgent } from 'ai';

const mem0 = createMem0({
  provider: 'openai',
  mem0ApiKey: process.env.MEM0_API_KEY,
  apiKey: process.env.OPENAI_API_KEY,
});

const agent = new ToolLoopAgent({
  model: mem0('gpt-6-astra', { user_id: 'user-123' }),
});

const { text } = await agent.generate({
  prompt: 'Remember that my favorite editor is Neovim',
});
```

Mem0 支持多种大语言模型供应商（OpenAI、Anthropic、Google、Groq、Cohere）。你也可以显式管理记忆：

```ts
import { addMemories, retrieveMemories } from '@mem0/vercel-ai-provider';

await addMemories(messages, { user_id: 'user-123' });
const context = await retrieveMemories(prompt, { user_id: 'user-123' });
```

完整的安装与配置方法见 [Mem0 供应商文档](https://ai-sdk.dev/providers/community-providers/mem0)。

### Supermemory {#supermemory}

[Supermemory](https://supermemory.ai) 是一个长期记忆平台，为 AI 应用提供持久、能自主增长的记忆。它提供通过语义搜索自动保存和检索记忆的工具。

```bash
pnpm add @supermemory/tools
```

```ts
import { supermemoryTools } from '@supermemory/tools/ai-sdk';
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: supermemoryTools(process.env.SUPERMEMORY_API_KEY!),
});

const result = await agent.generate({
  prompt: 'Remember that my favorite editor is Neovim',
});
```

Supermemory 适用于任何 AI SDK 供应商。这些工具为模型提供 `addMemory` 和 `searchMemories` 操作，负责存储与检索。

完整的安装与配置方法见 [Supermemory 供应商文档](https://ai-sdk.dev/providers/community-providers/supermemory)。

### Hindsight {#hindsight}

[Hindsight](https://ai-sdk.dev/providers/community-providers/hindsight) 通过五个工具为 Agent 提供持久记忆：`retain`、`recall`、`reflect`、`getMentalModel` 和 `getDocument`。可以用 Docker 自托管，也可作为云服务使用。

```bash
pnpm add @vectorize-io/hindsight-ai-sdk @vectorize-io/hindsight-client
```

```ts
import { HindsightClient } from '@vectorize-io/hindsight-client';
import { createHindsightTools } from '@vectorize-io/hindsight-ai-sdk';
import { ToolLoopAgent } from 'ai';
import { openai } from '@ai-sdk/openai';

const client = new HindsightClient({ baseUrl: process.env.HINDSIGHT_API_URL });

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: createHindsightTools({ client, bankId: 'user-123' }),
  instructions: 'You are a helpful assistant with long-term memory.',
});

const result = await agent.generate({
  prompt: 'Remember that my favorite editor is Neovim',
});
```

`bankId` 标识记忆库，通常为用户 ID。在多用户应用中，应在请求处理函数内调用 `createHindsightTools`，确保每个请求使用正确的记忆库。Hindsight 适用于任何 AI SDK 供应商。

完整的安装与配置方法见 [Hindsight 供应商文档](https://ai-sdk.dev/providers/community-providers/hindsight)。

### MongoDB {#mongodb}

[`@mongodb-developer/vercel-ai-memory`](https://www.npmjs.com/package/@mongodb-developer/vercel-ai-memory) 基于 MongoDB Atlas 提供五层结构化持久记忆：**会话（Session）**、**语义（Semantic）**、**程序性（Procedural）**、**情景（Episodic）**与**暂存（Scratchpad）**。检索由 Atlas Vector Search 驱动，可使用任意 AI SDK 嵌入模型，并支持自动创建索引及按类型设置保留策略。

```bash
pnpm add @mongodb-developer/vercel-ai-memory
```

该集成面向 AI SDK v6，因为它依赖 `ModelMessage`、`ToolLoopAgent` 和 `isLoopFinished()` 等 v6 API：

```json
{
  "peerDependencies": {
    "ai": "^6.0.0",
    "mongodb": "^6.0.0",
    "zod": "^3.0.0"
  }
}
```

```ts
import { createMongoDBMemory } from '@mongodb-developer/vercel-ai-memory';
import { openai } from '@ai-sdk/openai';
import { ToolLoopAgent, isLoopFinished } from 'ai';

// Create the memory instance once at module/server level
const mongodbMemory = createMongoDBMemory({
  uri: process.env.MONGODB_URI!,
  embedder: openai.embedding('text-embedding-3-small'),
});

// Scope to a user and session per request
const agent = new ToolLoopAgent({
  model: openai('gpt-6-astra'),
  tools: mongodbMemory({ userId: 'alice', sessionId: 'sess-001' }),
  stopWhen: isLoopFinished(),
});

const result = await agent.generate({
  prompt: 'My name is Alice and I love hiking. Remember that.',
});
```

`isLoopFinished()` 让 Agent 持续运行直到工具循环自然结束。当记忆工具必须在最终回复之前完成读写时，这很有用。

会话记忆支持两种模式：**工具驱动**（由大语言模型决定何时读写，适合原型）与**Hook 驱动**（运行时通过 `prepareCall` + `onEnd` Hook 持久化每轮对话，推荐生产使用）。其他记忆层（语义、程序性、情景、暂存）始终由大语言模型控制，并采用选择性记忆设计。

MongoDB 记忆支持任意 AI SDK 模型及嵌入供应商，除 MongoDB Atlas 外不存在其他供应商锁定。

### Membase {#membase}

[Membase](https://ai-sdk.dev/providers/community-providers/membase) 通过三个工具为 Agent 提供用户自己的长期记忆：`membase_search`、`membase_save` 和 `membase_profile`。每条搜索结果标明它来自哪个 Memory，且模型只在用户提出要求时保存。它可托管运行，也可使用本地引擎在你的机器上运行。

```bash
pnpm add @membaseai/vercel-ai-sdk
```

```ts
import { membaseTools } from '@membaseai/vercel-ai-sdk';
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: membaseTools({ apiKey: process.env.MEMBASE_API_KEY }),
  instructions: 'You are a helpful assistant with long-term memory.',
});

const result = await agent.generate({
  prompt: 'Remember that my favorite editor is Neovim',
});
```

一个 Membase 密钥对应一个人的记忆。在多用户应用中，应在请求处理函数内调用 `membaseTools`，使用已登录用户的密钥；密钥应来自认证会话，而不是请求参数。Membase 适用于任意 AI SDK 供应商。

完整的安装与配置方法见 [Membase 供应商文档](https://ai-sdk.dev/providers/community-providers/membase)。

**何时使用记忆供应商**：当你希望获得记忆功能但不想搭建存储基础设施时，这类供应商很合适。代价是供应商掌控记忆行为，因此你对保存内容及检索方式的可见性较低，同时也引入了对外部服务的依赖。

### Redis Agent Memory {#redis-agent-memory}

[Redis Agent Memory](https://redis.io/agent-memory/) 是一个结合会话历史与长期记忆的托管记忆层。[`@redis/vercel-ai-sdk`](https://www.npmjs.com/package/@redis/vercel-ai-sdk) 包封装你已经配置好的模型，在每次调用前恢复用户会话、召回相关长期记忆，在调用后记录对话。模型不需要记忆工具。对于需要自主管理记忆的 Agent，它也提供记忆工具。

```bash
pnpm add @redis/vercel-ai-sdk
```

```ts
import { anthropic } from '@ai-sdk/anthropic';
import { createRedisAgentMemory } from '@redis/vercel-ai-sdk';
import { ToolLoopAgent } from 'ai';

// Create the memory factory once at module/server level
const memory = createRedisAgentMemory({
  serverUrl: process.env.AGENT_MEMORY_URL,
  storeId: process.env.AGENT_MEMORY_STORE_ID,
  apiKey: process.env.AGENT_MEMORY_API_KEY,
  model: anthropic('claude-sonnet-4-5'),
});

// Create a new memory model for each request, scoped to a user and session
const agent = new ToolLoopAgent({
  model: memory.model({
    scope: { userId: 'user-123', sessionId: 'session-456' },
    assistantId: 'assistant',
  }),
});

const result = await agent.generate({
  prompt: 'Remember that my favorite editor is Neovim',
});
```

召回的记忆及恢复的历史作为有界、不可信上下文注入，同时记录用户消息和每个产生文本的步骤。如果应用已自行管理对话历史，且只需要长期记忆召回，请设置 `historyMode: 'application'`。

若希望模型自行管理记忆，可以改用 `memory.tools({ scope })` 作为 `tools`。这会为模型提供 `search_memories` 和 `create_memories` 等操作。

该包要求 AI SDK 7；接收已经配置的模型对象，而非模型名称字符串。写入采用尽力而为的方式，因此应使用与已认证用户关联、抗碰撞的会话 ID，并串行处理同一会话的请求。

完整的安装与配置方法见 [Redis Agent Memory 供应商文档](https://ai-sdk.dev/providers/community-providers/redis-agent-memory)。

### Upstash AgentKit {#upstash-agentkit}

[Upstash AgentKit](https://upstash.com/docs/redis/sdks/agentkit/ai-sdk) 将长期记忆存储在 Upstash Redis 中。[`@upstash/agentkit-ai-sdk`](https://www.npmjs.com/package/@upstash/agentkit-ai-sdk) 包提供 `recall_memory` 和 `save_memory` 工具，由模型决定保存什么、何时检索。回忆功能基于 Upstash Redis Search，因此不需要单独的向量数据库。

```bash
pnpm add @upstash/agentkit-ai-sdk
```

```ts
import { createMemoryTools } from '@upstash/agentkit-ai-sdk';
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: createMemoryTools({ userId: 'user-123' }),
});

const result = await agent.generate({
  prompt: 'Remember that my favorite editor is Neovim',
});
```

这些工具默认从环境中读取 `UPSTASH_REDIS_REST_URL` 和 `UPSTASH_REDIS_REST_TOKEN`。`userId` 是唯一的租户隔离边界，因此务必从认证会话取得。在多用户应用中，应在请求处理函数内调用 `createMemoryTools`，以确保每个请求使用正确的用户。该包要求 AI SDK 7，并适用于任何 AI SDK 供应商。

完整的安装与配置方法见 [Upstash AgentKit 供应商文档](https://ai-sdk.dev/providers/community-providers/upstash-agentkit)，其中也介绍了聊天历史、RAG 搜索工具、限流和工具缓存。

## 自定义工具 {#custom-tool}

从头构建自己的记忆工具是最灵活的方案。你可以控制存储格式、接口和检索逻辑。它需要最多的前期工作，却让你完全掌控记忆的工作方式，没有供应商锁定，也没有外部依赖。

常见的模式有两种：

- **结构化操作**：定义清晰的操作（`view`、`create`、`update`、`search`），并自行处理结构化输入。由于每项操作都由你控制，设计本身具有安全性。
- **基于 Bash**：给模型一个沙箱化的 Bash 环境，让它组合 Shell 命令（`cat`、`grep`、`sed`、`echo`），实现灵活的记忆访问。能力更强，但需要验证命令以保证安全。

要了解实现自定义记忆工具的完整过程，包括基于 Bash 的接口、基于 AST 的命令校验以及文件系统持久化，请阅读 **[构建自定义记忆工具](https://ai-sdk.dev/cookbook/guides/custom-memory-tool)** 实战指南。

## 延伸阅读 {#ai-sdk-read-more}

- [子 Agent](/zh-doc-ai-sdk/docs/agents/subagents/)：将上下文密集的任务委托给专业子 Agent，让主 Agent 保持专注。
- [工具审批](/zh-doc-ai-sdk/docs/agents/tool-approvals/)：为 ToolLoopAgent 的工具添加手动与自动审批流程。
- [持久性](/zh-doc-ai-sdk/docs/agents/durability/)：在故障、长时间等待和客户端断开连接时保留 Agent 执行进度。
- [WorkflowAgent](/zh-doc-ai-sdk/docs/agents/workflow-agent/)：使用 `@ai-sdk/workflow` 中的 WorkflowAgent 构建持久、可恢复的 Agent。
