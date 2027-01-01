---
title: "experimental_getRealtimeToolDefinitions"
slug: "docs/reference/ai-sdk-core/get-realtime-tool-definitions"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/get-realtime-tool-definitions"
sourceHash: "d3408e8ff1e406f340c31d4f3609691abf16c4c7fdf29ed79afb561b9b66f63a"
---

`experimental_getRealtimeToolDefinitions` 是实验性实时 API 的一部分。

将 AI SDK 的 `ToolSet` 转换为与供应商无关的实时工具定义，使其可以传递给实时会话的初始化请求。

请在用于创建短期有效的实时供应商令牌的服务端初始化端点中使用它。

```ts
import { openai } from '@ai-sdk/openai';
import { experimental_getRealtimeToolDefinitions, tool } from 'ai';
import { z } from 'zod';

const tools = {
  getWeather: tool({
    description: 'Get the current weather for a city',
    inputSchema: z.object({
      city: z.string(),
    }),
  }),
};

const toolDefinitions = await experimental_getRealtimeToolDefinitions({
  tools,
});

const token = await openai.experimental_realtime.getToken({
  model: 'gpt-realtime',
  sessionConfig: {
    tools: toolDefinitions,
  },
});
```

## 导入 {#import}

```
import { experimental_getRealtimeToolDefinitions } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `options` (`Object`): 转换工具的选项。
  - `Object`
    - `tools` (`ToolSet`): 要向实时模型公开的 AI SDK 工具。函数工具和动态工具会转换为实时函数定义。供应商工具会被跳过。
    - `toolsContext?` (`InferToolSetContext<TOOLS>`): 在解析动态工具描述时使用的各工具上下文。

### 返回值 {#returns}

一个 `Promise<Experimental_RealtimeToolDefinition[]>`。

每个返回的定义都包含：

- `type` (`'function'`): 实时工具定义的类型。
- `name` (`string`): 来自输入 ToolSet 的工具名称。
- `description` (`string | undefined`): 发送给实时模型的工具描述。
- `parameters` (`JSONSchema7`): 从工具的 inputSchema 转换而来的 JSON Schema。实时模型使用此 Schema 生成工具调用参数。

## 注意事项 {#notes}

- `experimental_getRealtimeToolDefinitions` 不负责执行工具。使用 [`experimental_useRealtime`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-realtime/) 的 `onToolCall` 和 `addToolOutput` 来执行工具并返回结果。
- 实时供应商要求在会话配置中提供常规函数定义，因此会跳过供应商工具。
- 返回定义前，使用 `toolsContext` 中相匹配的值解析动态工具描述。
