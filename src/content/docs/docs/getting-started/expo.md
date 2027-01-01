---
title: "Expo"
slug: "docs/getting-started/expo"
original: "https://ai-sdk.dev/docs/getting-started/expo"
sourceHash: "ba374821b2e985936e646918fadb161e23ab71d820a5d50c07f966f207f65380"
---

在本快速开始教程中，你将使用 [Expo](https://expo.dev/) 构建一个具有流式聊天用户界面的简单 Agent。在这一过程中，你将学习在项目中使用 SDK 所必需的一些关键概念与技巧。

如果不熟悉[提示词工程](/zh-doc-ai-sdk/docs/advanced/prompt-engineering/)和 [HTTP 流式传输](/zh-doc-ai-sdk/docs/foundations/streaming/)的概念，可以选择先阅读对应文档。

## 前置条件 {#prerequisites}

按照本快速开始指南操作，需要准备：

- 本地开发环境已安装 Node.js 22 或更高版本及 pnpm。
- 一个 [Vercel AI Gateway](https://vercel.com/ai-gateway) API Key。

如果尚未获取 Vercel AI Gateway API Key，可以访问 Vercel 网站[注册](https://vercel.com/d?to=%2F%5Bteam%5D%2F%7E%2Fai&title=Go+to+AI+Gateway)获取。

## 创建应用 {#create-your-application}

首先创建一个新的 Expo 应用。以下命令会创建名为 `my-ai-app` 的新目录，并在其中初始化一个基础的 Expo 应用。

```
pnpm create expo-app@latest my-ai-app
```

进入新创建的目录：

```
cd my-ai-app
```

本指南要求 Expo 52 或更高版本。

### 安装依赖 {#install-dependencies}

安装 `ai` 与 `@ai-sdk/react`，它们分别是 AI 软件包及 AI SDK 的 React Hook。AI SDK 的 [Vercel AI Gateway 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/ai-gateway)随 `ai` 软件包提供。还需安装 `zod`，这是一种用于定义工具输入的 Schema 验证库。

本指南使用 Vercel AI Gateway 供应商，只需一个 API Key 就能访问不同供应商的数百个模型，但你也可以通过安装其相应软件包切换至任意供应商或模型。更多信息请参阅可用的 [AI SDK 供应商](https://ai-sdk.dev/providers/ai-sdk-providers)。

```bash
pnpm add ai @ai-sdk/react zod
```

### 配置 AI Gateway API Key {#configure-your-ai-gateway-api-key}

在项目根目录创建 `.env.local` 文件，并添加 AI Gateway API Key。该 Key 用于你的应用向 Vercel AI Gateway 进行身份验证。

```
touch .env.local
```

编辑 `.env.local` 文件：

```dotenv title=".env.local"
AI_GATEWAY_API_KEY=xxxxxxxxx
```

将 `xxxxxxxxx` 替换成实际的 Vercel AI Gateway API Key。

AI SDK 的 Vercel AI Gateway 供应商默认使用 `AI_GATEWAY_API_KEY` 环境变量。

## 创建 API 路由 {#create-an-api-route}

创建一个路由处理程序 `app/api/chat+api.ts`，并添加如下代码：

```tsx title="app/api/chat+api.ts"
import {
  streamText,
  UIMessage,
  convertToModelMessages,
  createUIMessageStreamResponse,
  toUIMessageStream,
} from 'ai';

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
    headers: {
      'Content-Type': 'application/octet-stream',
      'Content-Encoding': 'none',
    },
  });
}
```

来看看这段代码的执行过程：

1. 定义异步的 `POST` 请求处理程序，从请求体中提取 `messages`。该变量包含你和聊天机器人之间的对话历史，为聊天机器人下一次生成提供必要的上下文。
2. 调用从 `ai` 软件包中导入的 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/)。该函数接受一个配置对象，其中包含 `model` ID 字符串（通过 AI Gateway 解析）和第 1 步定义的 `messages`。还可以传入其他[设置](/zh-doc-ai-sdk/docs/ai-sdk-core/settings/)，进一步定制模型行为。
3. `streamText` 函数返回一个 [`StreamTextResult`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/#result-object)。将其 `stream` 传给 `toUIMessageStream`，再通过 `createUIMessageStreamResponse` 返回，以创建一个流式响应对象。
4. 最后，将结果返回客户端，让响应流式传输到客户端。

该 API 路由在 `/api/chat` 创建了一个 POST 请求端点。

如果已部署的 Expo API Route 尽管使用了上述流式响应头，却仍然对响应进行缓冲，请在不使用部署适配器的情况下测试相同的处理程序，以隔离问题的原因。作为临时解决方案，可以将聊天端点托管在独立的 Vercel Function 中，并将 `EXPO_PUBLIC_API_BASE_URL` 设置为该函数的基础 URL。

## 选择供应商 {#choosing-a-provider}

AI SDK 通过[第一方](https://ai-sdk.dev/providers/ai-sdk-providers)、[OpenAI 兼容](https://ai-sdk.dev/providers/openai-compatible-providers)和[社区](https://ai-sdk.dev/providers/community-providers)软件包支持数十家模型供应商。

本快速开始指南使用 [Vercel AI Gateway](https://vercel.com/ai-gateway) 供应商，它是默认的[全局供应商](/zh-doc-ai-sdk/docs/ai-sdk-core/provider-management/#global-provider-configuration)。这意味着可以在模型配置中使用简单的字符串来访问模型：

```ts
model: "anthropic/claude-sonnet-5.5";
```

也可以通过以下两种等效的方式显式导入和使用 Gateway 供应商：

```ts
// Option 1: Import from 'ai' package (included by default)
import { gateway } from 'ai';
model: gateway('anthropic/claude-sonnet-5.5');

// Option 2: Install and import from '@ai-sdk/gateway' package
import { gateway } from '@ai-sdk/gateway';
model: gateway('anthropic/claude-sonnet-5.5');
```

### 使用其他供应商 {#using-other-providers}

如果想使用不同的供应商，请安装对应的软件包并创建供应商实例。例如，直接使用 OpenAI：

```bash
pnpm add @ai-sdk/openai
```

```ts
import { openai } from '@ai-sdk/openai';

model: openai('gpt-6-astra');
```

#### 更新全局供应商 {#updating-the-global-provider}

可以更改默认的全局供应商，让应用内采用字符串形式的模型引用始终使用你偏好的供应商。进一步了解[供应商管理](/zh-doc-ai-sdk/docs/ai-sdk-core/provider-management/#global-provider-configuration)。

请根据你在整个应用中管理供应商的需求，选择最合适的方式。

## 接入 UI {#wire-up-the-ui}

现在已经创建了能够查询 LLM 的 API 路由，是时候配置前端了。AI SDK 的 [UI](https://ai-sdk.dev/docs/ai-sdk-ui) 软件包将聊天界面的复杂性抽象为一个 Hook：[`useChat`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/)。

使用下列代码更新根页面（`app/(tabs)/index.tsx`），展示聊天消息列表并提供用户消息输入框：

```tsx title="app/(tabs)/index.tsx"
import { generateAPIUrl } from '@/utils';
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';
import { fetch as expoFetch } from 'expo/fetch';
import { useState } from 'react';
import { View, TextInput, ScrollView, Text, SafeAreaView } from 'react-native';

export default function App() {
  const [input, setInput] = useState('');
  const { messages, error, sendMessage } = useChat({
    transport: new DefaultChatTransport({
      fetch: expoFetch as unknown as typeof globalThis.fetch,
      api: generateAPIUrl('/api/chat'),
    }),
    onError: error => console.error(error, 'ERROR'),
  });

  if (error) return <Text>{error.message}</Text>;

  return (
    <SafeAreaView style={{ height: '100%' }}>
      <View
        style={{
          height: '95%',
          display: 'flex',
          flexDirection: 'column',
          paddingHorizontal: 8,
        }}
      >
        <ScrollView style={{ flex: 1 }}>
          {messages.map(m => (
            <View key={m.id} style={{ marginVertical: 8 }}>
              <View>
                <Text style={{ fontWeight: 700 }}>{m.role}</Text>
                {m.parts.map((part, i) => {
                  switch (part.type) {
                    case 'text':
                      return <Text key={`${m.id}-${i}`}>{part.text}</Text>;
                  }
                })}
              </View>
            </View>
          ))}
        </ScrollView>

        <View style={{ marginTop: 8 }}>
          <TextInput
            style={{ backgroundColor: 'white', padding: 8 }}
            placeholder="Say something..."
            value={input}
            onChange={e => setInput(e.nativeEvent.text)}
            onSubmitEditing={e => {
              e.preventDefault();
              sendMessage({ text: input });
              setInput('');
            }}
            autoFocus={true}
          />
        </View>
      </View>
    </SafeAreaView>
  );
}
```

这个页面使用了 `useChat` Hook，它默认会使用之前创建的 `POST` API 路由（`/api/chat`）。该 Hook 提供处理用户输入和表单提交所需的函数与状态。`useChat` Hook 提供了多个实用函数及状态变量：

- `messages`：当前的聊天消息（由具有 `id`、`role` 和 `parts` 属性的对象组成的数组）。
- `sendMessage`：用于将消息发送至聊天 API 的函数。

组件使用本地状态（`useState`）管理输入框的值。提交表单时，通过输入文本调用 `sendMessage`，随后清空输入框。

通过消息的 `parts` 数组访问 LLM 的响应。每条消息都包含一个有序的 `parts` 数组，表示模型在响应中生成的全部内容。这些内容部分可以包含纯文本、推理 Token，以及下文将介绍的更多内容。`parts` 数组保留了模型输出的顺序，因此可以按照各部分生成的先后顺序进行显示或处理。

你使用 expo/fetch 函数而不是 Node 原生的 fetch，以便启用聊天响应的流式传输。这要求 Expo 52 或更高版本。

### 创建 API URL 生成器 {#create-the-api-url-generator}

由于使用 expo/fetch 而不是原生 fetch 来处理流式响应，因此需要一个 API URL 生成器，确保根据客户端环境（例如 Web 或移动端）选择正确的基础 URL 和格式。在项目根目录中创建一个名为 `utils.ts` 的文件，并添加以下代码：

```ts title="utils.ts"
import Constants from 'expo-constants';

export const generateAPIUrl = (relativePath: string) => {
  const origin = Constants.experienceUrl.replace('exp://', 'http://');

  const path = relativePath.startsWith('/') ? relativePath : `/${relativePath}`;

  if (process.env.NODE_ENV === 'development') {
    return origin.concat(path);
  }

  if (!process.env.EXPO_PUBLIC_API_BASE_URL) {
    throw new Error(
      'EXPO_PUBLIC_API_BASE_URL environment variable is not defined',
    );
  }

  return process.env.EXPO_PUBLIC_API_BASE_URL.concat(path);
};
```

该工具函数负责处理开发和生产环境中的 URL 生成，确保 API 调用在不同设备和配置下都能正确工作。

在部署到生产环境之前，必须在生产环境中设置 `EXPO_PUBLIC_API_BASE_URL` 环境变量。该变量应该指向 API 服务器的基础 URL。

## 运行应用 {#running-your-application}

至此，构建聊天机器人所需的功能已经齐备！使用以下命令启动应用：

```
pnpm expo
```

在浏览器中打开 `http://localhost:8081`，应该会看到一个输入框。输入一条消息进行测试，观察 AI 聊天机器人如何实时回应。AI SDK 让使用 Expo 构建 AI 聊天界面变得快速而简单。

如果在移动端遇到“Property `structuredClone` doesn't exist”错误，请添加[下文介绍的 Polyfill](#polyfills)。

## 为聊天机器人添加工具 {#enhance-your-chatbot-with-tools}

尽管大语言模型（LLM）具有惊人的生成能力，但在执行离散任务（例如数学运算）及与外部世界交互（例如获取天气）方面却并不擅长。[工具](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)正是为此而来。

工具是 LLM 可以调用的操作。可以将这些操作的结果返回给 LLM，供它生成下一次响应时参考。

例如，如果用户询问当前天气，没有工具时，模型只能根据训练数据提供一般性的信息。而有了天气工具，模型就可以获取并提供最新、针对特定地点的天气信息。

现在，我们通过添加一个简单的天气工具来增强聊天机器人。

### 更新 API 路由 {#update-your-api-route}

修改 `app/api/chat+api.ts`，加入新的天气工具：

```tsx title="app/api/chat+api.ts" {9,18-32}
import {
  streamText,
  UIMessage,
  convertToModelMessages,
  tool,
  createUIMessageStreamResponse,
  toUIMessageStream,
} from 'ai';
import { z } from 'zod';

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
    tools: {
      weather: tool({
        description: 'Get the weather in a location (fahrenheit)',
        inputSchema: z.object({
          location: z.string().describe('The location to get the weather for'),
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

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
    headers: {
      'Content-Type': 'application/octet-stream',
      'Content-Encoding': 'none',
    },
  });
}
```

在更新后的代码中：

1. 从 `ai` 软件包导入 `tool` 函数，同时从 `zod` 导入用于 Schema 验证的 `z`。
2. 定义一个包含 `weather` 工具的 `tools` 对象。此工具：
   - 包含一个描述，帮助模型理解何时使用它。
   - 使用 Zod Schema 定义 `inputSchema`，指定执行工具需要一个 `location` 字符串。模型会尝试从对话上下文中提取这个输入。如果不能，就会向用户询问缺失的信息。
   - 定义一个异步的 `execute` 函数，模拟获取天气数据的操作（本例中返回随机温度）。该函数在服务器上运行，因此也可以从外部 API 获取真实数据。

现在聊天机器人可以“获取”用户询问的任意地点的天气信息。当模型判断需要使用天气工具时，将生成一个带有所需输入的工具调用。随后会自动运行 `execute` 函数，并将工具输出作为 `tool` 消息添加到 `messages` 中。

可能需要重新启动开发服务器，才能使更改生效。

试着询问“What's the weather in New York?”（纽约的天气如何？），观察模型如何使用新的工具。

注意到 UI 中的空白响应了吗？这是因为模型没有生成文本响应，而是生成了工具调用。在客户端，可以通过 `message.parts` 数组中的 `tool-weather` 内容部分访问工具调用及随后的工具结果。

工具内容部分的命名始终为 `tool-{toolName}`，其中 `{toolName}` 是定义工具时使用的键。这里将工具定义为 `weather`，因此内容部分的类型为 `tool-weather`。

### 更新 UI {#update-the-ui}

要在 UI 中展示天气工具的调用，请更新 `app/(tabs)/index.tsx` 文件：

```tsx title="app/(tabs)/index.tsx" {31-35}
import { generateAPIUrl } from '@/utils';
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';
import { fetch as expoFetch } from 'expo/fetch';
import { useState } from 'react';
import { View, TextInput, ScrollView, Text, SafeAreaView } from 'react-native';

export default function App() {
  const [input, setInput] = useState('');
  const { messages, error, sendMessage } = useChat({
    transport: new DefaultChatTransport({
      fetch: expoFetch as unknown as typeof globalThis.fetch,
      api: generateAPIUrl('/api/chat'),
    }),
    onError: error => console.error(error, 'ERROR'),
  });

  if (error) return <Text>{error.message}</Text>;

  return (
    <SafeAreaView style={{ height: '100%' }}>
      <View
        style={{
          height: '95%',
          display: 'flex',
          flexDirection: 'column',
          paddingHorizontal: 8,
        }}
      >
        <ScrollView style={{ flex: 1 }}>
          {messages.map(m => (
            <View key={m.id} style={{ marginVertical: 8 }}>
              <View>
                <Text style={{ fontWeight: 700 }}>{m.role}</Text>
                {m.parts.map((part, i) => {
                  switch (part.type) {
                    case 'text':
                      return <Text key={`${m.id}-${i}`}>{part.text}</Text>;
                    case 'tool-weather':
                      return (
                        <Text key={`${m.id}-${i}`}>
                          {JSON.stringify(part, null, 2)}
                        </Text>
                      );
                  }
                })}
              </View>
            </View>
          ))}
        </ScrollView>

        <View style={{ marginTop: 8 }}>
          <TextInput
            style={{ backgroundColor: 'white', padding: 8 }}
            placeholder="Say something..."
            value={input}
            onChange={e => setInput(e.nativeEvent.text)}
            onSubmitEditing={e => {
              e.preventDefault();
              sendMessage({ text: input });
              setInput('');
            }}
            autoFocus={true}
          />
        </View>
      </View>
    </SafeAreaView>
  );
}
```

可能需要重新启动开发服务器，才能使更改生效。

通过这一变更，你更新了 UI，使其能够处理不同消息内容部分。对于文本部分，依然沿用之前的方式来显示文本；对于天气工具调用，则会展示工具调用及其结果的 JSON 表示。

现在，询问天气时，你将在聊天界面中看到工具调用及其结果。

## 启用多步骤工具调用 {#enabling-multi-step-tool-calls}

你可能注意到了，虽然聊天界面已经显示工具结果，但模型并未利用这些信息回答最初的问题。这是因为模型一旦生成工具调用，从技术上讲就已经完成了这次生成。

为解决这个问题，可以通过 `stopWhen` 启用多步骤工具调用。默认情况下，`stopWhen` 设置为 `isStepCount(1)`，这意味着存在工具结果时，会在第一个步骤后停止生成。通过更改这个条件，可以允许模型自动将工具结果发送回自身以触发后续生成，直至满足指定的停止条件。在这个场景中，我们希望模型继续生成，以便利用天气工具的结果回答最初的问题。

### 更新 API 路由 {#update-your-api-route-1}

修改 `app/api/chat+api.ts` 文件，加入 `stopWhen` 条件：

```tsx title="app/api/chat+api.ts" {19}
import {
  streamText,
  UIMessage,
  convertToModelMessages,
  tool,
  isStepCount,
  createUIMessageStreamResponse,
  toUIMessageStream,
} from 'ai';
import { z } from 'zod';

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
    stopWhen: isStepCount(5),
    tools: {
      weather: tool({
        description: 'Get the weather in a location (fahrenheit)',
        inputSchema: z.object({
          location: z.string().describe('The location to get the weather for'),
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

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
    headers: {
      'Content-Type': 'application/octet-stream',
      'Content-Encoding': 'none',
    },
  });
}
```

可能需要重新启动开发服务器，才能使更改生效。

回到 Expo 应用中询问某个地点的天气。现在应该能看到模型利用天气工具结果来回答问题。

设置 `stopWhen: isStepCount(5)` 后，对于每次给定的生成过程，允许模型最多执行 5 个“步骤”。这支持更复杂的交互，也让模型在必要时能够通过多个步骤收集和处理信息。可以再添加一个将华氏温度转换成摄氏温度的工具，实际观察这一机制。

### 添加更多工具 {#add-more-tools}

更新 `app/api/chat+api.ts`，添加一个将华氏温度转换成摄氏温度的新工具：

```tsx title="app/api/chat+api.ts" {34-47}
import {
  streamText,
  UIMessage,
  convertToModelMessages,
  tool,
  isStepCount,
  createUIMessageStreamResponse,
  toUIMessageStream,
} from 'ai';
import { z } from 'zod';

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
    stopWhen: isStepCount(5),
    tools: {
      weather: tool({
        description: 'Get the weather in a location (fahrenheit)',
        inputSchema: z.object({
          location: z.string().describe('The location to get the weather for'),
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
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
    headers: {
      'Content-Type': 'application/octet-stream',
      'Content-Encoding': 'none',
    },
  });
}
```

可能需要重新启动开发服务器，才能使更改生效。

### 更新 UI 以支持新工具 {#update-the-ui-for-the-new-tool}

为了在 UI 中展示温度转换工具的调用，请更新 `app/(tabs)/index.tsx`，处理新的工具内容部分：

```tsx title="app/(tabs)/index.tsx" {39-45}
import { generateAPIUrl } from '@/utils';
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';
import { fetch as expoFetch } from 'expo/fetch';
import { useState } from 'react';
import { View, TextInput, ScrollView, Text, SafeAreaView } from 'react-native';

export default function App() {
  const [input, setInput] = useState('');
  const { messages, error, sendMessage } = useChat({
    transport: new DefaultChatTransport({
      fetch: expoFetch as unknown as typeof globalThis.fetch,
      api: generateAPIUrl('/api/chat'),
    }),
    onError: error => console.error(error, 'ERROR'),
  });

  if (error) return <Text>{error.message}</Text>;

  return (
    <SafeAreaView style={{ height: '100%' }}>
      <View
        style={{
          height: '95%',
          display: 'flex',
          flexDirection: 'column',
          paddingHorizontal: 8,
        }}
      >
        <ScrollView style={{ flex: 1 }}>
          {messages.map(m => (
            <View key={m.id} style={{ marginVertical: 8 }}>
              <View>
                <Text style={{ fontWeight: 700 }}>{m.role}</Text>
                {m.parts.map((part, i) => {
                  switch (part.type) {
                    case 'text':
                      return <Text key={`${m.id}-${i}`}>{part.text}</Text>;
                    case 'tool-weather':
                    case 'tool-convertFahrenheitToCelsius':
                      return (
                        <Text key={`${m.id}-${i}`}>
                          {JSON.stringify(part, null, 2)}
                        </Text>
                      );
                  }
                })}
              </View>
            </View>
          ))}
        </ScrollView>

        <View style={{ marginTop: 8 }}>
          <TextInput
            style={{ backgroundColor: 'white', padding: 8 }}
            placeholder="Say something..."
            value={input}
            onChange={e => setInput(e.nativeEvent.text)}
            onSubmitEditing={e => {
              e.preventDefault();
              sendMessage({ text: input });
              setInput('');
            }}
            autoFocus={true}
          />
        </View>
      </View>
    </SafeAreaView>
  );
}
```

可能需要重新启动开发服务器，才能使更改生效。

现在，当你询问“What's the weather in New York in celsius?”（纽约现在的天气以摄氏度表示是多少？），应该能看到更完整的交互过程：

1. 模型将调用天气工具，查询纽约的天气。
2. 界面将显示工具结果。
3. 随后模型会调用温度转换工具，将华氏温度转换为摄氏温度。
4. 模型利用这些信息，以自然语言回答有关纽约天气的问题。

这种多步骤方式让模型可以收集并使用信息，提供更准确且符合上下文的响应，大大提高聊天机器人的实用性。

这个简单的示例演示了如何借助工具扩展模型能力。还可以创建更复杂的工具，与真实 API、数据库或任何其他外部系统集成，让模型实时访问和处理现实世界的数据。工具弥合了模型的知识截止时间与当前信息之间的差距。

## Polyfill（兼容性填充） {#polyfills}

取决于你的配置和目标平台，AI SDK 内部使用的一些函数可能无法在 Expo 运行时中使用。

首先安装以下软件包：

```bash
pnpm add @ungap/structured-clone @stardazed/streams-text-encoding
```

然后在项目根目录新建一个文件，写入以下 Polyfill：

```ts title="polyfills.js"
import { Platform } from 'react-native';
import structuredClone from '@ungap/structured-clone';

if (Platform.OS !== 'web') {
  const setupPolyfills = async () => {
    const { polyfillGlobal } =
      await import('react-native/Libraries/Utilities/PolyfillFunctions');

    const { TextEncoderStream, TextDecoderStream } =
      await import('@stardazed/streams-text-encoding');

    if (!('structuredClone' in global)) {
      polyfillGlobal('structuredClone', () => structuredClone);
    }

    polyfillGlobal('TextEncoderStream', () => TextEncoderStream);
    polyfillGlobal('TextDecoderStream', () => TextDecoderStream);
  };

  setupPolyfills();
}

export {};
```

最后，在根目录的 `_layout.tsx` 中导入这些 Polyfill：

```ts title="_layout.tsx"
import '@/polyfills';
```

## 接下来 {#where-to-next}

你已经使用 AI SDK 构建了一个 AI 聊天机器人！现在有几个方向可以继续探索：

- 如需进一步了解 AI SDK，请阅读[文档](https://ai-sdk.dev/docs)。
- 如果对更深入的指南感兴趣，参阅 [RAG（检索增强生成）](https://ai-sdk.dev/cookbook/guides/rag-chatbot)与[多模态聊天机器人](https://ai-sdk.dev/cookbook/guides/multi-modal-chatbot)指南。
- 如果希望快速启动你的第一个 AI 项目，探索可用的[模板](https://vercel.com/templates?type=ai)。
