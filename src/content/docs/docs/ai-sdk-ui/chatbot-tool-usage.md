---
title: "聊天机器人工具用法"
slug: "docs/ai-sdk-ui/chatbot-tool-usage"
original: "https://ai-sdk.dev/docs/ai-sdk-ui/chatbot-tool-usage"
sourceHash: "e0e4b09dbc2bb2e90fcdad54f02f9ae3aac87ba9f4bd4c7fb2e26411c5bb50f5"
---

借助 [`useChat`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/) 和 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/)，可以在聊天机器人应用中使用工具。

在此场景下，AI SDK 支持三种工具执行模式：

1. 自动执行的服务端工具。
2. 自动执行的客户端工具。
3. 需要用户交互的工具，例如确认对话框。

流程如下：

1. 用户在聊天 UI 中输入消息。
2. 消息发送到 API 路由。
3. 在服务端路由中，语言模型在 `streamText` 调用期间生成工具调用。
4. 所有工具调用都被转发到客户端。
5. 服务端工具通过其 `execute` 方法执行，结果转发到客户端。
6. 需要自动执行的客户端工具通过 `onToolCall` 回调处理。必须调用 `addToolOutput` 来提供工具结果。
7. 需要用户交互的客户端工具可以显示在 UI 中。工具调用与结果以工具调用 part 的形式出现在最后一条助手消息的 `parts` 属性中。
8. 用户完成交互之后，可以使用 `addToolOutput` 将工具结果添加到聊天中。
9. 可以使用 `sendAutomaticallyWhen` 配置聊天，使其在所有工具结果可用后自动提交。这将触发新一轮上述流程。

工具调用及工具执行作为具有明确类型的工具 part 集成到助手消息中。工具 part 起初是工具调用，然后在工具执行后变成工具结果。工具结果包含关于工具调用的所有信息，以及工具执行的结果。

可以使用 `sendAutomaticallyWhen` 选项配置工具结果的提交。你可以使用 `lastAssistantMessageIsCompleteWithToolCalls` 辅助函数，在全部工具结果可用时自动提交。这样既能简化客户端代码，也能在必要时保留完全的控制能力。

## 示例 {#example}

本示例将使用三个工具：

- `getWeatherInformation`：自动执行的服务端工具，用于返回指定城市的天气。
- `askForConfirmation`：需要用户交互的客户端工具，请求用户进行确认。
- `getLocation`：自动执行的客户端工具，返回一个随机城市。

### API 路由 {#api-route}

```tsx title='app/api/chat/route.ts'
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
  UIMessage,
} from 'ai';
import { z } from 'zod';

// Allow streaming responses up to 30 seconds
export const maxDuration = 30;

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
    tools: {
      // server-side tool with execute function:
      getWeatherInformation: {
        description: 'show the weather in a given city to the user',
        inputSchema: z.object({ city: z.string() }),
        execute: async ({}: { city: string }) => {
          const weatherOptions = ['sunny', 'cloudy', 'rainy', 'snowy', 'windy'];
          return weatherOptions[
            Math.floor(Math.random() * weatherOptions.length)
          ];
        },
      },
      // client-side tool that starts user interaction:
      askForConfirmation: {
        description: 'Ask the user for confirmation.',
        inputSchema: z.object({
          message: z.string().describe('The message to ask for confirmation.'),
        }),
      },
      // client-side tool that is automatically executed on the client:
      getLocation: {
        description:
          'Get the user location. Always ask for confirmation before using this tool.',
        inputSchema: z.object({}),
      },
    },
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

### 客户端页面 {#client-side-page}

客户端页面使用 `useChat` Hook 创建支持实时消息流的聊天机器人应用。工具调用以具有明确类型的工具 part 显示在聊天 UI 中。请务必使用消息的 `parts` 属性来渲染消息。

有三点值得强调：

1. [`onToolCall`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/#on-tool-call) 回调用于处理应自动执行的客户端工具。在本例中，`getLocation` 是一个返回随机城市的客户端工具。调用 `addToolOutput` 提供结果（不要使用 `await`，以避免潜在的死锁）。

   在 `onToolCall` 处理函数中务必先检查 `if (toolCall.dynamic)`。如果没有此检查，在 `addToolOutput` 中使用 `toolCall.toolName` 时，TypeScript 会抛出类似 `Type 'string' is not assignable to type '"toolName1" | "toolName2"'` 的错误。

2. [`sendAutomaticallyWhen`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/#send-automatically-when) 选项配合 `lastAssistantMessageIsCompleteWithToolCalls` 辅助函数，在所有工具结果可用时自动提交。

3. 助手消息的 `parts` 数组包含具有具体类型名称的工具 part，如 `tool-askForConfirmation`。客户端工具 `askForConfirmation` 显示在 UI 中。它请求用户确认，并在用户确认或拒绝执行后显示结果。结果通过 `addToolOutput` 添加到聊天中，并使用 `tool` 参数保证类型安全。

具有明确类型的工具 part 还包含 `approval-requested`、`approval-responded` 和 `output-denied` 状态。对 `part.state` 做穷尽处理时，应包含这些状态，即使某个工具并不需要审批。完整审批 UI 请参阅[工具执行审批](#tool-execution-approval)。

```tsx title='app/page.tsx' {6,11,16,19-23,25-26,28-33,51,66-70,77-81}
'use client';

