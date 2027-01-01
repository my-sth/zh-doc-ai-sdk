---
title: "tool"
slug: "docs/reference/ai-sdk-core/tool"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/tool"
sourceHash: "5d993a1b04d9a2faeb88152c875fcd965b7492c3dc4d16dbd9eb76bc27a0be31"
---

tool 是一个辅助函数，它可以为工具的 `execute` 方法和生命周期回调推断工具输入及上下文的类型。

它没有任何运行时行为，但能帮助 TypeScript 推断工具回调的类型。

没有此辅助函数时，TypeScript 无法建立 `inputSchema` 和 `contextSchema` 属性与工具回调之间的对应关系，从而无法推断回调参数的类型。

有关 `runtimeContext`、`toolsContext`、工具 `context` 和敏感上下文过滤的完整模型，请参见[运行时与工具上下文](/zh-doc-ai-sdk/docs/ai-sdk-core/runtime-and-tool-context/)。

`Tool` 类型是四类工具的联合类型：

- `FunctionTool`：具有已知输入和输出类型的用户自定义函数式工具。
- `DynamicTool`：在运行时定义、输入和输出类型均为 `unknown` 的函数式工具。
- `ProviderDefinedTool`：由供应商定义、由你的代码执行的工具。
- `ProviderExecutedTool`：由供应商定义并执行的工具。

```ts {1,4,9,10}
import { tool } from 'ai';
import { z } from 'zod';

export const weatherTool = tool({
  description: 'Get the weather in a location',
  inputSchema: z.object({
    location: z.string().describe('The location to get the weather for'),
  }),
  // location below is inferred to be a string:
  execute: async ({ location }) => ({
    location,
    temperature: 72 + Math.floor(Math.random() * 21) - 10,
  }),
});
```

## 导入 {#import}

