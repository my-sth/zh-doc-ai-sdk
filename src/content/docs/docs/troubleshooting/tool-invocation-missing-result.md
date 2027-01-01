---
title: "工具调用缺少结果错误"
slug: "docs/troubleshooting/tool-invocation-missing-result"
original: "https://ai-sdk.dev/docs/troubleshooting/tool-invocation-missing-result"
sourceHash: "fe03e11d1babe4cbd095536ede2b4012ad0d2358c07647a5700f888cd4480420"
---

## 问题 {#issue}

使用 `generateText()` 或 `streamText()` 时，如果调用了没有 `execute` 函数的工具，可能会遇到 "ToolInvocation must have a result" 错误。

## 原因 {#cause}

如果定义了没有 `execute` 函数的工具，又没有通过其他方式提供结果（例如 `useChat` 的 `onToolCall` 或 `addToolOutput` 函数），就会发生此错误。

每次调用工具后，模型都期望收到结果，再继续对话。如果缺少结果，模型无法判断工具调用是否成功，对话状态便会失效。

## 解决方案 {#solution}

处理工具结果有两种方式：

1. 在服务端执行具有 `execute` 函数的工具：

```tsx
const tools = {
  weather: tool({
    description: 'Get the weather in a location',
    inputSchema: z.object({
      location: z
        .string()
        .describe('The city and state, e.g. "San Francisco, CA"'),
    }),
    execute: async ({ location }) => {
      // Fetch and return weather data
      return { temperature: 72, conditions: 'sunny', location };
    },
  }),
};
```

2. 使用 `useChat` 在客户端执行时（省略 `execute` 函数），必须通过 `addToolOutput` 提供结果：

```tsx
import { useChat } from '@ai-sdk/react';
import {
  DefaultChatTransport,
  lastAssistantMessageIsCompleteWithToolCalls,
} from 'ai';

const { messages, sendMessage, addToolOutput } = useChat({
  // Automatically submit when all tool results are available
  sendAutomaticallyWhen: lastAssistantMessageIsCompleteWithToolCalls,

  // Handle tool calls in onToolCall
  onToolCall: async ({ toolCall }) => {
    if (toolCall.toolName === 'getLocation') {
      try {
        const result = await getLocationData();

        // Important: Don't await addToolOutput inside onToolCall to avoid deadlocks
        addToolOutput({
          tool: 'getLocation',
          toolCallId: toolCall.toolCallId,
          output: result,
        });
      } catch (err) {
        // Important: Don't await addToolOutput inside onToolCall to avoid deadlocks
        addToolOutput({
          tool: 'getLocation',
          toolCallId: toolCall.toolCallId,
          state: 'output-error',
          errorText: 'Failed to get location',
        });
      }
    }
  },
});
```

```tsx
// For interactive UI elements:
const { messages, sendMessage, addToolOutput } = useChat({
  transport: new DefaultChatTransport({ api: '/api/chat' }),
  sendAutomaticallyWhen: lastAssistantMessageIsCompleteWithToolCalls,
});

// Inside your JSX, when rendering tool calls:
<button
  onClick={() =>
    addToolOutput({
      tool: 'myTool',
      toolCallId, // must provide tool call ID
      output: {
        /* your tool result */
      },
    })
  }
>
  Confirm
</button>;
```

无论工具是在服务端还是客户端处理，每次工具调用都必须有对应的结果，对话才能继续。

## 延伸阅读 {#ai-sdk-read-more}

- [经过代理后流式传输失效](/zh-doc-ai-sdk/docs/troubleshooting/streaming-not-working-when-proxied/)：排查经过代理的应用中的流式传输问题。
- [部署到 Vercel 时出现超时](/zh-doc-ai-sdk/docs/troubleshooting/timeout-on-vercel/)：了解如何解决部署到 Vercel 时的超时与响应截断。
- [未关闭的流](/zh-doc-ai-sdk/docs/troubleshooting/unclosed-streams/)：排查未关闭流相关的错误。
- [useChat 无法解析流](/zh-doc-ai-sdk/docs/troubleshooting/use-chat-failed-to-parse-stream/)：排查 Use Chat Failed to Parse Stream 相关错误。
