---
title: "createMCPClient"
slug: "docs/reference/ai-sdk-core/create-mcp-client"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/create-mcp-client"
sourceHash: "122b21eb56ad1678cfd51589150e4abf21477f8c34a025e89ae3d7212ea78348"
---

创建一个轻量级的模型上下文协议（Model Context Protocol，MCP）客户端，用于连接 MCP 服务器。该客户端提供：

- **工具（Tools）**：自动在 MCP 工具与 AI SDK 工具之间转换。
- **资源（Resources）**：列出和读取 MCP 服务器的资源，以及发现资源模板的方法。
- **提示词（Prompts）**：列出可用提示词和获取提示词消息的方法。
- **补全（Completions）**：为提示词参数及资源模板变量请求自动补全建议的方法。
- **输入请求（Elicitation）**：支持在工具执行期间处理服务器发起的额外输入请求。
- **通知与取消**：通过 `client.onNotification()` 订阅传入的 JSON-RPC 通知，通过 `client.subscribe()` 打开 `subscriptions/listen` 变更流，使用 `options.onProgress` 跟踪每个请求的进度，以及通过 `AbortSignal` 或超时取消正在执行的请求（可选 `resetTimeoutOnProgress`）。
- **实验性事件**：通过 `client.experimental_events` 发现事件并管理 Webhook 订阅。

