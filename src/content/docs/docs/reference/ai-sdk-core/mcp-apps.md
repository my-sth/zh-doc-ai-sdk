---
title: "MCP Apps"
slug: "docs/reference/ai-sdk-core/mcp-apps"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/mcp-apps"
sourceHash: "bfa07d8bab8c1d21b669224a66ecbd9dfeea070700d8bad45a157d9f864f5cb0"
---

`@ai-sdk/mcp` 中的 MCP Apps 辅助函数帮助 MCP 宿主声明 UI 支持能力，将模型可见的工具与应用可见的工具分开，并读取用于渲染的 `ui://` HTML 资源。

## 导入 {#import}

```
import {
MCP_APP_MIME_TYPE,
mcpAppClientCapabilities,
readMCPAppResource,
splitMCPAppTools,
} from "@ai-sdk/mcp"
```

## `MCP_APP_MIME_TYPE` {#mcp_app_mime_type}

应该作为 MCP Apps 渲染的 HTML 资源的 MIME 类型。

```ts
const MCP_APP_MIME_TYPE = 'text/html;profile=mcp-app';
```

## `mcpAppClientCapabilities` {#mcpappclientcapabilities}

当宿主支持 MCP Apps 时，传给 [`createMCPClient`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-mcp-client/) 的客户端能力。

```ts
import { createMCPClient, mcpAppClientCapabilities } from '@ai-sdk/mcp';

const client = await createMCPClient({
  transport: {
    type: 'http',
    url: 'https://example.com/mcp',
  },
  capabilities: mcpAppClientCapabilities,
});
```

声明的能力如下：

```json
{
  "extensions": {
    "io.modelcontextprotocol/ui": {
      "mimeTypes": ["text/html;profile=mcp-app"]
    }
  }
}
```

## `splitMCPAppTools()` {#splitmcpapptools}

将 MCP 工具定义分为模型可见的工具和应用可见的工具。

没有 MCP Apps 可见性元数据的工具仍然对模型可见。对于 `_meta.ui.visibility` 包含 `"app"` 的工具，会将它们放入返回值的 `appVisible` 中。

```ts
const definitions = await client.listTools();
const { modelVisible, appVisible } = splitMCPAppTools(definitions);

const tools = client.toolsFromDefinitions(modelVisible);
```

### 参数 {#parameters}

- `definitions` (`ListToolsResult`)：`client.listTools()` 返回的工具定义。

### 返回值 {#returns}

- `modelVisible` (`ListToolsResult`)：可以向语言模型公开的工具定义。
- `appVisible` (`ListToolsResult`)：MCP App 可以通过宿主桥接机制调用的工具定义。

## `readMCPAppResource()` {#readmcpappresource}

从 MCP 服务器读取一个 `ui://` 资源，将其标准化为 HTML 和渲染元数据。

```ts
const resource = await readMCPAppResource({
  client,
  uri: 'ui://example/dashboard',
});
```

该辅助函数会校验 URI 是否以 `ui://` 开头，要求 MIME 类型为 `text/html;profile=mcp-app`，并支持以文本或 base64 编码的 blob 数据返回资源内容。

### 参数 {#parameters-1}

- `client` (`Pick<MCPClient, 'readResource'>`)：用于读取资源的 MCP 客户端。
- `uri` (`string`)：要读取的 `ui://` 资源 URI。
- `options?` (`RequestOptions`)：可选的请求选项，例如中止信号或超时时间。

### 返回值 {#returns-1}

返回一个 `Promise<MCPAppResource>`。

- `uri` (`string`)：`ui://` 资源 URI。
- `mimeType` (`'text/html;profile=mcp-app'`)：MCP Apps HTML 的 MIME 类型。
- `html` (`string`)：在沙箱 iframe 中渲染的应用 HTML。
- `meta?` (`MCPAppResourceMeta`)：来自资源 `_meta.ui` 的渲染元数据，例如 CSP、权限和 `prefersBorder`。

## 另请参阅 {#see-also}

- [MCP Apps 指南](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-apps/)
- [createMCPClient](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-mcp-client/)