import { useChat } from '@ai-sdk/react';
import {
  DefaultChatTransport,
  lastAssistantMessageIsCompleteWithToolCalls,
} from 'ai';
import { useState } from 'react';

export default function Chat() {
  const { messages, sendMessage, addToolOutput } = useChat({
    transport: new DefaultChatTransport({
      api: '/api/chat',
    }),

    sendAutomaticallyWhen: lastAssistantMessageIsCompleteWithToolCalls,

    // run client-side tools that are automatically executed:
    async onToolCall({ toolCall }) {
      // Check if it's a dynamic tool first for proper type narrowing
      if (toolCall.dynamic) {
        return;
      }

      if (toolCall.toolName === 'getLocation') {
        const cities = ['New York', 'Los Angeles', 'Chicago', 'San Francisco'];

        // No await - avoids potential deadlocks
        addToolOutput({
          tool: 'getLocation',
          toolCallId: toolCall.toolCallId,
          output: cities[Math.floor(Math.random() * cities.length)],
        });
      }
    },
  });
  const [input, setInput] = useState('');

  return (
    <>
      {messages?.map(message => (
        <div key={message.id}>
          <strong>{`${message.role}: `}</strong>
          {message.parts.map(part => {
            switch (part.type) {
              // render text parts as simple text:
              case 'text':
                return part.text;

              // for tool parts, use the typed tool part names:
              case 'tool-askForConfirmation': {
                const callId = part.toolCallId;

                switch (part.state) {
                  case 'input-streaming':
                    return (
                      <div key={callId}>Loading confirmation request...</div>
                    );
                  case 'input-available':
                    return (
                      <div key={callId}>
                        {part.input.message}
                        <div>
                          <button
                            onClick={() =>
                              addToolOutput({
                                tool: 'askForConfirmation',
                                toolCallId: callId,
                                output: 'Yes, confirmed.',
                              })
                            }
                          >
                            Yes
                          </button>
                          <button
                            onClick={() =>
                              addToolOutput({
                                tool: 'askForConfirmation',
                                toolCallId: callId,
                                output: 'No, denied',
                              })
                            }
                          >
                            No
                          </button>
                        </div>
                      </div>
                    );
                  case 'approval-requested':
                    return <div key={callId}>Approval requested.</div>;
                  case 'approval-responded':
                    return <div key={callId}>Approval response received.</div>;
                  case 'output-available':
                    return (
                      <div key={callId}>Confirmation result: {part.output}</div>
                    );
                  case 'output-error':
                    return <div key={callId}>Error: {part.errorText}</div>;
                  case 'output-denied':
                    return <div key={callId}>Tool call denied.</div>;
                }
                break;
              }

              case 'tool-getLocation': {
                const callId = part.toolCallId;

                switch (part.state) {
                  case 'input-streaming':
                    return (
                      <div key={callId}>Preparing location request...</div>
                    );
                  case 'input-available':
                    return <div key={callId}>Getting location...</div>;
                  case 'approval-requested':
                    return <div key={callId}>Approval requested.</div>;
                  case 'approval-responded':
                    return <div key={callId}>Approval response received.</div>;
                  case 'output-available':
                    return <div key={callId}>Location: {part.output}</div>;
                  case 'output-error':
                    return (
                      <div key={callId}>
                        Error getting location: {part.errorText}
                      </div>
                    );
                  case 'output-denied':
                    return <div key={callId}>Location request denied.</div>;
                }
                break;
              }

              case 'tool-getWeatherInformation': {
                const callId = part.toolCallId;

                switch (part.state) {
                  // example of pre-rendering streaming tool inputs:
                  case 'input-streaming':
                    return (
                      <pre key={callId}>{JSON.stringify(part, null, 2)}</pre>
                    );
                  case 'input-available':
                    return (
                      <div key={callId}>
                        Getting weather information for {part.input.city}...
                      </div>
                    );
                  case 'approval-requested':
                    return <div key={callId}>Approval requested.</div>;
                  case 'approval-responded':
                    return <div key={callId}>Approval response received.</div>;
                  case 'output-available':
                    return (
                      <div key={callId}>
                        Weather in {part.input.city}: {part.output}
                      </div>
                    );
                  case 'output-error':
                    return (
                      <div key={callId}>
                        Error getting weather for {part.input.city}:{' '}
                        {part.errorText}
                      </div>
                    );
                  case 'output-denied':
                    return <div key={callId}>Weather request denied.</div>;
                }
                break;
              }
            }
          })}
          <br />
        </div>
      ))}

      <form
        onSubmit={e => {
          e.preventDefault();
          if (input.trim()) {
            sendMessage({ text: input });
            setInput('');
          }
        }}
      >
        <input value={input} onChange={e => setInput(e.target.value)} />
      </form>
    </>
  );
}
```

### 错误处理 {#error-handling}

客户端工具执行期间有时可能发生错误。使用 `addToolOutput` 方法，将 `state` 设为 `output-error`，并提供 `errorText` 值而不是 `output` 来记录错误。

```tsx title='app/page.tsx' {19,36-41}
'use client';

