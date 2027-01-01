---
title: "createAgentUIStreamResponse"
slug: "docs/reference/ai-sdk-core/create-agent-ui-stream-response"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/create-agent-ui-stream-response"
sourceHash: "3b2e13587bf78234d145de1201b881aaf7fdd8086662071aef0e02077df376ee"
---

`createAgentUIStreamResponse` 函数执行一个 [Agent](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/agent/)，将其流式输出作为 UI 消息流处理，并返回一个 HTTP [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response) 对象，其响应体是实时的 UI 消息输出流。它专为交付实时 Agent 结果的 API 路由而设计，例如聊天端点或流式工具调用操作。

## 导入 {#import}

```
import { createAgentUIStreamResponse } from "ai"
```

## 用法 {#usage}

```ts
import { ToolLoopAgent, createAgentUIStreamResponse } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: 'You are a helpful assistant.',
  tools: { weather: weatherTool, calculator: calculatorTool },
});

export async function POST(request: Request) {
  const { messages } = await request.json();

  return createAgentUIStreamResponse({
    agent,
    uiMessages: messages,
    abortSignal: request.signal, // optional: aborts when the client disconnects
    // experimental_sandbox, // optional: passed through to tool execution
    // ...other UIMessageStreamOptions like sendSources, experimental_transform, etc.
  });
}
```

## 参数 {#parameters}

- `agent`（`Agent`）：提供流式响应的 Agent 实例。必须实现 `.stream({ prompt, ... })`，并定义 `tools` 属性。
- `uiMessages`（`unknown[]`）：提供给 Agent 的输入 UI 消息数组（例如用户消息和助手消息）。
- `convertDataPart`（`(part: DataUIPart) => TextPart | FilePart | undefined`）：将自定义 UI 数据部分转换为模型使用的文本部分或文件部分。省略此回调或返回 undefined 时，数据部分会被忽略。
- `abortSignal`（`AbortSignal`）：可选的中止信号，用于取消流式输出，例如在客户端断开连接时。此参数应为 [`AbortSignal`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) 实例。
- `timeout`（`number | { totalMs?: number }`）：超时时间，单位为毫秒。可指定一个数字，或者包含 totalMs 属性的对象。调用超过指定时间即会中止。可与 abortSignal 一起使用。
- `experimental_sandbox`（`Experimental_SandboxSession`）：可选的实验性沙箱环境，透传给工具执行过程。工具可以通过执行上下文访问它。
- `options`（`CALL_OPTIONS`）：可选的 Agent 调用选项，用于带有泛型参数 `CALL_OPTIONS` 的 Agent。
- `experimental_transform`（`StreamTextTransform | StreamTextTransform[]`）：可选的流转换操作，用于对文本输出进行后处理，与底层流式 API 的转换操作相同。
- `onStepEnd`（`GenerateTextOnStepEndCallback`）：每个 Agent 步骤（LLM 调用或工具调用）完成后调用的回调，适用于跟踪 Token 用量或记录中间步骤。
- `onStepFinish`（`GenerateTextOnStepFinishCallback`）：已弃用。请改用 `onStepEnd`。只有未提供 `onStepEnd` 时才会回退到此别名。
- `onUIMessageStepEnd`（`UIMessageStreamOnStepEndCallback`）：每个 UI 消息步骤组装完成后调用的回调。它接收 `messages`、`isContinuation` 和累积的 `responseMessage`，用于中间状态的持久化。
- `...UIMessageStreamOptions`（`UIMessageStreamOptions`）：其他 UI 消息输出选项，包括消息 ID、元数据、最终回调、来源和推理内容。
- `headers`（`HeadersInit`）：可选的 HTTP 响应头，包含在 Response 对象中。
- `status`（`number`）：可选的 HTTP 状态码。
- `statusText`（`string`）：可选的 HTTP 状态文本。
- `consumeSseStream`（`(options: { stream: ReadableStream<string> }) => PromiseLike<void> | void`）：用于消费 SSE 流的可选函数。提供此函数时，会将 SSE 流传给它处理。

## 返回值 {#returns}

一个 `Promise<Response>`，其 `body` 是 Agent 的 UI 消息输出流。可直接将它用作 serverless、Next.js、Express、Hono 或 Edge Runtime 中 API/服务端处理函数的返回值。

使用 `onUIMessageStepEnd` 可以在每个 Agent 步骤结束后持久化累积的 UI 响应。流会等待回调完成，然后继续传递对应的 `finish-step` 分块。请使用幂等的写入操作，并将模型输出、推理内容、工具输入和工具输出作为敏感会话数据加以保护。原有的 `onStepEnd` 回调仍用于底层生成过程，提供用量、结束原因和原始步骤详情。

## 示例：Next.js API 路由处理函数 {#example-nextjs-api-route-handler}

```ts
import { createAgentUIStreamResponse } from 'ai';
import { MyCustomAgent } from '@/agent/my-custom-agent';

export async function POST(request: Request) {
  const { messages } = await request.json();

  return createAgentUIStreamResponse({
    agent: MyCustomAgent,
    uiMessages: messages,
    // experimental_sandbox, // optional
    sendSources: true, // (optional)
    // headers, status, abortSignal, and other UIMessageStreamOptions also supported
  });
}
```

## 工作原理 {#how-it-works}

1. **UI 消息校验：** 根据 Agent 指定的工具和要求，校验传入的 `uiMessages` 数组。
2. **模型消息转换：** 将校验通过的 UI 消息转换为 Agent 使用的内部模型消息格式。
3. **Agent 流式输出：** 调用 Agent 的 `.stream({ prompt, ... })` 获取分块流（步骤/UI 消息），并透传 `experimental_sandbox` 等选项。
4. **创建 HTTP 响应：** 将输出流包装成一个可读取的 HTTP `Response` 对象，将 UI 消息分块流式传递给客户端。

## 注意事项 {#notes}

- 要使用此函数，Agent **必须**实现 `.stream({ prompt, ... })` 并定义 `tools` 属性（即使其值只是 `{}`）。
- **仅限服务端：** 应仅在后端或服务端环境中调用此 API（例如 API 路由、Edge/serverless/服务端路由处理函数等），不可用于浏览器。
- 当 Agent 的工具在执行期间需要实验性沙箱环境时，请传入 `experimental_sandbox`。
- 高级场景可使用其他选项，例如 `headers`、`status`、UI 流选项及转换操作等。
- 此函数基于 [ReadableStream](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream)，因此你的平台或客户端必须支持消费 HTTP 流式响应。

## 另请参阅 {#see-also}

- [`Agent`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/agent/)
- [`ToolLoopAgent`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool-loop-agent/)
- [`UIMessage`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/ui-message/)
- [`createAgentUIStream`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-agent-ui-stream/)
