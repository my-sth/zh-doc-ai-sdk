---
title: "Angular"
slug: "docs/getting-started/angular"
original: "https://ai-sdk.dev/docs/getting-started/angular"
sourceHash: "99ff81c1a638e80f8bceadeb9131501cdfec229226e0bf76d1f14c7900e646e0"
---

AI SDK 是一个功能强大的 TypeScript 库，旨在帮助开发者构建 AI 应用。

在本快速开始教程中，你将使用 Angular 和 Express 后端构建一个带有流式聊天界面的简单 Agent。在这个过程中，你将学习在项目中使用 AI SDK 所必需的一些关键概念与技巧。

如果不熟悉[提示词工程](/zh-doc-ai-sdk/docs/advanced/prompt-engineering/)和 [HTTP 流式传输](/zh-doc-ai-sdk/docs/foundations/streaming/)的概念，可以选择先阅读相应文档。

## 前置条件 {#prerequisites}

按照本快速开始指南操作，需要准备：

- 本地开发环境已安装 Node.js 24.15 或更高版本（或其他 [Angular 支持的版本](https://angular.dev/reference/versions)）及 pnpm。
- 一个 [Vercel AI Gateway](https://vercel.com/ai-gateway) API Key。

如果尚未获取 Vercel AI Gateway API Key，可以访问 Vercel 网站[注册](https://vercel.com/d?to=%2F%5Bteam%5D%2F%7E%2Fai&title=Go+to+AI+Gateway)获取。

## 搭建应用 {#set-up-your-application}

使用 Angular CLI 创建一个新的 Angular 应用：

```
pnpm dlx @angular/cli@latest new my-ai-app --defaults --ssr=false --package-manager=pnpm
```

这将创建一个独立（standalone）的 Angular 应用。本指南采用客户端渲染，并使用独立的 Express 服务器提供聊天 API。

进入新创建的目录：

```
cd my-ai-app
```

### 安装依赖 {#install-dependencies}

安装 `ai` 和 `@ai-sdk/angular`，它们分别是 AI 软件包和 AI SDK 的 Angular 绑定。还要安装后端使用的 `express`、用于加载环境变量的 `dotenv`，以及用于定义工具输入的 `zod`。

```bash
pnpm add ai @ai-sdk/angular express dotenv zod
```

安装 TypeScript 运行工具和服务器类型定义：

```bash
pnpm add -D tsx @types/express @types/node
```

本指南使用随 `ai` 软件包提供的 Vercel AI Gateway 供应商。只用一个 API Key 即可访问数百个模型，也可以切换至其他 [AI SDK 供应商](https://ai-sdk.dev/providers/ai-sdk-providers)。

### 配置 AI Gateway API Key {#configure-your-ai-gateway-api-key}

在项目根目录创建一个 `.env` 文件：

```dotenv title=".env"
AI_GATEWAY_API_KEY=xxxxxxxxx
```

将 `xxxxxxxxx` 替换成实际的 Vercel AI Gateway API Key。Express 服务器会通过 `dotenv` 加载这个文件，AI SDK 的 Gateway 供应商则会自动读取 `AI_GATEWAY_API_KEY` 环境变量。请将 API Key 保存在服务器端，并将 `.env` 添加到 `.gitignore` 中。

## 创建 API 路由 {#create-an-api-route}

在项目根目录创建 `server.ts` 文件并添加以下代码：

```ts title="server.ts"
import {
  streamText,
  type UIMessage,
  convertToModelMessages,
  pipeUIMessageStreamToResponse,
  toUIMessageStream,
} from 'ai';
import 'dotenv/config';
import express from 'express';

const app = express();
app.use(express.json());

app.post('/api/chat', async (req, res) => {
  const { messages }: { messages: UIMessage[] } = req.body;

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
  });

  await pipeUIMessageStreamToResponse({
    response: res,
    stream: toUIMessageStream({ stream: result.stream }),
  });
});

app.listen(3000, '127.0.0.1', () => {
  console.log('Chat API listening on http://127.0.0.1:3000');
});
```

服务器监听 `127.0.0.1` 地址，让开发 API 仅在本机访问。上述代码创建了 `POST /api/chat` 端点。我们来看看服务器接收到请求时发生了什么：

1. `express.json()` 解析请求体，其中包含对话的 `UIMessage` 对象。
2. [`convertToModelMessages`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/convert-to-model-messages/) 将 UI 消息转换成模型所需的格式。
3. [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 通过 AI Gateway 调用模型。
4. `toUIMessageStream` 将模型输出转换成 UI 消息流格式，之后 `pipeUIMessageStreamToResponse` 将其作为服务器发送事件（SSE）写入 Express 响应。

### 配置开发代理 {#configure-the-development-proxy}

在项目根目录创建 `proxy.conf.json` 文件：

```json title="proxy.conf.json"
{
  "/api/**": {
    "target": "http://127.0.0.1:3000"
  }
}
```

使用此代理配置启动 Angular 后，对 `/api/chat` 的请求将转发到 Express 服务器。浏览器可以使用相对 URL `/api/chat`，这也是 AI SDK 的 `Chat` 类的默认端点。

该代理适用于本地开发。部署时，应将 `/api/chat` 路由至你的后端，或通过 [`DefaultChatTransport`](/zh-doc-ai-sdk/docs/ai-sdk-ui/transport/) 配置不同的 API URL。

## 选择供应商 {#choosing-a-provider}

AI SDK 通过[第一方](https://ai-sdk.dev/providers/ai-sdk-providers)、[OpenAI 兼容](https://ai-sdk.dev/providers/openai-compatible-providers)和[社区](https://ai-sdk.dev/providers/community-providers)软件包支持数十家模型供应商。

本快速开始指南使用 [Vercel AI Gateway](https://vercel.com/ai-gateway) 供应商，它也是默认的[全局供应商](/zh-doc-ai-sdk/docs/ai-sdk-core/provider-management/#global-provider-configuration)。可以在服务器配置中通过一个字符串选择模型：

```ts
model: "anthropic/claude-sonnet-5.5";
```

如果希望直接使用某个供应商，请安装其软件包并创建供应商实例。进一步了解[供应商管理](/zh-doc-ai-sdk/docs/ai-sdk-core/provider-management/#global-provider-configuration)。

## 接入 UI {#wire-up-the-ui}

`@ai-sdk/angular` 软件包提供了一个 `Chat` 类，用于管理消息、流式传输响应，并暴露当前请求的状态。其状态依托 Angular Signals 实现，因此模板会随着新内容到达而更新。

将 `src/app/app.ts` 替换为如下组件：

```ts title="src/app/app.ts"
import { JsonPipe } from '@angular/common';
import { Component, signal } from '@angular/core';
import { Chat } from '@ai-sdk/angular';

@Component({
  selector: 'app-root',
  imports: [JsonPipe],
  template: `
    <main>
      @for (message of chat.messages; track message.id) {
        <div>
          <strong>{{ message.role === 'user' ? 'User' : 'AI' }}:</strong>
          @for (part of message.parts; track $index) {
            @if (part.type === 'text') {
              <p style="white-space: pre-wrap">{{ part.text }}</p>
            } @else if (part.type.startsWith('tool-')) {
              <pre>{{ part | json }}</pre>
            }
          }
        </div>
      }

      @if (chat.status === 'submitted') {
        <p>Waiting for a response...</p>
      }

      @if (chat.error; as error) {
        <p role="alert">{{ error.message }}</p>
      }

      <form (submit)="sendMessage($event)">
        <label for="message">Your message</label>
        <input
          id="message"
          #messageInput
          [value]="input()"
          (input)="input.set(messageInput.value)"
        />
        <button
          type="submit"
          [disabled]="
            chat.status === 'submitted' || chat.status === 'streaming'
          "
        >
          Send
        </button>
        @if (chat.status === 'submitted' || chat.status === 'streaming') {
          <button type="button" (click)="chat.stop()">Stop</button>
        }
      </form>
    </main>
  `,
})
export class App {
  readonly chat = new Chat({});
  readonly input = signal('');

  sendMessage(event: Event) {
    event.preventDefault();
    const text = this.input().trim();

    if (
      !text ||
      this.chat.status === 'submitted' ||
      this.chat.status === 'streaming'
    ) {
      return;
    }

    this.chat.sendMessage({ text });
    this.input.set('');
  }
}
```

较早的 Angular 项目可能将根组件文件命名为 `app.component.ts`，并将类命名为 `AppComponent`。如果使用已有项目，请保留其文件名和类名，以确保 `src/main.ts` 中的导入仍然有效。

该组件创建了一个 `Chat` 实例，并使用其响应式属性：

- `messages` 包含对话。每条消息都有一个 `role` 和一个有序的 `parts` 数组。
- `sendMessage` 向 `/api/chat` 发送用户消息，然后将响应流式传入 `messages`。
- `status` 表示聊天处于就绪、已提交、流式传输或错误状态。
- `error` 包含最近一次请求的错误。
- `stop` 取消当前响应。

通过 `chat.messages`、`chat.status` 和 `chat.error` 读取这些属性。`Chat` 类负责管理底层的 Signals。输入框使用独立的 Angular Signal，通过 `input()` 读取它。

模板会在文本内容部分到达时将它们渲染出来，并使用 Angular 的 `JsonPipe` 展示工具调用和工具结果。接下来将添加这一功能。

## 运行应用 {#running-your-application}

在一个终端中，从项目根目录启动 Express 后端：

```
pnpm exec tsx watch server.ts
```

在第二个终端中，从同一个目录启动 Angular 开发服务器：

```
pnpm exec ng serve --proxy-config proxy.conf.json
```

打开 `http://localhost:4200`，输入一条消息，观察响应如何流式传入聊天界面。

如果修改了 `proxy.conf.json`，请重新启动 Angular 开发服务器，使其加载新配置。

## 为聊天机器人添加工具 {#enhance-your-chatbot-with-tools}

[工具](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)允许模型请求执行操作，例如查询天气。服务器执行操作后将结果返回给模型。

将 `server.ts` 替换为以下代码，添加一个天气工具：

```ts title="server.ts"
import {
  streamText,
  type UIMessage,
  convertToModelMessages,
  pipeUIMessageStreamToResponse,
  toUIMessageStream,
  tool,
  isStepCount,
} from 'ai';
import 'dotenv/config';
import express from 'express';
import * as z4 from 'zod/v4';

const app = express();
app.use(express.json());

app.post('/api/chat', async (req, res) => {
  const { messages }: { messages: UIMessage[] } = req.body;

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
    stopWhen: isStepCount(5),
    tools: {
      weather: tool({
        description: 'Get the weather in a location (fahrenheit)',
        inputSchema: z4.object({
          location: z4.string().describe('The location to get the weather for'),
        }),
        execute: async ({ location }) => {
          const temperature = Math.round(Math.random() * (90 - 32) + 32);
          return { location, temperature };
        },
      }),
    },
  });

  await pipeUIMessageStreamToResponse({
    response: res,
    stream: toUIMessageStream({ stream: result.stream }),
  });
});

app.listen(3000, '127.0.0.1', () => {
  console.log('Chat API listening on http://127.0.0.1:3000');
});
```

`weather` 工具包含一个描述、一个输入 Schema 和一个 `execute` 函数。模型使用描述判断何时应该调用该工具，并使用 Schema 生成工具输入。服务器随后执行这个函数并返回结果。

此示例返回模拟的温度。可以将该函数替换为天气 API 调用，以返回真实数据。

### 启用多步骤工具调用 {#enabling-multi-step-tool-calls}

默认情况下，生成过程在完成一个步骤后停止。设置 `stopWhen: isStepCount(5)` 允许模型在收到工具结果后继续生成，最多执行五个步骤。这样一来，模型可以使用返回的天气数据回答原始问题。

在聊天界面中询问“What's the weather in San Francisco?”（旧金山的天气如何？）。模板首先以 JSON 格式显示 `tool-weather` 内容部分，随后显示模型的文本响应。前端无须作任何修改：`Chat` 类已经支持处理 UI 消息流中的工具内容部分。

## 接下来 {#where-to-go-next}

你已经构建了一个能够流式传输响应、调用工具，并在多步骤生成中使用工具结果的 Angular 聊天界面。

- 探索 [Angular 示例](https://github.com/vercel/ai/tree/main/examples/angular)，其中包含聊天、文本补全及结构化输出示例。
- 进一步了解 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/) 和[工具及工具调用](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)。
- 使用[传输 API](/zh-doc-ai-sdk/docs/ai-sdk-ui/transport/)将 Angular 前端连接到已有后端。
