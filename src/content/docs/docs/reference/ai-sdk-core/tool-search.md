---
title: "toolSearch"
slug: "docs/reference/ai-sdk-core/tool-search"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/tool-search"
sourceHash: "79065ad830518c8954a671345836f6e20634508c84fad251dba42b91f0f74b11"
---

创建一个工具，在当前生成过程所处上下文的延迟加载工具中进行搜索。默认采用关键词匹配，也可使用自定义搜索回调。可以将其与 `generateText`、`streamText`、`ToolLoopAgent`，或 `@ai-sdk/workflow` 中的 `WorkflowAgent` 配合使用。

`WorkflowAgent` 支持直接调用工具。其他 API 还支持配置了 `toolDiscovery: 'conversation'` 的 code mode。

```ts
import { toolSearch } from 'ai';

const search = toolSearch();
```

有关直接调用和 code mode 的示例，包括 code mode 如何保留工具定义缓存，请参见[工具搜索指南](/zh-doc-ai-sdk/docs/ai-sdk-core/tool-search/)。

## 选项 {#options}

传入可选的配置对象，控制结果数量上限：

```ts
const search = toolSearch({ maxResults: 10 });
```

`maxResults` 是每次搜索返回并发现的匹配工具的最大数量。默认为 `5`，且必须为正的安全整数。创建搜索工具时，如果值无效，则抛出 `InvalidArgumentError`。面向模型的描述会反映已配置的上限。

该上限对默认关键词搜索及自定义搜索回调均适用，不会改变它们的匹配或排序逻辑。已发现的工具会在多次搜索中累积，因此它并不限制一次生成过程中加载工具的总数量。

传入 `search` 回调可根据应用自身的搜索逻辑选择工具并进行排序。该回调可以同步或异步返回：

```ts
const search = toolSearch({
  search: ({ query, tools }) => {
    const preferred = /\bgmail\b/i.test(query)
      ? ['gmail_list_messages', 'gmail_get_message']
      : [];
    return preferred.filter(name => tools.some(tool => tool.name === name));
  },
});
```

回调的签名如下：

```ts
search?: (options: {
  query: string;
  tools: Array<{ name: string; description?: string }>;
}) => string[] | PromiseLike<string[]>;
```

`tools` 包含所有符合条件的延迟加载工具，此时尚未进行关键词匹配或排序。资格判断遵循 `activeTools` 及调用方路由。描述使用当前工具上下文及沙箱解析，不包含 schema。

按排名顺序返回工具名称。SDK 会忽略未知或不符合条件的名称，去除重复项并保留顺序，然后保留前 `maxResults` 个有效名称（默认为五个）。返回的描述来自 SDK 的候选工具目录。空数组意味着没有发现任何工具。回调错误遵循正常的工具执行错误处理机制；SDK 不会回退到关键词搜索。

未提供回调时，`toolSearch()` 使用下文介绍的默认关键词搜索。

## 模型输入 {#model-input}

模型向搜索工具提供以下输入：

```json
{ "query": "weather forecast" }
```

`query` 为必填项，必须是非空字符串。默认情况下，搜索在本地执行，不区分大小写，并匹配工具名称与描述中的单词。驼峰式名称会拆分成单词。名称匹配的排名高于描述匹配；得分相同的工具保留注册顺序。函数形式的描述使用当前工具上下文与沙箱进行解析。默认搜索不使用嵌入服务，也不发起额外的模型调用。自定义回调可以使用其中任一种。

## 输出 {#output}

```ts
{
  tools: [
    { name: 'getForecast', description: 'Get the weather forecast for a city.' },
  ],
}
```

结果最多包含 `maxResults` 个匹配工具（默认为五个），以及它们的名称与可选描述，不包含 schema。没有匹配项时返回 `{ tools: [] }`。

每个返回的匹配项都会进入待发现队列。新发现的工具只能在下一次模型步骤中调用，此时它们的定义已经提供。与搜索调用出现在同一响应中的并行调用无法使用新发现的工具。对于 code mode，请结束当前执行，并等待能力更新。

## 发现生命周期 {#discovery-lifecycle}

在下一次模型步骤开始前，SDK 通过已配置的调用方使发现的工具可用：

- **直接调用：** 供应商接收更新后的工具定义。
- **Code mode：** SDK 追加一条包含更新后能力目录的用户消息。供应商可见的 code mode 定义保持不变。既有目录仍保留在对话中，最新的目录描述当前可用的完整工具集。

提示词缓存是否实际得到复用取决于供应商。Code mode 搜索仍要求 `toolDiscovery: 'conversation'`；不支持描述发现和供应商调用方。

发现的工具在生成过程剩余期间保持加载状态，但受 `activeTools` 约束。搜索无法发现被 `activeTools` 排除的工具。发现状态在不同生成调用之间隔离，包括复用相同 Agent 或工具实例的调用。

如果向 `generateText` 或 `streamText` 传递对话历史，下一轮会恢复直接搜索结果中列出的延迟加载工具，或恢复成功的直接调用中使用且具有匹配结果的延迟加载工具。嵌套在 `code` 工具调用中的搜索与调用不会根据该调用结果恢复。

使用 `generateText` 和 `streamText` 时，设置多步骤 `stopWhen` 条件，使模型可以先搜索、再使用发现的工具，最后作答。

## 延伸阅读 {#ai-sdk-read-more}

- [MCP Apps](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-apps/)：`@ai-sdk/mcp` 中 MCP Apps 辅助函数的 API 参考。
- [MCP Events](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-events/)：实验性 MCP 事件方法、Webhook 处理程序、订阅和存储类型的参考文档。
- [StdioMCPTransport](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-stdio-transport/)：创建传输层，使模型上下文协议（MCP）客户端使用标准输入输出流与 MCP 服务器通信。
- [createMCPTools](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-mcp-tools/)：无需建立连接即可将 MCP 工具定义转换为 AI SDK 工具。