关于实验性的 Webhook 交付，请参见 [MCP Events 指南](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-events/)、[事件方法参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-events/)和 [Webhook 处理器参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-events/#webhook-handler)。

## 导入 {#import}

```
import { createMCPClient } from "@ai-sdk/mcp"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `config`（`MCPClientConfig`）：MCP 客户端的配置。
  - `MCPClientConfig`
    - `experimental_events?`（`Experimental_MCPEventsConfig`）：实验性事件订阅。配置用于直接 Webhook 模式的私有持久化存储，或配置托管适配器。参见 [MCP Events](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-events/#managed-subscriptions)。
      - `Experimental_MCPEventsConfig`
        - `store?`（`Experimental_MCPEventStore`）：直接模式下必需。持久化订阅标识、回调 URL、签名密钥、游标和过期时间。与 Webhook 接收器共享。不可与 adapter 一起使用。
        - `adapter?`（`Experimental_MCPEventAdapter`）：托管模式下必需。在传输启动之前创建一次绑定好的订阅操作，接收传输元数据：HTTP/SSE 对应 `{ type, url }`，自定义传输对应 `{ type: 'custom' }`。不可与 store 或 validateArguments 组合使用。无需本地事件存储或刷新循环。
        - `validateArguments?`（`({ definition, arguments }) => void | PromiseLike<void>`）：可选的应用层事件过滤器校验函数。抛出异常可在持久化订阅密钥或发送 events/subscribe 前拒绝订阅。
    - `transport`（`MCPTransportConfig | MCPTransport`）：消息传输层的配置。
      - `MCPTransport`
        - `start`（`() => Promise<void>`）：启动传输的方法。
        - `send`（`(message: JSONRPCMessage) => Promise<void>`）：通过传输发送消息的方法。
        - `close`（`() => Promise<void>`）：关闭传输的方法。
        - `onclose`（`() => void`）：传输关闭时调用的方法。
        - `onerror`（`(error: Error) => void`）：传输发生错误时调用的方法。
        - `onmessage`（`(message: JSONRPCMessage) => void`）：传输收到消息时调用的方法。
      - `MCPTransportConfig`
        - `type`（`'sse' | 'http'`）：使用服务器发送事件（Server-Sent Events）进行通信。
        - `url`（`string`）：MCP 服务器的 URL。
        - `headers?`（`Record<string, string>`）：随请求发送的额外 HTTP 请求头。
        - `authProvider?`（`OAuthClientProvider`）：可选的 OAuth 提供方，用于授权访问受保护的远程 MCP 服务器。在提供方上实现 `validateAuthorizationServerURL`，以便在获取元数据之前，根据允许列表校验发现的 OAuth 授权服务器 URL。在 Node.js 等服务端运行时中，如果授权服务器与 MCP 服务器不同源，还必须提供 `fetch` 选项。
        - `redirect?`（`'follow' | 'error'`）：控制传输请求如何处理 HTTP 重定向。设为 `'follow'` 时允许重定向响应。默认为 `'error'`，拒绝任何重定向响应，防止服务器将请求重定向至非预期的主机。
        - `initialSessionId?`（`string`）：恢复 Streamable HTTP 请求时，在初始化之后要发送的初始旧版 MCP 会话 ID。使用 createMCPClient 时与 initialInitializeResult 配合使用。仅用于 HTTP 传输以及基于初始化的协议版本。
        - `initialProtocolVersion?`（`string`）：initialize 协商协议版本前发送的初始旧版 MCP 协议版本。仅用于 HTTP 传输。
        - `onSessionIdChange?`（`(sessionId: string | undefined) => void`）：Streamable HTTP 服务器创建、更改或清除 MCP 会话 ID 时调用的回调。仅用于 HTTP 传输。
        - `onSessionExpired?`（`(sessionId: string) => void`）：Streamable HTTP 请求针对已有 MCP 会话 ID 返回 404 时调用的回调。传输会先清除会话 ID，再报告底层 HTTP 错误。仅用于 HTTP 传输。
        - `terminateSessionOnClose?`（`boolean`）：close() 是否应对当前 MCP 会话 ID 发送 DELETE。如果应用打算稍后重新附着到该会话，请设为 false。默认为 true。仅用于 HTTP 传输。
        - `fetch?`（`FetchFunction`）：内置 HTTP/SSE 传输及其 OAuth 请求可选的自定义 fetch 实现，例如用于用户配置的服务器 URL 的 `guarded-fetch` 传输（参见[保护远程服务器 URL](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-tools/#securing-remote-server-urls)）。在 Node.js 等服务端运行时中，如果 OAuth 授权服务器与 MCP 服务器不同源，必须在此提供执行连接时 DNS 校验的 fetch。对于需要请求局部 fetch 的运行时也很有用。
    - `protocolVersionDiscovery?`（`boolean`）：支持协议发现的传输是否在旧版初始化之前使用 server/discover 进行探测。默认为 true。对于已知的旧版服务器，设为 false 可从 initialize 开始。已识别的现代协议错误不会触发自动回退到旧版协议。
    - `initializationOptions?`（`RequestOptions`）：可选的信号和超时设置，用于限制传输启动及协议协商的过程。超时或中止会关闭传输并使 createMCPClient 返回的 Promise 被拒绝。
    - `clientName?`（`string`）：客户端名称。默认为 "ai-sdk-mcp-client"。
    - `name?`（`string`）：已弃用。请改用 `clientName`。默认为 "ai-sdk-mcp-client"。
    - `version?`（`string`）：客户端版本。默认为 "1.0.0"。
    - `onUncaughtError?`（`(error: unknown) => void`）：未捕获错误的处理器。
    - `maxRetries?`（`number`）：MCP 工具调用遇到暂时性故障时的最大重试次数。设为 0 可禁用重试，默认为 0。重试需显式启用，且适用于 tools/call 请求。由于失败的调用可能实际上已经执行过，发生暂时性故障后，只重试带有 readOnlyHint 或 idempotentHint 注解的工具。其他工具以及直接 callTool() 调用，仅在顶层错误码确认连接无法建立时才重试。
    - `initialInitializeResult?`（`InitializeResult`）：先前旧版 MCP 会话的初始化结果。如果提供，客户端启动传输后会复用此元数据，而不发送新的 initialize 请求。
    - `capabilities?`（`ClientCapabilities`）：可选的客户端能力，在旧版初始化期间或每个无状态现代请求中声明。例如，设置 `{ elicitation: {} }` 可启用对服务器输入请求的处理。

### 返回值 {#returns}

返回一个 Promise，兑现为具有下列属性和方法的 `MCPClient`：

- `experimental_events`（`Experimental_MCPEvents | Experimental_ManagedMCPEvents`）：事件目录发现与特定模式的订阅方法。托管模式额外提供 getSubscription 和 listSubscriptions；直接模式提供 refresh。参见 [MCP Events 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-events/)。
- `initializeResult`（`InitializeResult`）：此客户端使用的连接元数据。对于旧版服务器，这是 initialize 的结果；对于现代服务器，则由协议发现推导出等价的值。
- `serverInfo`（`Configuration`）：连接的 MCP 服务器信息（名称、版本、可选标题），由初始化或协议发现过程报告。
- `instructions?`（`string`）：服务器在 initialize 握手期间提供的可选说明。描述如何使用服务器及其功能，可用于加入 LLM 系统提示词。
- `tools`（`async (options?: { schemas?: TOOL_SCHEMAS }) => Promise<McpToolSet<TOOL_SCHEMAS>>`）：获取 MCP 服务器提供的工具。自动跟踪工具列表分页，最多 100 页，并拒绝重复的分页游标。对于规模更大的目录，请使用 `listTools({ params: { cursor } })` 和 `toolsFromDefinitions()` 手动分页。
  - `options`
    - `schemas?`（`TOOL_SCHEMAS`）：用于编译时类型检查的 Schema 定义。不提供时，从服务器推断 Schema。每个工具的 Schema 可以包含用于类型化输入的 inputSchema；当服务器返回 structuredContent 时，还可以包含用于类型化输出的可选 outputSchema。
  - `TOOL_SCHEMAS`
    - `inputSchema`（`FlexibleSchema`）：定义工具预期输入参数的 Zod Schema 或 JSON Schema。
    - `outputSchema?`（`FlexibleSchema`）：定义预期输出结构的 Zod Schema 或 JSON Schema。提供后，客户端会提取并校验工具结果中的 structuredContent，从而获得类型化输出。
- `listTools`（`async (options?: { params?: PaginatedRequest['params']; options?: RequestOptions; }) => Promise<ListToolsResult>`）：列出 MCP 服务器可用的工具定义，不将它们转换为 AI SDK 工具。
  - `options`
    - `params?`（`PaginatedRequest['params']`）：可选的分页参数，包括 cursor。
    - `options?`（`RequestOptions`）：可选请求选项，包括 signal 和 timeout。
- `callTool`（`async (args: { name: string; arguments?: Record<string, unknown>; options?: RequestOptions; }) => Promise<CallToolResult>`）：调用 MCP 服务器上的工具。适用于由宿主转发的调用，例如 MCP Apps iframe 请求。
  - `args`
    - `name`（`string`）：要调用的 MCP 工具名称。
    - `arguments?`（`Record<string, unknown>`）：传给 MCP 工具的参数。
    - `options?`（`RequestOptions`）：可选请求选项，包括 signal 和 timeout。
- `toolsFromDefinitions`（`(definitions: ListToolsResult, options?: { schemas?: TOOL_SCHEMAS }) => McpToolSet<TOOL_SCHEMAS>`）：将现有的 MCP 工具定义转换为 AI SDK 工具，无需再次列出工具。
  - `parameters`
    - `definitions`（`ListToolsResult`）：工具定义，通常由 `listTools` 返回。
    - `options?`（`{ schemas?: TOOL_SCHEMAS }`）：转换工具定义时使用的选项。
      - `options`
        - `schemas?`（`TOOL_SCHEMAS`）：用于编译时类型检查与类型化输出的可选 Schema 定义。
- `listResources`（`async (options?: { params?: PaginatedRequest['params']; options?: RequestOptions; }) => Promise<ListResourcesResult>`）：列出 MCP 服务器上所有可用资源。
  - `options`
    - `params?`（`PaginatedRequest['params']`）：可选的分页参数，包括 cursor。
    - `options?`（`RequestOptions`）：可选请求选项，包括 signal 和 timeout。
- `readResource`（`async (args: { uri: string; options?: RequestOptions; }) => Promise<ReadResourceResult>`）：通过 URI 读取指定资源的内容。
  - `args`
    - `uri`（`string`）：要读取的资源的 URI。
    - `options?`（`RequestOptions`）：可选请求选项，包括 signal 和 timeout。
- `listResourceTemplates`（`async (options?: { params?: PaginatedRequest['params']; options?: RequestOptions; }) => Promise<ListResourceTemplatesResult>`）：列出 MCP 服务器上所有可用资源模板。
  - `options`
    - `params?`（`PaginatedRequest['params']`）：可选的分页参数，包括 cursor。
    - `options?`（`RequestOptions`）：可选请求选项，包括 signal 和 timeout。
- `complete`（`async (args: CompleteRequestParams & { options?: RequestOptions; }) => Promise<CompleteResult>`）：为提示词参数或资源模板变量请求自动补全建议。服务器必须声明 completions 能力。
  - `args`
    - `ref`（`{ type: 'ref/prompt'; name: string } | { type: 'ref/resource'; uri: string }`）：要补全的提示词或资源模板的引用。
    - `argument`（`{ name: string; value: string }`）：参数名称与当前待补全的部分值。
    - `context?`（`{ arguments: Record<string, string> }`）：此前已解析的参数值，用于为包含多个参数的提示词或资源模板提供上下文。
    - `options?`（`RequestOptions`）：可选请求选项，包括 signal 和 timeout。
- `listPrompts`（`async (options?: { params?: PaginatedRequest['params']; options?: RequestOptions; }) => Promise<ListPromptsResult>`）：列出 MCP 服务器中所有可用的提示词。
  - `options`
    - `params?`（`PaginatedRequest['params']`）：可选的分页参数，包括 cursor。
    - `options?`（`RequestOptions`）：可选请求选项，包括 signal 和 timeout。
- `getPrompt`（`async (args: { name: string; arguments?: Record<string, unknown>; options?: RequestOptions; }) => Promise<GetPromptResult>`）：按名称获取提示词，可选择传入参数。
  - `args`
    - `name`（`string`）：要获取的提示词名称。
    - `arguments?`（`Record<string, unknown>`）：可选的、用于填充提示词的参数。
    - `options?`（`RequestOptions`）：可选请求选项，包括 signal 和 timeout。
- `onElicitationRequest`（`(schema: typeof ElicitationRequestSchema, handler: (request: ElicitationRequest) => Promise<ElicitResult> | ElicitResult) => void`）：注册处理 MCP 服务器输入请求的处理器。当服务器在工具执行期间需要额外输入时，处理器会收到请求。
  - `parameters`
    - `schema`（`typeof ElicitationRequestSchema`）：用于校验请求的 Schema。必须为 ElicitationRequestSchema。
    - `handler`（`(request: ElicitationRequest) => Promise<ElicitResult> | ElicitResult`）：处理输入请求的函数。请求包含 message 和 requestedSchema。处理器必须返回包含 action（"accept"、"decline" 或 "cancel"）的对象，接受请求时还可包含 content。
- `onNotification`（`(handler: (notification: JSONRPCNotification) => void | Promise<void>) => () => void`）：注册来自 MCP 服务器的入站 JSON-RPC 通知处理器，并返回取消订阅函数。处理器抛出的错误或被拒绝的 Promise 将转交给 `onUncaughtError`。
  - `parameters`
    - `handler`（`(notification: JSONRPCNotification) => void | Promise<void>`）：每条入站服务器通知到达时调用的回调。
- `subscribe`（`async (args: { notifications: SubscriptionFilter; onNotification: (notification: MCPSubscriptionNotification) => void | Promise<void>; options?: RequestOptions; }) => Promise<MCPSubscription>`）：打开 `subscriptions/listen` 订阅（MCP `2026-07-28`），在服务器发送 `notifications/subscriptions/acknowledged` 后，兑现为一个 `MCPSubscription` 句柄。
  - `args`
    - `notifications`（`SubscriptionFilter`）：请求的变更通知（`toolsListChanged`、`promptsListChanged`、`resourcesListChanged`、`resourceSubscriptions`）。
    - `onNotification`（`(notification: MCPSubscriptionNotification) => void | Promise<void>`）：接收到通过 `_meta["io.modelcontextprotocol/subscriptionId"]` 与该订阅关联的变更通知时调用的回调。
    - `options?`（`RequestOptions`）：可选的 `signal`（确认前取消订阅，确认后关闭订阅）与 `timeout`/`maxTotalTimeout`（仅限制等待初次确认的时长）。
  - `MCPSubscription`
    - `id`（`number`）：JSON-RPC 请求 ID / 订阅 ID。
    - `notifications`（`SubscriptionFilter`）：服务器支持并接受的请求通知子集。
    - `closed`（`Promise<MCPSubscriptionCloseResult>`）：订阅结束时兑现；服务器通过结果关闭时为 `{ graceful: true }`，取消、客户端关闭或断开连接时为 `{ graceful: false, reason?, error? }`。
    - `close`（`() => Promise<void>`）：以幂等方式关闭订阅，中止 HTTP SSE 流或在 stdio 上发送 `notifications/cancelled`。
- `close`（`() => Promise<void>`）：关闭与 MCP 服务器的连接，并清理资源。

## 示例 {#example}

```typescript
import { createMCPClient } from '@ai-sdk/mcp';
import { generateText } from 'ai';
import { StdioMCPTransport } from '@ai-sdk/mcp/mcp-stdio';

let client;

try {
  client = await createMCPClient({
    transport: new StdioMCPTransport({
      command: 'node server.js',
    }),
  });

  const tools = await client.tools();

  const response = await generateText({
    model: "anthropic/claude-sonnet-5.5",
    tools,
    messages: [{ role: 'user', content: 'Query the data' }],
  });

  console.log(response);
} catch (error) {
  console.error('Error:', error);
} finally {
  // ensure the client is closed even if an error occurs
  if (client) {
    await client.close();
  }
}
```

## 请求取消与进度 {#request-cancellation--progress}

请求接受 `RequestOptions`（`signal`、`timeout`、`maxTotalTimeout`、`onProgress` 和 `resetTimeoutOnProgress`）：

- 传入 `onProgress` 会为请求附加唯一的 `_meta.progressToken`，并将匹配的 `notifications/progress` 更新转交给回调，直到请求结束。
- 设置 `resetTimeoutOnProgress: true` 后，每次匹配的进度通知到达时都会重置 `timeout`，而 `maxTotalTimeout` 仍对请求总时长施加强制上限。
- 在 **Streamable HTTP** 中，中止或超时会取消 HTTP 请求，并关闭所有已打开的 SSE 响应流。
- 在 **stdio** 和**旧版 SSE** 中，客户端会尽力发送带有请求 ID 和取消原因的 `notifications/cancelled` 通知。
- 对于已经取消的请求 ID，任何延迟到达的响应都会被静默忽略，而不会引发协议错误。

## 错误处理 {#error-handling}

出现以下情况时，客户端会抛出 `MCPClientError`：

- 客户端初始化失败。
- 协议版本不匹配。
- 服务器缺少相应能力。
- 连接失败。

从 `@ai-sdk/mcp` 导入 `MCPClientError`，使用其 `isInstance` 方法安全地缩窄未知错误的类型：

```typescript
import { createMCPClient, MCPClientError } from '@ai-sdk/mcp';

try {
  await createMCPClient({
    transport: {
      type: 'http',
      url: 'https://your-server.com/mcp',
    },
  });
} catch (error) {
  if (MCPClientError.isInstance(error)) {
    if (error.statusCode === 401 || error.statusCode === 403) {
      // Authentication or authorization must be fixed before retrying.
      throw error;
    }

    // Inspect error.code and error.statusCode according to your application's policy.
  }

  throw error;
}
```

该错误公开可选的 `code`、`statusCode`、`url` 和 `responseBody` 属性。`code` 是 JSON-RPC 应用层错误码。`statusCode`、`url` 和 `responseBody` 在可用时包含 HTTP 传输上下文。对于没有 HTTP 响应的故障，例如网络错误、超时、请求中止及 stdio 传输故障，它们均为 `undefined`。

`MCPClientError` 还表示配置和协议错误，因此仅凭其类型或缺失的 `statusCode`，不能判断故障是否可重试。OAuth 故障也可能抛出单独导出的 `UnauthorizedError` 或 `MCPClientOAuthError`。

在记录 `url` 或 `responseBody` 之前，请先遮盖敏感的端点、查询参数或服务器响应数据。

对于工具执行，错误将以 `CallToolError` 的形式传播。

对于未知错误，客户端提供 `onUncaughtError` 回调，可用于手动记录或处理已知错误类型尚未覆盖的错误。

## 延伸阅读 {#ai-sdk-read-more}

- [toolSearch](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool-search/)：搜索延迟加载的工具，并按需加载定义，供直接调用或代码模式使用。
- [experimental_listBatches](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/list-batches/)：experimental_listBatches 的 API 参考。
- [MCP Apps](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-apps/)：@ai-sdk/mcp 中 MCP Apps 辅助函数的 API 参考。
- [MCP Events](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-events/)：实验性 MCP 事件方法、Webhook 处理器以及订阅和存储类型的参考。
