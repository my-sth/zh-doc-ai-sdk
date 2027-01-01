---
title: "dynamicTool"
slug: "docs/reference/ai-sdk-core/dynamic-tool"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/dynamic-tool"
sourceHash: "ae4cfecf851f35ea363316c2b793555f310ec427ec2301964b5a4343589276b8"
---

`dynamicTool` 函数用于创建在编译时无法确定输入和输出类型的工具。它适用于如下场景：

- 没有 Schema 的 MCP（Model Context Protocol，模型上下文协议）工具。
- 运行时加载的用户自定义函数。
- 从外部来源或数据库加载的工具。
- 根据用户输入动态生成工具。

与普通的 `tool` 函数不同，`dynamicTool` 接受并返回 `unknown` 类型，让你能够处理 Schema 在运行时确定的工具。

```ts {1,4,9,11}
import { dynamicTool } from 'ai';
import { z } from 'zod';

export const customTool = dynamicTool({
  description: 'Execute a custom user-defined function',
  inputSchema: z.object({ action: z.string(), parameters: z.unknown() }),
  // input is typed as 'unknown'
  execute: async input => {
    const { action, parameters } = input as any;

    // Execute your dynamic logic
    return {
      result: `Executed ${action} with ${JSON.stringify(parameters)}`,
    };
  },
});
```

## 导入 {#import}

```
import { dynamicTool } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `tool`（`Object`）：动态工具的定义。
  - `Object`
    - `description?`（`string | ((options: { context: Context; experimental_sandbox?: Experimental_SandboxSession }) => string)`）：有关工具用途的信息，包括模型如何以及何时使用它的细节。为固定描述提供字符串，或提供函数，使其在每次模型调用前根据工具专属上下文及可选的实验性沙箱推导出描述。
    - `deferLoading?`（`boolean`）：将此工具排除在模型上下文之外，直到 toolSearch 发现它。支持直接调用或使用 `toolDiscovery: 'conversation'` 的代码模式。发现的工具会在下一步模型调用时可用。默认为 false。
    - `replay?`（`'never' | 'safe'`）：工具执行中断且未记录执行结果后，持久化执行器是否可以再次运行工具。`'never'` 表示每次工具调用最多执行一次，并将中断的执行报告为已中断；`'safe'` 允许再次执行，例如只读工具或幂等工具。仅与具有 World 的 HarnessAgent 等持久化执行器有关。默认为 `'never'`。
    - `title?`（`string`）：已弃用。请使用 `providerMetadata` 表示来源专属的工具展示元数据。
    - `needsApproval?`（`boolean | ((input: unknown, options: { toolCallId: string; messages: ModelMessage[]; context: Context }) => boolean | Promise<boolean>)`）：已弃用。对于 `generateText`、`streamText` 和 `ToolLoopAgent`，请改用 `toolApproval` 配置审批。现有的 `needsApproval` 用法仍可作为兼容性回退方案。使用时可以是布尔值，也可以是接收工具输入和执行元数据的函数。
    - `inputSchema`（`FlexibleSchema<unknown>`）：工具所期望的输入 Schema。虽然类型未知，但仍需提供 Schema 进行验证。对于完全动态的输入，可以使用 Zod Schema 的 z.unknown() 或 z.any()。
    - `execute`（`ToolExecuteFunction<unknown, unknown, Context>`）：接收工具调用参数的异步函数。输入类型为 unknown，必须在运行时进行验证或类型转换。
      - `ToolExecutionOptions<Context>`
        - `toolCallId`（`string`）：工具调用 ID。
        - `messages`（`ModelMessage[]`）：已发送给语言模型的消息。
        - `abortSignal?`（`AbortSignal`）：可选的中止信号。
        - `context`（`Context`）：传入工具执行过程的工具专属上下文。该值来自 `toolsContext` 中匹配的条目。
    - `outputSchema?`（`Zod Schema | JSON Schema`）：工具产生的输出 Schema，用于验证和类型推断。
    - `toModelOutput?`（`({toolCallId: string; input: unknown; output: unknown}) => ToolResultOutput | PromiseLike<ToolResultOutput>`）：可选的转换函数，将工具结果映射为语言模型可使用的输出。
    - `onInputStart?`（`(options: ToolExecutionOptions<Context>) => void | PromiseLike<void>`）：可选函数，模型开始生成工具输入时调用。在非流式场景中，它会紧接在 onInputAvailable 之前调用。
    - `onInputDelta?`（`(options: { inputTextDelta: string } & ToolExecutionOptions<Context>) => void | PromiseLike<void>`）：可选函数，有参数流式增量可用时调用。仅在流式场景中使用该工具时调用。
    - `onInputAvailable?`（`(options: { input: unknown } & ToolExecutionOptions<Context>) => void | PromiseLike<void>`）：可选函数，工具调用可以开始时调用，即使没有提供 execute 函数也会调用。
    - `providerOptions?`（`ProviderOptions`）：附加的供应商专属元数据。
    - `metadata?`（`JSONObject`）：关于工具本身的可选元数据（例如其来源）。它会传播到生成的工具调用的 toolMetadata，从而使使用方能够从工具调用/结果部分以及 UI 消息部分读取该元数据。适用于动态工具来源（例如 MCP 服务器）标识其自身。

### 返回值 {#returns}

一个 `type: 'dynamic'` 的 `Tool<unknown, unknown>`，可与 `generateText`、`streamText` 和其他 AI SDK 函数一起使用。

## 类型安全的用法 {#type-safe-usage}

动态工具和静态工具一起使用时，需要检查 `dynamic` 标志以正确缩窄类型：

```ts
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    // Static tool with known types
    weather: weatherTool,
    // Dynamic tool with unknown types
    custom: dynamicTool({
      /* ... */
    }),
  },
  onStepEnd: ({ toolCalls, toolResults }) => {
    for (const toolCall of toolCalls) {
      if (toolCall.dynamic) {
        // Dynamic tool: input/output are 'unknown'
        console.log('Dynamic tool:', toolCall.toolName);
        console.log('Input:', toolCall.input);
        continue;
      }

      // Static tools have full type inference
      switch (toolCall.toolName) {
        case 'weather':
          // TypeScript knows the exact types
          console.log(toolCall.input.location); // string
          break;
      }
    }
  },
});
```

## 与 useChat 一起使用 {#usage-with-usechat}

与 useChat（`UIMessage` 格式）一起使用时，动态工具会表现为 `dynamic-tool` 部分：

```tsx
{
  message.parts.map(part => {
    switch (part.type) {
      case 'dynamic-tool':
        return (
          <div key={part.toolCallId}>
            <h4>Tool: {part.toolName}</h4>
            <pre>{JSON.stringify(part.input, null, 2)}</pre>
          </div>
        );
      // ... handle other part types
    }
  });
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [experimental_cancelBatch](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/cancel-batch/)：experimental_cancelBatch API 参考。
- [experimental_connectRealtime](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/connect-realtime/)：experimental_connectRealtime API 参考。
- [createMCPClient](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-mcp-client/)：创建用于连接 MCP 服务器的客户端。
- [experimental_getRealtimeToolDefinitions](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/get-realtime-tool-definitions/)：experimental_getRealtimeToolDefinitions API 参考。
