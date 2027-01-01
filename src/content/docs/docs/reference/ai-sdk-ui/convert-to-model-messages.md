---
title: "convertToModelMessages"
slug: "docs/reference/ai-sdk-ui/convert-to-model-messages"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-ui/convert-to-model-messages"
sourceHash: "b22e2d744323f36fdeb70bd1a6b4b2bb4ba28421b54bbbd29401d22103640464"
---

`convertToModelMessages` 函数将 `useChat` Hook 中的 UI 消息数组转换为 `ModelMessage` 对象数组。这些 `ModelMessage` 对象与 `streamText` 等 AI Core 函数兼容。

```ts title="app/api/chat/route.ts"
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
} from 'ai';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

## 导入 {#import}

```
import { convertToModelMessages } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `messages` (`Message[]`): 待转换的、来自 useChat Hook 的 UI 消息数组。
- `options` (`{ tools?: ToolSet, ignoreIncompleteToolCalls?: boolean, convertDataPart?: (part: DataUIPart) => TextPart | FilePart | undefined }`): 可选配置对象。提供 tools 以启用多模态工具响应；将 ignoreIncompleteToolCalls 设置为 true 可跳过没有结果的工具调用（默认值为 false）；使用 convertDataPart 将自定义数据片段转换为与模型兼容的内容。

### 返回值 {#returns}

一个兑现为 [`ModelMessage`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/model-message/) 对象数组的 Promise。

- `Promise<ModelMessage[]>` (`Promise`): 一个兑现为 ModelMessage 对象数组的 Promise。

## 已弃用的 `rawInput` 字段 {#deprecated-rawinput-field}

处于 `output-error` 状态的工具片段应将工具参数存储在 `input` 中。对于已持久化的消息，仍支持旧版 `rawInput` 字段，但 `convertToModelMessages` 遇到已定义的值时会发出 AI SDK 弃用警告。

当两个字段都存在时，如果 `input` 不为 null 或 undefined，则优先使用它。为保持向后兼容，`input` 为 `null` 或 `undefined` 时，仍以 `rawInput` 作为 fallback。请在下一个主版本移除 `rawInput` 之前，将存储的消息迁移到 `input`。

## 工具审批状态 {#tool-approval-states}

`convertToModelMessages` 将 UI 消息转换回 `ModelMessage`，用于后续 `generateText` 或 `streamText` 调用时，会保留其中的工具审批状态。

- 包含审批元数据的工具片段会产生 `tool-approval-request` 内容片段。如果存在 `approval.requestReason`，则将其作为请求的 `reason` 转发。
- 处于 `approval-responded` 状态的工具片段也会转换为 `tool-approval-response` 内容片段。如果存在单独的响应 `reason`，也会转发它。
- 通过将 `approval.isAutomatic` 转发给 `tool-approval-request` 片段，保留自动审批元数据。
- 被拒绝的工具审批还会产生一个合成的 `tool-result`，其中 `output: { type: 'execution-denied', reason?: string }`，从而使模型收到完整的工具生命周期，并能在下一步对拒绝作出响应。

## 多模态工具响应 {#multi-modal-tool-responses}

`convertToModelMessages` 函数支持可以返回多模态内容的工具。当工具需要返回图像等非文本内容时，这非常有用。

```ts
import { tool } from 'ai';
import { z } from 'zod';

const screenshotTool = tool({
  inputSchema: z.object({}),
  execute: async () => 'imgbase64',
  toModelOutput: ({ output }) => [
    { type: 'file-data', data: output, mediaType: 'image/png' },
  ],
});

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  messages: await convertToModelMessages(messages, {
    tools: {
      screenshot: screenshotTool,
    },
  }),
});
```

工具可以实现可选的 `toModelOutput` 方法，将其结果转换为多模态内容。内容是内容片段的数组，每个片段都具有一个 `type`（例如 'text'、'image'）及对应的数据。

## 自定义数据片段转换 {#custom-data-part-conversion}

`convertToModelMessages` 函数支持转换附加到用户消息中的自定义数据片段。当用户需要随消息提供额外上下文（URL、代码文件、JSON 配置）时，这非常有用。

### 基本用法 {#basic-usage}

默认情况下，用户消息中的数据片段会在转换时被过滤。要包含它们，请提供 `convertDataPart` 回调，将数据片段转换为模型能理解的文本或文件片段：

```ts title="app/api/chat/route.ts"
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
  type UIMessage,
} from 'ai';

type CustomUIMessage = UIMessage<
  never,
  {
    url: { url: string; title: string; content: string };
    'code-file': { filename: string; code: string; language: string };
  }
>;

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages<CustomUIMessage>(messages, {
      convertDataPart: part => {
        // Convert URL attachments to text
        if (part.type === 'data-url') {
          return {
            type: 'text',
            text: `[Reference: ${part.data.title}](${part.data.url})\n\n${part.data.content}`,
          };
        }

        // Convert code file attachments
        if (part.type === 'data-code-file') {
          return {
            type: 'text',
            text: `\`\`\`${part.data.language}\n// ${part.data.filename}\n${part.data.code}\n\`\`\``,
          };
        }

        // Other data parts are ignored
      },
    }),
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

### 使用场景 {#use-cases}

**附加 URL 内容**

允许用户为消息附加 URL，获取其内容并格式化为模型可用的内容：

```ts
// Client side
sendMessage({
  parts: [
    { type: 'text', text: 'Analyze this article' },
    {
      type: 'data-url',
      data: {
        url: 'https://example.com/article',
        title: 'Important Article',
        content: '...',
      },
    },
  ],
});
```

**将代码文件作为上下文**

允许用户在对话中引用代码文件：

```ts
convertDataPart: part => {
  if (part.type === 'data-code-file') {
    return {
      type: 'text',
      text: `\`\`\`${part.data.language}\n${part.data.code}\n\`\`\``,
    };
  }
};
```

**选择性包含**

仅包含你返回文本或文件模型消息片段的数据片段，其他数据片段均被忽略。

```ts
const result = await convertToModelMessages<
  UIMessage<
    unknown,
    {
      url: { url: string; title: string };
      code: { code: string; language: string };
      note: { text: string };
    }
  >
>(messages, {
  convertDataPart: part => {
    if (part.type === 'data-url') {
      return {
        type: 'text',
        text: `[${part.data.title}](${part.data.url})`,
      };
    }

    // data-code and data-note are ignored
  },
});
```

### 类型安全 {#type-safety}

泛型参数确保自定义数据片段完全具备类型安全性：

```ts
type MyUIMessage = UIMessage<
  unknown,
  {
    url: { url: string; content: string };
    config: { key: string; value: string };
  }
>;

// TypeScript knows the exact shape of part.data
convertToModelMessages<MyUIMessage>(messages, {
  convertDataPart: part => {
    if (part.type === 'data-url') {
      // part.data is typed as { url: string; content: string }
      return { type: 'text', text: part.data.url };
    }
    // Return undefined to skip this part
  },
});
```

## 延伸阅读 {#ai-sdk-read-more}

- [createUIMessageStream](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/create-ui-message-stream/)：createUIMessageStream 的 API 参考。
- [createUIMessageStreamResponse](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/create-ui-message-stream-response/)：createUIMessageStreamResponse 的 API 参考。
- [pipeUIMessageStreamToResponse](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/pipe-ui-message-stream-to-response/)：了解如何使用 pipeUIMessageStreamToResponse 辅助函数将流式数据通过管道传输到 ServerResponse 对象。
- [readUIMessageStream](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/read-ui-message-stream/)：readUIMessageStream 的 API 参考。
