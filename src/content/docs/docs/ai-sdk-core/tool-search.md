---
title: "工具搜索"
slug: "docs/ai-sdk-core/tool-search"
original: "https://ai-sdk.dev/docs/ai-sdk-core/tool-search"
sourceHash: "0e775ab7b969302d54996b877eb329e396fb7a9e6e334280326622f64bc11fbb"
---

`toolSearch()` 让模型在不将所有工具定义加载到初始上下文的情况下，查找所需的工具。注册工具时设置 `deferLoading: true`；搜索会匹配工具名称和描述，让它们在**下一次模型步骤**中可用。

可将其与 `generateText`、`streamText`、`ToolLoopAgent` 或来自 `@ai-sdk/workflow` 的 `WorkflowAgent` 配合使用。模型提供搜索查询；该工厂还可以选择接收由应用定义的 `search` 回调，以及 `maxResults` 数量限制。`WorkflowAgent` 支持直接工具调用；其他 API 还支持保留缓存的代码模式。

## 直接工具调用 {#direct-tool-calling}

模型最初只能看到 `search`。搜索后，匹配的定义会加入供应商的工具列表，模型便可以直接调用这些工具。这会改变工具定义，可能导致缓存的提示词前缀失效。

```ts
import { generateText, isStepCount, tool, toolSearch } from 'ai';
import { z } from 'zod/v4';

const weather = tool({
  deferLoading: true,
  description: 'Get the weather forecast for a city.',
  inputSchema: z.object({ city: z.string() }),
  execute: async ({ city }) => ({ city, forecast: 'Rain tomorrow.' }),
});

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: { search: toolSearch(), weather },
  stopWhen: isStepCount(5),
  prompt: 'Will it rain in Bangalore tomorrow?',
});
```

## 代码模式 {#code-mode}

使用[代码模式](/zh-doc-ai-sdk/docs/ai-sdk-core/code-mode/)时，模型通过生成的代码搜索和调用工具。设置 `toolDiscovery: 'conversation'`，在用户消息中告知新发现的定义，同时保持供应商可见的代码工具不变。**这使工具定义缓存在发现新工具时保持有效。** 实际的提示词缓存复用情况取决于供应商。

使用上面定义的 `weather` 工具：

```ts
import { experimental_codeModeTool as codeModeTool } from '@ai-sdk/code-mode';

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    code: codeModeTool({ toolDiscovery: 'conversation' }),
    search: toolSearch(),
    weather,
  },
  experimental_toolCallers: {
    search: ['code'],
    weather: ['code'],
  },
  stopWhen: isStepCount(5),
  prompt: 'Will it rain in Bangalore tomorrow?',
});
```

模型首先运行 `tools.search({ query: 'weather forecast' })`。在下一步中，它会收到更新后的能力目录，并可以调用 `tools.weather({ city: 'Bangalore' })`。

在两种模式下，搜索默认最多加载五项匹配结果，遵守 `activeTools` 和调用方路由，并使已发现的工具在本次生成的剩余过程中保持可用。

MCP 客户端工具同样适用：为 `client.tools()` 返回的工具添加 `deferLoading: true`。

当向 `generateText` 或 `streamText` 传入以前的消息时，下一轮会恢复直接搜索结果中列出的延迟加载工具，或在成功的直接调用中使用且具有匹配结果的延迟加载工具。在代码模式示例中，历史记录只记录 `code` 调用及其结果。模型需要在下一轮再次搜索，才能发现 `weather`。

设置 `maxResults`，改变每次搜索加载的匹配工具数量：

```ts
const search = toolSearch({ maxResults: 10 });
```

`maxResults` 必须是正的安全整数。较大的限制可以在一次搜索中加载相关工具，但也会向模型上下文添加更多工具定义。它不会改变关键词匹配或排序。

## 自定义搜索 {#custom-search}

应用需要不同的匹配或排序方式时，可提供 `search` 回调。它会接收查询、所有符合条件的延迟加载工具名称以及解析后的描述，并返回按优先级排列的工具名称。它可以是同步或异步的。

```ts
const search = toolSearch({
  search: ({ query, tools }) => {
    // Discover related Gmail actions together, in the application's preferred order.
    const preferred = /\bgmail\b/i.test(query)
      ? ['gmail_list_messages', 'gmail_get_message']
      : [];
    return preferred.filter(name => tools.some(tool => tool.name === name));
  },
});
```

SDK 会过滤掉未知名称及重复名称，随后保留最前面的 `maxResults` 项有效结果（默认为五项）。被 `activeTools` 或调用方路由排除的工具仍然不可用。

发现的工具仍在下一次模型步骤时生效。如果没有回调，搜索将保持默认的关键词匹配及排序方式。

输入、输出和匹配细节，参见 [`toolSearch()` 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool-search/)。

## 延伸阅读 {#ai-sdk-read-more}

- [上下文压缩](/zh-doc-ai-sdk/docs/ai-sdk-core/compaction/)：在 AI SDK Core、ToolLoopAgent 或自定义 Agent 循环中压缩长期模型对话的可组合消息辅助函数。
- [设置](/zh-doc-ai-sdk/docs/ai-sdk-core/settings/)：了解如何配置 AI SDK。
- [推理](/zh-doc-ai-sdk/docs/ai-sdk-core/reasoning/)：了解如何通过顶层 reasoning 参数控制不同供应商的推理行为。
- [嵌入](/zh-doc-ai-sdk/docs/ai-sdk-core/embeddings/)：了解如何使用 AI SDK 对值进行嵌入。
