---
title: "MCP Apps"
slug: "docs/ai-sdk-core/mcp-apps"
original: "https://ai-sdk.dev/docs/ai-sdk-core/mcp-apps"
sourceHash: "54ed28ddcad8e4d4097ac39df346cfb1c05b6d807e10294241e3e0b00e453675"
---

MCP Apps 通过交互式 UI 资源扩展[模型上下文协议（MCP）](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-tools/)工具。模型仍然调用普通 MCP 工具，但工具可以指向包含 HTML 的 `ui://` 资源，应用在沙箱 iframe 中渲染该资源。

AI SDK 提供两个部分，用于构建 MCP Apps 宿主：

- [`@ai-sdk/mcp`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-apps/) 辅助函数，用于声明 MCP Apps 支持、筛选模型可见及应用可见的工具，以及读取 `ui://` 资源。
- [`@ai-sdk/react`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/mcp-app-renderer/) 组件，用于渲染应用 iframe，并桥接 MCP Apps JSON-RPC 消息。

## 宿主流程 {#host-flow}

MCP Apps 宿主通常执行以下步骤：

1. 使用 MCP Apps 客户端能力连接 MCP 服务器。
2. 列出工具，并根据 MCP Apps 可见性进行划分。
3. 仅将模型可见的工具传给 `streamText` 或 `generateText`。
4. 当工具部分包含 MCP App 元数据时，读取应用的 `ui://` 资源。
5. 在沙箱 iframe 中渲染 HTML 资源。
6. 将允许的 iframe 请求（例如应用可见的 `tools/call`）代理回 MCP 服务器。

## 连接时启用 MCP Apps 支持 {#connect-with-mcp-apps-support}

创建 MCP 客户端时使用 `mcpAppClientCapabilities`。这会声明宿主具备渲染 `text/html;profile=mcp-app` 资源的能力。

```ts
import { createMCPClient, mcpAppClientCapabilities } from '@ai-sdk/mcp';
import { StreamableHTTPClientTransport } from '@modelcontextprotocol/sdk/client/streamableHttp.js';

export function createMCPAppsClient(origin: string) {
  return createMCPClient({
    transport: new StreamableHTTPClientTransport(new URL('/mcp', origin)),
    clientName: 'my-mcp-apps-host',
    capabilities: mcpAppClientCapabilities,
  });
}
```

只有宿主可以安全获取和渲染 MCP App 资源时，才应声明这些能力。

## 仅暴露模型可见的工具 {#expose-only-model-visible-tools}

MCP Apps 工具可以声明 `_meta.ui.visibility`。具有 `"model"` 可见性的工具可以传给模型；只具有 `"app"` 可见性的工具应该保留用于 iframe 请求，不应暴露给模型。

```ts title="app/api/chat/route.ts"
import { splitMCPAppTools } from '@ai-sdk/mcp';
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
} from 'ai';
import { createMCPAppsClient } from './mcp-client';
import { openai } from '@ai-sdk/openai';

export async function POST(req: Request) {
  const requestUrl = new URL(req.url);
  const client = await createMCPAppsClient(requestUrl.origin);
  const { messages } = await req.json();

  try {
    const definitions = await client.listTools();
    const { modelVisible } = splitMCPAppTools(definitions);
    const tools = client.toolsFromDefinitions(modelVisible);

    const result = streamText({
      model: openai('gpt-6-luna'),
      tools,
      messages: await convertToModelMessages(messages),
      onEnd: async () => {
        await client.close();
      },
    });

    return createUIMessageStreamResponse({
      stream: toUIMessageStream({ stream: result.stream }),
    });
  } catch (error) {
    await client.close();
    throw error;
  }
}
```

模型调用由 app 支持的工具时，MCP 客户端会在工具 UI 部分中保留应用元数据。React 渲染器利用这些元数据判断工具部分是否具有 MCP App。

## 读取应用资源 {#read-app-resources}

在将应用资源发送给浏览器宿主之前，使用 `readMCPAppResource` 读取资源并将其标准化。

```ts title="app/api/mcp-app-host/read-resource/route.ts"
import { readMCPAppResource } from '@ai-sdk/mcp';
import { createMCPAppsClient } from '../../chat/mcp-client';

export async function POST(req: Request) {
  const requestUrl = new URL(req.url);
  const { uri } = await req.json();
  const client = await createMCPAppsClient(requestUrl.origin);

  try {
    return Response.json(await readMCPAppResource({ client, uri }));
  } finally {
    await client.close();
  }
}
```

`readMCPAppResource` 会验证资源使用 `ui://` URI，要求资源具备 MCP Apps MIME 类型，解码文本或 base64 资源内容，并返回 HTML 及 CSP、权限等渲染元数据。

