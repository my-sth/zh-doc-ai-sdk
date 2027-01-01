---
title: "生成式用户界面"
slug: "docs/ai-sdk-ui/generative-user-interfaces"
original: "https://ai-sdk.dev/docs/ai-sdk-ui/generative-user-interfaces"
sourceHash: "5c7f595b80568876c43f1f3e6b151ecbd57ccabdb769370f6e80938d96ad5856"
---

生成式用户界面（generative UI）是让大语言模型（LLM）超越文本、能够“生成 UI”的过程。它为用户创造更富吸引力、更具 AI 原生特征的体验。

生成式 UI 的核心是[工具](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)，即你提供给模型、用于执行专门任务的函数，例如获取指定地点的天气。模型可以根据对话上下文决定何时以及如何使用这些工具。

生成式 UI 是将工具调用结果与 React 组件连接起来的过程。具体工作方式如下：

1. 向模型提供提示词或对话历史，以及一组工具。
2. 根据上下文，模型可能决定调用某个工具。
3. 如果调用了工具，它就会执行并返回数据。
4. 随后可以将此数据传给 React 组件进行渲染。

通过将工具结果传给 React 组件，你可以创建更有吸引力、更能适应自身需求的生成式 UI 体验。

## 构建生成式 UI 聊天界面 {#build-a-generative-ui-chat-interface}

让我们创建一个既能处理基于文本的对话，又能根据模型响应融入动态 UI 元素的聊天界面。

### 基础聊天实现 {#basic-chat-implementation}

首先使用 `useChat` Hook 实现基本聊天功能：

```tsx title="app/page.tsx"
'use client';

import { useChat } from '@ai-sdk/react';
import { useState } from 'react';

export default function Page() {
  const [input, setInput] = useState('');
  const { messages, sendMessage } = useChat();

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    sendMessage({ text: input });
    setInput('');
  };

  return (
    <div>
      {messages.map(message => (
        <div key={message.id}>
          <div>{message.role === 'user' ? 'User: ' : 'AI: '}</div>
          <div>
            {message.parts.map((part, index) => {
              if (part.type === 'text') {
                return <span key={index}>{part.text}</span>;
              }
              return null;
            })}
          </div>
        </div>
      ))}

      <form onSubmit={handleSubmit}>
        <input
          value={input}
          onChange={e => setInput(e.target.value)}
          placeholder="Type a message..."
        />
        <button type="submit">Send</button>
      </form>
    </div>
  );
}
```

为了处理聊天请求与模型响应，配置一个 API 路由：

```ts title="app/api/chat/route.ts"
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  isStepCount,
  streamText,
  toUIMessageStream,
  UIMessage,
} from 'ai';

export async function POST(request: Request) {
  const { messages }: { messages: UIMessage[] } = await request.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    instructions: 'You are a friendly assistant!',
    messages: await convertToModelMessages(messages),
    stopWhen: isStepCount(5),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

该 API 路由使用 `streamText` 函数处理聊天消息，并将模型响应流式传回客户端。

### 创建工具 {#create-a-tool}

在用动态 UI 元素增强聊天界面之前，需要创建一个工具以及对应的 React 组件。工具允许模型执行特定操作，例如获取天气信息。

创建一个名为 `ai/tools.ts` 的新文件，内容如下：

```ts title="ai/tools.ts"
import { tool as createTool } from 'ai';
import { z } from 'zod';

export const weatherTool = createTool({
  description: 'Display the weather for a location',
  inputSchema: z.object({
    location: z.string().describe('The location to get the weather for'),
  }),
  execute: async function ({ location }) {
    await new Promise(resolve => setTimeout(resolve, 2000));
    return { weather: 'Sunny', temperature: 75, location };
  },
});

export const tools = {
  displayWeather: weatherTool,
};
```

在此文件中，你创建了一个名为 `weatherTool` 的工具。该工具模拟获取指定地点的天气信息。工具将在 2 秒延迟后返回模拟数据。在真实应用中，需要用实际调用天气服务的 API 取代此模拟行为。

### 更新 API 路由 {#update-the-api-route}

更新 API 路由，将你定义的工具包含在内：

```ts title="app/api/chat/route.ts" {10,15,20}
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  isStepCount,
  streamText,
  toUIMessageStream,
  UIMessage,
} from 'ai';
import { tools } from '@/ai/tools';

