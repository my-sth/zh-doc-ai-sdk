---
title: "运行时与工具上下文"
slug: "docs/ai-sdk-core/runtime-and-tool-context"
original: "https://ai-sdk.dev/docs/ai-sdk-core/runtime-and-tool-context"
sourceHash: "7f747da2f9bb6bd74f5df3ffab09863ab99237be6ddc87943157eaa55d3df051"
---

上下文让你在一次生成或 Agent 循环中传递服务端状态，而不必将这些状态放入提示词。AI SDK 将共享运行时状态与各个工具的执行状态分开，让 Agent 能够跟踪自身工作进度，同时让工具只接收所需的值。

租户信息、功能开关、会话数据、请求 ID、API 凭据、访问令牌，以及其他应当影响执行过程的应用状态，都适合通过上下文传递。

## 上下文类型 {#context-types}

| 概念 | 定义位置 | 读取位置 | 用途 |
| --- | --- | --- | --- |
| `runtimeContext` | `generateText` 或 `streamText` 调用；`ToolLoopAgent` 设置或 `prepareCall` | `prepareStep`、生命周期回调、步骤结果和遥测 | 共享生成状态或 Agent 状态 |
| `toolsContext` | `generateText` 或 `streamText` 调用；`ToolLoopAgent` 设置或 `prepareCall` | `prepareStep`、审批回调、工具上下文解析和工具描述函数 | 以工具名称为键的各工具上下文值映射 |
| 工具的 `context` | 每个工具在 `toolsContext` 中的对应条目，由其 `contextSchema` 校验 | 工具描述函数、工具的 `execute`、`needsApproval` 和工具输入生命周期回调 | 单个工具所需的值 |
| `toolContext` | 从某个工具的上下文派生 | 工具审批回调和工具执行事件 | 单个工具上下文在事件或回调中的名称 |
| `telemetry.includeRuntimeContext` | 生成调用或 `ToolLoopAgent` 设置 | 遥测过滤 | 要纳入遥测的 `runtimeContext` 顶层属性 |
| `telemetry.includeToolsContext` | 生成调用或 `ToolLoopAgent` 设置 | 遥测过滤 | 要纳入遥测的各工具上下文顶层属性 |

在 Agent 中，`runtimeContext` 是 Agent 的共享运行时状态。它贯穿整个循环，并可在模型调用之间通过 `prepareStep` 读取或更新。工具专属数据则保留在 `toolsContext` 中，每个工具仅接收自身经过校验的 `context`。

```txt
generateText / streamText / ToolLoopAgent settings
  -> runtimeContext
       -> prepareStep, lifecycle callbacks, step results
       -> telemetry, filtered by telemetry.includeRuntimeContext
  -> toolsContext
       -> prepareStep
       -> one tool's context / toolContext
            -> execute, approval callbacks, tool events
            -> telemetry, filtered by telemetry.includeToolsContext
```

## 运行时上下文 {#runtime-context}

需要为整个生成过程或 Agent 循环共享状态时，传入 `runtimeContext`。它不会自动添加到模型提示词中。可用它配置步骤准备过程、跟踪服务端状态，或关联各生命周期事件。

```ts
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Help the user plan their trip.',
  runtimeContext: {
    tenantId: 'tenant_123',
    plan: 'enterprise',
    requestId: 'req_abc',
  },
  prepareStep: async ({ runtimeContext }) => {
    if (runtimeContext.plan === 'enterprise') {
      return { temperature: 0.2 };
    }

    return {};
  },
});
```

`prepareStep` 可以返回新的 `runtimeContext`。新值会影响当前步骤和所有后续步骤，因此这里是更新 Agent 循环中各轮之间状态的合适位置。

## 工具上下文 {#tool-context}

使用 `toolsContext` 传递属于特定工具的值。每个工具通过 `contextSchema` 声明其期望的上下文；系统校验 `toolsContext` 中对应的条目，并将其作为 `context` 传给工具。

```ts {9-12,25-30}
import { generateText, tool } from 'ai';
import { z } from 'zod';

const weatherTool = tool({
  description: 'Get the weather in a location',
  inputSchema: z.object({
    location: z.string(),
  }),
  contextSchema: z.object({
    weatherApiKey: z.string(),
    defaultUnit: z.enum(['celsius', 'fahrenheit']),
  }),
  execute: async ({ location }, { context }) => {
    return fetchWeather({
      location,
      apiKey: context.weatherApiKey,
      unit: context.defaultUnit,
    });
  },
});

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: { weather: weatherTool },
  toolsContext: {
    weather: {
      weatherApiKey: process.env.WEATHER_API_KEY!,
      defaultUnit: 'fahrenheit',
    },
  },
  prompt: 'What is the weather in San Francisco?',
});
```

只要至少一个工具声明了 `contextSchema`，就必须为需要上下文的工具提供 `toolsContext`。工具只接收自己的上下文，而不是完整的 `toolsContext` 映射。每次模型调用之前，工具描述函数都会接收相同的、具有类型的 `context`，因此描述可以随当前工具上下文变化。

在工具内部应将工具上下文视为不可变数据。若需要在步骤之间修改工具上下文，可在 `prepareStep` 中检查上一步的结果并返回更新后的 `toolsContext`。

