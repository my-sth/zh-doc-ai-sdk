---
title: "工具"
slug: "docs/foundations/tools"
original: "https://ai-sdk.dev/docs/foundations/tools"
sourceHash: "a12f0c3e616bc35e62935ffe164fc4053ab90b4832dfb446251ad1e530552f72"
---

尽管[大语言模型（LLM）](/zh-doc-ai-sdk/docs/foundations/overview/#large-language-models)具有惊人的生成能力，但在执行离散任务（例如数学运算）和与外部世界交互（例如获取天气）方面却并不擅长。

工具（Tool）是 LLM 可以调用的操作。可以将这些操作的结果返回给 LLM，供它生成下一次响应时参考。

例如，当询问 LLM“伦敦的天气如何”，并且有可用的天气工具时，它可以以伦敦为参数调用天气工具。工具随后获取天气数据并将其返回给 LLM，LLM 就能够在响应中使用这些信息。

## 什么是工具？ {#what-is-a-tool}

工具是一个可由模型调用以执行特定任务的对象。可以通过 `tools` 参数将一个或多个工具传递给 [`generateText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/) 和 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/)，从而使用工具。

一个工具由三个属性组成：

- **`description`**：可选的工具描述，可以影响选择该工具的时机。函数工具与动态工具既可以使用字符串作为描述，也可以使用根据工具上下文与实验性沙箱派生描述的函数。
- **`inputSchema`**：用于定义工具运行所需输入的 [Zod Schema](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/zod-schema/) 或 [JSON Schema](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/json-schema/)。LLM 会使用此 Schema，它也用于验证 LLM 的工具调用。
- **`execute`**：可选的异步函数，调用时会接收工具调用中的参数。

`streamUI` 使用带有 `generate` 函数的 UI 生成工具，此函数能够返回 React 组件。

如果 LLM 决定使用某个工具，它就会生成一个工具调用。生成调用时，包含 `execute` 函数的工具将自动执行。工具调用的输出通过工具结果对象返回。

可以借助 `streamText` 和 `generateText` 的[多步骤调用](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/#multi-step-calls-using-stopwhen)自动将工具结果传回 LLM。

## 工具类型 {#types-of-tools}

AI SDK 支持四种工具类型，各有不同的权衡取舍：

### 函数工具 {#function-tools}

函数工具是完全由你自行定义的工具，包括描述、输入 Schema 和可选的执行函数。它们与供应商无关，让你拥有完整的控制权。

```ts
import { tool } from 'ai';
import { z } from 'zod';

const weatherTool = tool({
  description: 'Get the weather in a location',
  inputSchema: z.object({
    location: z.string().describe('The location to get the weather for'),
  }),
  execute: async ({ location }) => {
    // Your implementation
    return { temperature: 72, conditions: 'sunny' };
  },
});
```

**使用时机**：需要完整的控制权、希望能在不同供应商之间移植工具，或者要实现特定于应用的功能时。

### 动态工具 {#dynamic-tools}

动态工具是函数形式的工具，其输入和输出类型在开发时并不明确。它们适合从外部来源加载工具，例如 MCP 服务器、用户定义的函数或数据库。

```ts
import { dynamicTool } from 'ai';
import { z } from 'zod';

const runtimeTool = dynamicTool({
  description: 'Execute a tool loaded at runtime',
  inputSchema: z.object({}),
  execute: async input => {
    // input is typed as unknown
    return runRuntimeTool(input);
  },
});
```

**使用时机**：当工具在运行时被发现或生成，并且在编写代码时尚不知道具体 TypeScript 输入、输出类型时。

### 供应商定义的工具 {#provider-defined-tools}

供应商定义的工具由供应商指定工具的 `inputSchema` 和 `description`，但 `execute` 函数由你提供。由于工具在你这一端执行，它们有时也称为“客户端工具”。

例如 Anthropic 的 `bash` 和 `text_editor` 工具。模型经过了专门训练，能够有效地使用这些工具，因此可以在它们支持的任务上获得更好的性能。

```ts
import { anthropic } from '@ai-sdk/anthropic';
import { generateText } from 'ai';

const result = await generateText({
  model: anthropic('claude-opus-4-5'),
  tools: {
    bash: anthropic.tools.bash_20250124({
      execute: async ({ command }) => {
        // Your implementation to run the command
        return runCommand(command);
      },
    }),
  },
  prompt: 'List files in the current directory',
});
```

**使用时机**：当供应商提供了一个模型通过训练已经十分擅长使用的工具，并且你希望针对这一特定任务获得更好的性能时。

### 供应商执行的工具 {#provider-executed-tools}

供应商执行的工具完全运行在供应商的服务器上。你负责配置工具，供应商负责执行。这类工具有时称为“服务端工具”。

例如 OpenAI 的网络搜索，以及 Anthropic 的代码执行工具。它们提供开箱即用的功能，不需要你自行搭建基础设施。

```ts
import { openai } from '@ai-sdk/openai';
import { generateText } from 'ai';

const result = await generateText({
  model: openai('gpt-6-astra'),
  tools: {
    web_search: openai.tools.webSearch(),
  },
  prompt: 'What happened in the news today?',
});
```

**使用时机**：需要网络搜索、沙箱代码执行等强大的功能，却不希望自行管理基础设施时。

### 对比 {#comparison}

| 维度 | 函数工具 | 动态工具 | 供应商定义的工具 | 供应商执行的工具 |
| --- | --- | --- | --- | --- |
| **执行位置** | 你的代码 | 你的代码 | 你的代码 | 供应商服务器 |
| **Schema** | 由你定义 | 运行时定义 | 供应商定义 | 供应商定义 |
| **可移植性** | 适用于任何供应商 | 适用于任何供应商 | 特定供应商专属 | 特定供应商专属 |
| **模型训练** | 通用工具使用能力 | 通用工具使用能力 | 针对该工具优化 | 针对该工具优化 |
| **设置方式** | 你实现所有内容 | 你加载或生成工具 | 你实现 execute 函数 | 只需配置 |

各家供应商的文档页面中均介绍了供应商定义与供应商执行的工具。示例请参阅 [Anthropic 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic)和 [OpenAI 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/openai)。

## Schema（模式） {#schemas}

Schema 用于定义并验证[工具输入](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)、工具输出和结构化输出生成。

AI SDK 支持以下 Schema：

- [Zod](https://zod.dev/) v3 和 v4，可以直接使用，也可以通过 [`zodSchema()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/zod-schema/) 使用
- [Valibot](https://valibot.dev/)，通过 `@ai-sdk/valibot` 中的 [`valibotSchema()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/valibot-schema/) 使用
- 与 [Standard JSON Schema](https://standardschema.dev/json-schema) 兼容的 Schema
- 通过 [`jsonSchema()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/json-schema/) 使用原始 JSON Schema

还可以通过 [`generateText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/) 和 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 的 `output` 设置，用 Schema 生成结构化输出。

## 调整工具输入 {#refining-tool-inputs}

针对同一种工具输入类型，不同的 LLM 供应商可能会生成略有差异的工具输入。例如，某个供应商可能针对一个可选字段生成 `null`，而另一家供应商则生成空字符串。

当你并不拥有这个工具时（例如它来自第三方软件包），可能无法更改工具的 `inputSchema`，让它同时接受这两种数据形态。在这种情况下，可以使用实验性的 `experimental_refineToolInput` 选项，在工具执行之前，以及工具输入出现在输出、生命周期回调和遥测数据之前，对已解析的工具输入进行规范化处理。

```ts
import { generateText, tool } from 'ai';
import { z } from 'zod';

const result = await generateText({
  model: 'openai/gpt-6-luna',
  tools: {
    search: tool({
      inputSchema: z.object({
        query: z.string(),
        category: z.string().nullable(),
      }),
      execute: async ({ query, category }) => {
        return search({ query, category });
      },
    }),
  },
  experimental_refineToolInput: {
    search: input => ({
      ...input,
      category: input.category === '' ? null : input.category,
    }),
  },
  prompt: 'Search for ski jackets with no category.',
});
```

调整函数的类型按工具分别定义。每个函数接收其对应工具具有类型标注的输入，必须返回符合相同类型结构的输入。

## 工具软件包 {#tool-packages}

工具本质上是 JavaScript 对象，因此可以像其他任何库一样，通过 npm 打包和分发。这使得在多个项目之间及社区中共享可复用工具变得十分容易。

### 使用现成的工具软件包 {#using-ready-made-tool-packages}

安装工具软件包，并导入需要的工具：

```bash
pnpm add some-tool-package
```

然后直接将它们传递给 `generateText`、`streamText` 或 Agent 的定义：

```ts {2, 8}
import { generateText, isStepCount } from 'ai';
import { searchTool } from 'some-tool-package';

const { text } = await generateText({
  model: 'anthropic/claude-haiku-5.5',
  prompt: 'When was Vercel Ship AI?',
  tools: {
    webSearch: searchTool,
  },
  stopWhen: isStepCount(10),
});
```

### 发布自己的工具 {#publishing-your-own-tools}

你可以将自己的工具软件包发布到 npm，供他人使用。只需从软件包中导出工具对象：

```ts title="my-tools/index.ts"
import { tool } from 'ai';
import { z } from 'zod';

export const myTool = tool({
  description: 'A helpful tool',
  inputSchema: z.object({
    query: z.string(),
  }),
  execute: async ({ query }) => {
    // your tool logic
    return result;
  },
});
```

随后，任何人都可以安装软件包并通过导入的方式使用你的工具。

入门时可以使用 [AI SDK 工具软件包模板](https://github.com/vercel-labs/ai-sdk-tool-as-package-template)，它为发布自己的工具提供了开箱即用的起点。

## 工具集 {#toolsets}

在使用工具时，通常需要混合使用应用专属工具与通用工具。社区已经创建了各种工具集和资源，帮助你构建并使用工具。

### 开箱即用的工具软件包 {#ready-to-use-tool-packages}

以下软件包提供了预构建的工具，可以安装后立即使用：

- **[@exalabs/ai-sdk](https://www.npmjs.com/package/@exalabs/ai-sdk)** —— 网络搜索工具，使 AI 能够搜索网络并获取实时信息。
- **[@parallel-web/ai-sdk-tools](https://www.npmjs.com/package/@parallel-web/ai-sdk-tools)** —— 由 Parallel Web API 提供支持的网络搜索与提取工具集，可获取实时信息并提取内容。
- **[@perplexity-ai/ai-sdk](https://www.npmjs.com/package/@perplexity-ai/ai-sdk)** —— 通过 Perplexity 的 Search API 支持实时结果及高级筛选的网络搜索工具。
- **[@tavily/ai-sdk](https://www.npmjs.com/package/@tavily/ai-sdk)** —— 为企业级 Agent 提供搜索、提取、爬取与站点映射工具，支持实时探索网络。
- **[Stripe Agent 工具](https://docs.stripe.com/agents?framework=vercel)** —— 用于与 Stripe 交互的工具。
- **[StackOne ToolSet](https://docs.stackone.com/agents/typescript/frameworks/vercel-ai-sdk)** —— 为数百个[企业 SaaS](https://www.stackone.com/integrations) 平台提供 Agent 集成。
- **[agentic](https://docs.agentic.so/marketplace/ts-sdks/ai-sdk)** —— 包含 20 多个工具的集合，可连接到 [Exa](https://exa.ai/) 或 [E2B](https://e2b.dev/) 等外部 API。
- **[Amazon Bedrock AgentCore](https://github.com/aws/bedrock-agentcore-sdk-typescript)** —— 全托管的 AI Agent 服务，包括 [**Browser**](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/built-in-tools.html)（一种快速安全的云端浏览器运行时，使 Agent 能够与 Web 应用交互、填写表单、浏览网页以及提取信息）和 [**Code Interpreter**](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/built-in-tools.html)（隔离的沙箱环境，供 Agent 执行 Python、JavaScript 和 TypeScript 代码，提高准确性并拓展解决复杂端到端任务的能力）。
- **[@airweave/vercel-ai-sdk](https://www.npmjs.com/package/@airweave/vercel-ai-sdk)** —— 为 AI Agent 提供跨 35 多种数据源的统一语义搜索，包括 Notion、Slack、Google Drive、数据库等。
- **[Composio](https://docs.composio.dev/providers/vercel)** —— 提供 250 多种工具，例如 GitHub、Gmail、Salesforce 和[其他工具](https://composio.dev/tools)。
- **[JigsawStack](http://www.jigsawstack.com/docs/integration/vercel)** —— 提供 30 多个经过细粒度微调、面向特定用途的小型定制模型。
- **[AI Tools Registry](https://ai-tools-registry.vercel.app)** —— 面向 AI SDK 的 Shadcn 兼容工具定义和组件注册中心。
- **[Toolhouse](https://docs.toolhouse.ai/toolhouse/toolhouse-sdk/using-vercel-ai)** —— 只需 3 行代码即可针对 25 多种操作实现 AI 函数调用。
- **[bash-tool](https://www.npmjs.com/package/bash-tool)** —— 为 AI Agent 提供 `bash`、`readFile` 和 `writeFile` 工具。支持通过 [@vercel/sandbox](https://vercel.com/docs/vercel-sandbox) 实现完整的虚拟机隔离。

### MCP 工具 {#mcp-tools}

以下是以 MCP 服务器形式提供的预构建工具：

- **[Smithery](https://smithery.ai/docs/integrations/vercel_ai_sdk)** —— 包含 6,000 多个 MCP 服务的开放市场，包括 [Browserbase](https://browserbase.com/) 和 [Exa](https://exa.ai/)。
- **[Pipedream](https://pipedream.com/docs/connect/mcp/ai-frameworks/vercel-ai-sdk)** —— 开发者工具包，可以轻松地为应用或 AI Agent 添加 3,000 多项集成。
- **[Apify](https://docs.apify.com/platform/integrations/vercel-ai-sdk)** —— Apify 提供一个[工具市场](https://apify.com/store)，其中包括数千个网络数据抓取、数据提取及浏览器自动化工具。

### 工具构建教程 {#tool-building-tutorials}

以下教程和指南帮助你构建集成特定服务的自定义工具：

- **[browserbase](https://docs.browserbase.com/integrations/vercel/introduction#vercel-ai-integration)** —— 构建运行无头浏览器的浏览器工具的教程。
- **[browserless](https://docs.browserless.io/ai-integrations/vercel-ai-sdk)** —— 集成浏览器自动化（自行托管或基于云端）的指南。
- **[AI Tool Maker](https://github.com/nihaocami/ai-tool-maker)** —— 根据 OpenAPI 规范生成 AI SDK 工具的命令行实用程序。
- **[Interlify](https://www.interlify.com/docs/integrate-with-vercel-ai)** —— 将 API 转换为工具的指南。
- **[DeepAgent](https://deepagent.amardeep.space/docs/vercel-ai-sdk)** —— 包含 50 多个 AI 工具和集成的套件，可无缝连接 Tavily、E2B、Airtable 及[其他 API](https://deepagent.amardeep.space/docs)。

如果你拥有与 AI SDK 兼容的开源工具或者工具库，欢迎[提交 Pull Request](https://github.com/vercel/ai/pulls)，将其加入此列表。

## 了解更多 {#learn-more}

AI SDK Core 的[工具调用](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)文档以及 [Agents 文档](https://ai-sdk.dev/docs/agents)提供了更多有关工具和工具调用的信息。
