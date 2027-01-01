---
title: "使用语言模型渲染 UI"
slug: "docs/advanced/rendering-ui-with-language-models"
original: "https://ai-sdk.dev/docs/advanced/rendering-ui-with-language-models"
sourceHash: "117684a72037146f7e7f6a5c63760b63cea63a761dd4d128407e0e3e3d8bf15c"
---

语言模型生成文本，因此乍看之下，你似乎只需要在应用中渲染文本。

```tsx {16} title="app/actions.tsx"
const text = generateText({
  model: "anthropic/claude-sonnet-5.5",
  instructions: 'You are a friendly assistant',
  prompt: 'What is the weather in SF?',
  tools: {
    getWeather: {
      description: 'Get the weather for a location',
      inputSchema: z.object({
        city: z.string().describe('The city to get the weather for'),
        unit: z
          .enum(['C', 'F'])
          .describe('The unit to display the temperature in'),
      }),
      execute: async ({ city, unit }) => {
        const weather = getWeather({ city, unit });
        return `It is currently ${weather.value}°${unit} and ${weather.description} in ${city}!`;
      },
    },
  },
});
```

上面的代码向语言模型提供了一个名为 `getWeather` 的[工具](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)，它以文本形式返回天气信息。但如果返回的是表示天气信息的 JSON 对象，而不是文本，你就可以使用它来渲染 React 组件。

```tsx {18-23} title="app/action.ts"
const text = generateText({
  model: "anthropic/claude-sonnet-5.5",
  instructions: 'You are a friendly assistant',
  prompt: 'What is the weather in SF?',
  tools: {
    getWeather: {
      description: 'Get the weather for a location',
      inputSchema: z.object({
        city: z.string().describe('The city to get the weather for'),
        unit: z
          .enum(['C', 'F'])
          .describe('The unit to display the temperature in'),
      }),
      execute: async ({ city, unit }) => {
        const weather = getWeather({ city, unit });
        const { temperature, description, forecast } = weather;

        return {
          temperature,
          unit,
          description,
          forecast,
        };
      },
    },
  },
});
```

现在，你可以根据 `getWeather` 函数返回的对象有条件地渲染 React 组件 `<WeatherCard/>`，将该对象作为 props 传入，以展示天气信息。

```tsx title="app/page.tsx"
return (
  <div>
    {messages.map(message => {
      // Check assistant message parts for tool results
      if (message.role === 'assistant') {
        return message.parts.map(part => {
          if (
            part.type === 'tool-weather' &&
            part.state === 'output-available'
          ) {
            const { temperature, unit, description, forecast } = part.output;

            return (
              <WeatherCard
                weather={{
                  temperature,
                  unit,
                  description,
                  forecast,
                }}
              />
            );
          }
        });
      }
    })}
  </div>
);
```

下面是这种效果的简要预览。

:::info[交互示例：天气]
一个在流式传输的组件中渲染天气信息的助手示例。

[在官网查看交互示例](https://ai-sdk.dev/docs/advanced/rendering-ui-with-language-models)
:::

将界面渲染作为语言模型生成过程的一部分，可以提升应用的用户体验，让用户不再局限于通过文本与语言模型交互。

这也使你更容易理解分多个步骤执行的[连续工具调用](/zh-doc-ai-sdk/docs/ai-sdk-rsc/multistep-interfaces/)，并有助于识别模型在哪一步推理出错、进行调试。

## 渲染多个用户界面 {#rendering-multiple-user-interfaces}

回顾一下，应用要在模型生成过程中渲染用户界面，需要经过以下步骤：

1. 用户向语言模型发送提示词。
2. 语言模型生成包含工具调用的响应。
3. 工具调用返回表示用户界面的 JSON 对象。
4. 响应被发送至客户端。
5. 客户端收到响应，检查最新消息是否为工具调用。
6. 如果是工具调用，客户端根据工具调用返回的 JSON 对象渲染用户界面。

大多数应用都提供多个供语言模型调用的工具，而且每个工具都可能返回不同的用户界面。

例如，搜索课程的工具可以返回课程列表，而搜索人员的工具可以返回人员列表。随着工具列表不断增长，应用的复杂度也会随之增加，管理这些用户界面会变得越来越困难。

```tsx title='app/page.tsx'
{
  message.parts.map(part => {
    if (part.state !== 'output-available') return null;

    switch (part.type) {
      case 'tool-api-search-course':
        return <Courses courses={part.output} />;
      case 'tool-api-search-profile':
        return <People people={part.output} />;
      case 'tool-api-meetings':
        return <Meetings meetings={part.output} />;
      case 'tool-api-search-building':
        return <Buildings buildings={part.output} />;
      case 'tool-api-events':
        return <Events events={part.output} />;
      case 'tool-api-meals':
        return <Meals meals={part.output} />;
      case 'text':
        return <div>{part.text}</div>;
      default:
        return null;
    }
  });
}
```

## 在服务器上渲染用户界面 {#rendering-user-interfaces-on-the-server}

**AI SDK RSC（`@ai-sdk/rsc`）**利用 React Server Components（RSC），解决需要在客户端管理所有 React 组件的问题，使你能够在服务器上渲染 React 组件并将其流式传输到客户端。

你不再需要根据语言模型返回的数据在客户端有条件地渲染用户界面，而是可以在模型生成过程中直接从服务器流式传输它们。

```tsx {3,22-31,38} title="app/action.ts"
import { createStreamableUI } from '@ai-sdk/rsc';

const uiStream = createStreamableUI();

const text = generateText({
  model: "anthropic/claude-sonnet-5.5",
  instructions: 'you are a friendly assistant',
  prompt: 'what is the weather in SF?',
  tools: {
    getWeather: {
      description: 'Get the weather for a location',
      inputSchema: z.object({
        city: z.string().describe('The city to get the weather for'),
        unit: z
          .enum(['C', 'F'])
          .describe('The unit to display the temperature in'),
      }),
      execute: async ({ city, unit }) => {
        const weather = getWeather({ city, unit });
        const { temperature, description, forecast } = weather;

        uiStream.done(
          <WeatherCard
            weather={{
              temperature: 47,
              unit: 'F',
              description: 'sunny',
              forecast,
            }}
          />,
        );
      },
    },
  },
});

return {
  display: uiStream.value,
};
```

[`createStreamableUI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-ui/) 函数属于 `@ai-sdk/rsc` 模块，它创建一个能够向客户端发送 React 组件的流。

在服务器上，你使用传入的 props 渲染 `<WeatherCard/>` 组件，然后将其流式传输到客户端。在客户端，你只需要渲染服务器流式传输过来的 UI。

```tsx title="app/page.tsx" {4}
return (
  <div>
    {messages.map(message => (
      <div>{message.display}</div>
    ))}
  </div>
);
```

现在，涉及的步骤得到了简化：

1. 用户向语言模型发送提示词。
2. 语言模型生成包含工具调用的响应。
3. 工具调用使用表示用户界面的相关 props 渲染 React 组件。
4. 响应被流式传输至客户端并直接渲染。

> **注意：** 你也可以使用 React Server Components 在服务器上渲染文本并将其流式传输至客户端。这样，从语言模型生成到 UI 渲染的所有操作都可以在服务器上完成，客户端只需渲染服务器流式传输过来的 UI。

请查看这个[示例](https://ai-sdk.dev/examples/next-app/interface/stream-component-updates)，了解如何在 Next.js App Router 中使用 React Server Components 流式传输组件更新的完整过程。
