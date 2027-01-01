---
title: "MCP Events"
slug: "docs/reference/ai-sdk-core/mcp-events"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/mcp-events"
sourceHash: "b178497d81a561b2a0b7eace9c691fadd39935580d74f0923400242da06316a5"
---

本页介绍 `client.experimental_events` 上的实验性方法、Webhook 处理函数及其公开类型。使用 [`createMCPClient`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-mcp-client/) 创建客户端。有关应用的处理流程，请参阅 [MCP Events 指南](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-events/)。

## 设置 {#setup}

```ts
import { createMCPClient } from '@ai-sdk/mcp';
import { eventStore } from './event-store';

const client = await createMCPClient({
  transport: { type: 'http', url: 'https://service.example/mcp' },
  experimental_events: { store: eventStore },
});
```

`experimental_events` 接受 [`Experimental_MCPEventsConfig`](https://ai-sdk.dev/docs/reference/ai-sdk-core/mcp-events#client-configuration)。在直接模式中，订阅、刷新和取消订阅操作都必须提供存储。也可以按下文所述配置托管适配器。发现事件目录不需要配置以上任一模式。请在订阅之前挂载 [Webhook 处理函数](#webhook-handler)。

以下方法属于 `client.experimental_events`，并非可独立导入的函数。

## 列出事件 {#listing-events}

### `client.experimental_events.list()` {#clientexperimental_eventslist}

发送 `events/list`，并返回事件目录的一页结果。

```ts
const { events, nextCursor } = await client.experimental_events.list();
console.log(events.map(event => event.name));

if (nextCursor != null) {
  const nextPage = await client.experimental_events.list({
    params: { cursor: nextCursor },
  });
  console.log(nextPage.events);
}
```

### 参数 {#parameters}

可选参数具有以下属性：

- `params?` (`{ cursor?: string }`)：分页参数。省略时读取第一页。传入上一次返回的 `nextCursor` 来读取下一页。
- `options?` (`{ signal?: AbortSignal; timeout?: number; maxTotalTimeout?: number }`)：请求的取消和超时设置。请参阅下文的请求选项。

### 返回值 {#returns}

`Promise<Experimental_ListEventsResult>`：

- `events` (`Experimental_MCPEventDefinition[]`)：事件定义，包括名称、可选描述、交付模式、`inputSchema` 和 `payloadSchema`。请参阅事件定义的类型参考。
- `nextCursor?` (`string | null`)：事件目录下一页的游标。缺失或为 `null` 表示没有下一页。

有关定义字段，请参阅 [`Experimental_MCPEventDefinition`](https://ai-sdk.dev/docs/reference/ai-sdk-core/mcp-events#event-definition)。分页需要显式处理；此方法不会获取所有页面。

## 托管订阅 {#managed-subscriptions}

配置 `experimental_events: { adapter }`，将订阅生命周期操作委托给后端。`adapter` 配置需要使用来自 `@ai-sdk/mcp` 的 `Experimental_MCPEventAdapter`。其 `createAdapter({ transport })` 方法返回 `Experimental_MCPEventOperations`，由你的应用或集成包将该操作对象绑定到已获授权的账户、端点和交付目的地。

```ts
import { createMCPClient } from '@ai-sdk/mcp';
import { authenticatedTransport, eventsAdapter } from '@/lib/mcp';

const client = await createMCPClient({
  transport: authenticatedTransport,
  experimental_events: { adapter: eventsAdapter },
});

try {
  // Authenticated MCP discovery; this does not list saved subscriptions.
  const catalog = await client.experimental_events.list();

  const watch = await client.experimental_events.subscribe({
    name: 'comment.created',
    arguments: { document_id: 'doc_123' },
    context: { bindingId: 'saved_intent_123' },
    ttlMs: null,
    idempotencyKey: 'saved_intent_123',
  });

  const state = await client.experimental_events.getSubscription({
    id: watch.id,
  });
  const page = await client.experimental_events.listSubscriptions({
    status: 'active',
    limit: 20,
  });
  const stopped = await client.experimental_events.unsubscribe({
    id: watch.id,
  });
} finally {
  await client.close();
}
```

`authenticatedTransport` 和 `eventsAdapter` 由你的应用提供。请使用同一已获授权的账户进行事件发现和订阅管理。绝不要根据模型提供的参数推导账户身份、交付目的地或授权信息。

### 使用适配器辅助函数 {#using-an-adapter-helper}

后端 SDK 或应用辅助函数可以直接返回 `Experimental_MCPEventAdapter`。将辅助函数的返回值传给 `adapter` 即可，不需要再包装一层对象或内联 `createAdapter` 回调：

```ts
import { createMCPClient } from '@ai-sdk/mcp';
import { createBackendEventsAdapter } from './my-events-adapter';

const client = await createMCPClient({
  transport: { type: 'http', url: 'https://service.example/mcp' },
  experimental_events: {
    adapter: createBackendEventsAdapter({
      accountId: authenticatedUser.id,
      destination: { path: '/hooks' },
    }),
  },
});
```

辅助函数保存已获授权的账户和交付配置。AI SDK 在内部将传输类型和 URL 提供给其 `createAdapter` 方法，因此应用只需配置一次该 URL。如果后端 SDK 导出了此辅助函数，请从该 SDK 而不是应用模块中导入。MCP 传输和后端订阅操作必须使用同一个已获授权的账户。

### 实现适配器辅助函数 {#implementing-an-adapter-helper}

后端集成的编写者会在自己的辅助函数内部实现 `createAdapter`：

```ts title="my-events-adapter.ts"
import type { Experimental_MCPEventAdapter } from '@ai-sdk/mcp';
import { createBackendEventOperations } from './my-events-backend';

type BackendEventsConfig = {
  accountId: string;
  destination: { path: string };
  mcpUrl?: string;
};

export function createBackendEventsAdapter(
  config: BackendEventsConfig,
): Experimental_MCPEventAdapter {
  return {
    createAdapter({ transport }) {
      return createBackendEventOperations({
        ...config,
        mcpUrl:
          config.mcpUrl ??
          (transport.type === 'custom' ? undefined : transport.url),
      });
    },
  };
}
```

这些辅助函数及 `BackendEventsConfig` 是用来进行说明的应用或后端 SDK 代码，并非 AI SDK 导出项。`createBackendEventOperations` 返回的 `Experimental_MCPEventOperations` 绑定到已获授权的账户、端点和交付目的地。上面的辅助函数允许显式的 `mcpUrl` 覆盖传输 URL，以用于后端操作；它不会改变 MCP 客户端的传输方式或目录发现行为。后端仍会对选定的端点进行授权校验。

AI SDK 的适配器契约如下：

```ts
interface MCPEventAdapter {
  createAdapter(context: {
    transport: { type: 'http' | 'sse'; url: string } | { type: 'custom' };
  }): MCPEventOperations;
}
```

该接口以 `Experimental_MCPEventAdapter` 导出。客户端会在启动传输前调用一次 `createAdapter`，并将返回的操作用于托管订阅。返回值必须是一个对象，且具有可调用的 `subscribe`、`getSubscription`、`listSubscriptions` 和 `unsubscribe` 方法。如果返回 `null` 或 `undefined`、缺少方法或方法不可调用，或者返回的是 Promise 或 thenable，`createMCPClient` 将在传输开始前以 `MCPClientError` 拒绝。`createAdapter` 抛出的错误也会导致初始化被拒绝，且不会启动传输。`experimental_events.adapter` 不再直接接受已绑定的操作。要迁移已有订阅操作，请显式地包装它们：

```ts
experimental_events: {
  adapter: {
    createAdapter: () => existingOperations,
  },
}
```

只有当这些已绑定操作的账户、端点和交付目的地对使用它们的每个客户端都正确时，才复用这些操作。此前的订阅操作接口现在以 `Experimental_MCPEventOperations` 导出；`Experimental_MCPEventAdapter` 指的是包含 `createAdapter` 的已配置集成。

对于 HTTP 和 SSE 传输配置，上下文包含一个新创建的 `transport: { type, url }` 对象。`url` 是配置的字符串，包括其路径和查询参数，而不是解析后的重定向目标。自定义 `MCPTransport` 实例收到的上下文为 `transport: { type: 'custom' }`，不含 `url` 属性；不会检查实例上的任意其他属性。

这只是对传输方式的描述，并非完整配置或活动实例。请求头、认证提供者、fetch 函数、会话回调以及 `start`/`send`/`close` 方法都不会传给适配器。将信息归入 `transport` 字段为其他客户端上下文信息保留了空间，而不必将其与传输元数据混在一起。初始化之前不会提供已协商的协议版本。

为每个客户端分别返回已绑定的操作，而不是修改共享的端点状态。适配器可以优先使用自己显式配置的端点覆盖值，或者在 `transport.type` 为 `'custom'` 时解析已配置的端点。该策略属于适配器本身；它不会改变客户端的传输方式或目录发现行为。托管后端在向某端点发送凭据之前，仍必须对该端点进行授权。收到传输 URL 并不意味着已获得此授权。

### 托管操作契约 {#managed-operations-contract}

```ts
import type { JSONObject } from '@ai-sdk/provider';

type ManagedSubscription = {
  id: string;
  name: string;
  arguments: JSONObject;
  status:
    | 'pending'
    | 'active'
    | 'needs_auth'
    | 'stopped'
    | 'expired'
    | 'failed';
  expiresAt: string | null;
  cleanupStatus?: 'pending' | 'complete' | 'exhausted';
};

type ManagedSubscribeInput = {
  name: string;
  arguments: JSONObject;
  context?: JSONObject;
  idempotencyKey: string;
  ttlMs: number | null;
  options?: {
    signal?: AbortSignal;
    timeout?: number;
    maxTotalTimeout?: number;
  };
};
```

这些类型分别以 `Experimental_ManagedSubscription` 和 `Experimental_ManagedSubscribeInput` 导出。创建时必须提供 `ttlMs`：一个以毫秒为单位的正整数时长，或为 `null` 表示一直监控到主动停止。后端负责校验这些值并实施自身的限制。`expiresAt` 仅在响应中返回。

如果创建结果不确定，重试时请复用原来的时长和幂等键。后端只计算一次截止期限；重试不得延长该期限。

`Experimental_MCPEventOperations` 包含四个操作：

| 操作 | 输入 | 结果 |
| --- | --- | --- |
| `subscribe` | `Experimental_ManagedSubscribeInput` | `Experimental_ManagedSubscription` |
| `getSubscription` | `{ id, options? }` | `Experimental_ManagedSubscription` |
| `listSubscriptions` | 可选 `{ cursor?, limit?, status?, options? }` | `{ subscriptions, nextCursor? }` |
| `unsubscribe` | `{ id, options? }` | `Experimental_ManagedSubscription` |

所有操作均返回 Promise。客户端直接传递输入、取消/超时选项、结果和错误，不会重试或重新映射。适配器必须实现请求选项的处理，并保留具有可操作性的后端错误，例如需要获得同意、超出配额或暂时不可用。

托管 ID 用于标识后端记录。`expiresAt` 是应用的监控截止期限，并非上游 MCP 授予的 `refreshBefore` 期限。处于待处理状态的结果表示后端已持久化接受了请求；上游设置可能仍在运行。停止订阅时可能返回 `cleanupStatus: 'pending'`，表示远程清理仍在继续。

后端负责回调 URL、密钥、上游订阅调用、验证、续期和清理。托管的 `subscribe` 不会隐式发现事件目录、生成密钥、写入本地存储或调用上游的 `events/subscribe`。`getSubscription` 和 `listSubscriptions` 是适配器的方法，而不是 MCP 传输协议的方法。托管模式提供的接口不包含 `refresh()`；即使应用的监控没有截止期限，后端也会续期上游具有有限期限的租约。

创建结果不确定时，请持久化保存应用的操作意图，并在后端文档规定的恢复时间窗口内复用其幂等键。请求超时或中止并不能证明远程订阅已取消。关闭 MCP 客户端并不会取消托管的监控订阅。

托管的事件交付独立于此客户端。请使用后端的交付验证机制和接收方契约；`experimental_createMCPEventWebhook` 用于直接模式下的 MCP Webhook。应用仍需负责已获授权的路由、持久化接收和幂等任务调度。适配器不会调用事件回调。

### 配置和类型 {#configuration-and-types}

`experimental_events: { adapter }` 和 `experimental_events: { store }` 二选一。混合使用两者在 TypeScript 和运行时都会被拒绝。`validateArguments` 是直接模式的选项；托管模式下的校验由后端负责。尚未发布的 `events` 配置写法已替换为 `experimental_events`。

配置了适配器时，`createMCPClient` 会推断出含有 `Experimental_ManagedMCPEvents` 的 `Experimental_ManagedMCPClient`。两种模式均使用 `MCPClientConfig`，其 `experimental_events` 属性接受 `Experimental_MCPEventsConfig` 联合类型。直接模式的客户端仍使用 `MCPClient` 和 `Experimental_MCPEvents`。两种模式的输入和结果类型仍然各自独立。

保存配置时请使用 `satisfies MCPClientConfig`，以保留对所选模式的类型推断。对于只有在运行时才能知道模式的配置，会返回两种客户端类型的联合类型，而不保证包含 `refresh()` 等直接模式专用方法。如果只需发现事件目录，不提供存储或适配器，请完全省略 `experimental_events`。

下文关于订阅、刷新和取消订阅的部分均介绍直接模式。

## 订阅事件 {#subscribing-to-events}

### `client.experimental_events.subscribe(options)` {#clientexperimental_eventssubscribeoptions}

发现指定名称的事件，检查 Webhook 支持情况，保存一条待处理的订阅记录，然后发送 `events/subscribe`。

```ts
const subscription = await client.experimental_events.subscribe({
  name: 'comment.created',
  arguments: { document_id: 'doc_123' },
  delivery: {
    mode: 'webhook',
    url: 'https://app.example/api/mcp-events',
  },
  ttlMs: 3_600_000,
});

console.log(subscription.id, subscription.refreshBefore);
```

### 参数 {#parameters-1}

`options` 的类型为 [`Experimental_SubscribeEventOptions`](https://ai-sdk.dev/docs/reference/ai-sdk-core/mcp-events#subscription-options)：

- `name` (`string`)：要订阅的事件名称。
- `arguments?` (`JSONObject`)：事件筛选条件，默认为 `{}`。SDK 不会自动根据 `inputSchema` 校验这些条件；`experimental_events.validateArguments` 可用于提供应用层校验。
- `delivery` (`{ mode: 'webhook'; url: string; secret?: string; allowInsecureLocalhost?: boolean }`)：Webhook 交付配置。
  - `Webhook delivery`
    - `mode` (`'webhook'`)：唯一受支持的交付模式。
    - `url` (`string`)：可访问的 HTTPS 回调 URL，不包含凭据或片段。SDK 会添加 `mcp_event_subscription` 查询参数；转发请求时请保留它。
    - `secret?` (`string`)：`whsec_` 格式的 Standard Webhooks 密钥，包含 24–64 个经过 Base64 编码的随机字节。省略时，SDK 会生成一个 32 字节的密钥。在发送 `events/subscribe` 之前，将其以私有方式保存在 `delivery.secret` 中。
    - `allowInsecureLocalhost?` (`boolean`)：默认为 `false`。在本地开发过程中，仅允许字面地址 `127.0.0.1` 或 `[::1]` 的回调使用 HTTP。此选项不会发送给服务端。
- `cursor?` (`string | null`)：重放位置，默认为 `null`。
- `ttlMs?` (`number | null`)：以毫秒为单位请求的有效期，为正安全整数。省略时使用服务端默认有效期；`null` 表示请求永不过期。授予的截止期限由服务端决定。
- `maxAgeMs?` (`number`)：可选的重放事件年龄上限，以毫秒为单位，必须为非负安全整数。
- `options?` (`{ signal?: AbortSignal; timeout?: number; maxTotalTimeout?: number }`)：MCP 请求的取消和超时设置。目录发现可能发出多次请求。

订阅创建失败时，会保留待处理记录，因为超时的请求可能已在远程注册成功。请从应用的存储中获取待处理记录的 `key`，然后通过 `refresh({ key })` 恢复，或者通过 `unsubscribe({ key })` 取消订阅。即使没有保存服务端 ID，两者也会复用之前保存的回调标识。再次调用 `subscribe` 会创建新的回调标识。

```ts
// pending is the record retained by your application's store after a failed subscribe.
const recovered = await client.experimental_events.refresh({
  key: pending.key,
});
// Alternatively, cancel the uncertain remote subscription:
await client.experimental_events.unsubscribe({ key: pending.key });
```

### 返回值 {#returns-1}

`Promise<Experimental_SubscribeEventResult>`：

- `id` (`string`)：由服务端产生的订阅 ID。在刷新和取消订阅时使用。
- `refreshBefore` (`string | null`)：服务端授予的续期截止期限，以 ISO 时间戳表示。`null` 表示未授予续期截止期限。
- `cursor` (`string | null`)：服务端提供的重放游标。如果服务端省略它，SDK 就返回 `null`。`null` 表示没有可用的重放游标。
- `truncated` (`boolean`)：服务端是否报告请求的重放历史已被截断。

结果不包含签名密钥。在方法完成前，会使用服务端 ID、截止期限、游标和活动状态更新存储。

## 刷新订阅 {#refreshing-a-subscription}

### `client.experimental_events.refresh(options)` {#clientexperimental_eventsrefreshoptions}

根据 ID 或存储键读取已保存的订阅，并使用其原始名称、参数、回调 URL、密钥、请求的有效期以及最新保存的游标发送 `events/subscribe`。

续期前会将订阅标记为待处理状态。在收到响应、保存新的过期时间并恢复活动状态之前，事件交付返回 `503`。如果续期失败，记录仍处于待处理状态，因为服务端可能已经完成续期；你可以使用已保存的 ID 或键重试刷新或取消订阅。

即使续期仍处于待处理状态，也能处理具有已保存 ID 的订阅所收到的、经过验证的终止消息。例如，如果访问权限已被撤销，`onTerminated` 仍可以执行，并在成功处理后删除已保存的订阅。

```ts
const renewed = await client.experimental_events.refresh({
  id: subscription.id,
});
console.log(renewed.refreshBefore);
```

### 参数 {#parameters-2}

`id` 或 `key` 必须且只能提供其中之一。

- `id?` (`string`)：配置的存储中已保存订阅的 ID。
- `key?` (`string`)：已保存订阅的存储键。用于恢复服务端 ID 未知的待处理订阅。
- `options?` (`{ signal?: AbortSignal; timeout?: number; maxTotalTimeout?: number }`)：请求的取消和超时设置。

### 返回值 {#returns-2}

`Promise<Experimental_SubscribeEventResult>`，字段与 [subscribe](#subscribing-to-events) 相同。新的截止期限和游标会保存在本地。

由你的应用在 `refreshBefore` 之前安排续期。SDK 不会运行后台续期计时器。刷新会复用已保存的筛选条件，不会再次调用 `validateArguments`。

## 取消订阅事件 {#unsubscribing-from-events}

### `client.experimental_events.unsubscribe(options)` {#clientexperimental_eventsunsubscribeoptions}

根据 ID 或存储键解析已保存的名称、参数和回调 URL，然后发送 `events/unsubscribe`。只有在服务端成功处理之后才删除本地记录。

```ts
await client.experimental_events.unsubscribe({ id: subscription.id });
```

### 参数 {#parameters-3}

`id` 或 `key` 必须且只能提供其中之一。

- `id?` (`string`)：配置的存储中已保存订阅的 ID。
- `key?` (`string`)：已保存订阅的存储键。用于取消服务端 ID 未知的待处理订阅。
- `options?` (`{ signal?: AbortSignal; timeout?: number; maxTotalTimeout?: number }`)：请求的取消和超时设置。

### 返回值 {#returns-3}

`Promise<void>`。如果服务端请求失败，本地记录会被保留。调用 `client.close()` 只会关闭 MCP 连接，并不会取消订阅。

## 请求选项 {#request-options}

上述四种方法均接受 `options` 属性，包含以下字段。列出事件的方法接受 `{ params, options }`；其他方法则将 `options` 与各自的参数一起提供。

- `signal?` (`AbortSignal`)：中止 MCP 请求。
- `timeout?` (`number`)：请求超时时间，以毫秒为单位。
- `maxTotalTimeout?` (`number`)：请求的最长持续时间，以毫秒为单位。如果还提供了 `timeout`，则采用其中较小的限制。

## 错误 {#errors}

客户端会拒绝向既未声明 `io.modelcontextprotocol/events` 扩展，也未声明旧版 `events` 能力的服务端发出请求。订阅生命周期方法必须提供 `experimental_events.store`；刷新及取消订阅还需要已知的订阅 ID 或存储键。订阅操作会拒绝未知事件名称、不受支持的交付模式、无效的回调 URL、签名密钥或有效期设置。这些检查使用 `MCPClientError`，但 URL 解析可能抛出 `TypeError`。

MCP 请求错误、存储故障及应用校验错误都会传播给调用方。客户端的工具调用重试设置不会使事件请求重试。请参阅 [MCP 客户端错误处理](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-mcp-client/#error-handling)。

## Webhook 处理函数 {#webhook-handler}

### `experimental_createMCPEventWebhook()` {#experimental_createmcpeventwebhook}

为实验性 MCP Webhook 事件创建一个 Web Request/Response 处理函数。它使用 [`client.experimental_events.subscribe`](#subscribing-to-events) 保存的订阅来验证回调质询和事件签名。

### 导入 {#import}

```
import { experimental_createMCPEventWebhook } from "@ai-sdk/mcp"
```

### 示例 {#example}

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
  onError(error) {
    console.error(error);
  },
});
```

请在订阅前挂载此路由。处理函数和发起订阅的客户端必须访问同一个私有订阅存储。

### 参数 {#parameters-4}

参数的类型为 [`Experimental_MCPEventWebhookOptions`](https://ai-sdk.dev/docs/reference/ai-sdk-core/mcp-events#webhook-options)。

- <span id="event-store"></span>`store` (`Experimental_MCPEventStore`)：共享订阅存储，用于查找路由键和签名密钥，并在成功处理后保存游标。
- `onEvent` (`({ subscription, event }) => Promise<void>`)：用于处理已验证事件的必需应用处理函数。成功处理或持久化接受后应完成 Promise。抛出错误会返回 `503`，以允许重试。
- `onGap?` (`({ subscription, messageId, gap }) => Promise<void>`)：当部分事件无法重放时调用的可选处理函数。协调应用状态或通知 Agent，然后在处理完成或持久化接受后完成 Promise。辅助函数会保存新的游标以及 `truncated: true`；订阅保持活动状态。抛出错误会返回 `503`，且不会修改已保存状态。
- `onTerminated?` (`({ subscription, messageId, termination }) => Promise<void>`)：当服务端终止订阅时调用的可选处理函数。检查 `termination.error` 以确定原因，并通知 Agent；在处理完成或持久化接受后完成 Promise。辅助函数会删除已保存的订阅。抛出错误会返回 `503`，且不会修改已保存状态。
- `validatePayload?` (`({ definition, data }) => void | PromiseLike<void>`)：应用可在签名和事件信封检查之后、调用 `onEvent` 之前执行的可选校验。接收已保存的事件定义及 `event.data`。抛出错误会返回 `400`，既不会调用 `onEvent`，也不会推进游标。
- `onError?` (`(error: unknown) => void`)：报告处理、存储和载荷校验回调中的错误。此回调不应抛出错误。签名无效和格式错误的请求会返回对应的 HTTP 状态码，不会调用此回调。

#### 回调参数 {#callback-arguments}

`onEvent` 接收：

- `subscription` (`Experimental_MCPEventSubscriptionInfo`)：订阅的 `id`、`name`、`arguments`、交付模式和 URL，以及 `refreshBefore`。不包含 `delivery.secret`。
- `event` (`Experimental_MCPEvent`)：`eventId`、`name`、`timestamp`、`data` 对象以及可选且允许为 `null` 的游标。

完整类型请参阅[订阅元数据](https://ai-sdk.dev/docs/reference/ai-sdk-core/mcp-events#subscription-metadata)和[事件字段](https://ai-sdk.dev/docs/reference/ai-sdk-core/mcp-events#event)。

`onGap` 和 `onTerminated` 接收同样安全的 `subscription` 元数据，以及来自已签名的 `webhook-id` 请求头的 `messageId`。每个回调只接收与其对应的控制载荷，因此无需检查 `type`。请通过订阅 ID 和 `messageId` 对重试进行去重。

- `onGap` 接收 `gap: { type: 'gap', cursor, truncated: true }`。这表示有些事件已无法重放。请协调应用状态或通知 Agent。回调完成后，辅助函数会添加 `truncated: true` 并将它与新的游标一起保存。订阅保持活动状态，事件交付继续进行。
- `onTerminated` 接收 `termination: { type: 'terminated', error: { code, message, data? } }`。这表示服务端已终止订阅。请检查错误以确定原因，并通知 Agent。回调完成后，辅助函数会删除已保存的订阅记录。

两者在成功处理后均返回 `204`。即使省略相应回调，也会更新状态。回调或存储故障会返回 `503`，以便重试。在激活或续期结果被持久化之前，事件和缺口消息均返回 `503`。在续期处于待处理状态时，如果已保存订阅 ID，仍然可以接受终止消息；未保存 ID 的订阅则仍返回 `503`。即使已保存的过期时间已经过去，控制消息也会被处理。控制消息绝不会被传给 `onEvent` 或 `validatePayload`。辅助函数不会自动运行或通知 Agent。

### 返回值 {#returns-4}

```ts
(request: Request) => Promise<Response>;
```

处理函数接受带有 `Content-Type: application/json` 的 `POST` 请求。请传入原始请求体的字节，并保留发起订阅的客户端添加的 `mcp_event_subscription` 查询参数。将请求体传给此处理函数前，不要对其解析后再重新序列化。

服务端必须包含 `webhook-id`、`webhook-timestamp`、`webhook-signature` 和 `X-MCP-Subscription-Id`。辅助函数会验证 Standard Webhooks v1 HMAC-SHA256 签名，并接受与当前时间相差不超过五分钟的签名时间戳。事件名称必须与订阅匹配。

## 事件类型 {#event-types}

以下类型由 `@ai-sdk/mcp` 导出，目前属于实验性功能。

```ts
import type {
  Experimental_MCPEvents,
  Experimental_MCPEventsConfig,
  Experimental_MCPEventDefinition,
  Experimental_ListEventsResult,
  Experimental_SubscribeEventOptions,
  Experimental_SubscribeEventResult,
  Experimental_MCPEvent,
  Experimental_MCPEventControl,
  Experimental_MCPEventSubscription,
  Experimental_MCPEventSubscriptionInfo,
  Experimental_MCPEventStore,
  Experimental_MCPEventWebhookOptions,
} from '@ai-sdk/mcp';
```

下列类型结构使用来自 `@ai-sdk/provider` 的 `JSONObject` 表示与 JSON 兼容的筛选对象。由于 `@ai-sdk/mcp` 不导出 `RequestOptions`，因此请求设置采用内联类型写法。

### Webhook 控制消息 {#webhook-controls}

`Experimental_MCPEventControl` 是生命周期载荷的联合类型。`onGap` 接收其 `gap` 变体，`onTerminated` 接收其 `terminated` 变体，并将其作为 `termination`：

```ts
type Experimental_MCPEventControl =
  | { type: 'gap'; cursor: string; truncated: true }
  | {
      type: 'terminated';
      error: { code: number; message: string; data?: unknown };
    };
```

未知的扩展字段将被保留。验证质询会自动回显，不会调用 `onEvent`、`onGap` 或 `onTerminated`。

### 客户端方法 {#client-methods}

`Experimental_MCPEvents` 描述了 `client.experimental_events` 属性：

```ts
interface Experimental_MCPEvents {
  list(options?: {
    params?: { cursor?: string };
    options?: {
      signal?: AbortSignal;
      timeout?: number;
      maxTotalTimeout?: number;
    };
  }): Promise<Experimental_ListEventsResult>;

  subscribe(
    options: Experimental_SubscribeEventOptions,
  ): Promise<Experimental_SubscribeEventResult>;

  refresh(
    options: ({ id: string; key?: never } | { key: string; id?: never }) & {
      options?: {
        signal?: AbortSignal;
        timeout?: number;
        maxTotalTimeout?: number;
      };
    },
  ): Promise<Experimental_SubscribeEventResult>;

  unsubscribe(
    options: ({ id: string; key?: never } | { key: string; id?: never }) & {
      options?: {
        signal?: AbortSignal;
        timeout?: number;
        maxTotalTimeout?: number;
      };
    },
  ): Promise<void>;
}
```

## 相关指南 {#related-guides}

- [MCP Events 指南](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-events/)
- [MCP 客户端配置](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-mcp-client/)
- [可运行的示例](https://github.com/vercel/ai/tree/main/examples/mcp/src/events)