import { useChat } from '@ai-sdk/react';
import {
  DefaultChatTransport,
  lastAssistantMessageIsCompleteWithToolCalls,
} from 'ai';
import { useState } from 'react';

export default function Chat() {
  const { messages, sendMessage, addToolOutput } = useChat({
    transport: new DefaultChatTransport({
      api: '/api/chat',
    }),

    sendAutomaticallyWhen: lastAssistantMessageIsCompleteWithToolCalls,

    // run client-side tools that are automatically executed:
    async onToolCall({ toolCall }) {
      // Check if it's a dynamic tool first for proper type narrowing
      if (toolCall.dynamic) {
        return;
      }

      if (toolCall.toolName === 'getLocation') {
        try {
          const location = await getLocation();

          // No await - avoids potential deadlocks
          addToolOutput({
            tool: 'getLocation',
            toolCallId: toolCall.toolCallId,
            output: location,
          });
        } catch (err) {
          addToolOutput({
            tool: 'getLocation',
            toolCallId: toolCall.toolCallId,
            state: 'output-error',
            errorText: 'Unable to get the user location',
          });
        }
      }
    },
  });
}
```

渲染消息时，可以使用 `isToolOutputErrorUIPart` 来识别失败的静态与动态工具 part，而无需直接检查工具状态：

```tsx
import { isToolOutputErrorUIPart, type UIMessage } from 'ai';

