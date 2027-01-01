---
title: "createMCPTools"
slug: "docs/reference/ai-sdk-core/create-mcp-tools"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/create-mcp-tools"
sourceHash: "a026c17067b0adff4621e31fb448df67bd4783a71b54ccdf40f5b4e9c337940c"
---

将 MCP 工具定义数组转换为不含 `execute` 函数的 AI SDK 动态工具。当模型在后端运行，而工具在其他位置执行时，可使用此函数，例如在浏览器中使用 [`Experimental_WebMCPTransport`](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-tools/#webmcp-transport)。

```ts
import { createMCPTools } from '@ai-sdk/mcp';
import { convertToModelMessages, streamText } from 'ai';

// In your API route, after applying application-specific request policies:
const { messages, tools: definitions } = await request.json();
const tools = createMCPTools(definitions);

const result = streamText({
  model,
  messages: await convertToModelMessages(messages, { tools }),
  tools,
});
```

浏览器通过 `const { tools } = await client.listTools()` 获取定义，并将该数组随聊天请求一起发送。它通过 `useChat.onToolCall` 处理返回的调用，再通过 `addToolOutput` 提交结果。该辅助函数不会连接浏览器，也不会创建 MCP 客户端。

## 参数 {#parameters}

- **`definitions: unknown`**（必需）：格式与 `listTools().tools` 一致的数组。每项必须包含 `name` 和 `inputSchema`，也可以包含 MCP 字段，例如 `description`、`title`、`annotations` 和 `_meta`。可直接传入反序列化后的请求数据。

## 返回值 {#returns}

以工具名称为键、AI SDK 动态工具为值的 Record。此辅助函数：

- 验证 MCP 定义结构，并拒绝重复名称。
- 采用与 `client.tools()` 相同的自动 Schema 转换方式转换输入 Schema，包括将 `properties` 默认为 `{}`，并设置 `additionalProperties: false`。
- 保留标题、标准 MCP 注解、MCP App 元数据及 `_meta`。
- 添加 `toModelOutput`，用于将返回的 MCP 文本和图片内容转换为模型内容。向 `convertToModelMessages` 传入 `{ tools }`，即可在聊天历史中对浏览器工具结果使用此转换。
- 不设置 `execute`，由应用转发调用并返回结果。

与自动 Schema 模式下的 `client.tools()` 一样，已声明的 MCP 输出 Schema 不用于验证结果。

## 错误 {#errors}

当定义格式不正确或名称重复时，会抛出 `MCPClientError`。API 路由可以捕获它并返回 HTTP 400。校验只检查 MCP 定义结构，并不建立信任关系、强制执行应用限制，或完整校验 JSON Schema 文档。请对请求应用自己的身份验证和工具策略。

如果要在模型所在的同一运行时内通过 MCP 连接执行工具，请改用 [`client.tools()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-mcp-client/)。

## 延伸阅读 {#ai-sdk-read-more}

- [zodSchema](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/zod-schema/)：用于创建 Zod Schema 的辅助函数。
- [valibotSchema](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/valibot-schema/)：用于创建 Valibot Schema 的辅助函数。
- [Output](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/output/)：Output 的 API 参考。
- [filterActiveTools](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/filter-active-tools/)：将工具集筛选为当前活跃的工具（API 参考）。
