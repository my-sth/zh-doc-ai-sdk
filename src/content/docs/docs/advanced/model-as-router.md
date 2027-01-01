---
title: "将语言模型用作路由器"
slug: "docs/advanced/model-as-router"
original: "https://ai-sdk.dev/docs/advanced/model-as-router"
sourceHash: "91946d21c01d1bd43b0646c698ba2c973ca872d6435c074601c3a682b86b7158"
---

由于语言模型可以在生成过程中渲染用户界面，其生成结果被称为生成式用户界面。

本节将进一步了解生成式用户界面，以及它们对 AI 应用开发方式的影响。

## 确定性路由与概率性路由 {#deterministic-routes-and-probabilistic-routing}

生成式用户界面本质上并非确定性的，因为它们取决于模型的生成结果。这些生成结果本身具有概率性，因此用户的每次查询都可能产生不同的用户界面。

用户期望使用应用时获得可预测的体验，因此非确定性的用户界面乍看起来似乎不是一个好主意。不过，可以利用语言模型调用函数的能力，将其生成结果限制在特定的一组输出之中。

当为语言模型提供一组函数定义，并指示它根据用户查询执行其中的函数时，模型会采取以下两种行为之一：

- 执行与用户查询最相关的函数。
- 如果用户查询超出了可用函数的范围，则不执行任何函数。

```tsx title='app/actions.ts'
const sendMessage = (prompt: string) =>
  generateText({
    model: "anthropic/claude-sonnet-5.5",
    instructions: 'you are a friendly weather assistant!',
    prompt,
    tools: {
      getWeather: {
        description: 'Get the weather in a location',
        inputSchema: z.object({
          location: z.string().describe('The location to get the weather for'),
        }),
        execute: async ({ location }: { location: string }) => ({
          location,
          temperature: 72 + Math.floor(Math.random() * 21) - 10,
        }),
      },
    },
  });

sendMessage('What is the weather in San Francisco?'); // getWeather is called
sendMessage('What is the weather in New York?'); // getWeather is called
sendMessage('What events are happening in London?'); // No function is called
```

这样，既能确保生成结果采用确定性的输出形式，又能让模型所做出的选择保持概率性。

语言模型展现出的这种根据用户查询选择是否需要执行函数的涌现能力，被认为是模型在模拟“推理”。

因此，语言模型既能推理应该执行哪个函数，又能渲染用户界面。将这两种能力结合起来，就可以构建以语言模型作为路由器的应用。

## 将语言模型用作路由器 {#language-models-as-routers}

以往，开发者必须编写路由逻辑，将应用的不同部分连接起来，使用户能够在其中导航并完成特定任务。

如今，在 Web 应用中，大多数路由逻辑通过路由实现：

- `/login` 会将你导航到带有登录表单的页面。
- `/user/john` 会将你导航到展示 John 个人资料详情的页面。
- `/api/events?limit=5` 会展示事件数据库中最近的五个事件。

尽管路由有助于你构建连接应用不同部分、提供流畅用户体验的 Web 应用，但是随着应用的复杂度增长，管理路由也可能成为一种负担。

Next.js 通过引入以下功能，帮助降低了路由开发的复杂度：

- 基于文件的路由系统
- 动态路由
- API 路由
- 中间件
- App Router 等等……

随着语言模型的推理能力不断提升，我们相信未来开发者只需要编写应用特有的核心组件，而模型会根据用户在应用中的状态负责这些组件之间的路由。

借助生成式用户界面，语言模型根据用户在应用中的状态决定渲染哪个用户界面，让用户能够灵活地以对话方式与应用交互，而不是在一系列预先定义的路由中逐个导航。

### 按参数路由 {#routing-by-parameters}

对于以下含有依赖动态数据的路由片段的路由：

- `/profile/[username]`
- `/search?q=[query]`
- `/media/[id]`

语言模型能够生成正确的参数并渲染用户界面。

例如，在搜索应用中，你可以要求语言模型搜索不同艺术家的作品。语言模型会将艺术家的姓名作为参数调用搜索函数，并渲染搜索结果。

:::info[交互示例：媒体搜索]
在搜索体验中直接渲染组件，让用户看到比文字所能表达的更多的信息。

[在官网查看交互示例](https://ai-sdk.dev/docs/advanced/model-as-router#routing-by-parameters)
:::

### 按顺序路由 {#routing-by-sequence}

对于需要在不同路由之间导航、按顺序完成多个步骤的操作，语言模型能够生成正确的路由序列，完成这些步骤以满足用户的请求。

例如，在日历应用中，你可以请语言模型安排一个与朋友一起享受欢乐时光的夜晚。语言模型会理解你的请求，并按照正确的顺序进行[工具调用](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)，以便：

1. 查询你的日历。
2. 查询朋友的日历。
3. 确定适合所有人的最佳时间。
4. 搜索附近适合欢乐时光的场所。
5. 创建活动并向朋友发出邀请。

:::info[交互示例：规划活动]
模型根据用户意图调用函数并生成界面，发挥路由器的作用。

[在官网查看交互示例](https://ai-sdk.dev/docs/advanced/model-as-router#routing-by-sequence)
:::

只需定义查找联系人、获取日历事件以及搜索附近地点的函数，模型就能代替你按顺序完成路由导航。

想了解更多，请查看这些使用 `streamUI` 函数的[示例](https://ai-sdk.dev/examples/next-app/interface)，它们根据语言模型的响应向客户端流式传输生成式用户界面。