function ToolError({ part }: { part: UIMessage['parts'][number] }) {
  if (!isToolOutputErrorUIPart(part)) {
    return null;
  }

  return <div role="alert">{part.errorText}</div>;
}
```

## 工具执行审批 {#tool-execution-approval}

工具执行审批允许你在服务端工具运行前要求用户确认。与在浏览器中运行的[客户端工具](#example)不同，需要审批的工具仍在服务端执行，但只有在用户批准之后才会执行。

在以下情形中使用工具执行审批：

- 确认敏感操作（支付、删除、外部 API 调用）。
- 让用户在执行之前检查工具输入。
- 为自动化工作流增加人工监督。

需要在浏览器中运行的工具（更新 UI 状态、访问浏览器 API）则应改用客户端工具。

### 服务端配置 {#server-setup}

在 `streamText` 上使用 `toolApproval` 启用审批。工具上旧的 `needsApproval` 属性已被弃用。配置选项（包括基于输入动态决定是否审批）请参阅[工具执行审批](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/#tool-execution-approval)。

```tsx title='app/api/chat/route.ts'
import {
  createUIMessageStreamResponse,
  streamText,
  tool,
  toUIMessageStream,
} from 'ai';
import { z } from 'zod';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages,
    tools: {
      getWeather: tool({
        description: 'Get the weather in a location',
        inputSchema: z.object({
          city: z.string(),
        }),
        execute: async ({ city }) => {
          const weather = await fetchWeather(city);
          return weather;
        },
      }),
    },
    toolApproval: {
      getWeather: 'user-approval',
    },
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

### 客户端审批 UI {#client-side-approval-ui}

当工具需要手动审批时，工具 part 的状态为 `approval-requested`。自动批准与拒绝也会经过相同的审批状态，但会设置 `part.approval.isAutomatic === true`，因此可以仅渲染状态，而无需调用 `addToolApprovalResponse`。自动审批决定也可以包含 `part.approval.reason`。

```tsx title='app/page.tsx'
'use client';

import { useChat } from '@ai-sdk/react';

export default function Chat() {
  const { messages, addToolApprovalResponse } = useChat();

  return (
    <>
      {messages.map(message => (
        <div key={message.id}>
          {message.parts.map(part => {
            if (part.type === 'tool-getWeather') {
              switch (part.state) {
                case 'approval-requested': {
                  if (part.approval.isAutomatic) {
                    return (
                      <div key={part.toolCallId}>
                        Checking approval for {part.input.city}...
                      </div>
                    );
                  }

                  return (
                    <div key={part.toolCallId}>
                      <p>Get weather for {part.input.city}?</p>
                      {part.approval.requestReason && (
                        <p>{part.approval.requestReason}</p>
                      )}
                      <button
                        onClick={() =>
                          addToolApprovalResponse({
                            id: part.approval.id,
                            approved: true,
                          })
                        }
                      >
                        Approve
                      </button>
                      <button
                        onClick={() =>
                          addToolApprovalResponse({
                            id: part.approval.id,
                            approved: false,
                          })
                        }
                      >
                        Deny
                      </button>
                    </div>
                  );
                }
                case 'approval-responded':
                  return (
                    <div key={part.toolCallId}>
                      Weather request for {part.input.city} was
                      {part.approval.isAutomatic ? ' automatically' : ''}{' '}
                      {part.approval.approved ? 'approved' : 'denied'}.
                      {part.approval.reason
                        ? ` Reason: ${part.approval.reason}`
                        : ''}
                    </div>
                  );
                case 'output-available':
                  return (
                    <div key={part.toolCallId}>
                      Weather in {part.input.city}: {part.output}
                    </div>
                  );
                case 'output-denied':
                  return (
                    <div key={part.toolCallId}>
                      Weather request for {part.input.city} was denied.
                      {part.approval.reason
                        ? ` Reason: ${part.approval.reason}`
                        : ''}
                    </div>
                  );
              }
            }
            // Handle other part types...
          })}
        </div>
      ))}
    </>
  );
}
```

仅对手动审批调用 `addToolApprovalResponse`。自动审批决定已经作为 `approval-requested` 和 `approval-responded` 状态出现在 UI 流中；被拒绝的执行随后进入 `output-denied` 状态。

如果自动批准或拒绝时返回 `reason`，客户端可通过 `part.approval.reason` 获取它。

对于手动审批请求，要求审批的原因可通过 `part.approval.requestReason` 获取。它与传给 `addToolApprovalResponse` 的可选响应原因是分开的。

