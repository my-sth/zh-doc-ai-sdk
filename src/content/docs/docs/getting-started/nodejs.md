---
title: "Node.js"
slug: "docs/getting-started/nodejs"
original: "https://ai-sdk.dev/docs/getting-started/nodejs"
sourceHash: "d126afc93d24e3ac058dfcf1ccc03e05107356ca711cfa8bacb85e17a6a7ab8e"
---

AI SDK 是一个功能强大的 TypeScript 库，旨在帮助开发者构建 AI 应用。

在本快速开始教程中，你将构建一个具有流式聊天界面的简单 Agent。在这一过程中，你将学习在项目中使用 SDK 所必需的一些关键概念和技巧。

如果不熟悉[提示词工程](/zh-doc-ai-sdk/docs/advanced/prompt-engineering/)和 [HTTP 流式传输](/zh-doc-ai-sdk/docs/foundations/streaming/)的概念，可以选择先阅读这些文档。

## 前置条件 {#prerequisites}

按照本快速开始指南操作，需要准备：

- 本地开发环境已安装 Node.js 22 或更高版本及 pnpm。
- 一个 [Vercel AI Gateway](https://vercel.com/ai-gateway) API Key。

如果尚未获取 Vercel AI Gateway API Key，可以访问 Vercel 网站[注册](https://vercel.com/d?to=%2F%5Bteam%5D%2F%7E%2Fai&title=Go+to+AI+Gateway)获取。

## 搭建应用 {#setup-your-application}

首先，通过 `mkdir` 命令创建一个新目录。进入新目录后运行 `pnpm init` 命令，在新目录中创建 `package.json` 文件。

```bash
mkdir my-ai-app
cd my-ai-app
pnpm init
```

### 安装依赖 {#install-dependencies}

安装 `ai`（即 AI SDK）及其他必要依赖。

AI SDK 被设计为用于与任意大语言模型交互的统一接口。这意味着你只需更改一行代码就可以切换模型及供应商！请在[供应商](https://ai-sdk.dev/providers)部分进一步了解[可用供应商](https://ai-sdk.dev/providers)和[构建自定义供应商](https://ai-sdk.dev/providers/community-providers/custom-providers)的方式。

```bash
pnpm add ai zod dotenv
pnpm add -D @types/node tsx typescript
```

`ai` 软件包包含 AI SDK。将使用 `zod` 定义要传递给大语言模型（LLM）的类型安全 Schema，使用 `dotenv` 在应用内部访问环境变量（你的 Vercel AI Gateway Key）。此外，还有三个使用 `-D` 标志安装的开发依赖，它们是运行 TypeScript 代码所必需的。

### 配置 Vercel AI Gateway API Key {#configure-vercel-ai-gateway-api-key}

在项目的根目录中创建一个 `.env` 文件，并添加 Vercel AI Gateway API Key。该 Key 用于你的应用向 Vercel AI Gateway 服务进行身份验证。

```
touch .env
```

编辑 `.env` 文件：

```dotenv title=".env"
AI_GATEWAY_API_KEY=xxxxxxxxx
```

将 `xxxxxxxxx` 替换成实际的 Vercel AI Gateway API Key。

AI SDK 将使用 `AI_GATEWAY_API_KEY` 环境变量向 Vercel AI Gateway 进行身份验证。

## 创建应用 {#create-your-application}

在项目根目录创建一个 `index.ts` 文件，并添加以下代码：

```ts title="index.ts"
import { ModelMessage, streamText } from 'ai';
import 'dotenv/config';
import * as readline from 'node:readline/promises';

const terminal = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
});

const messages: ModelMessage[] = [];

async function main() {
  while (true) {
    const userInput = await terminal.question('You: ');

    messages.push({ role: 'user', content: userInput });

    const result = streamText({
      model: "anthropic/claude-sonnet-5.5",
      messages,
    });

    let fullResponse = '';
    process.stdout.write('\nAssistant: ');
    for await (const delta of result.textStream) {
      fullResponse += delta;
      process.stdout.write(delta);
    }
    process.stdout.write('\n\n');

    messages.push({ role: 'assistant', content: fullResponse });
  }
}

main().catch(console.error);
```

下面来看看这段代码的执行过程：

1. 设置一个 readline 接口，用于接收终端输入，从而直接在命令行上开展交互式会话。
2. 初始化名为 `messages` 的数组，以存储对话历史记录。这些历史记录使 Agent 能在持续对话中保持上下文。
3. 在 `main` 函数中：

   - 提示用户输入并收集其输入，存入 `userInput`。
   - 将用户输入作为用户消息添加到 `messages` 数组中。
   - 调用从 `ai` 软件包导入的 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/)。该函数接受一个包含 `model` 供应商和 `messages` 的配置对象。
   - 遍历 `streamText` 函数返回的文本流（`result.textStream`），并将流内容打印到终端。
   - 将助手的响应添加到 `messages` 数组。

## 运行应用 {#running-your-application}

至此，构建 Agent 所需的功能已经齐备！使用以下命令启动应用：

```
pnpm tsx index.ts
```

此时终端中应该会出现输入提示。输入一条消息进行测试，观察 AI Agent 如何实时回应。AI SDK 让使用 Node.js 构建 AI 聊天界面变得快速而简单。

## 选择供应商 {#choosing-a-provider}

AI SDK 通过[第一方](https://ai-sdk.dev/providers/ai-sdk-providers)、[OpenAI 兼容](https://ai-sdk.dev/providers/openai-compatible-providers)和[社区](https://ai-sdk.dev/providers/community-providers)软件包支持数十家模型供应商。

本快速开始指南使用 [Vercel AI Gateway](https://vercel.com/ai-gateway) 供应商，它也是默认的[全局供应商](/zh-doc-ai-sdk/docs/ai-sdk-core/provider-management/#global-provider-configuration)。这意味着可以通过模型配置中简单的字符串访问模型：

```ts
model: "anthropic/claude-sonnet-5.5";
```

也可以通过以下两种等效方式显式导入并使用 Gateway 供应商：

```ts
// Option 1: Import from 'ai' package (included by default)
import { gateway } from 'ai';
model: gateway('anthropic/claude-sonnet-5.5');

// Option 2: Install and import from '@ai-sdk/gateway' package
import { gateway } from '@ai-sdk/gateway';
model: gateway('anthropic/claude-sonnet-5.5');
```

### 使用其他供应商 {#using-other-providers}

要使用不同的供应商，请安装其软件包并创建供应商实例。例如，直接使用 OpenAI：

```bash
pnpm add @ai-sdk/openai
```

```ts
import { openai } from '@ai-sdk/openai';

model: openai('gpt-6-astra');
```

## 为 Agent 添加工具 {#enhance-your-agent-with-tools}

尽管大语言模型（LLM）具有惊人的生成能力，但在执行离散任务（例如数学运算）以及与外部世界交互（例如获取天气）方面却并不擅长。[工具](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)正是为此而来。

工具是 LLM 可以调用的操作。可以将这些操作的结果返回给 LLM，供它生成下一次响应时参考。

例如，如果用户询问当前天气，没有工具时，Agent 只能根据训练数据提供一般性的信息。有了天气工具之后，Agent 就可以获取并提供最新、针对特定地点的天气信息。

现在，我们通过添加一个简单的天气工具来增强 Agent。

### 更新应用 {#update-your-application}

修改 `index.ts` 文件，加入新的天气工具：

```ts title="index.ts" {2,4,24-38}
import { ModelMessage, streamText, tool } from 'ai';
import 'dotenv/config';
import { z } from 'zod';
import * as readline from 'node:readline/promises';

const terminal = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
});

const messages: ModelMessage[] = [];

async function main() {
  while (true) {
    const userInput = await terminal.question('You: ');

    messages.push({ role: 'user', content: userInput });

    const result = streamText({
      model: "anthropic/claude-sonnet-5.5",
      messages,
      tools: {
        weather: tool({
          description: 'Get the weather in a location (fahrenheit)',
          inputSchema: z.object({
            location: z
              .string()
              .describe('The location to get the weather for'),
          }),
          execute: async ({ location }) => {
            const temperature = Math.round(Math.random() * (90 - 32) + 32);
            return {
              location,
              temperature,
            };
          },
        }),
      },
    });

    let fullResponse = '';
    process.stdout.write('\nAssistant: ');
    for await (const delta of result.textStream) {
      fullResponse += delta;
      process.stdout.write(delta);
    }
    process.stdout.write('\n\n');

    messages.push({ role: 'assistant', content: fullResponse });
  }
}

main().catch(console.error);
```

在更新后的代码中：

1. 从 `ai` 软件包导入 `tool` 函数。
2. 定义一个包含 `weather` 工具的 `tools` 对象。此工具：
   - 包含一个描述，帮助 Agent 理解何时使用它。
   - 使用 Zod Schema 定义 `inputSchema`，指定执行工具需要一个 `location` 字符串。Agent 会尝试从对话上下文中提取这个输入。如果不能，就会向用户询问缺失的信息。
   - 定义一个异步的 `execute` 函数，模拟获取天气数据的操作（本例中返回随机温度）。该函数在服务器上运行，因此也可以从外部 API 获取真实数据。

现在 Agent 可以“获取”用户询问的任意地点的天气信息。当 Agent 判断需要使用天气工具时，将生成带有必要参数的工具调用。随后会自动执行 `execute` 函数，结果将由 Agent 用于生成响应。

试着询问“What's the weather in New York?”（纽约的天气如何？），观察 Agent 如何使用新的工具。

注意到空白的“assistant”响应了吗？这是因为 Agent 没有生成文本响应，而是生成了工具调用。可以在结果对象的 `toolCalls` 和 `toolResults` 属性中访问工具调用及随后的工具结果。

```typescript {50-51}
import { ModelMessage, streamText, tool } from 'ai';
import 'dotenv/config';
import { z } from 'zod';
import * as readline from 'node:readline/promises';

const terminal = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
});

const messages: ModelMessage[] = [];

async function main() {
  while (true) {
    const userInput = await terminal.question('You: ');

    messages.push({ role: 'user', content: userInput });

    const result = streamText({
      model: "anthropic/claude-sonnet-5.5",
      messages,
      tools: {
        weather: tool({
          description: 'Get the weather in a location (fahrenheit)',
          inputSchema: z.object({
            location: z
              .string()
              .describe('The location to get the weather for'),
          }),
          execute: async ({ location }) => {
            const temperature = Math.round(Math.random() * (90 - 32) + 32);
            return {
              location,
              temperature,
            };
          },
        }),
      },
    });

    let fullResponse = '';
    process.stdout.write('\nAssistant: ');
    for await (const delta of result.textStream) {
      fullResponse += delta;
      process.stdout.write(delta);
    }
    process.stdout.write('\n\n');

    console.log(await result.toolCalls);
    console.log(await result.toolResults);
    messages.push({ role: 'assistant', content: fullResponse });
  }
}

main().catch(console.error);
```

现在，当询问天气时，你将在聊天界面中看到工具调用和工具结果。

## 启用多步骤工具调用 {#enabling-multi-step-tool-calls}

你可能已经注意到，虽然聊天界面中已经显示了工具结果，但 Agent 并没有利用这些信息回答你的原始问题。这是因为 Agent 一旦生成工具调用，从技术上讲就已经完成了该次生成。

为解决这个问题，可以通过 `stopWhen` 启用多步骤工具调用。此功能会自动将工具结果发送回 Agent 以触发后续生成，直到满足你定义的停止条件。在此场景中，我们希望 Agent 利用天气工具的结果回答问题。

### 更新应用 {#update-your-application-1}

修改 `index.ts` 文件，通过 `stopWhen` 配置停止条件：

```ts title="index.ts" {1,40-45}
import { ModelMessage, streamText, tool, isStepCount } from 'ai';
import 'dotenv/config';
import { z } from 'zod';
import * as readline from 'node:readline/promises';

const terminal = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
});

const messages: ModelMessage[] = [];

async function main() {
  while (true) {
    const userInput = await terminal.question('You: ');

    messages.push({ role: 'user', content: userInput });

    const result = streamText({
      model: "anthropic/claude-sonnet-5.5",
      messages,
      tools: {
        weather: tool({
          description: 'Get the weather in a location (fahrenheit)',
          inputSchema: z.object({
            location: z
              .string()
              .describe('The location to get the weather for'),
          }),
          execute: async ({ location }) => {
            const temperature = Math.round(Math.random() * (90 - 32) + 32);
            return {
              location,
              temperature,
            };
          },
        }),
      },
      stopWhen: isStepCount(5),
      onStepEnd: async ({ toolResults }) => {
        if (toolResults.length) {
          console.log(JSON.stringify(toolResults, null, 2));
        }
      },
    });

    let fullResponse = '';
    process.stdout.write('\nAssistant: ');
    for await (const delta of result.textStream) {
      fullResponse += delta;
      process.stdout.write(delta);
    }
    process.stdout.write('\n\n');

    messages.push({ role: 'assistant', content: fullResponse });
  }
}

main().catch(console.error);
```

在更新后的代码中：

1. 通过将 `stopWhen` 设置为 `isStepCount(5)`，允许 Agent 在任意一次生成过程中最多执行 5 个“步骤”。
2. 添加 `onStepEnd` 回调，用来记录交互中每个步骤的 `toolResults`，帮助你了解 Agent 使用工具的情况。这意味着还可以删除上一个示例中用于打印 `toolCalls` 和 `toolResults` 的 `console.log` 语句。

现在当你询问某个地点的天气时，应该能看到 Agent 利用天气工具的结果来回答问题。

设置 `stopWhen: isStepCount(5)` 后，允许 Agent 在任意一次生成中最多执行 5 个“步骤”。这支持更复杂的交互，也让 Agent 在必要时能够通过多个步骤收集和处理信息。你可以再添加一个将华氏温度转换成摄氏温度的工具，实际观察这一机制。

### 添加第二个工具 {#adding-a-second-tool}

更新 `index.ts` 文件，添加一个将华氏温度转换成摄氏温度的新工具：

```ts title="index.ts" {39-52}
import { ModelMessage, streamText, tool, isStepCount } from 'ai';
import 'dotenv/config';
import { z } from 'zod';
import * as readline from 'node:readline/promises';

const terminal = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
});

const messages: ModelMessage[] = [];

async function main() {
  while (true) {
    const userInput = await terminal.question('You: ');

    messages.push({ role: 'user', content: userInput });

    const result = streamText({
      model: "anthropic/claude-sonnet-5.5",
      messages,
      tools: {
        weather: tool({
          description: 'Get the weather in a location (fahrenheit)',
          inputSchema: z.object({
            location: z
              .string()
              .describe('The location to get the weather for'),
          }),
          execute: async ({ location }) => {
            const temperature = Math.round(Math.random() * (90 - 32) + 32);
            return {
              location,
              temperature,
            };
          },
        }),
        convertFahrenheitToCelsius: tool({
          description: 'Convert a temperature in fahrenheit to celsius',
          inputSchema: z.object({
            temperature: z
              .number()
              .describe('The temperature in fahrenheit to convert'),
          }),
          execute: async ({ temperature }) => {
            const celsius = Math.round((temperature - 32) * (5 / 9));
            return {
              celsius,
            };
          },
        }),
      },
      stopWhen: isStepCount(5),
      onStepEnd: async ({ toolResults }) => {
        if (toolResults.length) {
          console.log(JSON.stringify(toolResults, null, 2));
        }
      },
    });

    let fullResponse = '';
    process.stdout.write('\nAssistant: ');
    for await (const delta of result.textStream) {
      fullResponse += delta;
      process.stdout.write(delta);
    }
    process.stdout.write('\n\n');

    messages.push({ role: 'assistant', content: fullResponse });
  }
}

main().catch(console.error);
```

现在，当你询问“What's the weather in New York in celsius?”（纽约现在的天气以摄氏度表示是多少？），应该能看到一个更完整的交互过程：

1. Agent 将调用天气工具，查询纽约的天气。
2. 界面将记录工具结果。
3. 随后 Agent 会调用温度转换工具，将华氏温度转换为摄氏温度。
4. Agent 利用这些信息，以自然语言回答有关纽约天气的问题。

这种多步骤方式让 Agent 可以收集并使用信息，提供更准确且符合上下文的响应，大大提高 Agent 的实用性。

这个示例演示了如何借助工具扩展 Agent 的能力。还可以创建更复杂的工具，与真实的 API、数据库或者任何其他外部系统集成，让 Agent 实时访问和处理现实世界的数据，并执行与外部世界交互的操作。工具弥合了 Agent 的知识截止时间与当前信息之间的差距，同时使它能够在生成文本响应之外采取实际有用的行动。

## 接下来 {#where-to-next}

你已经使用 AI SDK 构建了一个 AI Agent！现在有几个方向可以继续探索：

- 如需进一步了解 AI SDK，请阅读[文档](https://ai-sdk.dev/docs)。
- 如果希望学习更深入的指南，参阅 [RAG（检索增强生成）](https://ai-sdk.dev/cookbook/guides/rag-chatbot)与[多模态聊天机器人](https://ai-sdk.dev/cookbook/guides/multi-modal-chatbot)指南。
- 如果希望快速启动你的第一个 AI 项目，探索可用的[模板](https://vercel.com/templates?type=ai)。