## 代理应用可见的工具调用 {#proxy-app-visible-tool-calls}

iframe 无法直接连接 MCP 服务器。它会向宿主发送 JSON-RPC 消息，由宿主决定允许哪些操作。

对于应用发起的工具调用，在调用 MCP 服务器之前，验证被请求的工具是否对应用可见。

```ts title="app/api/mcp-app-host/call-tool/route.ts"
import { splitMCPAppTools } from '@ai-sdk/mcp';
import { createMCPAppsClient } from '../../chat/mcp-client';

export async function POST(req: Request) {
  const requestUrl = new URL(req.url);
  const { name, arguments: toolArguments } = await req.json();
  const client = await createMCPAppsClient(requestUrl.origin);

  try {
    const { appVisible } = splitMCPAppTools(await client.listTools());
    const isAllowed = appVisible.tools.some(tool => tool.name === name);

    if (!isAllowed) {
      return Response.json(
        { error: 'Tool is not app-visible' },
        { status: 403 },
      );
    }

    return Response.json(
      await client.callTool({
        name,
        arguments: toolArguments ?? {},
      }),
    );
  } finally {
    await client.close();
  }
}
```

在生产环境中，转发 iframe 请求之前，应添加应用需要的任何策略控制及用户审批检查。

## 使用 React 渲染 {#render-with-react}

在 React 聊天 UI 中，按常规方式渲染普通消息部分，并将工具部分传给 `MCPAppRenderer`。

```tsx title="app/page.tsx"
'use client';

import {
  MCPAppRenderer,
  useChat,
  type MCPAppBridgeHandlers,
  type MCPAppMetadata,
  type MCPAppResource,
  type MCPAppSandboxConfig,
} from '@ai-sdk/react';
import { DefaultChatTransport, isToolUIPart } from 'ai';

const sandbox = {
  url: '/mcp-app-sandbox',
  className: 'h-80 w-full rounded-lg border',
  style: { border: 0 },
} satisfies MCPAppSandboxConfig;

async function loadResource(app: MCPAppMetadata): Promise<MCPAppResource> {
  const response = await fetch('/api/mcp-app-host/read-resource', {
    method: 'POST',
    body: JSON.stringify({ uri: app.resourceUri }),
  });

  if (!response.ok) {
    throw new Error('Failed to load MCP App resource');
  }

  return response.json();
}

const handlers: MCPAppBridgeHandlers = {
  callTool: params =>
    fetch('/api/mcp-app-host/call-tool', {
      method: 'POST',
      body: JSON.stringify(params),
    }).then(response => response.json()),
  openLink: ({ url }) => {
    window.open(url, '_blank', 'noopener,noreferrer');
    return {};
  },
};

export default function Chat() {
  const { messages, sendMessage } = useChat({
    transport: new DefaultChatTransport({ api: '/api/chat' }),
  });

  return (
    <>
      {messages.map(message =>
        message.parts.map((part, index) => {
          if (part.type === 'text') {
            return <div key={index}>{part.text}</div>;
          }

          if (isToolUIPart(part)) {
            return (
              <MCPAppRenderer
                key={part.toolCallId}
                part={part}
                loadResource={loadResource}
                handlers={handlers}
                sandbox={sandbox}
                fallback={<div>Loading MCP App...</div>}
              />
            );
          }

          return null;
        }),
      )}

      <button onClick={() => sendMessage({ text: 'Show me a dashboard' })}>
        Send
      </button>
    </>
  );
}
```

对于普通工具，`MCPAppRenderer` 会渲染所提供的 `fallback`（没有提供 fallback 时不渲染任何内容）。对于由 app 支持的工具，它加载资源、创建沙箱桥接、向 iframe 发送工具输入和结果通知，并通过你的处理函数转发受支持的应用请求。

## 最佳实践 {#best-practices}

- 将 MCP App HTML 视为不可信内容。在沙箱 iframe 中渲染它，理想情况下通过位于独立来源上的沙箱代理路由渲染。
- 绝不要将仅应用可见的工具传给模型。使用 `splitMCPAppTools`，仅暴露 `modelVisible` 工具。
- 在通过 `client.callTool` 调用工具之前，在服务端校验每个 iframe 请求。
- 按 `resourceUri` 缓存应用资源，避免重复工具调用重新获取相同 HTML。
- 保证工具的 `content` 和 `structuredContent` 在没有 UI 时也有用，这样仅文本的宿主仍能正常工作。
- 响应或宿主请求结束时，关闭短期使用的 MCP 客户端。

## 参考 {#reference}

- [MCP Apps 辅助函数](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-apps/)
- [MCP App 渲染器](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/mcp-app-renderer/)