如果在拒绝时提供了响应原因，它会包含在模型看到的 `execution-denied` 工具结果中。对于由 AI SDK 执行的工具，如果批准时提供了响应原因，它会记录在消息 part 上，但 SDK 不会将其放入模型提示词、改变工具输入或通过专用执行选项暴露它。要从用户处为工具收集输入，请改用客户端工具及 `addToolOutput`。

审批请求数据块也可以包含带有不透明应用专属元数据的 `approvalDescriptor`。UI 消息处理过程会在 `approval-requested` 状态中将它暴露为 `part.approval.descriptor`，并在后续携带审批信息的状态中保留它，包括 `approval-responded`。这样客户端就可以渲染或持久化服务端计算的审批元数据，而不将这些元数据用于判断工具是否得到批准。

### 保护敏感工具的审批安全 {#securing-approvals-for-sensitive-tools}

在 `useChat` 模式下，客户端每轮都会将完整消息历史发送到服务端。如果没有额外防护，被修改的客户端可以伪造审批响应。对于执行敏感操作的工具，在 `streamText` 调用中添加 `experimental_toolApprovalSecret`，使服务端通过密码学方式验证自己确实签发过该审批：

```tsx title='app/api/chat/route.ts' {6}
const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  messages,
  tools: { deleteFile },
  toolApproval: { deleteFile: 'user-approval' },
  experimental_toolApprovalSecret: process.env.TOOL_APPROVAL_SECRET,
});
```

有关配置详情请参阅[安全注意事项](/zh-doc-ai-sdk/docs/agents/tool-approvals/#security-considerations)。

### 审批后自动提交 {#auto-submit-after-approval}

如果批准工具执行后没有发生任何事情，请确保你已手动调用 `sendMessage`，或在 `useChat` Hook 上配置了 `sendAutomaticallyWhen`。

使用 `lastAssistantMessageIsCompleteWithApprovalResponses`，可以在审批之后自动继续对话：

```tsx
import { useChat } from '@ai-sdk/react';
import { lastAssistantMessageIsCompleteWithApprovalResponses } from 'ai';

const { messages, addToolApprovalResponse } = useChat({
  sendAutomaticallyWhen: lastAssistantMessageIsCompleteWithApprovalResponses,
});
```

## 动态工具 {#dynamic-tools}

使用动态工具（编译时类型未知的工具）时，UI parts 使用通用的 `dynamic-tool` 类型，而不是具体的工具类型：

```tsx title='app/page.tsx'
{
  message.parts.map((part, index) => {
    switch (part.type) {
      // Static tools with specific (`tool-${toolName}`) types
      case 'tool-getWeatherInformation':
        return <WeatherDisplay part={part} />;

      // Dynamic tools use generic `dynamic-tool` type
      case 'dynamic-tool':
        return (
          <div key={index}>
            <h4>Tool: {part.toolName}</h4>
            {part.state === 'input-streaming' && (
              <pre>{JSON.stringify(part.input, null, 2)}</pre>
            )}
            {part.state === 'output-available' && (
              <pre>{JSON.stringify(part.output, null, 2)}</pre>
            )}
            {part.state === 'output-error' && (
              <div>Error: {part.errorText}</div>
            )}
          </div>
        );
    }
  });
}
```

动态工具在以下集成场景中很有用：

- 没有 schema 的 MCP（模型上下文协议）工具。
- 运行时加载的用户定义函数。
- 外部工具供应商。

## 工具调用流式传输 {#tool-call-streaming}

AI SDK 5.0 中的工具调用流式传输**默认启用**，允许在工具调用生成的同时对其进行流式传输。通过实时显示正在生成的工具输入，可以提供更好的用户体验。

```tsx title='app/api/chat/route.ts'
export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
    // toolCallStreaming is enabled by default in v5
    // ...
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

启用工具调用流式传输后，部分工具调用会作为数据流的一部分进行流式传输，可通过 `useChat` Hook 获取。

助手消息中具有明确类型的工具 part 也会包含部分工具调用。可以使用工具 part 的 `state` 属性渲染正确的 UI。

```tsx title='app/page.tsx' {9,10}
export default function Chat() {
  // ...
  return (
    <>
      {messages?.map(message => (
        <div key={message.id}>
          {message.parts.map(part => {
            switch (part.type) {
              case 'tool-askForConfirmation':
              case 'tool-getLocation':
              case 'tool-getWeatherInformation':
                switch (part.state) {
                  case 'input-streaming':
                    return <pre>{JSON.stringify(part.input, null, 2)}</pre>;
                  case 'input-available':
                    return <pre>{JSON.stringify(part.input, null, 2)}</pre>;
                  case 'approval-requested':
                    return <div>Approval requested.</div>;
                  case 'approval-responded':
                    return <div>Approval response received.</div>;
                  case 'output-available':
                    return <pre>{JSON.stringify(part.output, null, 2)}</pre>;
                  case 'output-error':
                    return <div>Error: {part.errorText}</div>;
                  case 'output-denied':
                    return <div>Tool call denied.</div>;
                }
            }
          })}
        </div>
      ))}
    </>
  );
}
```

## 步骤开始 parts {#step-start-parts}

使用多步工具调用时，AI SDK 会向助手消息添加步骤开始 part。如果希望显示工具调用之间的边界，可以按如下方式使用 `step-start` parts：

```tsx title='app/page.tsx'
// ...
// where you render the message parts:
message.parts.map((part, index) => {
  switch (part.type) {
    case 'step-start':
      // show step boundaries as horizontal lines:
      return index > 0 ? (
        <div key={index} className="text-gray-500">
          <hr className="my-2 border-gray-300" />
        </div>
      ) : null;
    case 'text':
    // ...
    case 'tool-askForConfirmation':
    case 'tool-getLocation':
    case 'tool-getWeatherInformation':
    // ...
  }
});
// ...
```

## 服务端多步调用 {#server-side-multi-step-calls}

也可以使用 `streamText` 在服务端进行多步调用。当所有被调用的工具在服务端均具有 `execute` 函数时，此方式可用。

```tsx title='app/api/chat/route.ts' {22-28,31}
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  isStepCount,
  streamText,
  toUIMessageStream,
  UIMessage,
} from 'ai';
import { z } from 'zod';

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
    tools: {
      getWeatherInformation: {
        description: 'show the weather in a given city to the user',
        inputSchema: z.object({ city: z.string() }),
        // tool has execute function:
        execute: async ({}: { city: string }) => {
          const weatherOptions = ['sunny', 'cloudy', 'rainy', 'snowy', 'windy'];
          return weatherOptions[
            Math.floor(Math.random() * weatherOptions.length)
          ];
        },
      },
    },
    stopWhen: isStepCount(5),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

