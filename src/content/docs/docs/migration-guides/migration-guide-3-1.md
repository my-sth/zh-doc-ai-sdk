---
title: "将 AI SDK 3.0 迁移到 3.1"
slug: "docs/migration-guides/migration-guide-3-1"
original: "https://ai-sdk.dev/docs/migration-guides/migration-guide-3-1"
sourceHash: "df342d1a7cd9083f86e197dddb6ccb1d852f9eb09775e13da082c94d186be50e"
---

有关该版本的更多信息，请查看 [AI SDK 3.1 发布博客](https://vercel.com/blog/vercel-ai-sdk-3-1-modelfusion-joins-the-team)。

本指南将帮助你：

- 升级到 AI SDK 3.1。
- 从旧版供应商迁移到 AI SDK Core。
- 从 [`render`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/render/) 迁移到 [`streamUI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/)。

升级到 AI SDK 3.1 并不要求使用新发布的 AI SDK Core API 或 [`streamUI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/) 函数。

## 升级 {#upgrading}

### AI SDK {#ai-sdk}

若要升级至 AI SDK 3.1 版本，请使用你偏好的包管理器运行以下命令：

```
pnpm add ai@3.1
```

## 后续步骤 {#next-steps}

AI SDK 3.1 的发布引入若干新功能，改进了使用 SDK 构建 AI 应用的方式：

- AI SDK Core：用于与大型语言模型（LLM）交互的全新统一 API。
- [`streamUI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/)：基于 AI SDK Core 函数构建的新抽象，简化了流式 UI 的构建。

## 从旧版供应商迁移到 AI SDK Core {#migrating-from-legacy-providers-to-ai-sdk-core}

在 AI SDK Core 之前，你必须使用模型供应商的 SDK 查询其模型。

在下方路由处理器中，使用 OpenAI SDK 查询其模型，然后将响应传入 `OpenAIStream` 函数。该函数返回一个 [`ReadableStream`](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream)，可通过新的 `StreamingTextResponse` 传给客户端。

```tsx
import OpenAI from 'openai';
import { OpenAIStream, StreamingTextResponse } from 'ai';

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY!,
});

export async function POST(req: Request) {
  const { messages } = await req.json();

  const response = await openai.chat.completions.create({
    model: 'gpt-4.1',
    stream: true,
    messages,
  });

  const stream = OpenAIStream(response);

  return new StreamingTextResponse(stream);
}
```

AI SDK Core 提供统一的 API，适用于任何实现 [AI SDK 语言模型规范](https://ai-sdk.dev/providers/community-providers/custom-providers)的供应商。

来看一下重构后的上述示例，使用 AI SDK Core API 和 AI SDK OpenAI 供应商。示例中，从 `ai` 包导入所需的 LLM 函数，从 `@ai-sdk/openai` 导入 OpenAI 供应商，随后调用模型，并使用 `toDataStreamResponse()` 辅助函数返回响应。

```tsx
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = await streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages,
  });

  return result.toDataStreamResponse();
}
```

## 从 `render` 迁移到 `streamUI` {#migrating-from-render-to-streamui}

AI SDK RSC API 作为 3.0 版本的一部分发布。此 API 引入了 [`render`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/render/) 函数，它是使用 OpenAI 模型创建流式 UI 的辅助函数。新的 AI SDK Core API 使任何兼容的供应商都能构建流式 UI。

下面的 Server Action 示例通过直接来自 OpenAI 的模型供应商使用 `render` 函数。首先使用 OpenAI SDK 创建 OpenAI 供应商实例，再将其传给 render 函数的 provider 键，同时传入一个返回 React 服务器组件的工具，组件在该工具的 `render` 键中定义。

```tsx
import { render } from '@ai-sdk/rsc';
import OpenAI from 'openai';
import { z } from 'zod';
import { Spinner, Weather } from '@/components';
import { getWeather } from '@/utils';

const openai = new OpenAI();

async function submitMessage(userInput = 'What is the weather in SF?') {
  'use server';

  return render({
    provider: openai,
    model: 'gpt-4.1',
    messages: [
      { role: 'system', content: 'You are a helpful assistant' },
      { role: 'user', content: userInput },
    ],
    text: ({ content }) => <p>{content}</p>,
    tools: {
      get_city_weather: {
        description: 'Get the current weather for a city',
        parameters: z
          .object({
            city: z.string().describe('the city'),
          })
          .required(),
        render: async function* ({ city }) {
          yield <Spinner />;
          const weather = await getWeather(city);
          return <Weather info={weather} />;
        },
      },
    },
  });
}
```

使用新的 [`streamUI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/) 函数后，现在可以使用任意兼容的 AI SDK 供应商。示例中，先导入 AI SDK OpenAI 供应商，再将其传给新版 [`streamUI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/) 函数的 [`model`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/#model) 键。最后声明工具，并在工具的 [`generate`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/#tools.tool.generate) 键中定义并返回 React 服务器组件。

```tsx
import { streamUI } from '@ai-sdk/rsc';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';
import { Spinner, Weather } from '@/components';
import { getWeather } from '@/utils';

async function submitMessage(userInput = 'What is the weather in SF?') {
  'use server';

  const result = await streamUI({
    model: "anthropic/claude-sonnet-5.5",
    system: 'You are a helpful assistant',
    messages: [{ role: 'user', content: userInput }],
    text: ({ content }) => <p>{content}</p>,
    tools: {
      get_city_weather: {
        description: 'Get the current weather for a city',
        parameters: z
          .object({
            city: z.string().describe('Name of the city'),
          })
          .required(),
        generate: async function* ({ city }) {
          yield <Spinner />;
          const weather = await getWeather(city);
          return <Weather info={weather} />;
        },
      },
    },
  });

  return result.value;
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [迁移指南](/zh-doc-ai-sdk/docs/migration-guides/)：了解如何在 Vercel AI 版本之间升级。
- [版本管理](/zh-doc-ai-sdk/docs/migration-guides/versioning/)：了解 AI SDK 如何管理版本。
- [将 AI SDK 6.x 迁移到 7.0](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-7-0/)：了解如何将 AI SDK 6.x 升级到 7.0。
- [将 AI SDK 5.x 迁移到 6.0](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-6-0/)：了解如何将 AI SDK 5.x 升级到 6.0。