export async function POST(request: Request) {
  const { messages }: { messages: UIMessage[] } = await request.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    instructions: 'You are a friendly assistant!',
    messages: await convertToModelMessages(messages),
    stopWhen: isStepCount(5),
    tools,
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

既然已定义工具并将其添加到了 `streamText` 调用中，接下来构建 React 组件，用于显示该工具返回的天气信息。

### 创建 UI 组件 {#create-ui-components}

创建一个名为 `components/weather.tsx` 的新文件：

```tsx title="components/weather.tsx"
type WeatherProps = {
  temperature: number;
  weather: string;
  location: string;
};

export const Weather = ({ temperature, weather, location }: WeatherProps) => {
  return (
    <div>
      <h2>Current Weather for {location}</h2>
      <p>Condition: {weather}</p>
      <p>Temperature: {temperature}°C</p>
    </div>
  );
};
```

该组件将展示指定地点的天气信息。它接收三个 props：`temperature`、`weather` 与 `location`（正好是 `weatherTool` 返回的内容）。

### 渲染 Weather 组件 {#render-the-weather-component}

现在工具和对应的 React 组件都已准备就绪，将它们集成到聊天界面中。模型调用天气工具时，你将渲染 Weather 组件。

要检查模型是否调用了工具，可以检查 UIMessage 对象的 `parts` 数组中是否包含工具专属的 part。在 AI SDK 5.0 中，工具 parts 使用具有明确类型的命名：`tool-${toolName}`，而非通用类型。

更新 `page.tsx` 文件：

```tsx title="app/page.tsx" {4,9,14-15,19-46}
'use client';

import { useChat } from '@ai-sdk/react';
import { useState } from 'react';
import { Weather } from '@/components/weather';

export default function Page() {
  const [input, setInput] = useState('');
  const { messages, sendMessage } = useChat();

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    sendMessage({ text: input });
    setInput('');
  };

  return (
    <div>
      {messages.map(message => (
        <div key={message.id}>
          <div>{message.role === 'user' ? 'User: ' : 'AI: '}</div>
          <div>
            {message.parts.map((part, index) => {
              if (part.type === 'text') {
                return <span key={index}>{part.text}</span>;
              }

              if (part.type === 'tool-displayWeather') {
                switch (part.state) {
                  case 'input-available':
                    return <div key={index}>Loading weather...</div>;
                  case 'output-available':
                    return (
                      <div key={index}>
                        <Weather {...part.output} />
                      </div>
                    );
                  case 'output-error':
                    return <div key={index}>Error: {part.errorText}</div>;
                  default:
                    return null;
                }
              }

              return null;
            })}
          </div>
        </div>
      ))}

      <form onSubmit={handleSubmit}>
        <input
          value={input}
          onChange={e => setInput(e.target.value)}
          placeholder="Type a message..."
        />
        <button type="submit">Send</button>
      </form>
    </div>
  );
}
```

在这段更新后的代码中，你：

1. 使用 `useState` 手动管理输入状态，而非使用内置的 `input` 与 `handleInputChange`。
2. 使用 `sendMessage` 而非 `handleSubmit` 来发送消息。
3. 检查每条消息的 `parts` 数组，识别不同内容类型。
4. 处理类型为 `tool-displayWeather` 的工具 parts 及其不同状态（`input-available`、`output-available`、`output-error`）。

这种方式允许你根据模型响应动态渲染 UI 组件，创建更具交互性且能够感知上下文的聊天体验。

## 扩展生成式 UI 应用 {#expanding-your-generative-ui-application}

通过添加更多工具与组件，可以增强聊天应用，创造更丰富、更多用途的用户体验。下面介绍如何扩展应用。

### 添加更多工具 {#adding-more-tools}

要添加更多工具，只需在 `ai/tools.ts` 文件中定义它们：

```ts
// Add a new stock tool
export const stockTool = createTool({
  description: 'Get price for a stock',
  inputSchema: z.object({
    symbol: z.string().describe('The stock symbol to get the price for'),
  }),
  execute: async function ({ symbol }) {
    // Simulated API call
    await new Promise(resolve => setTimeout(resolve, 2000));
    return { symbol, price: 100 };
  },
});

// Update the tools object
export const tools = {
  displayWeather: weatherTool,
  getStockPrice: stockTool,
};
```

现在，创建一个名为 `components/stock.tsx` 的新文件：

```tsx
type StockProps = {
  price: number;
  symbol: string;
};

export const Stock = ({ price, symbol }: StockProps) => {
  return (
    <div>
      <h2>Stock Information</h2>
      <p>Symbol: {symbol}</p>
      <p>Price: ${price}</p>
    </div>
  );
};
```

最后，更新 `page.tsx` 文件以包含新的 Stock 组件：

```tsx
'use client';

import { useChat } from '@ai-sdk/react';
import { useState } from 'react';
import { Weather } from '@/components/weather';
import { Stock } from '@/components/stock';

export default function Page() {
  const [input, setInput] = useState('');
  const { messages, sendMessage } = useChat();

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    sendMessage({ text: input });
    setInput('');
  };

  return (
    <div>
      {messages.map(message => (
        <div key={message.id}>
          <div>{message.role}</div>
          <div>
            {message.parts.map((part, index) => {
              if (part.type === 'text') {
                return <span key={index}>{part.text}</span>;
              }

              if (part.type === 'tool-displayWeather') {
                switch (part.state) {
                  case 'input-available':
                    return <div key={index}>Loading weather...</div>;
                  case 'output-available':
                    return (
                      <div key={index}>
                        <Weather {...part.output} />
                      </div>
                    );
                  case 'output-error':
                    return <div key={index}>Error: {part.errorText}</div>;
                  default:
                    return null;
                }
              }

              if (part.type === 'tool-getStockPrice') {
                switch (part.state) {
                  case 'input-available':
                    return <div key={index}>Loading stock price...</div>;
                  case 'output-available':
                    return (
                      <div key={index}>
                        <Stock {...part.output} />
                      </div>
                    );
                  case 'output-error':
                    return <div key={index}>Error: {part.errorText}</div>;
                  default:
                    return null;
                }
              }

              return null;
            })}
          </div>
        </div>
      ))}

      <form onSubmit={handleSubmit}>
        <input
          type="text"
          value={input}
          onChange={e => setInput(e.target.value)}
        />
        <button type="submit">Send</button>
      </form>
    </div>
  );
}
```

遵循这种模式，就可以继续添加更多工具与组件，扩展生成式 UI 应用的能力。

---

## 延伸阅读 {#ai-sdk-read-more}

- [对象生成](/zh-doc-ai-sdk/docs/ai-sdk-ui/object-generation/)：了解如何使用 `useObject` Hook。
- [流式传输自定义数据](/zh-doc-ai-sdk/docs/ai-sdk-ui/streaming-data/)：了解如何将自定义数据从服务端流式传输到客户端。
- [错误处理](/zh-doc-ai-sdk/docs/ai-sdk-ui/error-handling/)：了解如何在 AI SDK UI 中处理错误。
- [Transport](/zh-doc-ai-sdk/docs/ai-sdk-ui/transport/)：了解如何为 `useChat` 使用自定义 transport。
