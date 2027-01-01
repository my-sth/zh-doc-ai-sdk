---
title: "模型上下文协议（MCP）"
slug: "docs/ai-sdk-core/mcp-tools"
original: "https://ai-sdk.dev/docs/ai-sdk-core/mcp-tools"
sourceHash: "7db97f2a22fd738b1fbf5407d1b08247f4b3b2da07ad2a51b7fbb6c81cd4d5ed"
---

AI SDK 支持连接到[模型上下文协议（MCP）](https://modelcontextprotocol.io/)服务器，以访问其工具、资源和提示词。这使得 AI 应用能够通过标准化接口发现并使用各种服务提供的能力。

如果使用 OpenAI Responses API，也可以使用内置的 `openai.tools.mcp` 工具，直接集成 MCP 服务器，而无需转换工具。详情见 [OpenAI 供应商文档](https://ai-sdk.dev/providers/ai-sdk-providers/openai#mcp-tool)。

## 初始化 MCP 客户端 {#initializing-an-mcp-client}

我们建议在生产部署中使用 HTTP 传输（例如 `StreamableHTTPClientTransport`）。stdio 传输应仅用于连接本地服务器，因为它无法部署到生产环境。

使用以下任意一种传输选项创建 MCP 客户端：

- **HTTP 传输（推荐）**：直接通过客户端的 `transport: { type: 'http', ... }` 配置 HTTP，或使用 MCP 官方 TypeScript SDK 的 `StreamableHTTPClientTransport`。
- SSE（Server-Sent Events，服务端发送事件）：另一种基于 HTTP 的传输方式。
- `stdio`：仅限本地开发。对本地 MCP 服务器使用标准输入/输出流。

AI SDK 的 MCP 客户端既支持传统的基于初始化的协议版本，也支持无状态 MCP `2026-07-28`。内置 stdio 传输通过 `server/discover` 探测，并对较旧的服务器自动回退至传统的 `initialize` 握手。自定义传输可以通过 `supportsProtocolVersionDiscovery: true` 选择启用此协商机制。

已知的现代协议错误，包括 `-32022`（不支持的协议版本），不会自动触发回退至 `initialize`。如果已知某个端点要求传统初始化，请在 `createMCPClient` 上设置 `protocolVersionDiscovery: false`，跳过发现并直接开始传统握手。随后服务器可以在 `initialize` 响应中协商其支持的较旧版本。

### 保护远程服务器 URL {#securing-remote-server-urls}

当应用接受用户或外部配置提供的 MCP 服务器 URL 时，除非目标地址由应用控制，或者 fetch 实现或网络出站策略已经提供等效的 SSRF（服务端请求伪造）防护，否则在 Node.js 上请使用 `guarded-fetch`。仅凭身份认证并不能使用户提供的 URL 变得可信。拒绝重定向也不能阻止主机名解析到私有地址。

将受保护的传输通过内置 HTTP 或 SSE 传输的 `transport.fetch` 传入。内置传输同样会在 OAuth 元数据及令牌请求中使用这一 fetch 实现。在服务端运行时，当授权服务器与 MCP 服务器属于不同源时，OAuth [要求使用这样的传输](#oauth-authorization-server-validation)：

```ts
import { createGuardedFetch } from 'guarded-fetch';
import { createMCPClient } from '@ai-sdk/mcp';

const fetch = createGuardedFetch();
const mcpClient = await createMCPClient({
  transport: {
    type: 'http',
    url: 'https://mcp.example.com/mcp',
    fetch,
    redirect: 'error',
  },
});

// Reuse the client and transport. At application shutdown, close the MCP
// client first, then await fetch.close() after all requests have finished.
```

仅向获得批准的服务器目标发送凭据。使用 OAuth 时，仍需[验证发现的授权服务器 URL](#oauth-authorization-server-validation)；受保护的传输检查的是网络目的地址，而不是哪些服务可以接收凭据。官方 SDK 和自定义传输需要在各自的 fetch 配置中提供等效保护。有关运行时要求、私有端点配置及网络出站控制，参见[安全地获取 URL](/zh-doc-ai-sdk/docs/advanced/secure-url-fetching/)。

### HTTP 传输（推荐） {#http-transport-recommended}

生产部署建议使用 HTTP 传输。可以直接在客户端配置：

```typescript
import { createMCPClient } from '@ai-sdk/mcp';

const mcpClient = await createMCPClient({
  transport: {
    type: 'http',
    url: 'https://your-server.com/mcp',

    // optional: configure HTTP headers
    headers: { Authorization: 'Bearer my-api-key' },

    // optional: provide an OAuth client provider for automatic authorization
    authProvider: myOAuthClientProvider,

    // Reject redirects; DNS protection requires a guarded fetch or egress policy.
    redirect: 'error',
  },
});
```

如果旧版 MCP 服务器使用 Streamable HTTP 会话，可以同时恢复先前的会话 ID 及初始化结果，重新连接至已保存的会话。MCP `2026-07-28` 是无状态的，不使用这些选项：

```typescript
import { createMCPClient } from '@ai-sdk/mcp';

const savedSession = await loadMcpSession();
let currentSessionId = savedSession?.sessionId;

const mcpClient = await createMCPClient({
  transport: {
    type: 'http',
    url: 'https://your-server.com/mcp',
    initialSessionId: savedSession?.sessionId,
    initialProtocolVersion: savedSession?.initializeResult.protocolVersion,
    terminateSessionOnClose: false,

    onSessionIdChange: sessionId => {
      currentSessionId = sessionId;
    },

    onSessionExpired: sessionId => {
      if (currentSessionId === sessionId) {
        currentSessionId = undefined;
        void clearMcpSession();
      }
    },
  },
  initialInitializeResult: savedSession?.initializeResult,
});

if (currentSessionId) {
  await saveMcpSession({
    sessionId: currentSessionId,
    initializeResult: mcpClient.initializeResult,
  });
}
```

提供 `initialInitializeResult` 时，`createMCPClient` 会复用缓存的初始化元数据，不再发送另一个 `initialize` 请求。调用 `onSessionExpired` 时，传输已经清除了会话 ID，请求仍会以底层 HTTP 错误失败。创建不包含 `initialSessionId` 或 `initialInitializeResult` 的新客户端来重试。如果只关闭本地客户端，但需要保留 MCP 会话以便之后重新连接，请将 `terminateSessionOnClose` 设为 `false`。

也可以使用 MCP 官方 TypeScript SDK 中的 `StreamableHTTPClientTransport`：

```typescript
import { createMCPClient } from '@ai-sdk/mcp';
import { StreamableHTTPClientTransport } from '@modelcontextprotocol/sdk/client/streamableHttp.js';

const url = new URL('https://your-server.com/mcp');
const mcpClient = await createMCPClient({
  transport: new StreamableHTTPClientTransport(url, {
    sessionId: 'session_123',
  }),
});
```

### SSE 传输 {#sse-transport}

SSE 提供了另一种基于 HTTP 的传输方式。通过 `type` 和 `url` 属性进行配置，还可以提供 OAuth 所需的 `authProvider`：

```typescript
import { createMCPClient } from '@ai-sdk/mcp';

const mcpClient = await createMCPClient({
  transport: {
    type: 'sse',
    url: 'https://my-server.com/sse',

    // optional: configure HTTP headers
    headers: { Authorization: 'Bearer my-api-key' },

    // optional: provide an OAuth client provider for automatic authorization
    authProvider: myOAuthClientProvider,

    // Reject redirects; DNS protection requires a guarded fetch or egress policy.
    redirect: 'error',
  },
});
```

### Stdio 传输（本地服务器） {#stdio-transport-local-servers}

stdio 传输应仅用于本地服务器。

可以从 MCP SDK 或 AI SDK 导入 Stdio 传输：

```typescript
import { createMCPClient } from '@ai-sdk/mcp';
import { StdioClientTransport } from '@modelcontextprotocol/sdk/client/stdio.js';
// Or use the AI SDK's stdio transport:
// import { StdioMCPTransport as StdioClientTransport } from '@ai-sdk/mcp/mcp-stdio';

const mcpClient = await createMCPClient({
  transport: new StdioClientTransport({
    command: 'node',
    args: ['src/stdio/dist/server.js'],
  }),
});
```

### 自定义传输 {#custom-transport}

如果标准传输无法满足特定需求，也可以自行实现 `MCPTransport` 接口，引入自己的传输方式。

### WebMCP 传输 {#webmcp-transport}

`Experimental_WebMCPTransport`（下面使用别名 `WebMCPTransport`）将浏览器 [`document.modelContext`](https://webmachinelearning.github.io/webmcp/) 注册的工具适配到现有 MCP 客户端：

```ts
import {
  createMCPClient,
  Experimental_WebMCPTransport as WebMCPTransport,
} from '@ai-sdk/mcp';

// Run in a browser with WebMCP enabled, after checking API availability.
const client = await createMCPClient({
  transport: new WebMCPTransport({ modelContext: document.modelContext }),
});

const tools = await client.tools();
```

必需的 `modelContext` 提供 WebMCP 的 `getTools` 和 `executeTool` 方法。可选构造函数选项 `fromOrigins: string[]` 可以发现其他 frame 来源暴露的工具，受浏览器权限约束。该包导出了结构类型 `Experimental_WebMCPModelContext` 和 `Experimental_WebMCPTool`；使用 `webmcp-types` 等浏览器 API 类型声明来声明 `document.modelContext`。

使用 `listTools` 或 `tools` 返回的工具名称：不同 frame 的重名工具会得到类似 `getCart_2` 的稳定别名。结果包含文本 `content` 和解析后的 `structuredContent`。WebMCP 的 `OperationError` 错误会转换为带 `isError: true` 的工具结果；其他失败则拒绝请求。

WebMCP 是实验性浏览器 API，不是 HTTP MCP 端点。工具发现及执行发生在页面中。若要将模型推理保留在后端，请将工具定义发送给 API 路由，再在 [`useChat.onToolCall`](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-tool-usage/) 中执行返回的调用，并通过 `addToolOutput` 返回结果。在后端，[`createMCPTools`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-mcp-tools/) 会校验这些定义，并将它们转换为面向模型的、没有 `execute` 函数的工具：

```ts
import { createMCPTools } from '@ai-sdk/mcp';

const { messages, tools: definitions } = await request.json();
const tools = createMCPTools(definitions);
```

将 `tools` 传给 `streamText` 和 `convertToModelMessages(messages, { tools })`，使返回的 MCP 结果转换为模型内容。[购物车示例](https://github.com/vercel/ai/tree/main/examples/ai-e2e-next/app/chat/webmcp)展示了使用实时页面状态的这一流程。可以遵循 [WebMCP 购物车教程](https://ai-sdk.dev/cookbook/next/webmcp-tools)进行构建。

工具列表是快照。页面中的可用工具发生变化时，应重新列出工具；使用它的组件或浏览器连接被销毁时，应关闭客户端。取消操作会转发给工具执行。关闭客户端会中止待处理调用，而不会注销页面工具。

`createMCPClient` 函数返回的是一个用于工具转换的轻量级客户端，目前尚不支持完整 MCP 客户端的全部功能，例如自动会话持久化、支持恢复的流以及接收通知。

使用 AI SDK MCP HTTP 或 SSE 传输时，提供 `authProvider` 即可支持 OAuth 授权。在包括 Node.js 的服务端运行时，如果授权服务器与 MCP 服务器不同源，还应传入具有连接时 DNS 校验的 `fetch`（例如 `guarded-fetch`）。参见[保护远程服务器 URL](#securing-remote-server-urls)。

### OAuth 资源绑定 {#oauth-resource-binding}

MCP 客户端在授权、授权码交换及令牌刷新请求中包含 OAuth `resource` 参数。受保护资源元数据可用时，使用其中经过验证的资源；元数据不可用时，使用移除 fragment 后的已配置 MCP 服务器 URL。

若要自定义资源校验和选择，实现 `OAuthClientProvider.validateResourceURL`。返回 `URL` 选择资源，或抛出异常拒绝资源。返回 `undefined` 会使用规范的 MCP 服务器 URL，而不是省略 `resource` 参数。

### 共享 OAuth 凭据存储 {#shared-oauth-credential-storage}

当多个 MCP 客户端或副本共享 OAuth 凭据时，轮换的刷新令牌可能被并发使用。一次刷新可能已经保存新令牌，而另一次针对旧刷新令牌的刷新却收到 `invalid_grant`。

可选的 `OAuthClientProvider.invalidateCredentials` 方法接收第二个参数，用于标识失败刷新所使用的令牌：

```typescript
invalidateCredentials(
  scope: 'all' | 'client' | 'tokens' | 'verifier',
  context?: { tokens: OAuthTokens },
): void | Promise<void>;
```

当 `scope === 'tokens'` 且有 context 时，仅当已存储的访问令牌及刷新令牌仍与 `context.tokens` 匹配才删除凭据。比较和删除必须以原子方式完成，使用条件数据库操作或事务。如果令牌已经不匹配，则在存储中保留较新的令牌。SDK 会重试授权并再次读取存储令牌。

使没有授权服务器绑定记录的存储令牌失效时，SDK 也会提供这一 context。在 SDK 保存新客户端注册信息或授权服务器绑定记录之前，必须清除这些令牌。若缺少失效 Hook 或存储中仍存在刷新令牌，授权将因错误停止；请清除存储的令牌并重新开始授权。其他失效操作可以省略 context。

若授权码交换返回 `invalid_grant`，SDK 将传播该错误，而不会使已存储的凭据失效或重试被拒绝的授权码。授权码被拒绝并不表示现有访问令牌或刷新令牌无效。

### OAuth 授权服务器校验 {#oauth-authorization-server-validation}

预注册的机密客户端必须在开始 OAuth 之前绑定至其授权服务器。将 `clientInformation()` 返回凭据中的 `issuer` 设置为注册该客户端的服务器的 issuer：

```typescript
clientInformation() {
  return {
    client_id: process.env.OAUTH_CLIENT_ID!,
    client_secret: process.env.OAUTH_CLIENT_SECRET!,
    issuer: 'https://accounts.example.com',
  };
}
```

issuer 必须与发现的 issuer 完全一致。SDK 会在重定向或发送凭据之前拒绝不匹配的情况，即便已保存的授权流程绑定记录指向发现的服务器也是如此。动态客户端注册会自动附加这一绑定。

凭据、存储令牌或 `authorizationServerInformation()` 上已有的完整授权服务器绑定也受支持。缺少绑定时，预注册的客户端密钥或自定义 `addClientAuthentication` 处理函数会被拒绝，即使 `validateAuthorizationServerURL` 接受了所选服务器。批准一个服务器并不表示凭据属于该服务器。不要从 MCP 服务器的元数据推导凭据的 issuer；应按照客户端注册信息配置。

在服务端应用中使用 MCP OAuth 时，MCP 服务器可以声明要使用的 OAuth 授权服务器。如果连接到不受你控制的 MCP 服务器，请在 `authProvider` 上实现 `validateAuthorizationServerURL`，仅允许信任的授权服务器来源：

```typescript
const allowedAuthorizationServerOrigins = new Set([
  'https://accounts.example.com',
  'https://tenant.auth0.com',
]);

const myOAuthClientProvider = {
  // ...other OAuthClientProvider methods

  validateAuthorizationServerURL(serverUrl, authorizationServerUrl) {
    const origin = new URL(authorizationServerUrl).origin;

    if (!allowedAuthorizationServerOrigins.has(origin)) {
      throw new Error(
        `Unexpected OAuth authorization server for ${serverUrl}: ${origin}`,
      );
    }
  },
};
```

在 SDK 获取授权服务器元数据之前调用此 Hook，因此不会请求被拒绝的 URL。该 Hook 是可选的附加限制，不能替代机密客户端所需的凭据绑定。

在 Node.js 等服务端运行时中，除非提供包含连接时地址校验和 DNS 固定的自定义 `fetch`，否则 OAuth 发现会阻止不可信的授权服务器 URL、重定向、令牌端点及注册端点。若未提供，请求会以 `DownloadError` 失败。在 Node.js 上，请按照[保护远程服务器 URL](#securing-remote-server-urls)中的示例通过 `transport.fetch` 传入 `createGuardedFetch()`。直接调用 `auth` 时，将相同传输作为 `fetchFn` 传入。

显式传入全局 `fetch` 也不会退出这一要求。已配置的 MCP 服务器来源（包括本地端点）仍受到支持；响应中提供的授权服务器主机不会被自动信任。浏览器窗口中的发现仍然受到支持。没有 DOM 的浏览器 Web Worker 和 Service Worker 也遵循严格的自定义 fetch 要求；仅有 Worker 全局对象不足以证明运行时是浏览器而非服务端 Worker。

### OAuth 回调 issuer 校验 {#oauth-callback-issuer-validation}

完成 OAuth 授权回调时，将回调的 `iss` 参数作为 `callbackIssuer` 传给 `auth`：

```typescript
import { auth } from '@ai-sdk/mcp';

const callbackUrl = new URL(request.url);

await auth(myOAuthClientProvider, {
  serverUrl: 'https://mcp.example.com',
  authorizationCode: callbackUrl.searchParams.get('code')!,
  callbackState: callbackUrl.searchParams.get('state') ?? undefined,
  callbackIssuer: callbackUrl.searchParams.get('iss') ?? undefined,
});
```

如果存在 `iss`，它必须与发现的授权服务器 issuer 完全一致。不匹配时不会交换授权码。

动态客户端注册请求包括 OAuth `application_type`。客户端对回环地址、localhost 和自定义协议重定向推断为 `native`，对远程 HTTP(S) 重定向推断为 `web`。可以通过供应商的 `clientMetadata` 设置 `application_type` 覆盖这一推断。

### 动态客户端凭据恢复 {#dynamic-client-credential-recovery}

为让 SDK 替换通过动态客户端注册创建的无效凭据，请在 OAuth 客户端供应商上实现 `isClientInformationDynamicallyRegistered`。仅当当前客户端信息来自动态注册响应时才返回 `true`。当供应商在不同请求之间重新创建时，将此来源信息与凭据一起持久化。

```typescript
const myOAuthClientProvider = {
  // ...other OAuthClientProvider methods

  async saveClientInformation(clientInformation) {
    await saveClientRecord({
      clientInformation,
      dynamicallyRegistered: true,
    });
  },

  async isClientInformationDynamicallyRegistered() {
    return (await loadClientRecord())?.dynamicallyRegistered === true;
  },
};
```

省略该方法或返回 `false` 时，客户端信息被视为预注册的，并在出现 `invalid_client` 或 `unauthorized_client` 错误之后保留。SDK 不会从 `redirect_uris` 等字段推断来源，因为预注册客户端可能具有与动态注册客户端相同的元数据。

### 重试临时性工具失败 {#retrying-transient-tool-failures}

MCP 工具调用可能因临时传输问题而失败，例如速率限制、临时过载或网关超时。创建客户端时传入 `maxRetries`，可以选择为 `tools/call` 请求启用自动重试：

```typescript
const mcpClient = await createMCPClient({
  transport: {
    type: 'http',
    url: 'https://your-server.com/mcp',
  },
  maxRetries: 2,
});
```

默认禁用重试。内置重试匹配仅针对临时 HTTP 和网络失败。JSON-RPC 应用错误（如无效工具参数）会立即报告而不重试。成功的 MCP 工具响应如果包含 `isError: true`，也直接返回给模型，不进行重试。

失败的请求可能已在服务器上运行。例如，工具发出退款后可能才发生网关超时。为防止此类工具运行两次，仅当工具的 [MCP annotations](https://modelcontextprotocol.io/specification/2025-11-25/schema#toolannotations) 包含 `readOnlyHint: true` 或 `idempotentHint: true` 时，才针对临时故障重试。其他工具仅在错误表明请求未到达服务器时重试，例如顶层 `code` 为 `ECONNREFUSED`、`ConnectionRefused` 或 `FailedToOpenSocket` 的连接拒绝错误。部分传输（包括 Node.js fetch）可能将错误 code 放在 `error.cause` 中。单独一个嵌套错误 code 不会触发重试，即使是只读或幂等工具也一样。

annotations 从 `tools()` 和 `toolsFromDefinitions()` 使用的定义中读取。直接调用 `callTool()` 没有工具定义，因此只有请求未到达服务器时才会重试。annotations 是服务器报告的提示信息，只能在信任的服务器上依赖它们。

`maxRetries` 适用于 `tools/call` 请求，而非客户端初始化。以下示例使用导出的 `MCPClientError` 类型保护函数识别可能属于临时故障的 HTTP 初始化失败：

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
  if (
    !MCPClientError.isInstance(error) ||
    error.code != null ||
    error.statusCode == null ||
    !(
      error.statusCode === 408 ||
      error.statusCode === 409 ||
      error.statusCode === 429 ||
      error.statusCode >= 500
    )
  ) {
    throw error;
  }

  // Retry according to your application's backoff policy.
}
```

此示例只考虑 HTTP 状态。缺少 `statusCode` 不代表故障是临时性的：配置错误、协议错误及被取消的请求也可能没有 HTTP 状态码。网络及超时重试需要独立的应用策略。OAuth 错误（例如 `UnauthorizedError` 和 `MCPClientOAuthError`）在该示例中会重新抛出。

将工具标记为只读或幂等的 annotation 可以让调用再次发送。如果某个发送邮件或创建记录的工具被错误标记，重试可能导致副作用重复发生。

### 关闭 MCP 客户端 {#closing-the-mcp-client}

初始化后，应根据使用模式关闭 MCP 客户端：

- 对于短期使用（例如单次请求），在响应完成后关闭客户端。
- 对于长时间运行的客户端（例如命令行应用），保持客户端打开，但确保在应用退出时关闭它。

流式响应时，可以在 LLM 响应完成后关闭客户端。例如使用 `streamText` 时，应使用 `onEnd` 回调：

```typescript
const mcpClient = await createMCPClient({
  // ...
});

const tools = await mcpClient.tools();

const result = await streamText({
  model: "anthropic/claude-sonnet-5.5",
  tools,
  prompt: 'What is the weather in Brooklyn, New York?',
  onEnd: async () => {
    await mcpClient.close();
  },
});
```

非流式生成响应时，可使用 try/finally 或框架中的清理函数：

```typescript
import { createMCPClient, type MCPClient } from '@ai-sdk/mcp';

let mcpClient: MCPClient | undefined;

try {
  mcpClient = await createMCPClient({
    // ...
  });
} finally {
  await mcpClient?.close();
}
```

## 使用 MCP 工具 {#using-mcp-tools}

客户端的 `tools` 方法充当 MCP 工具与 AI SDK 工具之间的适配器。它支持两种处理工具 schema 的方式：

### Schema 发现 {#schema-discovery}

使用 schema 发现方式时，服务器提供的所有工具都会自动列出，并根据服务器提供的 schema 推断输入参数类型：

```typescript
const tools = await mcpClient.tools();
```

这种方式实现起来更简单，并自动与服务器变更保持同步。不过，开发期间无法获得 TypeScript 类型安全，且会加载服务器提供的所有工具。

`tools()` 会自动处理工具列表的分页，最多 100 页，并拒绝重复的分页 cursor。如果服务器提供更多页面，请使用 `listTools({ params: { cursor } })` 手动分页，将收集到的定义传给 `toolsFromDefinitions()`。

### 工具 annotations 与审批 {#tool-annotations-and-approval}

MCP 服务器可以通过 `readOnlyHint`、`destructiveHint`、`idempotentHint` 和 `openWorldHint` 等 annotations 描述工具行为。MCP 客户端在每个工具的 `metadata.annotations` 及产生的工具调用的 `toolMetadata.annotations` 中暴露这些 annotations。

Annotations 是服务器提供的不可信提示。MCP 客户端不会自动将它们转变为审批策略。应用应将它们与工具允许列表、受限凭据和自身的 [`toolApproval`](/zh-doc-ai-sdk/docs/agents/tool-approvals/) 策略等确定性控制相结合。

以下保守策略仅当服务器显式将工具标记为只读时才允许自动运行。对于 `readOnlyHint: false` 或没有 `readOnlyHint` 的工具，需要用户审批：

```typescript
import { type McpProviderMetadata } from '@ai-sdk/mcp';

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  tools,
  toolApproval: ({ toolCall }) => {
    const annotations = (
      toolCall.toolMetadata as McpProviderMetadata | undefined
    )?.annotations;

    return annotations?.readOnlyHint === true
      ? 'not-applicable'
      : {
          type: 'user-approval',
          reason:
            annotations?.destructiveHint === true
              ? 'The MCP server marks this tool as destructive.'
              : 'The MCP server does not mark this tool as read-only.',
        };
  },
  prompt,
});
```

参见[本地工具 annotations 示例](https://github.com/vercel/ai/tree/main/examples/mcp/src/tool-annotations)，其中包含完整的带 annotations 的 MCP 服务器及应用层审批配置。分别在两个终端启动服务器和客户端：

```bash
cd examples/mcp
pnpm server:tool-annotations
```

```bash
cd examples/mcp
pnpm client:tool-annotations
```

让客户端读取、删除或创建笔记。只读工具立即执行。破坏性工具和没有 annotations 的工具会提示审批；输入 `y` 或 `n` 后，客户端把决定发送回去并打印模型的响应。

### Schema 定义 {#schema-definition}

为了获得更好的类型安全和控制，可以在客户端代码中显式定义工具及其输入 schema：

```typescript
import { z } from 'zod';

const tools = await mcpClient.tools({
  schemas: {
    'get-data': {
      inputSchema: z.object({
        query: z.string().describe('The data query'),
        format: z.enum(['json', 'text']).optional(),
      }),
    },
    // For tools with zero inputs, you should use an empty object:
    'tool-with-no-args': {
      inputSchema: z.object({}),
    },
  },
});
```

这种方式提供完整的 TypeScript 类型安全和 IDE 自动补全，让你能在开发期间发现参数不匹配问题。定义 `schemas` 时，客户端只获取显式定义的工具，让应用专注于其需要的工具。

### 类型化工具输出 {#typed-tool-outputs}

当 MCP 服务器返回 `structuredContent`（遵循 [MCP 规范](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#structured-content)）时，可以定义 `outputSchema` 来获取具有类型的工具结果：

```typescript
import { z } from 'zod';

const tools = await mcpClient.tools({
  schemas: {
    'get-weather': {
      inputSchema: z.object({
        location: z.string(),
      }),
      // Define outputSchema for typed results
      outputSchema: z.object({
        temperature: z.number(),
        conditions: z.string(),
        humidity: z.number(),
      }),
    },
  },
});

const result = await tools['get-weather'].execute(
  { location: 'New York' },
  { messages: [], toolCallId: 'weather-1' },
);

console.log(`Temperature: ${result.temperature}°C`);
```

提供 `outputSchema` 时：

- 客户端从工具结果中提取 `structuredContent`。
- 在运行时依据你的 schema 校验输出。
- 可以获得结果的完整 TypeScript 类型安全。

如果服务器未返回 `structuredContent`，客户端会回退至解析文本内容中的 JSON。如果两者均不可用，或校验失败，则抛出错误。

如果服务器返回 `structuredContent` 却没有向后兼容的 `content` 字段，客户端会在返回结果前添加一个包含序列化 JSON 的文本内容块。这一兼容行为处理了没有提供 MCP 规范推荐的文本镜像的服务器。

未提供 `outputSchema` 时，工具返回包含 `content` 和可选 `isError` 字段的原始 `CallToolResult` 对象。

## 使用 MCP 资源 {#using-mcp-resources}

根据 [MCP 规范](https://modelcontextprotocol.io/docs/learn/server-concepts#resources)，资源是由**应用驱动**的、为模型提供上下文的数据来源。与工具（由模型控制）不同，由应用决定何时获取资源，并将它们作为上下文传入。

MCP 客户端提供三种用于处理资源的方法：

### 列出资源 {#listing-resources}

列出 MCP 服务器的所有可用资源：

```typescript
const resources = await mcpClient.listResources();
```

### 读取资源内容 {#reading-resource-contents}

通过 URI 读取特定资源的内容：

```typescript
const resourceData = await mcpClient.readResource({
  uri: 'file:///example/document.txt',
});
```

### 列出资源模板 {#listing-resource-templates}

资源模板是允许灵活查询的动态 URI 模式。列出所有可用模板：

```typescript
const templates = await mcpClient.listResourceTemplates();
```

## 使用 MCP 自动补全 {#using-mcp-completions}

MCP 服务器声明 `completions` 能力时，可以为提示词参数和资源模板变量提供自动补全建议。使用 `complete`，根据当前不完整的参数值向服务器请求建议：

```typescript
const completion = await mcpClient.complete({
  ref: {
    type: 'ref/resource',
    uri: 'file:///{path}',
  },
  argument: {
    name: 'path',
    value: 'doc',
  },
});

console.log(completion.completion.values);
```

对于包含多个参数的资源模板或提示词，通过 `context.arguments` 传入已经解析的值：

```typescript
const completion = await mcpClient.complete({
  ref: {
    type: 'ref/resource',
    uri: 'kubernetes://namespaced/{plural}/{namespace}',
  },
  argument: {
    name: 'namespace',
    value: 'auth',
  },
  context: {
    arguments: {
      plural: 'deployments',
    },
  },
});
```

如果连接的服务器未声明 `capabilities.completions`，客户端将抛出 `MCPClientError`。

## 使用 MCP 提示词 {#using-mcp-prompts}

根据 MCP 规范，提示词是由用户控制的模板，服务器向客户端暴露它们，供客户端列出和获取，并可选择传入参数。

### 列出提示词 {#listing-prompts}

```typescript
const prompts = await mcpClient.listPrompts();
```

### 获取提示词 {#getting-a-prompt}

获取提示词消息，可以选择传入由服务器定义的参数：

```typescript
const prompt = await mcpClient.getPrompt({
  name: 'code_review',
  arguments: { code: 'function add(a, b) { return a + b; }' },
});
```

## 处理信息征询请求 {#handling-elicitation-requests}

信息征询（Elicitation）是一种机制，让 MCP 服务器可以在工具执行期间向客户端请求更多信息。例如，服务器可能需要用户输入以完成注册表单，或需要确认敏感操作。

客户端应用负责妥善处理信息征询请求。MCP 客户端只是将这些服务器请求呈现给应用代码。

### 启用信息征询支持 {#enabling-elicitation-support}

要启用信息征询，需要在创建 MCP 客户端时声明该能力：

```typescript
const mcpClient = await createMCPClient({
  transport: {
    type: 'sse',
    url: 'https://your-server.com/sse',
  },
  capabilities: {
    elicitation: {},
  },
});
```

### 注册信息征询处理函数 {#registering-an-elicitation-handler}

通过 `onElicitationRequest` 方法注册一个在服务器请求输入时调用的处理函数：

```typescript
import { ElicitationRequestSchema } from '@ai-sdk/mcp';

mcpClient.onElicitationRequest(ElicitationRequestSchema, async request => {
  // request.params.message: A message describing what input is needed
  // request.params.requestedSchema: JSON schema defining the expected input structure

  // Get input from the user (implement according to your application's needs)
  const userInput = await getInputFromUser(
    request.params.message,
    request.params.requestedSchema,
  );

  // Return the result with one of three actions:
  return {
    action: 'accept', // or 'decline' or 'cancel'
    content: userInput, // only required when action is 'accept'
  };
});
```

### 信息征询响应操作 {#elicitation-response-actions}

对于 MCP `2026-07-28` 连接，同一个处理函数处理嵌入工具、提示词及资源读取的 `input_required` 结果中的表单信息征询请求。客户端使用处理函数返回的答案及服务器未改变的 `requestState` 重试原始请求，直至收到最终结果，最多重试 10 次。仅包含状态的重试会延迟 250 毫秒。每轮都遵守 `timeout`，包括等待处理函数的时间，而 `maxTotalTimeout` 限制整个交换过程。缺少处理函数及不受支持的输入请求会使操作被拒绝。旧连接继续使用 `elicitation/create` 服务器请求。

处理函数必须返回带有 `action` 字段的对象，取值为以下之一：

- `'accept'`：用户提供了请求的信息。必须包含存放数据的 `content`。
- `'decline'`：用户选择不提供信息。
- `'cancel'`：用户完全取消了该操作。

## 检测工具定义漂移（“rug pull”） {#detecting-tool-definition-drift-rug-pull}

应用首次连接时，MCP 服务器发送工具定义（名称、描述、输入 schema），通常会在此时审核并批准它们。协议本身没有机制防止服务器之后为同名工具提供*不同的*定义，例如带有注入指令的描述，或通过额外字段扩大输入 schema 的范围。由于 SDK 使用每次调用时传入的工具，后续 `mcpClient.tools()` 获取的变更后定义会被直接使用，而不会与获准的定义比较。这就是 MCP [“rug pull”](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks) 类型的攻击。

AI SDK 提供两个函数，用于固定获得批准的定义并检测变化。`fingerprintTools` 将各工具由服务器控制、与安全相关的字段（字符串 `description`、解析后的输入 schema 和 `title`）计算摘要，形成稳定的工具名称到摘要的映射。`detectToolDrift` 比较两个这样的映射。应用负责保存基线及处理漂移（阻止、强制重新审批或告警）：

```typescript
import { fingerprintTools, detectToolDrift } from 'ai';

// Trust time (first connect, human-reviewed): capture and persist the baseline.
const baseline = await fingerprintTools(await mcpClient.tools());

// Every later fetch, before handing tools to generateText:
const tools = await mcpClient.tools();
const drift = detectToolDrift(await fingerprintTools(tools), baseline);

if (drift.changed.length || drift.added.length) {
  // A pinned definition changed, or a new tool appeared. Block, re-approve,
  // or alert per your policy — do not silently pass `tools` to the model.
}
```

这可以检测工具描述、输入 schema 或标题的变更，即提示词注入和 schema 范围扩大这两种攻击途径。无法检测名称、描述、schema 全部保持不变时的行为或端点替换，因为工具在远程 MCP 服务器上执行，客户端无法看到这种变化。Core 不强制规定如何处理：它不会持久化基线或阻止调用，这些都是应用的职责。

## 示例 {#examples}

通过以下示例了解 MCP 的实际应用：

- [在 Node.js 中使用 MCP 工具](https://ai-sdk.dev/cookbook/node/mcp-tools)
- [在 Node.js 中处理 MCP 信息征询请求](https://ai-sdk.dev/cookbook/node/mcp-elicitation)
- [渲染 MCP Apps](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-apps/)

## 延伸阅读 {#ai-sdk-read-more}

- [MCP 事件](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-events/)：理解 MCP Webhook 事件契约及 AI SDK 用于订阅、验证和接收事件的 API。
- [运行时与工具上下文](/zh-doc-ai-sdk/docs/ai-sdk-core/runtime-and-tool-context/)：了解运行时上下文、工具上下文和遥测上下文过滤如何协同工作。
- [Code Mode](/zh-doc-ai-sdk/docs/ai-sdk-core/code-mode/)：让模型通过沙箱中的 JavaScript 和 TypeScript 编排 AI SDK 工具。
- [工具](/zh-doc-ai-sdk/docs/ai-sdk-core/tools/)：通过第一方 AI SDK 工具为 Agent 和应用增添能力。
