---
title: "MCPAppRenderer"
slug: "docs/reference/ai-sdk-ui/mcp-app-renderer"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-ui/mcp-app-renderer"
sourceHash: "eddfe8b5701e1e9dce7f1128f00c1793c9d95a06d03e82aa28cdad9978ac0a74"
---

`MCPAppRenderer` 为 AI SDK 的工具 UI 片段渲染 MCP App。它识别工具片段上的 MCP App 元数据，加载应用资源，在沙箱代理 iframe 中渲染应用，并在 iframe 与宿主应用之间桥接 MCP Apps 的 JSON-RPC 消息。

对于没有 MCP App 元数据的工具片段，组件会渲染 `fallback`。

## 导入 {#import}

```
import { MCPAppRenderer } from "@ai-sdk/react"
```

## 示例 {#example}

```tsx
'use client';

import {
  MCPAppRenderer,
  type MCPAppBridgeHandlers,
  type MCPAppMetadata,
  type MCPAppResource,
  type MCPAppSandboxConfig,
} from '@ai-sdk/react';
import { isToolUIPart } from 'ai';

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

export function MessagePart({ part }: { part: unknown }) {
  if (!isToolUIPart(part)) {
    return null;
  }

  return (
    <MCPAppRenderer
      part={part}
      loadResource={loadResource}
      handlers={handlers}
      sandbox={sandbox}
      fallback={null}
    />
  );
}
```

## Props {#props}

- `part` (`ToolUIPart<UITools> | DynamicToolUIPart`): AI SDK 工具 UI 片段。渲染器在 `part.toolMetadata.mcp.app` 中查找 MCP App 元数据。
- `sandbox` (`MCPAppSandboxConfig`): 用于托管应用的外层沙箱代理 iframe 的配置。
- `resource?` (`MCPAppResource`): 预先加载的 MCP App 资源。提供 `resource` 或 `loadResource`。
- `loadResource?` (`(app: MCPAppMetadata) => Promise<MCPAppResource>`): 根据工具片段中找到的应用元数据加载 MCP App 资源。
- `handlers?` (`MCPAppBridgeHandlers`): 用于处理 iframe 请求的回调，例如 `tools/call`、`resources/read`、`ui/open-link` 以及显示模式更改。
- `hostInfo?` (`{ name: string; version: string }`): 在 `ui/initialize` 握手期间返回给应用的宿主标识信息。
- `hostContext?` (`MCPAppHostContext`): 发送给应用的宿主上下文，例如主题、显示模式和可用显示模式。
- `fallback?` (`ReactNode`): 在资源加载、加载失败或工具片段不是 MCP App 时渲染。

## 沙箱配置 {#sandbox-config}

- `url` (`string | URL`): 沙箱代理 iframe 的 URL。代理从宿主接收应用 HTML 并创建内层应用 iframe。
- `title?` (`string`): 用于无障碍访问的 iframe 标题。
- `className?` (`string`): 应用到外层 iframe 的类名。
- `style?` (`CSSProperties`): 应用到外层 iframe 的内联样式。
- `targetOrigin?` (`string`): `postMessage` 使用的目标源。默认为 `*`；生产环境应将其设置为沙箱的源。
- `outerSandbox?` (`string`): 外层代理 iframe 的 sandbox 属性。默认为 `allow-scripts allow-same-origin allow-forms`。
- `innerSandbox?` (`string`): 发送给代理、用于内层应用 iframe 的 sandbox 属性。默认为 `allow-scripts allow-forms`。

## 桥接处理器 {#bridge-handlers}

`MCPAppRenderer` 使用这些处理器响应 iframe 请求。在生产环境中，由服务器支撑的处理器应在调用 MCP 服务器之前校验授权以及 MCP Apps 工具的可见性。

- `allowedTools?` (`string[]`): 可选的客户端允许列表，在转发 `tools/call` 请求之前进行检查。
- `callTool?` (`(params: MCPAppToolCallParams) => Promise<unknown> | unknown`): 处理由应用发起的 `tools/call` 请求。
- `readResource?` (`(params: { uri: string }) => Promise<unknown> | unknown`): 处理由应用发起的 `resources/read` 请求。
- `listResources?` (`(params?: unknown) => Promise<unknown> | unknown`): 处理由应用发起的 `resources/list` 请求。
- `openLink?` (`(params: { url: string }) => Promise<unknown> | unknown`): 处理由应用发起的 `ui/open-link` 请求。
- `sendMessage?` (`(params: unknown) => Promise<unknown> | unknown`): 处理由应用发起的 `ui/message` 请求。
- `updateModelContext?` (`(params: unknown) => Promise<unknown> | unknown`): 处理由应用发起的 `ui/update-model-context` 请求。
- `requestDisplayMode?` (`(params: { mode: 'inline' | 'fullscreen' | 'pip' }) => Promise<{ mode: MCPAppDisplayMode }> | { mode: MCPAppDisplayMode }`): 处理由应用发起的 `ui/request-display-mode` 请求。
- `onSizeChange?` (`(params: { width?: number; height?: number }) => void`): 应用发送尺寸变化通知时调用。
- `onInitialized?` (`() => void`): 应用发送 `ui/notifications/initialized` 后调用。
- `onRequestTeardown?` (`(params: unknown) => void`): 应用请求拆除时调用。
- `onLog?` (`(params: unknown) => void`): 应用发送日志通知时调用。
- `onError?` (`(error: Error) => void`): 在处理受支持的 iframe 请求期间发生失败时调用。

## 另请参阅 {#see-also}

- [MCP Apps 指南](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-apps/)
- [MCP Apps 辅助函数](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-apps/)
