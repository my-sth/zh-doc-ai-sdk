---
title: "MCP 事件"
slug: "docs/ai-sdk-core/mcp-events"
original: "https://ai-sdk.dev/docs/ai-sdk-core/mcp-events"
sourceHash: "0ba635c399f4ad58fd6353882c72df7b15edd159c51bff5f23a3545efc1cf52c"
---

MCP 事件让服务器在发生变化时通知应用，例如文档中出现新评论。MCP 客户端负责管理订阅，Webhook 端点负责接收事件。

这些 API 为实验性功能，实现了 [MCP Events 设计草案](https://github.com/modelcontextprotocol/experimental-ext-triggers-events/blob/main/docs/design-sketch-proposal.md)中的 Webhook 部分。不支持轮询及推送流投递。

## 选择由谁管理订阅 {#choose-who-manages-subscriptions}

当由后端管理订阅、Webhook 投递及续订时，使用 `experimental_events: { adapter }`。提供适配器，其中 `createAdapter({ transport })` 接收 MCP 传输类型和 URL（自定义传输只接收类型），并返回已经绑定的托管监听操作。无需 AI SDK 事件存储。后端 SDK 的辅助函数也可以直接返回这个适配器，因此调用方无需内联的 `createAdapter` 包装。参见[托管订阅](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-events/#managed-subscriptions)。

当应用直接注册 MCP Webhook、持久化其密钥并安排续订时，使用 `experimental_events: { store }`。以下流程描述这种直接模式。事件目录发现适用于任一模式，即使两者均未配置也能工作。

## MCP 事件如何工作 {#how-mcp-events-work}

1. 客户端发送 `events/subscribe`，包含事件名称、过滤条件、Webhook URL 和签名密钥。可选的 `ttlMs` 和 `cursor` 参数设置所请求的有效期及重放位置。
2. 服务器可以在接受订阅之前发送签名挑战，以验证 Webhook。验证后返回订阅 ID、`refreshBefore`、`cursor` 和 `truncated`。
3. 事件发生时，服务器向 Webhook 发送签名的 POST 请求。Webhook 校验每个签名、处理事件并确认投递。
4. 客户端在 `refreshBefore` 前使用相同标识发送 `events/subscribe` 续订，或使用 `events/unsubscribe` 停止订阅。具有有限有效期的订阅如果未续订就会过期。

由应用决定如何处理各事件。投递可能重复或顺序错乱，因此应使用订阅 ID 和事件 ID 对处理过程去重。

## 使用 MCP Events {#using-mcp-events}

通过 `createMCPClient` 创建 MCP 客户端，并通过 `client.experimental_events` 管理订阅。以下方法为实验性功能：

| 方法 | 描述 |
| --- | --- |
| [`list()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-events/#listing-events) | 使用 `events/list` 列出事件名称、schema 和投递模式。 |
| [`subscribe(options)`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-events/#subscribing-to-events) | 保存签名密钥，发送 `events/subscribe`，并返回订阅结果。 |
| [`refresh({ id })`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-events/#refreshing-a-subscription) | 使用 `events/subscribe` 续订现有订阅。 |
| [`unsubscribe({ id })`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-events/#unsubscribing-from-events) | 发送 `events/unsubscribe`，并在成功后移除已保存的订阅。 |

刷新会复用已保存的回调 URL、参数、签名密钥及最新 cursor。应用在 `refreshBefore` 之前安排续订。

要接收事件，请使用 [`experimental_createMCPEventWebhook({ store, onEvent })`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-events/#webhook-handler) 作为 Webhook 处理函数。它处理签名验证挑战、校验传入事件签名，并将各事件直接传给 `onEvent` 回调。

## 连接 Webhook 与客户端 {#connect-the-webhook-and-client}

两者都使用由应用提供的、实现 [`Experimental_MCPEventStore`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-events/#event-store) 的 `eventStore`。这是 AI SDK 存储适配器，而不是 MCP 协议基本单元。它以私有方式持久化订阅标识、回调 URL、签名密钥及 cursor，使双方均可访问。参见[文件存储示例](https://github.com/vercel/ai/blob/main/examples/mcp/src/events/event-store.ts)中的五个方法：`get`、`getById`、`set`、`update` 和 `delete`。使用范围限定于单个 MCP 服务器和已认证身份的共享持久存储；`update` 必须原子地合并提供的字段。

**首先，暴露 Webhook 路由。** 订阅前该路由必须可访问。

```ts title="app/api/mcp-events/route.ts"
import { experimental_createMCPEventWebhook } from '@ai-sdk/mcp';
import { eventStore } from '@/lib/event-store';

export const POST = experimental_createMCPEventWebhook({
  store: eventStore,
  async onEvent({ subscription, event }) {
    console.log(subscription.id, event.name, event.data);
  },
  async onGap({ subscription, gap }) {
    // Some events cannot be replayed; reconcile state or notify the agent.
    console.log('Replay gap:', subscription.id, gap.cursor, gap.truncated);
  },
  async onTerminated({ subscription, termination }) {
    // The server ended the subscription; notify the agent of the reason.
    console.log('Subscription terminated:', subscription.id, termination.error);
  },
});
```

辅助函数自动验证签名并回显挑战。它调用 `onEvent`，但不暴露密钥，并在成功处理后返回 `204`。处理失败时返回 `503`，以便服务器重试。在应用中，只能在处理完成或持久接收事件之后让 `onEvent` 成功兑现。

**识别重复的 Agent 运行。** 如果某个 Agent 在 `onEvent` 内完成，但后续操作（例如数据库写入）抛出异常，处理函数会返回 `503`。随后，重新投递可能导致同一事件再次运行 Agent，并产生另一个 `invoke_agent` trace。这些 span 不会自动包含 MCP 服务器或事件标识。

在[配置 OpenTelemetry tracer provider](/zh-doc-ai-sdk/docs/ai-sdk-core/telemetry/#enabling-telemetry) 后，可以在 `onEvent` 内使用以下模式将该标识附加到 Agent span 中。此处 `model` 是所配置的语言模型，`subscription` 和 `event` 是回调参数：

```ts
import { OpenTelemetry } from '@ai-sdk/otel';
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model,
  runtimeContext: {
    mcpServer: 'comments-server', // Identify the server this handler receives from.
    eventName: event.name,
    subscriptionId: subscription.id,
    eventId: event.eventId,
  },
  telemetry: {
    includeRuntimeContext: {
      mcpServer: true,
      eventName: true,
      subscriptionId: true,
      eventId: true,
    },
    integrations: new OpenTelemetry({
      enrichSpan: ({ runtimeContext }) => ({
        'app.mcp.server': runtimeContext?.mcpServer as string | undefined,
        'app.mcp.event_name': runtimeContext?.eventName as string | undefined,
        'app.mcp.subscription_id': runtimeContext?.subscriptionId as
          | string
          | undefined,
        'app.mcp.event_id': runtimeContext?.eventId as string | undefined,
      }),
    }),
  },
});

await agent.generate({ prompt: JSON.stringify(event.data) });
```

这使重复的运行可以被识别；应用仍然需要自行对处理过程去重。有关 `enrichSpan` 的更多信息，参见[自定义 OpenTelemetry span 属性](/zh-doc-ai-sdk/docs/ai-sdk-core/telemetry/#custom-opentelemetry-span-attributes)。

两个可选回调处理签名的订阅生命周期消息：

- `onGap({ subscription, messageId, gap })`：部分事件已经无法重放。对应用状态进行协调，或通知 Agent。回调成功后，辅助函数保存 `gap.cursor` 及 `truncated: true`；订阅继续保持活跃，事件投递继续进行。
- `onTerminated({ subscription, messageId, termination })`：服务器已经结束订阅。检查 `termination.error` 以获取原因，并通知 Agent。回调成功后，辅助函数移除已保存的订阅。

省略相应回调时也会发生状态更新。回调或存储失败时返回 `503` 以便重试。仅在处理完成或持久化接收后让回调成功兑现，并根据订阅 ID 和 `messageId`（签名的 `webhook-id`）去重。辅助函数不会自动运行或通知 Agent。

**然后使用相同的存储进行订阅。**

```ts
import { createMCPClient } from '@ai-sdk/mcp';
import { eventStore } from '@/lib/event-store';

const client = await createMCPClient({
  transport: { type: 'http', url: 'https://service.example/mcp' },
  experimental_events: { store: eventStore },
});

try {
  const { events } = await client.experimental_events.list();
  console.log(events.map(event => event.name));

  const subscription = await client.experimental_events.subscribe({
    name: 'comment.created',
    arguments: { document_id: 'doc_123' },
    delivery: {
      mode: 'webhook',
      url: 'https://my-app.example/api/mcp-events',
    },
    ttlMs: 60 * 60 * 1000,
  });

  // Save the ID and schedule renewal before the server's granted deadline.
  console.log(subscription.id, subscription.refreshBefore);
} finally {
  await client.close(); // Webhook delivery continues until unsubscribe or expiry.
}
```

在目录发现完成后、发送 `events/subscribe` 之前，SDK 会生成并保存 `delivery.secret`。它会在回调 URL 中附加 `mcp_event_subscription` 查询参数，使 Webhook 即使在验证尚未完成时也能找到此密钥。请保留此参数，并将原始请求体传给处理函数。

## 可运行示例 {#runnable-example}

有关接收事件及选择订阅后端的逐步讲解，请参见 [MCP 事件教程](https://ai-sdk.dev/cookbook/node/mcp-events)。

[本地示例](https://github.com/vercel/ai/tree/main/examples/mcp/src/events)使用 `@modelcontextprotocol/server` 发出评论，并通过 AI SDK 订阅、验证和接收该事件。无需模型 API Key。本地 HTTP 回调要求 `delivery.allowInsecureLocalhost: true`，生产环境回调使用 HTTPS。

## API 参考 {#api-reference}

- [事件发现与订阅方法](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-events/)
- [Webhook 处理函数](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-events/#webhook-handler)
- [事件类型与存储接口](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-events/#event-types)

## 延伸阅读 {#ai-sdk-read-more}

- [Code Mode](/zh-doc-ai-sdk/docs/ai-sdk-core/code-mode/)：让模型通过沙箱中的 JavaScript 和 TypeScript 编排 AI SDK 工具。
- [工具](/zh-doc-ai-sdk/docs/ai-sdk-core/tools/)：通过第一方 AI SDK 工具为 Agent 和应用增添能力。
- [工具搜索](/zh-doc-ai-sdk/docs/ai-sdk-core/tool-search/)：让模型按需发现工具，通过直接调用或保留缓存的 Code Mode 使用工具。
- [提示词工程](/zh-doc-ai-sdk/docs/ai-sdk-core/prompt-engineering/)：了解如何使用 AI SDK Core 开发提示词。