## 错误 {#errors}

语言模型在调用工具时可能出错，工具也可能在运行过程中失败。

默认情况下，客户端收到的失败工具调用的错误文本与模型收到的相同。这适用于工具执行错误和无效工具调用。UI 消息会在下一次请求中发送回模型，因此它们会保留模型进行推理与回答所依据的文本。

失败工具调用的错误文本可能包含服务端的详细信息，例如主机名或文件路径。模型会收到这些文本，并可能在回答中复述。要防止模型及客户端获取此类详情，请在工具的 `execute` 函数中捕获错误，并抛出带有安全错误消息的错误。

```tsx
const weatherTool = tool({
  description: 'Get the weather in a location',
  inputSchema: z.object({ location: z.string() }),
  execute: async ({ location }) => {
    try {
      return await getWeather(location);
    } catch (error) {
      console.error(error); // the details stay on the server

      // the model and the client receive this message:
      throw new Error('The weather service is unavailable.');
    }
  },
});
```

对于无效工具调用，`execute` 函数不会运行。其错误文本包含模型生成的输入、输入 schema 的校验消息或可用工具的名称。仅 [`redactToolErrors`](#redacting-tool-errors) 会替换这些文本。

标记为 `providerExecuted: true` 的工具执行错误也会原样发送。字符串错误直接传递，其他错误值通过 `JSON.stringify` 序列化。将持久化的 UI 消息转换回模型消息时，需要原始错误数据，例如为了保留 Anthropic 工具错误码。Harness runtime 的工具错误也会保留原始消息。

### 隐去工具错误信息 {#redacting-tool-errors}

要在失败工具调用的错误文本发送给客户端前将其替换，请将 `redactToolErrors` 设为 `true`。替换后的文本来自 `onError` 回调，默认返回 “An error occurred.”（发生错误。）：

```tsx
const result = streamText({
  // ...
});

return createUIMessageStreamResponse({
  stream: toUIMessageStream({
    stream: result.stream,
    redactToolErrors: true,
  }),
});
```

传入自定义 `onError` 时，该回调也会处理失败工具调用，除非将 `redactToolErrors` 设为 `false`。标记为 `providerExecuted: true` 的工具执行错误永远不会被脱敏。供应商执行工具的无效工具调用始终使用 `onError`。

隐去工具错误会改变消息历史。启用前请参阅[工具错误文本与消息历史](#tool-error-text-and-message-history)。

### 工具错误文本与消息历史 {#tool-error-text-and-message-history}

在[服务端多步调用](#server-side-multi-step-calls)中，模型收到失败工具调用的完整错误文本。隐去工具错误后，UI 收到的文本与之不同。那么下一次请求中，`convertToModelMessages` 从已存储的 UI 消息创建的工具结果，便不是模型之前收到的工具结果。

某些模型会将思考过程与其之前的消息绑定，并在这些消息发生变化时拒绝请求。例如，启用[保留思考过程](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic#thinking-binding-controls)的 Anthropic 模型会返回 400 错误，之后携带这些消息的每次请求都会以同样的方式失败。如果 UI 消息流发送了与模型所接收内容不同的工具错误文本，随后又发送后续步骤中的思考过程，AI SDK 会记录一条警告。

如果隐去工具错误，请使用以下方式之一来避免请求被拒绝：

- 设置 `sendReasoning: false`，使 UI 消息不包含需要发回模型的思考过程。
- 对使用自适应思考的 Anthropic 模型，将 `thinking.blockBinding.prefixMismatchBehavior` 设为 `drop_block`。这样 API 会丢弃不再匹配的思考过程，而不是拒绝请求。

使用任一方式时，模型在后续请求中读取的都是脱敏后的错误文本，而不是工具调用失败时收到的文本。

### 流错误 {#stream-errors}

与工具调用无关的错误（例如请求模型供应商失败）永远不会发送到模型。出于安全原因，这些错误会被屏蔽，在 UI 中显示为 “An error occurred.”（发生错误。）。

要自定义这些错误，将 `onError` 传给 `toUIMessageStream`：

```tsx
export function errorHandler(error: unknown) {
  if (error == null) {
    return 'unknown error';
  }

  if (typeof error === 'string') {
    return error;
  }

  if (error instanceof Error) {
    // matches the error text that the model receives for a failed tool call
    return error.toString();
  }

  return JSON.stringify(error);
}
```

```tsx
const result = streamText({
  // ...
});

return createUIMessageStreamResponse({
  stream: toUIMessageStream({
    stream: result.stream,
    onError: errorHandler,
  }),
});
```

自定义 `onError` 也会处理失败的工具调用，因此该处理函数返回的错误文本与模型接收的错误文本相同。如果希望 `onError` 仅处理流错误，请设置 `redactToolErrors: false`。

如果使用的是 `createUIMessageResponse`，可以在调用 `toUIMessageResponse` 时使用 `onError` 函数：

```tsx
const response = createUIMessageResponse({
  // ...
  async execute(dataStream) {
    // ...
  },
  onError: error => `Custom error: ${error.message}`,
});
```

---

## 延伸阅读 {#ai-sdk-read-more}

- [文本补全](/zh-doc-ai-sdk/docs/ai-sdk-ui/completion/)：了解如何使用 `useCompletion` Hook。
- [对象生成](/zh-doc-ai-sdk/docs/ai-sdk-ui/object-generation/)：了解如何使用 `useObject` Hook。
- [流式传输自定义数据](/zh-doc-ai-sdk/docs/ai-sdk-ui/streaming-data/)：了解如何将自定义数据从服务端流式传输到客户端。
- [错误处理](/zh-doc-ai-sdk/docs/ai-sdk-ui/error-handling/)：了解如何在 AI SDK UI 中处理错误。