对于 `ToolLoopAgent`，在构造函数中设置上下文。若上下文随每次调用变化，则使用 `callOptionsSchema` 和 `prepareCall`。参见[配置调用选项](/zh-doc-ai-sdk/docs/agents/configuring-call-options/)。

## 遥测上下文过滤 {#telemetry-context-filtering}

上下文常包含在应用内部有用、但不应发送给遥测供应商的值。使用 `telemetry.includeRuntimeContext` 将选定的运行时上下文顶层属性纳入遥测，并使用 `telemetry.includeToolsContext` 按工具选择要纳入遥测的工具上下文顶层属性。

```ts
import { ToolLoopAgent, tool } from 'ai';
import { z } from 'zod';

const customerLookup = tool({
  description: 'Look up customer account details',
  inputSchema: z.object({
    customerId: z.string(),
  }),
  contextSchema: z.object({
    apiKey: z.string(),
    region: z.string(),
  }),
  execute: async ({ customerId }, { context }) => {
    return lookupCustomer({
      customerId,
      apiKey: context.apiKey,
      region: context.region,
    });
  },
});

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: { customerLookup },
  runtimeContext: {
    requestId: 'req_abc',
    tenantId: 'tenant_123',
    userId: 'user_123',
  },
  telemetry: {
    includeRuntimeContext: {
      requestId: true,
    },
    includeToolsContext: {
      customerLookup: {
        region: true,
      },
    },
  },
  toolsContext: {
    customerLookup: {
      apiKey: process.env.CUSTOMER_API_KEY!,
      region: 'us',
    },
  },
});

const result = await agent.generate({
  prompt: 'Check whether customer cust_123 is eligible for priority support.',
});
```

此示例中，遥测只接收到 `runtimeContext` 中的 `requestId`，以及 `customerLookup` 上下文中的 `region`。

上下文过滤只影响遥测集成，包括 OpenTelemetry 集成。工具执行、生命周期回调和返回结果仍然接收完整的上下文值。

遥测上下文过滤采用浅层过滤。配置 `telemetry.includeRuntimeContext` 时，仅发送标记为 `true` 的顶层属性；省略该选项则不发送任何运行时上下文属性。配置 `telemetry.includeToolsContext` 时，仅发送标记为 `true` 的工具上下文顶层属性；省略该选项则不发送任何工具上下文属性。

## 上下文的可用位置 {#where-context-is-available}

| 位置 | `runtimeContext` | `toolsContext` | 工具的 `context` / `toolContext` |
| --- | --- | --- | --- |
| `prepareStep` | 读取和更新 | 读取和更新 | 不直接提供 |
| 工具描述函数 | 不直接传入 | 不直接传入 | 读取单个工具经过校验的 `context` |
| 工具的 `execute` | 不直接传入 | 不直接传入 | 读取单个工具经过校验的 `context` |
| 工具审批 | 在通用回调及各工具回调中读取 | 在通用回调中读取 | 在各工具回调中以 `toolContext` 读取 |
| 工具执行事件 | 不包含 | 不包含 | 以 `toolContext` 读取 |
| 步骤结果与完成回调 | 读取最终或各步骤的状态 | 读取最终或各步骤的状态 | 通过 `toolsContext` 中各工具条目获取 |
| 遥测 | 由 `telemetry.includeRuntimeContext` 过滤 | 由 `telemetry.includeToolsContext` 过滤 | 由 `telemetry.includeToolsContext` 过滤 |

## 选择合适的上下文 {#choosing-the-right-context}

- 对整个生成过程或 Agent 循环共享的状态使用 `runtimeContext`，例如请求元数据、租户设置、功能开关或 Agent 进度。
- 对特定工具所需的值使用 `toolsContext` 和 `contextSchema`，例如 API 密钥、限定作用域的客户端、用户权限或默认工具设置。
- 对模型应当推理或在回答中提及的信息，使用提示词消息。
- 使用 `telemetry.includeRuntimeContext` 和 `telemetry.includeToolsContext` 减少遥测数据暴露，而不是将其当作通用安全边界。

进一步了解[工具与工具调用](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)、[生命周期回调](/zh-doc-ai-sdk/docs/ai-sdk-core/lifecycle-callbacks/)和[遥测](/zh-doc-ai-sdk/docs/ai-sdk-core/telemetry/)。

## 延伸阅读 {#ai-sdk-read-more}

- [工具](/zh-doc-ai-sdk/docs/ai-sdk-core/tools/)：通过第一方 AI SDK 工具为 Agent 和应用增添能力。
- [工具搜索](/zh-doc-ai-sdk/docs/ai-sdk-core/tool-search/)：让模型按需发现工具，通过直接调用或保留缓存的 Code Mode 使用工具。
- [提示词工程](/zh-doc-ai-sdk/docs/ai-sdk-core/prompt-engineering/)：了解如何使用 AI SDK Core 开发提示词。
- [上下文压缩](/zh-doc-ai-sdk/docs/ai-sdk-core/compaction/)：在 AI SDK Core、ToolLoopAgent 或自定义 Agent 循环中压缩长期模型对话的可组合消息辅助函数。
