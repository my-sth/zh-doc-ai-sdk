---
title: "提示词工程"
slug: "docs/ai-sdk-core/prompt-engineering"
original: "https://ai-sdk.dev/docs/ai-sdk-core/prompt-engineering"
sourceHash: "259d0448ffccf1780261441a3f41dfc7655573557d3cf861e1274014694bc290"
---

## 实用技巧 {#tips}

### 面向工具的提示词 {#prompts-for-tools}

当提示词中涉及工具时，随着工具数量和复杂度增加，要让模型取得良好效果可能变得越来越困难。

以下技巧有助于改善效果：

1. 选择工具调用能力较强的模型，例如 `gpt-6-astra` 或 `claude-sonnet-5-5`。能力较弱的模型往往难以稳定、准确地调用工具。
2. 控制工具数量，比如不超过 5 个。
3. 尽量降低工具参数的复杂度。包含大量嵌套结构、可选字段、联合类型等的复杂 Zod Schema，可能让模型难以处理。
4. 为工具、参数及参数属性等选用具有明确语义的名称。提供给模型的信息越充分，它越容易理解你的意图。
5. 使用 `.describe("...")` 为 Zod Schema 的属性添加描述，让模型知道特定字段的用途。
6. 如果工具的输出不容易被模型理解，且工具之间存在依赖关系，可在工具的 `description` 字段中说明执行结果的含义。
7. 可以在提示词中提供工具调用输入、输出的示例，帮助模型理解工具的使用方式。注意，工具以 JSON 对象为数据形式，所以示例也应使用 JSON。

总体原则是：以清晰的方式向模型提供它所需的全部信息。

### 工具与结构化数据的 Schema {#tool--structured-data-schemas}

从 Zod Schema 到 LLM 输入（通常为 JSON Schema）的映射并不总是简单直接，因为两者并非一一对应。

#### Zod 的日期类型 {#zod-dates}

Zod 期望的是 JavaScript 的 Date 对象，而模型返回的日期是字符串。可以使用 `z.string().datetime()` 或 `z.string().date()` 指定并校验日期格式，再借助 Zod 的转换器将字符串转成 Date 对象。

```ts {8-11}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  output: Output.object({
    schema: z.object({
      events: z.array(
        z.object({
          event: z.string(),
          date: z
            .string()
            .date()
            .transform(value => new Date(value)),
        }),
      ),
    }),
  }),
  prompt: 'List 5 important events from the year 2000.',
});
```

#### 可选参数 {#optional-parameters}

当工具存在可选参数时，某些启用了严格 Schema 校验的供应商可能出现兼容性问题。

这一点在启用结构化输出（严格模式）的 OpenAI 模型中尤其需要注意。

为尽可能保证兼容性，可选参数应使用 `.nullable()`，而不是 `.optional()`：

```ts {6,7,16,17}
// This may fail with strict schema validation
const failingTool = tool({
  description: 'Execute a command',
  inputSchema: z.object({
    command: z.string(),
    workdir: z.string().optional(), // This can cause errors
    timeout: z.string().optional(),
  }),
});

// This works with strict schema validation
const workingTool = tool({
  description: 'Execute a command',
  inputSchema: z.object({
    command: z.string(),
    workdir: z.string().nullable(), // Use nullable instead
    timeout: z.string().nullable(),
  }),
});
```

#### Temperature（温度）设置 {#temperature-settings}

对于工具调用和对象生成，建议使用 `temperature: 0`，以获得更确定、更一致的生成结果：

```ts {3}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  temperature: 0, // Recommended for tool calls
  tools: {
    myTool: tool({
      description: 'Execute a command',
      inputSchema: z.object({
        command: z.string(),
      }),
    }),
  },
  prompt: 'Execute the ls command',
});
```

较低的温度值能够降低模型输出的随机性，当模型需要完成下列任务时尤其重要：

- 生成遵循特定格式的结构化数据。
- 使用正确参数精确调用工具。
- 始终遵循严格的 Schema。

## 调试 {#debugging}

### 查看警告 {#inspecting-warnings}

并非所有供应商都支持 AI SDK 的全部功能。供应商遇到不支持的特性时，可能抛出异常，也可能返回警告。

要确认提示词、工具、参数设置是否得到供应商的正确处理，可以查看调用产生的警告：

```ts
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Hello, world!',
});

console.log(result.warnings);
```

### 请求消息 {#request-messages}

可以通过 `request.messages` 查看最终步骤中实际发送给模型的输入消息。

设置 `include.requestMessages` 为 `true`，即可在步骤结果中包含这些消息。

```ts {4,7}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Hello, world!',
  include: { requestMessages: true },
});

console.log(result.finalStep.request.messages);
```

### HTTP 请求体 {#http-request-bodies}

对于提供此类数据的模型，例如 [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)，可以检查原始 HTTP 请求体。

这让你能够按照供应商特有的方式，查看实际发送给模型供应商的完整请求负载。

响应中的 `finalStep.request.body` 属性可用于访问请求体：

```ts {6}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Hello, world!',
});

console.log(result.finalStep.request.body);
```