```
import { tool } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `tool` (`Tool`)：工具定义。
  - `Tool`
    - `description?` (`string | ((options: { context: CONTEXT; experimental_sandbox?: Experimental_SandboxSession }) => string)`)：工具用途的信息，包括模型如何以及何时使用该工具的详细说明。对于固定描述，传入字符串；也可传入函数，在每次调用模型前根据工具专属上下文和可选实验性沙箱派生描述。
    - `deferLoading?` (`boolean`)：在 toolSearch 发现该工具之前，不将其纳入模型上下文。支持直接调用或使用 toolDiscovery: 'conversation' 的 code mode。发现的工具从下一次模型步骤开始可用。默认为 false。
    - `replay?` (`'never' | 'safe'`)：当工具执行中断且未记录结果时，持久化执行器是否可以再次执行该工具。'never' 表示每次工具调用最多执行一次工具，并将中断的执行报告为中断。'safe' 允许再次执行，例如只读或幂等工具。仅适用于持久化执行器，例如带有 World 的 HarnessAgent。默认为 'never'。
    - `title?` (`string`)：已弃用。请改用 `providerMetadata` 提供来源专属的工具显示元数据。
    - `needsApproval?` (`boolean | ((input: INPUT, options: { toolCallId: string; messages: ModelMessage[]; context: CONTEXT }) => boolean | Promise<boolean>)`)：已弃用。对于 `generateText`、`streamText` 和 `ToolLoopAgent`，请改用 `toolApproval` 配置审批。现有的 `needsApproval` 用法仍可作为兼容性后备方案。使用时，可以是布尔值，也可以是接收工具输入及执行元数据（包括带类型的 `context`）的函数。
    - `inputSchema` (`Zod Schema | JSON Schema`)：工具期望的输入 schema。语言模型使用它来生成输入。它也用于验证语言模型的输出（使用 `jsonSchema` 时，传入 `validate` 函数可启用本地验证）。通过描述使输入易于语言模型理解。可以传入 Zod schema，也可以使用 `jsonSchema` 函数传入 JSON schema。
    - `inputExamples?` (`Array<{ input: INPUT }>`)：可选的输入示例列表，向语言模型展示输入应是什么样子。
    - `contextSchema?` (`Zod Schema | JSON Schema`)：可选 schema，用于描述工具所期望的工具专属上下文。提供时，`execute`、`needsApproval` 及输入生命周期回调中的 `context` 类型均从此 schema 推断。其值通过 `toolsContext` 中对应工具的条目提供。
    - `strict?` (`boolean`)：工具的严格模式设置。支持严格模式的供应商会将生成内容限制在供应商支持的 `inputSchema` 子集内。某些供应商可能在发送 schema 之前剥离不受支持的 JSON Schema 约束，并依赖本地 schema 验证，因此 `strict: true` 不能替代具有验证能力的 schema（或 `jsonSchema()` 上的 `validate`）。
    - `execute?` (`async (input: INPUT, options: ToolExecutionOptions<CONTEXT>) => RESULT | Promise<RESULT> | AsyncIterable<RESULT>`)：接收工具调用参数并生成结果或结果可迭代对象的异步函数。如果提供可迭代对象，除最后一个结果外，其余结果均被视为初步结果。未提供时，工具不会自动执行。
      - `ToolExecutionOptions<CONTEXT>`
        - `toolCallId` (`string`)：工具调用 ID。例如，可在随流数据发送工具调用相关信息时使用。
        - `messages` (`ModelMessage[]`)：为发起包含该工具调用的响应而发送给语言模型的消息。这些消息不包括系统提示词，也不包括包含该工具调用的助手响应。
        - `abortSignal?` (`AbortSignal`)：可选的中止信号，指示整个操作应被中止。
        - `context` (`CONTEXT`)：传递给工具执行的工具专属上下文。提供 `contextSchema` 时，此类型从该 schema 推断，并由 `toolsContext` 中的匹配条目提供。
        - `experimental_sandbox?` (`Experimental_SandboxSession`)：从生成调用或 Agent 调用传递的可选实验性沙箱环境。工具需要在实验性沙箱中执行命令或代码时使用。
    - `outputSchema?` (`Zod Schema | JSON Schema`)：工具生成的输出的 schema，用于类型推断。
    - `toModelOutput?` (`({toolCallId: string; input: INPUT; output: OUTPUT}) => ToolResultOutput | PromiseLike<ToolResultOutput>`)：可选的转换函数，将工具结果映射为语言模型可使用的输出。未提供时，工具结果将作为 JSON 对象发送。此函数在服务器端由 "convertToModelMessages" 调用，因此请确保向 "convertToModelMessages" 和 "streamText"（或其他生成 API）传入相同的 "tools"（ToolSet）。
    - `onInputStart?` (`(options: ToolExecutionOptions<CONTEXT>) => void | PromiseLike<void>`)：可选函数，在模型开始生成工具输入时调用。在非流式场景下，它会紧接着在 onInputAvailable 之前调用。
    - `onInputDelta?` (`(options: { inputTextDelta: string } & ToolExecutionOptions<CONTEXT>) => void | PromiseLike<void>`)：可选函数，在参数流式增量可用时调用。仅在流式场景中使用工具时调用。
    - `onInputAvailable?` (`(options: { input: INPUT } & ToolExecutionOptions<CONTEXT>) => void | PromiseLike<void>`)：可选函数，在工具调用可以开始时调用，即使没有提供 execute 函数也会调用。
    - `providerOptions?` (`ProviderOptions`)：其他供应商专属元数据。它们由 AI SDK 透传给供应商，并支持可以完全封装在供应商内部的专属功能。
    - `metadata?` (`JSONObject`)：关于工具本身的可选元数据（例如其来源）。它会传播到生成的工具调用的 toolMetadata 中，使消费者可以从工具调用/结果组成部分和 UI 消息组成部分读取。适用于动态工具的来源（例如 MCP 服务器）进行自我标识。
    - `type?` (`'function' | 'dynamic' | 'provider'`)：工具类型。普通工具默认为 "function"；运行时定义的工具使用 "dynamic"，供应商专属工具使用 "provider"。
    - `id?` (`` `${string}.${string}` ``)：供应商工具的 ID。必须遵循 `<provider-name>.<unique-tool-name>` 格式。当 type 为 "provider" 时必填。
    - `isProviderExecuted?` (`boolean`)：供应商工具是否由供应商执行。对于 `ProviderDefinedTool` 设为 `false`，对于 `ProviderExecutedTool` 设为 `true`。当 type 为 "provider" 时必填。
    - `args?` (`Record<string, unknown>`)：配置供应商工具的参数，必须与供应商为此工具定义的预期参数匹配。当 type 为 "provider" 时必填。
    - `supportsDeferredResults?` (`boolean`)：供应商执行的工具是否支持在当前响应中没有匹配工具调用的情况下到达的结果。仅适用于 `ProviderExecutedTool`。

### 返回值 {#returns}

传入的工具。

## 延伸阅读 {#ai-sdk-read-more}

- [dynamicTool](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/dynamic-tool/)：用于创建类型未知的动态工具的辅助函数。
- [experimental_getBatchResults](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/get-batch-results/)：experimental_getBatchResults 的 API 参考。
- [experimental_cancelBatch](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/cancel-batch/)：experimental_cancelBatch 的 API 参考。
- [experimental_connectRealtime](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/connect-realtime/)：experimental_connectRealtime 的 API 参考。
