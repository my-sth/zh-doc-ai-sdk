---
title: "pipeAgentUIStreamToResponse"
slug: "docs/reference/ai-sdk-core/pipe-agent-ui-stream-to-response"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/pipe-agent-ui-stream-to-response"
sourceHash: "228b1c541b0091956e141a461b436008e2b5181e9aa63488a3f9a56081f997ce"
---

`pipeAgentUIStreamToResponse` 函数运行一个 [Agent](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/agent/)，并将产生的 UI 消息输出直接流式传输到 Node.js 的 [`ServerResponse`](https://nodejs.org/api/http.html#class-httpserverresponse) 对象。这非常适合在 Express、Hono 或自定义 Node 服务端等基于 Node.js 的框架中构建实时流式 API 端点（用于聊天、工具使用等）。

## 导入 {#import}

```
import { pipeAgentUIStreamToResponse } from "ai"
```

## 用法 {#usage}

```ts
import { pipeAgentUIStreamToResponse } from 'ai';
import { MyAgent } from './agent';

export async function handler(req, res) {
  const { messages } = JSON.parse(req.body);

  await pipeAgentUIStreamToResponse({
    response: res, // Node.js ServerResponse
    agent: MyAgent,
    uiMessages: messages, // Required: array of input UI messages
    // abortSignal: optional AbortSignal for cancellation
    // experimental_sandbox: optional experimental sandbox passed through to tool execution
    // status: 200,
    // headers: { ... },
    // ...other optional UI message stream options
  });
}
```

## 参数 {#parameters}

- `response` (`ServerResponse`)：要将 UI 消息流输出传入的 Node.js `ServerResponse` 对象。
- `agent` (`Agent`)：实现了 `.stream({ prompt, ... })` 并定义了 `tools` 属性的 Agent 实例。
- `uiMessages` (`unknown[]`)：发送给 Agent 的输入 UI 消息数组（例如用户/助手消息对象）。
- `convertDataPart` (`(part: DataUIPart) => TextPart | FilePart | undefined`)：将自定义 UI 数据部分转换为供模型使用的文本部分或文件部分。如果省略此回调，或其返回 `undefined`，则数据部分会被忽略。
- `abortSignal` (`AbortSignal`)：用于取消流式传输的可选中止信号（例如在客户端断开连接时）。请提供一个 [`AbortSignal`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal)，例如来自 `AbortController` 的信号。
- `timeout` (`number | { totalMs?: number }`)：超时时间，以毫秒为单位。可以指定为一个数字，或者一个具有 `totalMs` 属性的对象。如果调用所需时间超过指定的超时时间，就会被中止。可以与 `abortSignal` 一起使用。
- `experimental_sandbox` (`Experimental_SandboxSession`)：可选的实验性沙盒环境，传递给工具执行过程。工具可以从其执行上下文中访问该环境。
- `options` (`CALL_OPTIONS`)：可选的 Agent 调用选项，用于配置了泛型参数 `CALL_OPTIONS` 的 Agent。
- `experimental_transform` (`StreamTextTransform | StreamTextTransform[]`)：应用于 Agent 输出的可选流式文本转换函数（可以是一个或多个）。
- `onStepEnd` (`GenerateTextOnStepEndCallback`)：在每个 Agent 步骤（大语言模型/工具调用）完成后调用的回调。适用于跟踪 Token 用量、每步性能或记录中间步骤。
- `onStepFinish` (`GenerateTextOnStepFinishCallback`)：已弃用，请改用 `onStepEnd`。仅在未提供 `onStepEnd` 的情况下才使用此别名作为后备。
- `onUIMessageStepEnd` (`UIMessageStreamOnStepEndCallback`)：在每个 UI 消息步骤组装完成后调用的回调。它接收 `messages`、`isContinuation` 和截至该步骤累积的 `responseMessage`，以用于中间过程的持久化。
- `...UIMessageStreamResponseInit & AgentUIMessageStreamOptions` (`object`)：用于流式响应头、状态、SSE 流配置和其他 UI 消息流控制的选项。

## 返回值 {#returns}

`Promise<void>`。当 UI 消息流已经完整地发送至所提供的 `ServerResponse` 时，此函数完成。

使用 `onUIMessageStepEnd`，可在每个 Agent 步骤之后持久化保存累积的 UI 响应。在传出对应的 `finish-step` 数据块之前，会等待该回调完成。请使用幂等写入，并将模型输出、推理内容、工具输入及工具输出作为敏感对话数据予以保护。如果需要底层的生成用量、完成原因或原始步骤详情，则应使用现有的 `onStepEnd` 回调。

## 示例：Express 路由处理函数 {#example-express-route-handler}

```ts
import { pipeAgentUIStreamToResponse } from 'ai';
import { openaiWebSearchAgent } from './openai-web-search-agent';

app.post('/chat', async (req, res) => {
  // Use req.body.messages as input UI messages
  await pipeAgentUIStreamToResponse({
    response: res,
    agent: openaiWebSearchAgent,
    uiMessages: req.body.messages,
    // experimental_sandbox, // optional
    // abortSignal: yourController.signal
    // status: 200,
    // headers: { ... },
    // ...more options
  });
});
```

## 工作原理 {#how-it-works}

1. **运行 Agent：** 使用传入的 UI 消息和选项调用 Agent 的 `.stream` 方法，按需将其转换为模型消息，并透传 `experimental_sandbox` 等选项。
2. **流式传输 UI 消息输出：** 将 Agent 输出作为 UI 消息流传入 `ServerResponse`，通过流式 HTTP 响应发送数据（包括适当的响应头）。
3. **中止信号处理：** 如果提供了 `abortSignal`，则信号一旦触发（例如客户端断开连接），就会立即取消流式传输。
4. **不返回响应：** 与返回 `Response` 的 Edge/Serverless API 不同，此函数直接将字节写入 `ServerResponse`，不会返回响应对象。

## 注意事项 {#notes}

- **中止处理：** 为了获得最佳的健壮性，请使用 `AbortSignal`（例如连接到 Express/Hono 的客户端断开连接事件），确保快速取消 Agent 计算和流式传输。
- **仅限 Node.js：** 仅适用于 Node.js [ServerResponse](https://nodejs.org/api/http.html#class-httpserverresponse) 对象（例如 Express、Hono 的 Node.js 适配器等），不适用于 Edge/Serverless/Web Response API。
- **流式传输支持：** 为了充分发挥效果，请确保客户端（及任何代理）正确支持流式 HTTP 响应。
- **参数名称：** 为与 SDK Agent 实用工具保持一致，输入消息属性使用 `uiMessages`（而非 `messages`）。
- 当 Agent 工具在执行期间需要实验性沙盒环境时，请传入 `experimental_sandbox`。

## 另请参阅 {#see-also}

- [`createAgentUIStreamResponse`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-agent-ui-stream-response/)
- [`Agent`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/agent/)
- [`UIMessage`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/ui-message/)
