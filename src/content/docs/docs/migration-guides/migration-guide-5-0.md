---
title: "将 AI SDK 4.x 迁移到 5.0"
slug: "docs/migration-guides/migration-guide-5-0"
original: "https://ai-sdk.dev/docs/migration-guides/migration-guide-5-0"
sourceHash: "9c9eb93d1572ee72b80f998839657f10ee0034d35c8b10f55ed02d2f16fb0cdc"
---

## 推荐的迁移流程 {#recommended-migration-process}

1. 备份项目。如果使用版本控制系统，确保此前的所有版本都已提交。
2. 升级至 AI SDK 5.0。
3. 通过下列方式之一自动迁移代码：
   - 使用 [AI SDK 5 迁移 MCP 服务器](#ai-sdk-5-migration-mcp-server)，在 Cursor 或其他兼容 MCP 的编程 Agent 中进行 AI 辅助迁移。
   - 使用 [Codemod](#codemods) 自动转换代码。
4. 按照下文的破坏性变更指南操作。
5. 验证项目是否按预期运行。
6. 提交变更。

## AI SDK 5 迁移 MCP 服务器 {#ai-sdk-5-migration-mcp-server}

[AI SDK 5 迁移 Model Context Protocol（MCP）服务器](https://github.com/vercel-labs/ai-sdk-5-migration-mcp-server) 提供了使用编程 Agent 自动迁移项目的方法。该服务器专为 Cursor 设计，但也应当适用于任何支持 MCP 的编程 Agent。

首先，在项目中创建或编辑 `.cursor/mcp.json`：

```json
{
  "mcpServers": {
    "ai-sdk-5-migration": {
      "url": "https://ai-sdk-5-migration-mcp-server.vercel.app/api/mcp"
    }
  }
}
```

保存后打开命令面板（macOS 上为 Cmd+Shift+P，Windows/Linux 上为 Ctrl+Shift+P），搜索 “View: Open MCP Settings”。确认新服务器出现在列表中且处于启用状态。

然后使用以下提示词：

```
Please migrate this project to AI SDK 5 using the ai-sdk-5-migration mcp server. Start by creating a checklist.
```

更多信息参见 [AI SDK 5 迁移 MCP 服务器仓库](https://github.com/vercel-labs/ai-sdk-5-migration-mcp-server)。

## AI SDK 5.0 软件包版本 {#ai-sdk-50-package-versions}

需要在 `package.json` 文件中将以下包更新到指定版本：

- `ai` 包：`5.0.0`
- `@ai-sdk/provider` 包：`2.0.0`
- `@ai-sdk/provider-utils` 包：`3.0.0`
- `@ai-sdk/*` 包：`2.0.0`（其他 `@ai-sdk` 包）

此外，还需要更新以下对等依赖（peer dependencies）：

- `zod` 包：`4.1.8` 或更高版本（推荐，以避免 TypeScript 性能问题）。

升级命令示例：

```
npm install ai @ai-sdk/react @ai-sdk/openai zod@^4.1.8
```

如果升级后遇到 TypeScript 性能问题，请确保使用的是 Zod 4.1.8 或更高版本。如果问题仍然存在，请在 `tsconfig.json` 中使用 `moduleResolution: "nodenext"`。更多详细信息参见 [TypeScript 性能故障排查指南](/zh-doc-ai-sdk/docs/troubleshooting/typescript-performance-zod/)。

## Codemod {#codemods}

当功能被弃用、移除或发生其他变化时，AI SDK 提供 Codemod 转换工具帮助升级代码库。

Codemod 是自动作用于代码库的转换工具。使用它，可以轻松应用大量变更，而不必逐个手动检查文件。

Codemod 旨在辅助升级过程，可能无法覆盖所需的所有变更，你可能还需要手动进行额外修改。

在项目根目录运行以下命令，即可执行 5.0 升级过程中提供的全部 Codemod：

```sh
npx @ai-sdk/codemod upgrade
```

仅运行 v5 的 Codemod（从 v4 迁移到 v5）：

```sh
npx @ai-sdk/codemod v5
```

指定 Codemod 名称可以单独运行某个转换：

```sh
npx @ai-sdk/codemod <codemod-name> <path>
```

例如，运行某个特定的 v5 Codemod：

```sh
npx @ai-sdk/codemod v5/rename-format-stream-part src/
```

另见 [Codemod 表格](#codemod-table)。也可在 [`@ai-sdk/codemod`](https://github.com/vercel/ai/tree/main/packages/codemod/src/codemods) 仓库中找到最新的 Codemod 集合。

## AI SDK Core 变更 {#ai-sdk-core-changes}

### generateText 和 streamText 的变化 {#generatetext-and-streamtext-changes}

#### 最大输出 Token 数 {#maximum-output-tokens}

为使含义更明确，`maxTokens` 参数已重命名为 `maxOutputTokens`。

```tsx title="AI SDK 4.0"
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  maxTokens: 1024,
  prompt: 'Hello, world!',
});
```

```tsx title="AI SDK 5.0"
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  maxOutputTokens: 1024,
  prompt: 'Hello, world!',
});
```

### 消息和类型系统的变化 {#message-and-type-system-changes}

#### Core 类型重命名 {#core-type-renames}

##### `CoreMessage` → `ModelMessage` {#coremessage--modelmessage}

```tsx title="AI SDK 4.0"
import { CoreMessage } from 'ai';
```

```tsx title="AI SDK 5.0"
import { ModelMessage } from 'ai';
```

##### `Message` → `UIMessage` {#message--uimessage}

```tsx title="AI SDK 4.0"
import { Message, CreateMessage } from 'ai';
```

```tsx title="AI SDK 5.0"
import { UIMessage, CreateUIMessage } from 'ai';
```

##### `convertToCoreMessages` → `convertToModelMessages` {#converttocoremessages--converttomodelmessages}

```tsx title="AI SDK 4.0"
import { convertToCoreMessages, streamText } from 'ai';

const result = await streamText({
  model: "anthropic/claude-sonnet-5.5",
  messages: convertToCoreMessages(messages),
});
```

```tsx title="AI SDK 5.0"
import { convertToModelMessages, streamText } from 'ai';

const result = await streamText({
  model: "anthropic/claude-sonnet-5.5",
  messages: convertToModelMessages(messages),
});
```

有关模型消息的更多信息，参见 [Model Message 参考文档](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/model-message/)。

### UIMessage 的变化 {#uimessage-changes}

#### Content → Parts 数组 {#content--parts-array}

对于 `UIMessage`（以前称为 `Message`），`.content` 属性已被 `parts` 数组结构取代。

```tsx title="AI SDK 4.0"
import { type Message } from 'ai'; // v4 Message type

// Messages (useChat) - had content property
const message: Message = {
  id: '1',
  role: 'user',
  content: 'Bonjour!',
};
```

```tsx title="AI SDK 5.0"
import { type UIMessage, type ModelMessage } from 'ai';

// UIMessages (useChat) - now use parts array
const uiMessage: UIMessage = {
  id: '1',
  role: 'user',
  parts: [{ type: 'text', text: 'Bonjour!' }],
};
```

#### 移除 Data 角色 {#data-role-removed}

UI 消息已移除 `data` 角色。

```tsx title="AI SDK 4.0"
const message = {
  role: 'data',
  content: 'Some content',
  data: { customField: 'value' },
};
```

```tsx title="AI SDK 5.0"
// V5: Use UI message streams with custom data parts
const stream = createUIMessageStream({
  execute({ writer }) {
    // Write custom data instead of message annotations
    writer.write({
      type: 'data-custom',
      id: 'custom-1',
      data: { customField: 'value' },
    });
  },
});
```

#### UIMessage 的推理结构 {#uimessage-reasoning-structure}

UI 消息中的 reasoning 属性已移到 parts 内。

```tsx title="AI SDK 4.0"
const message: Message = {
  role: 'assistant',
  content: 'Hello',
  reasoning: 'I will greet the user',
};
```

```tsx title="AI SDK 5.0"
const message: UIMessage = {
  role: 'assistant',
  parts: [
    {
      type: 'reasoning',
      text: 'I will greet the user',
    },
    {
      type: 'text',
      text: 'Hello',
    },
  ],
};
```

#### 推理片段属性重命名 {#reasoning-part-property-rename}

推理 UI 片段上的 `reasoning` 属性已重命名为 `text`。

```tsx title="AI SDK 4.0"
{
  message.parts.map((part, index) => {
    if (part.type === 'reasoning') {
      return (
        <div key={index} className="reasoning-display">
          {part.reasoning}
        </div>
      );
    }
  });
}
```

```tsx title="AI SDK 5.0"
{
  message.parts.map((part, index) => {
    if (part.type === 'reasoning') {
      return (
        <div key={index} className="reasoning-display">
          {part.text}
        </div>
      );
    }
  });
}
```

### 文件片段的变化 {#file-part-changes}

文件片段现在使用 `.url`，而不是 `.data` 和 `.mimeType`。

```tsx title="AI SDK 4.0"
{
  messages.map(message => (
    <div key={message.id}>
      {message.parts.map((part, index) => {
        if (part.type === 'text') {
          return <div key={index}>{part.text}</div>;
        } else if (part.type === 'file' && part.mimeType.startsWith('image/')) {
          return (
            <img
              key={index}
              src={`data:${part.mimeType};base64,${part.data}`}
            />
          );
        }
      })}
    </div>
  ));
}
```

```tsx title="AI SDK 5.0"
{
  messages.map(message => (
    <div key={message.id}>
      {message.parts.map((part, index) => {
        if (part.type === 'text') {
          return <div key={index}>{part.text}</div>;
        } else if (
          part.type === 'file' &&
          part.mediaType.startsWith('image/')
        ) {
          return <img key={index} src={part.url} />;
        }
      })}
    </div>
  ));
}
```

### 移除 StreamData {#stream-data-removal}

`StreamData` 类已被完全移除，由用于自定义数据的 UI 消息流取代。

```tsx title="AI SDK 4.0"
import { StreamData } from 'ai';

const streamData = new StreamData();
streamData.append('custom-data');
streamData.close();
```

```tsx title="AI SDK 5.0"
import { createUIMessageStream, createUIMessageStreamResponse } from 'ai';

const stream = createUIMessageStream({
  execute({ writer }) {
    // Write custom data parts
    writer.write({
      type: 'data-custom',
      id: 'custom-1',
      data: 'custom-data',
    });

    // Can merge with LLM streams
    const result = streamText({
      model: "anthropic/claude-sonnet-5.5",
      messages,
    });

    writer.merge(result.toUIMessageStream());
  },
});

return createUIMessageStreamResponse({ stream });
```

### 自定义数据流式传输：移除 writeMessageAnnotation/writeData {#custom-data-streaming-writemessageannotationwritedata-removed}

`DataStreamWriter` 的 `writeMessageAnnotation` 和 `writeData` 方法已移除。请改用新 `UIMessage` 流架构中的自定义数据片段。

```tsx title="AI SDK 4.0"
import { createDataStreamResponse, streamText } from 'ai';

export async function POST(req: Request) {
  const { messages } = await req.json();

  return createDataStreamResponse({
    execute: dataStream => {
      // Write general data
      dataStream.writeData('call started');

      const result = streamText({
        model: "anthropic/claude-sonnet-5.5",
        messages,
        onChunk() {
          // Write message annotations
          dataStream.writeMessageAnnotation({
            status: 'streaming',
            timestamp: Date.now(),
          });
        },
        onFinish() {
          // Write final annotations
          dataStream.writeMessageAnnotation({
            id: generateId(),
            completed: true,
          });

          dataStream.writeData('call completed');
        },
      });

      result.mergeIntoDataStream(dataStream);
    },
  });
}
```

```tsx title="AI SDK 5.0"
import {
  createUIMessageStream,
  createUIMessageStreamResponse,
  streamText,
  generateId,
} from 'ai';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const stream = createUIMessageStream({
    execute: ({ writer }) => {
      const statusId = generateId();

      // Write general data (transient - not added to message history)
      writer.write({
        type: 'data-status',
        id: statusId,
        data: { status: 'call started' },
      });

      const result = streamText({
        model: "anthropic/claude-sonnet-5.5",
        messages,
        onChunk() {
          // Write data parts that update during streaming
          writer.write({
            type: 'data-status',
            id: statusId,
            data: {
              status: 'streaming',
              timestamp: Date.now(),
            },
          });
        },
        onFinish() {
          // Write final data parts
          writer.write({
            type: 'data-status',
            id: statusId,
            data: {
              status: 'completed',
            },
          });
        },
      });

      writer.merge(result.toUIMessageStream());
    },
  });

  return createUIMessageStreamResponse({ stream });
}
```

有关 v5 中流式传输自定义数据的详细信息，参见[流式数据指南](/zh-doc-ai-sdk/docs/ai-sdk-ui/streaming-data/)。

##### Provider Metadata → Provider Options {#provider-metadata--provider-options}

输入参数 `providerMetadata` 已重命名为 `providerOptions`。注意，结果中返回的元数据仍称为 `providerMetadata`。

```tsx title="AI SDK 4.0"
const result = await generateText({
  model: 'openai/gpt-5',
  prompt: 'Hello',
  providerMetadata: {
    openai: { store: false },
  },
});
```

```tsx title="AI SDK 5.0"
const result = await generateText({
  model: 'openai/gpt-5',
  prompt: 'Hello',
  providerOptions: {
    // Input parameter renamed
    openai: { store: false },
  },
});

// Returned metadata still uses providerMetadata:
console.log(result.providerMetadata?.openai);
```

#### 工具定义变更（parameters → inputSchema） {#tool-definition-changes-parameters--inputschema}

工具定义现在使用 `inputSchema` 取代 `parameters`，错误类也已重命名。

```tsx title="AI SDK 4.0"
import { tool } from 'ai';

const weatherTool = tool({
  description: 'Get the weather for a city',
  parameters: z.object({
    city: z.string(),
  }),
  execute: async ({ city }) => {
    return `Weather in ${city}`;
  },
});
```

```tsx title="AI SDK 5.0"
import { tool } from 'ai';

const weatherTool = tool({
  description: 'Get the weather for a city',
  inputSchema: z.object({
    city: z.string(),
  }),
  execute: async ({ city }) => {
    return `Weather in ${city}`;
  },
});
```

#### 工具结果内容：experimental_toToolResultContent → toModelOutput {#tool-result-content-experimental_totoolresultcontent--tomodeloutput}

`experimental_toToolResultContent` 选项已重命名为 `toModelOutput`，不再是实验性功能。

```tsx title="AI SDK 4.0"
const screenshotTool = tool({
  description: 'Take a screenshot',
  parameters: z.object({}),
  execute: async () => {
    const imageData = await takeScreenshot();
    return imageData; // base64 string
  },
  experimental_toToolResultContent: result => [{ type: 'image', data: result }],
});
```

```tsx title="AI SDK 5.0"
const screenshotTool = tool({
  description: 'Take a screenshot',
  inputSchema: z.object({}),
  execute: async () => {
    const imageData = await takeScreenshot();
    return imageData;
  },
  toModelOutput: result => ({
    type: 'content',
    value: [{ type: 'media', mediaType: 'image/png', data: result }],
  }),
});
```

### 工具属性的变化（args/result → input/output） {#tool-property-changes-argsresult--inputoutput}

为与 Schema 保持一致，工具调用和结果的属性已重命名。

```tsx title="AI SDK 4.0"
// Tool calls used "args" and "result"
for await (const part of result.fullStream) {
  switch (part.type) {
    case 'tool-call':
      console.log('Tool args:', part.args);
      break;
    case 'tool-result':
      console.log('Tool result:', part.result);
      break;
  }
}
```

```tsx title="AI SDK 5.0"
// Tool calls now use "input" and "output"
for await (const part of result.fullStream) {
  switch (part.type) {
    case 'tool-call':
      console.log('Tool input:', part.input);
      break;
    case 'tool-result':
      console.log('Tool output:', part.output);
      break;
  }
}
```

### 工具执行错误处理 {#tool-execution-error-handling}

`ToolExecutionError` 类已移除。工具执行错误现在作为结果步骤中的 `tool-error` 内容片段出现，使多步骤场景能够自动与 LLM 进行往返交互。

```tsx title="AI SDK 4.0"
import { ToolExecutionError } from 'ai';

try {
  const result = await generateText({
    // ...
  });
} catch (error) {
  if (error instanceof ToolExecutionError) {
    console.log('Tool execution failed:', error.message);
    console.log('Tool name:', error.toolName);
    console.log('Tool input:', error.toolInput);
  }
}
```

```tsx title="AI SDK 5.0"
// Tool execution errors now appear in result steps
const { steps } = await generateText({
  // ...
});

// check for tool errors in the steps
const toolErrors = steps.flatMap(step =>
  step.content.filter(part => part.type === 'tool-error'),
);

toolErrors.forEach(toolError => {
  console.log('Tool error:', toolError.error);
  console.log('Tool name:', toolError.toolName);
  console.log('Tool input:', toolError.input);
});
```

在流式传输场景中，工具执行错误以流中的 `tool-error` 片段出现，而其他错误则以 `error` 片段出现。

### 工具调用默认流式传输（移除 toolCallStreaming） {#tool-call-streaming-now-default-toolcallstreaming-removed}

AI SDK 5.0 已移除 `toolCallStreaming` 选项。工具调用的流式传输现在始终默认启用。

```tsx title="AI SDK 4.0"
const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  messages,
  toolCallStreaming: true, // Optional parameter to enable streaming
  tools: {
    weatherTool,
    searchTool,
  },
});
```

```tsx title="AI SDK 5.0"
const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  messages: convertToModelMessages(messages),
  // toolCallStreaming removed - streaming is always enabled
  tools: {
    weatherTool,
    searchTool,
  },
});
```

### 工具片段类型的变化（UIMessage） {#tool-part-type-changes-uimessage}

在 v5 中，UI 工具片段采用类型化的命名：`tool-${toolName}`，而不是通用类型。

```tsx title="AI SDK 4.0"
// Generic tool-invocation type
{
  message.parts.map(part => {
    if (part.type === 'tool-invocation') {
      return <div>{part.toolInvocation.toolName}</div>;
    }
  });
}
```

```tsx title="AI SDK 5.0"
// Type-safe tool parts with specific names
{
  message.parts.map(part => {
    switch (part.type) {
      case 'tool-getWeatherInformation':
        return <div>Getting weather...</div>;
      case 'tool-askForConfirmation':
        return <div>Asking for confirmation...</div>;
    }
  });
}
```

### 动态工具支持 {#dynamic-tools-support}

AI SDK 5.0 引入了动态工具，用于处理开发时类型未知的工具，例如未提供 Schema 的 MCP 工具，或在运行时由用户定义的函数。

#### 新增 dynamicTool 辅助函数 {#new-dynamictool-helper}

新的 `dynamicTool` 辅助函数允许定义编译时输入和输出类型不明确的工具。

```tsx title="AI SDK 5.0"
import { dynamicTool } from 'ai';
import { z } from 'zod';

// Define a dynamic tool
const runtimeTool = dynamicTool({
  description: 'A tool defined at runtime',
  inputSchema: z.object({}),
  execute: async input => {
    // Input and output are typed as 'unknown'
    const { query } = input as { query: string };
    return { result: `Processed: ${query}` };
  },
});
```

#### 不带 Schema 的 MCP 工具 {#mcp-tools-without-schemas}

没有提供 Schema 的 MCP 工具现在自动作为动态工具处理：

```tsx title="AI SDK 5.0"
import { MCPClient } from 'ai';

const client = new MCPClient({
  /* ... */
});
const tools = await client.getTools();

// Tools without schemas are now 'dynamic' type
// and won't break type inference when mixed with static tools
```

#### 混用工具时的类型安全处理 {#type-safe-handling-with-mixed-tools}

同时使用静态和动态工具时，使用 `dynamic` 标志进行类型收窄：

```tsx title="AI SDK 5.0"
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    // Static tool with known types
    weather: weatherTool,
    // Dynamic tool with unknown types
    customDynamicTool: dynamicTool({
      /* ... */
    }),
  },
  onStepFinish: step => {
    // Handle tool calls with type safety
    for (const toolCall of step.toolCalls) {
      if (toolCall.dynamic) {
        // Dynamic tool: input/output are 'unknown'
        console.log('Dynamic tool called:', toolCall.toolName);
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

#### 新增 dynamic-tool UI 片段 {#new-dynamic-tool-ui-part}

UI 消息现在包含 `dynamic-tool` 片段类型，用于渲染动态工具调用：

```tsx title="AI SDK 5.0"
{
  message.parts.map((part, index) => {
    switch (part.type) {
      // Static tools use specific types
      case 'tool-weather':
        return <div>Weather: {part.input.city}</div>;

      // Dynamic tools use the generic dynamic-tool type
      case 'dynamic-tool':
        return (
          <div>
            Dynamic tool: {part.toolName}
            <pre>{JSON.stringify(part.input, null, 2)}</pre>
          </div>
        );
    }
  });
}
```

#### 破坏性变更：工具调用和结果需要类型收窄 {#breaking-change-type-narrowing-required-for-tool-calls-and-results}

遍历 `toolCalls` 和 `toolResults` 时，现在需要先检查 `dynamic` 标志以正确收窄类型：

```tsx title="AI SDK 4.0"
// Direct type checking worked without dynamic flag
onStepFinish: step => {
  for (const toolCall of step.toolCalls) {
    switch (toolCall.toolName) {
      case 'weather':
        console.log(toolCall.input.location); // typed as string
        break;
      case 'search':
        console.log(toolCall.input.query); // typed as string
        break;
    }
  }
};
```

```tsx title="AI SDK 5.0"
// Must check dynamic flag first for type narrowing
onStepFinish: step => {
  for (const toolCall of step.toolCalls) {
    // Check if it's a dynamic tool first
    if (toolCall.dynamic) {
      console.log('Dynamic tool:', toolCall.toolName);
      console.log('Input:', toolCall.input); // typed as unknown
      continue;
    }

    // Now TypeScript knows it's a static tool
    switch (toolCall.toolName) {
      case 'weather':
        console.log(toolCall.input.location); // typed as string
        break;
      case 'search':
        console.log(toolCall.input.query); // typed as string
        break;
    }
  }
};
```

### 工具 UI 片段状态的变化 {#tool-ui-part-state-changes}

工具 UI 片段现在使用更细粒度的状态，以更准确表示流式传输生命周期和错误处理。

```tsx title="AI SDK 4.0"
// Old states
{
  message.parts.map(part => {
    if (part.type === 'tool-invocation') {
      switch (part.toolInvocation.state) {
        case 'partial-call':
          return <div>Loading...</div>;
        case 'call':
          return (
            <div>
              Tool called with {JSON.stringify(part.toolInvocation.args)}
            </div>
          );
        case 'result':
          return <div>Result: {part.toolInvocation.result}</div>;
      }
    }
  });
}
```

```tsx title="AI SDK 5.0"
// New granular states
{
  message.parts.map(part => {
    switch (part.type) {
      case 'tool-getWeatherInformation':
        switch (part.state) {
          case 'input-streaming':
            return <pre>{JSON.stringify(part.input, null, 2)}</pre>;
          case 'input-available':
            return <div>Getting weather for {part.input.city}...</div>;
          case 'output-available':
            return <div>Weather: {part.output}</div>;
          case 'output-error':
            return <div>Error: {part.errorText}</div>;
        }
    }
  });
}
```

**状态变化：**

- `partial-call` → `input-streaming`（正在流式传输工具输入）
- `call` → `input-available`（工具输入完整，可以执行）
- `result` → `output-available`（工具执行成功）
- 新增：`output-error`（工具执行失败）

#### 渲染工具调用（通用兜底模式） {#rendering-tool-invocations-catch-all-pattern}

在 v4 中，通常使用通用的 `tool-invocation` 类型渲染工具调用。在 v5 中，**推荐根据各工具专有的类型化片段名称（例如 `tool-getWeather`）分别处理工具**。不过，如果需要以同一种方式渲染所有工具调用，可以使用 `isToolUIPart` 和 `getToolName` 辅助函数作为兜底方案。

```tsx title="AI SDK 4.0"
{
  message.parts.map((part, index) => {
    switch (part.type) {
      case 'text':
        return <div key={index}>{part.text}</div>;
      case 'tool-invocation':
        const { toolInvocation } = part;
        return (
          <details key={`tool-${toolInvocation.toolCallId}`}>
            <summary>
              <span>{toolInvocation.toolName}</span>
              {toolInvocation.state === 'result' ? (
                <span>Click to expand</span>
              ) : (
                <span>calling...</span>
              )}
            </summary>
            {toolInvocation.state === 'result' ? (
              <div>
                <pre>{JSON.stringify(toolInvocation.result, null, 2)}</pre>
              </div>
            ) : null}
          </details>
        );
    }
  });
}
```

```tsx title="AI SDK 5.0"
import { isToolUIPart, getToolName } from 'ai';

{
  message.parts.map((part, index) => {
    switch (part.type) {
      case 'text':
        return <div key={index}>{part.text}</div>;
      default:
        if (isToolUIPart(part)) {
          const toolInvocation = part;
          return (
            <details key={`tool-${toolInvocation.toolCallId}`}>
              <summary>
                <span>{getToolName(toolInvocation)}</span>
                {toolInvocation.state === 'output-available' ? (
                  <span>Click to expand</span>
                ) : (
                  <span>calling...</span>
                )}
              </summary>
              {toolInvocation.state === 'output-available' ? (
                <div>
                  <pre>{JSON.stringify(toolInvocation.output, null, 2)}</pre>
                </div>
              ) : null}
            </details>
          );
        }
    }
  });
}
```

#### 媒体类型标准化 {#media-type-standardization}

为保持一致，`mimeType` 已重命名为 `mediaType`。模型消息支持图像和文件类型。

```tsx title="AI SDK 4.0"
const result = await generateText({
  model: someModel,
  messages: [
    {
      role: 'user',
      content: [
        { type: 'text', text: 'What do you see?' },
        {
          type: 'image',
          image: new Uint8Array([0, 1, 2, 3]),
          mimeType: 'image/png',
        },
        {
          type: 'file',
          data: contents,
          mimeType: 'application/pdf',
        },
      ],
    },
  ],
});
```

```tsx title="AI SDK 5.0"
const result = await generateText({
  model: someModel,
  messages: [
    {
      role: 'user',
      content: [
        { type: 'text', text: 'What do you see?' },
        {
          type: 'image',
          image: new Uint8Array([0, 1, 2, 3]),
          mediaType: 'image/png',
        },
        {
          type: 'file',
          data: contents,
          mediaType: 'application/pdf',
        },
      ],
    },
  ],
});
```

### 推理支持 {#reasoning-support}

#### 推理文本属性重命名 {#reasoning-text-property-rename}

对于多步骤生成，`.reasoning` 属性已重命名为 `.reasoningText`。

```tsx title="AI SDK 4.0"
for (const step of steps) {
  console.log(step.reasoning);
}
```

```tsx title="AI SDK 5.0"
for (const step of steps) {
  console.log(step.reasoningText);
}
```

#### 文本生成的推理属性变化 {#generate-text-reasoning-property-changes}

`generateText()` 和 `streamText()` 的结果中的推理属性已重命名。

```tsx title="AI SDK 4.0"
const result = await generateText({
  model: anthropic('claude-sonnet-4-20250514'),
  prompt: 'Explain your reasoning',
});

console.log(result.reasoning); // String reasoning text
console.log(result.reasoningDetails); // Array of reasoning details
```

```tsx title="AI SDK 5.0"
const result = await generateText({
  model: anthropic('claude-sonnet-4-20250514'),
  prompt: 'Explain your reasoning',
});

console.log(result.reasoningText); // String reasoning text
console.log(result.reasoning); // Array of reasoning details
```

### 移除继续生成步骤 {#continuation-steps-removal}

`generateText()` 已移除 `experimental_continueSteps` 选项。

```tsx title="AI SDK 4.0"
const result = await generateText({
  experimental_continueSteps: true,
  // ...
});
```

```tsx title="AI SDK 5.0"
const result = await generateText({
  // experimental_continueSteps has been removed
  // Use newer models with higher output token limits instead
  // ...
});
```

### 图像生成的变化 {#image-generation-changes}

图像模型设置已移到 `providerOptions`。

```tsx title="AI SDK 4.0"
await generateImage({
  model: luma.image('photon-flash-1', {
    maxImagesPerCall: 5,
    pollIntervalMillis: 500,
  }),
  prompt,
  n: 10,
});
```

```tsx title="AI SDK 5.0"
await generateImage({
  model: luma.image('photon-flash-1'),
  prompt,
  n: 10,
  maxImagesPerCall: 5,
  providerOptions: {
    luma: { pollIntervalMillis: 500 },
  },
});
```

### 步骤结果的变化 {#step-result-changes}

#### 移除步骤类型 {#step-type-removal}

步骤结果中已移除 `stepType` 属性。

```tsx title="AI SDK 4.0"
steps.forEach(step => {
  switch (step.stepType) {
    case 'initial':
      console.log('Initial step');
      break;
    case 'tool-result':
      console.log('Tool result step');
      break;
    case 'done':
      console.log('Final step');
      break;
  }
});
```

```tsx title="AI SDK 5.0"
steps.forEach((step, index) => {
  if (index === 0) {
    console.log('Initial step');
  } else if (step.toolResults.length > 0) {
    console.log('Tool result step');
  } else {
    console.log('Final step');
  }
});
```

### 步骤控制：maxSteps → stopWhen {#step-control-maxsteps--stopwhen}

对 `generateText`、`streamText` 等 Core 函数而言，原来的 `maxSteps` 参数已被 `stopWhen` 取代，以便更灵活地控制多步骤执行。`stopWhen` 参数定义了**最后一步包含工具结果时**停止生成的条件。传入包含多个条件的数组时，满足任意一个条件即停止生成。

```tsx title="AI SDK 4.0"
// V4: Simple numeric limit
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  messages,
  maxSteps: 5, // Stop after a maximum of 5 steps
});

// useChat with maxSteps
const { messages } = useChat({
  maxSteps: 3, // Stop after a maximum of 3 steps
});
```

```tsx title="AI SDK 5.0"
import { isStepCount, hasToolCall } from 'ai';

// V5: Server-side - flexible stopping conditions with stopWhen
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  messages,
  // Only triggers when last step has tool results
  stopWhen: isStepCount(5), // Stop at step 5 if tools were called
});

// Server-side - stop when a specific tool is called
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  messages,
  stopWhen: hasToolCall('finalizeTask'), // Stop when finalizeTask tool is called
});
```

**常见的停止模式：**

```tsx title="AI SDK 5.0"
// Stop after N steps (equivalent to old maxSteps)
// Note: Only applies when the last step has tool results
stopWhen: isStepCount(5);

// Stop when a specific tool is called
stopWhen: hasToolCall('finalizeTask');

// Stop when either tool is called
stopWhen: hasToolCall('submitOrder', 'finalizeTask');

// Multiple conditions (stops if ANY condition is met)
stopWhen: [
  isStepCount(10), // Maximum 10 steps
  hasToolCall('submitOrder'), // Or when order is submitted
];

// Custom condition based on step content
stopWhen: ({ steps }) => {
  const lastStep = steps[steps.length - 1];
  // Custom logic - only triggers if last step has tool results
  return lastStep?.text?.includes('COMPLETE');
};
```

**重要：** 只有最后一步包含工具结果时，才会计算 `stopWhen` 条件。

#### 单步用量与总用量 {#usage-vs-total-usage}

用量属性现在会区分单个步骤的用量和总用量。

```tsx title="AI SDK 4.0"
// usage contained total token usage across all steps
console.log(result.usage);
```

```tsx title="AI SDK 5.0"
// usage contains token usage from the final step only
console.log(result.usage);
// totalUsage contains total token usage across all steps
console.log(result.totalUsage);
```

## AI SDK UI 的变化 {#ai-sdk-ui-changes}

### 包结构的变化 {#package-structure-changes}

### 提取 `@ai-sdk/rsc` 包 {#ai-sdkrsc-package-extraction}

`ai/rsc` 导出已提取到独立的 `@ai-sdk/rsc` 包中。

```tsx title="AI SDK 4.0"
import { createStreamableValue } from 'ai/rsc';
```

```tsx title="AI SDK 5.0"
import { createStreamableValue } from '@ai-sdk/rsc';
```

别忘了安装新包：

`npm install @ai-sdk/rsc`

### React UI Hook 移至 `@ai-sdk/react` {#react-ui-hooks-moved-to-ai-sdkreact}

此前已弃用的 `ai/react` 导出已移除，改用 `@ai-sdk/react`。

```tsx title="AI SDK 4.0"
import { useChat } from 'ai/react';
```

```tsx title="AI SDK 5.0"
import { useChat } from '@ai-sdk/react';
```

别忘了安装新包：`npm install @ai-sdk/react`。

### useChat 的变化 {#usechat-changes}

`useChat` Hook 在 v5 中经历了重大变更，包括新的传输层架构、移除托管输入状态等。

#### 移除 maxSteps {#maxsteps-removal}

`useChat` 已移除 `maxSteps` 参数。现在应使用服务端的 `stopWhen` 条件控制多步骤工具执行，对于客户端工具调用，则手动提交工具结果并触发新消息。

```tsx title="AI SDK 4.0"
const { messages, sendMessage } = useChat({
  maxSteps: 5, // Automatic tool result submission
});
```

```tsx title="AI SDK 5.0"
// Server-side: Use stopWhen for multi-step control
import { streamText, convertToModelMessages, isStepCount } from 'ai';

const result = await streamText({
  model: "anthropic/claude-sonnet-5.5",
  messages: convertToModelMessages(messages),
  stopWhen: isStepCount(5), // Stop after 5 steps with tool calls
});

// Client-side: Configure automatic submission
import { useChat } from '@ai-sdk/react';
import {
  DefaultChatTransport,
  lastAssistantMessageIsCompleteWithToolCalls,
} from 'ai';

const { messages, sendMessage, addToolOutput } = useChat({
  // Automatically submit when all tool results are available
  sendAutomaticallyWhen: lastAssistantMessageIsCompleteWithToolCalls,

  async onToolCall({ toolCall }) {
    const result = await executeToolCall(toolCall);

    // Important: Don't await addToolOutput inside onToolCall to avoid deadlocks
    addToolOutput({
      tool: toolCall.toolName,
      toolCallId: toolCall.toolCallId,
      output: result,
    });
  },
});
```

重要：使用 `sendAutomaticallyWhen` 时，不要在 `onToolCall` 中对 `addToolOutput` 使用 `await`，否则可能导致死锁。如果未使用自动提交，并需要确保消息在手动调用 `sendMessage()` 之前已更新，那么使用 `await` 是有帮助的。

这项变化使工具调用的处理更加灵活，并使客户端行为与服务端多步骤执行模式保持一致。

有关新工具提交方式的详细信息，参见下文[工具结果提交的变化](#tool-result-submission-changes)。

#### 初始消息选项重命名 {#initial-messages-renamed}

`initialMessages` 选项已重命名为 `messages`。

```tsx title="AI SDK 4.0"
import { useChat, type Message } from '@ai-sdk/react';

function ChatComponent({ initialMessages }: { initialMessages: Message[] }) {
  const { messages } = useChat({
    initialMessages: initialMessages,
    // ...
  });

  // your component
}
```

```tsx title="AI SDK 5.0"
import { useChat, type UIMessage } from '@ai-sdk/react';

function ChatComponent({ initialMessages }: { initialMessages: UIMessage[] }) {
  const { messages } = useChat({
    messages: initialMessages,
    // ...
  });

  // your component
}
```

#### 共享 Chat 实例 {#sharing-chat-instances}

在 v4 中，可以在多个 `useChat` Hook 中使用相同的 `id` 参数，实现在组件间共享聊天状态。

```tsx title="AI SDK 4.0"
// Component A
const { messages } = useChat({
  id: 'shared-chat',
  api: '/api/chat',
});

// Component B - would share the same chat state
const { messages } = useChat({
  id: 'shared-chat',
  api: '/api/chat',
});
```

在 v5 中，需要通过传递共享的 `Chat` 实例来显式共享聊天实例。

```tsx title="AI SDK 5.0"
// e.g. Store Chat instance in React Context and create a custom hook

// Component A
const { chat } = useSharedChat(); // Custom hook that accesses shared Chat from context

const { messages, sendMessage } = useChat({
  chat, // Pass the shared chat instance
});

// Component B - shares the same chat instance
const { chat } = useSharedChat(); // Same hook to access shared Chat from context

const { messages } = useChat({
  chat, // Same shared chat instance
});
```

组件间共享聊天状态的完整示例，参见[跨组件共享聊天状态](https://ai-sdk.dev/cookbook/next/use-shared-chat-context)实战指南。

#### Chat 传输层架构 {#chat-transport-architecture}

现在通过传输对象而不是直接 API 选项来配置。

```tsx title="AI SDK 4.0"
import { useChat } from '@ai-sdk/react';

const { messages } = useChat({
  api: '/api/chat',
  credentials: 'include',
  headers: { 'Custom-Header': 'value' },
});
```

```tsx title="AI SDK 5.0"
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';

const { messages } = useChat({
  transport: new DefaultChatTransport({
    api: '/api/chat',
    credentials: 'include',
    headers: { 'Custom-Header': 'value' },
  }),
});
```

#### 移除托管输入状态 {#removed-managed-input-state}

`useChat` Hook 不再在内部管理输入状态。现在必须手动管理输入状态。

```tsx title="AI SDK 4.0"
import { useChat } from '@ai-sdk/react';

export default function Page() {
  const { messages, input, handleInputChange, handleSubmit } = useChat({
    api: '/api/chat',
  });

  return (
    <form onSubmit={handleSubmit}>
      <input value={input} onChange={handleInputChange} />
      <button type="submit">Send</button>
    </form>
  );
}
```

```tsx title="AI SDK 5.0"
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';
import { useState } from 'react';

export default function Page() {
  const [input, setInput] = useState('');
  const { messages, sendMessage } = useChat({
    transport: new DefaultChatTransport({ api: '/api/chat' }),
  });

  const handleSubmit = e => {
    e.preventDefault();
    sendMessage({ text: input });
    setInput('');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={input} onChange={e => setInput(e.target.value)} />
      <button type="submit">Send</button>
    </form>
  );
}
```

#### 消息发送：`append` → `sendMessage` {#message-sending-append--sendmessage}

`append` 函数已被 `sendMessage` 取代，并要求使用结构化消息格式。

```tsx title="AI SDK 4.0"
const { append } = useChat();

// Simple text message
append({ role: 'user', content: 'Hello' });

// With custom body
append(
  {
    role: 'user',
    content: 'Hello',
  },
  { body: { imageUrl: 'https://...' } },
);
```

```tsx title="AI SDK 5.0"
const { sendMessage } = useChat();

// Simple text message (most common usage)
sendMessage({ text: 'Hello' });

// Or with explicit parts array
sendMessage({
  parts: [{ type: 'text', text: 'Hello' }],
});

// With custom body (via request options)
sendMessage(
  { role: 'user', parts: [{ type: 'text', text: 'Hello' }] },
  { body: { imageUrl: 'https://...' } },
);
```

#### 重新生成消息：`reload` → `regenerate` {#message-regeneration-reload--regenerate}

`reload` 函数已重命名为 `regenerate`，功能也有所增强。

```tsx title="AI SDK 4.0"
const { reload } = useChat();

// Regenerate last message
reload();
```

```tsx title="AI SDK 5.0"
const { regenerate } = useChat();

// Regenerate last message
regenerate();

// Regenerate specific message
regenerate({ messageId: 'message-123' });
```

#### 移除 onResponse {#onresponse-removal}

`useChat` 和 `useCompletion` 已移除 `onResponse` 回调。

```tsx title="AI SDK 4.0"
const { messages } = useChat({
  onResponse(response) {
    // handle response
  },
});
```

```tsx title="AI SDK 5.0"
const { messages } = useChat({
  // onResponse is no longer available
});
```

#### 默认发送额外消息字段 {#send-extra-message-fields-default}

`sendExtraMessageFields` 选项已移除，原本对应的行为现在是默认行为。

```tsx title="AI SDK 4.0"
const { messages } = useChat({
  sendExtraMessageFields: true,
});
```

```tsx title="AI SDK 5.0"
const { messages } = useChat({
  // sendExtraMessageFields is now the default
});
```

#### 移除发生错误时保留最后一条消息的选项 {#keep-last-message-on-error-removal}

`keepLastMessageOnError` 选项因不再需要而被移除。

```tsx title="AI SDK 4.0"
const { messages } = useChat({
  keepLastMessageOnError: true,
});
```

```tsx title="AI SDK 5.0"
const { messages } = useChat({
  // keepLastMessageOnError is no longer needed
});
```

#### 聊天请求选项的变化 {#chat-request-options-changes}

`ChatRequestOptions` 中已移除 `data` 和 `allowEmptySubmit` 选项。

```tsx title="AI SDK 4.0"
handleSubmit(e, {
  data: { imageUrl: 'https://...' },
  body: { custom: 'value' },
  allowEmptySubmit: true,
});
```

```tsx title="AI SDK 5.0"
sendMessage(
  {
    /* yourMessage */
  },
  {
    body: {
      custom: 'value',
      imageUrl: 'https://...', // Move data to body
    },
  },
);
```

#### 请求选项类型重命名 {#request-options-type-rename}

`RequestOptions` 已重命名为 `CompletionRequestOptions`。

```tsx title="AI SDK 4.0"
import type { RequestOptions } from 'ai';
```

```tsx title="AI SDK 5.0"
import type { CompletionRequestOptions } from 'ai';
```

#### addToolResult 重命名为 addToolOutput {#addtoolresult-renamed-to-addtooloutput}

`addToolResult` 方法已重命名为 `addToolOutput`。此外，为与其他工具相关 API 保持一致，`result` 参数已重命名为 `output`。

```tsx title="AI SDK 4.0"
const { addToolResult } = useChat();

// Add tool result with 'result' parameter
addToolResult({
  toolCallId: 'tool-call-123',
  result: 'Weather: 72°F, sunny',
});
```

```tsx title="AI SDK 5.0"
const { addToolOutput } = useChat();

// Add tool output with 'output' parameter and 'tool' name for type safety
addToolOutput({
  tool: 'getWeather',
  toolCallId: 'tool-call-123',
  output: 'Weather: 72°F, sunny',
});
```

`addToolResult` 仍然可用，但已弃用，将在第 6 版中移除。

#### 工具结果提交的变化 {#tool-result-submission-changes}

`useChat` 和 `Chat` 组件中的自动提交工具结果行为已更新。现在可以更灵活地控制工具结果的提交时机。

- `onToolCall` 不再支持通过返回值自动提交工具结果。
- 必须显式调用 `addToolOutput` 提供工具结果。
- 使用 `sendAutomaticallyWhen` 与 `lastAssistantMessageIsCompleteWithToolCalls` 辅助函数实现自动提交。
- 重要：为了避免死锁，不要在 `onToolCall` 中对 `addToolOutput` 使用 `await`。
- `Chat` 组件和 `useChat` Hook 已移除 `maxSteps` 参数。
- 多步骤工具执行应改用服务端 `stopWhen` 条件（参见[移除 maxSteps](#maxsteps-removal)）。

```tsx title="AI SDK 4.0"
const { messages, sendMessage, addToolResult } = useChat({
  maxSteps: 5, // Removed in v5

  // Automatic submission by returning a value
  async onToolCall({ toolCall }) {
    if (toolCall.toolName === 'getLocation') {
      const cities = ['New York', 'Los Angeles', 'Chicago', 'San Francisco'];
      return cities[Math.floor(Math.random() * cities.length)];
    }
  },
});
```

```tsx title="AI SDK 5.0"
import { useChat } from '@ai-sdk/react';
import {
  DefaultChatTransport,
  lastAssistantMessageIsCompleteWithToolCalls,
} from 'ai';

const { messages, sendMessage, addToolOutput } = useChat({
  // Automatic submission with helper
  sendAutomaticallyWhen: lastAssistantMessageIsCompleteWithToolCalls,

  async onToolCall({ toolCall }) {
    if (toolCall.toolName === 'getLocation') {
      const cities = ['New York', 'Los Angeles', 'Chicago', 'San Francisco'];

      // Important: Don't await inside onToolCall to avoid deadlocks
      addToolOutput({
        tool: 'getLocation',
        toolCallId: toolCall.toolCallId,
        output: cities[Math.floor(Math.random() * cities.length)],
      });
    }
  },
});
```

#### 加载状态的变化 {#loading-state-changes}

此前已弃用的 `isLoading` 辅助属性已移除，改用 `status`。

```tsx title="AI SDK 4.0"
const { isLoading } = useChat();
```

```tsx title="AI SDK 5.0"
const { status } = useChat();
// Use state instead of isLoading for more granular control
```

#### 流恢复支持 {#resume-stream-support}

恢复流的功能已从 `experimental_resume` 移至 `resumeStream`。

```tsx title="AI SDK 4.0"
// Resume was experimental
const { messages } = useChat({
  experimental_resume: true,
});
```

```tsx title="AI SDK 5.0"
const { messages } = useChat({
  resumeStream: true, // Resume interrupted streams
});
```

#### 动态请求体值 {#dynamic-body-values}

在 v4 中，useChat 配置中的 `body` 选项会随着组件状态变化动态更新。在 v5 中，`body` 值仅在第一次渲染时获取，并在整个组件生命周期内保持不变。

```tsx title="AI SDK 4.0"
const [temperature, setTemperature] = useState(0.7);

const { messages } = useChat({
  api: '/api/chat',
  body: {
    temperature, // This would update dynamically in v4
  },
});
```

```tsx title="AI SDK 5.0"
const [temperature, setTemperature] = useState(0.7);

// Option 1: Use request-level configuration (Recommended)
const { messages, sendMessage } = useChat({
  transport: new DefaultChatTransport({ api: '/api/chat' }),
});

// Pass dynamic values at request time
sendMessage(
  { text: input },
  {
    body: {
      temperature, // Current temperature value at request time
    },
  },
);

// Option 2: Use function configuration with useRef
const temperatureRef = useRef(temperature);
temperatureRef.current = temperature;

const { messages } = useChat({
  transport: new DefaultChatTransport({
    api: '/api/chat',
    body: () => ({
      temperature: temperatureRef.current,
    }),
  }),
});
```

有关请求配置的详细信息，参见[聊天机器人指南](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot/#request-configuration)。

#### 用量信息 {#usage-information}

在 v4 中，可以通过 `onFinish` 回调的 options 参数直接访问用量信息。在 v5 中，用量数据通过 `toUIMessageStreamResponse` 中的 `messageMetadata` 函数作为元数据附加到单条消息。

```tsx title="AI SDK 4.0"
const { messages } = useChat({
  onFinish(message, options) {
    const usage = options.usage;
    console.log('Usage:', usage);
  },
});
```

```tsx title="AI SDK 5.0"
import {
  convertToModelMessages,
  streamText,
  UIMessage,
  type LanguageModelUsage,
} from 'ai';

// Create a new metadata type (optional for type-safety)
type MyMetadata = {
  totalUsage: LanguageModelUsage;
};

// Create a new custom message type with your own metadata
export type MyUIMessage = UIMessage<MyMetadata>;

export async function POST(req: Request) {
  const { messages }: { messages: MyUIMessage[] } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: convertToModelMessages(messages),
  });

  return result.toUIMessageStreamResponse({
    originalMessages: messages,
    messageMetadata: ({ part }) => {
      // Send total usage when generation is finished
      if (part.type === 'finish') {
        return { totalUsage: part.totalUsage };
      }
    },
  });
}
```

随后，在客户端可以访问消息级元数据。

```tsx title="AI SDK 5.0 - Client"
'use client';

import { useChat } from '@ai-sdk/react';
import type { MyUIMessage } from './api/chat/route';
import { DefaultChatTransport } from 'ai';

export default function Chat() {
  // Use custom message type defined on the server (optional for type-safety)
  const { messages } = useChat<MyUIMessage>({
    transport: new DefaultChatTransport({
      api: '/api/chat',
    }),
  });

  return (
    <div className="flex flex-col w-full max-w-md py-24 mx-auto stretch">
      {messages.map(m => (
        <div key={m.id} className="whitespace-pre-wrap">
          {m.role === 'user' ? 'User: ' : 'AI: '}
          {m.parts.map(part => {
            if (part.type === 'text') {
              return part.text;
            }
          })}
          {/* Render usage via metadata */}
          {m.metadata?.totalUsage && (
            <div>Total usage: {m.metadata?.totalUsage.totalTokens} tokens</div>
          )}
        </div>
      ))}
    </div>
  );
}
```

还可以通过 `useChat` 的 `onFinish` 回调访问元数据：

```tsx title="AI SDK 5.0 - onFinish"
'use client';

import { useChat } from '@ai-sdk/react';
import type { MyUIMessage } from './api/chat/route';
import { DefaultChatTransport } from 'ai';

export default function Chat() {
  // Use custom message type defined on the server (optional for type-safety)
  const { messages } = useChat<MyUIMessage>({
    transport: new DefaultChatTransport({
      api: '/api/chat',
    }),
    onFinish: ({ message }) => {
      // Access message metadata via onFinish callback
      console.log(message.metadata?.totalUsage);
    },
  });
}
```

#### 请求体准备：experimental_prepareRequestBody → prepareSendMessagesRequest {#request-body-preparation-experimental_preparerequestbody--preparesendmessagesrequest}

`experimental_prepareRequestBody` 选项已被传输层配置中的 `prepareSendMessagesRequest` 取代。

```tsx title="AI SDK 4.0"
import { useChat } from '@ai-sdk/react';

const { messages } = useChat({
  api: '/api/chat',
  // Only send the last message to the server:
  experimental_prepareRequestBody({ messages, id }) {
    return { message: messages[messages.length - 1], id };
  },
});
```

```tsx title="AI SDK 5.0"
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';

const { messages } = useChat({
  transport: new DefaultChatTransport({
    api: '/api/chat',
    // Only send the last message to the server:
    prepareSendMessagesRequest({ messages, id }) {
      return { body: { message: messages[messages.length - 1], id } };
    },
  }),
});
```

### `@ai-sdk/vue` 的变化 {#ai-sdkvue-changes}

Vue.js 集成已完全重构，用 `Chat` 类取代了 `useChat` 组合式函数。

#### Chat 类取代 useChat {#usechat-replaced-with-chat-class}

```typescript title="@ai-sdk/vue v1"
<script setup>
import { useChat } from '@ai-sdk/vue';

const { messages, input, handleSubmit } = useChat({
  api: '/api/chat',
});
</script>
```

```typescript title="@ai-sdk/vue v2"
<script setup>
import { Chat } from '@ai-sdk/vue';
import { DefaultChatTransport } from 'ai';
import { ref } from 'vue';

const input = ref('');
const chat = new Chat({
  transport: new DefaultChatTransport({ api: '/api/chat' }),
});

const handleSubmit = (e: Event) => {
  e.preventDefault();
  chat.sendMessage({ text: input.value });
  input.value = '';
};
</script>
```

#### 消息结构的变化 {#message-structure-changes}

消息现在使用 `parts` 数组取代 `content` 字符串。

```typescript title="@ai-sdk/vue v1"
<template>
  <div v-for="message in messages" :key="message.id">
    <div>{{ message.role }}: {{ message.content }}</div>
  </div>
</template>
```

```typescript title="@ai-sdk/vue v2"
<template>
  <div v-for="message in chat.messages" :key="message.id">
    <div>{{ message.role }}:</div>
    <div v-for="part in message.parts" :key="part.type">
      <span v-if="part.type === 'text'">{{ part.text }}</span>
    </div>
  </div>
</template>
```

### `@ai-sdk/svelte` 的变化 {#ai-sdksvelte-changes}

Svelte 集成也已更新，使用新的构造函数模式和只读属性。

#### 构造函数 API 的变化 {#constructor-api-changes}

```js title="@ai-sdk/svelte v1"
import { Chat } from '@ai-sdk/svelte';

const chatInstance = Chat({
  api: '/api/chat',
});
```

```js title="@ai-sdk/svelte v2"
import { Chat } from '@ai-sdk/svelte';
import { DefaultChatTransport } from 'ai';

const chatInstance = Chat(() => ({
  transport: new DefaultChatTransport({ api: '/api/chat' }),
}));
```

##### 属性改为只读 {#properties-made-readonly}

属性现在为只读，必须通过 setter 方法更新。

```js title="@ai-sdk/svelte v1"
// Direct property mutation was allowed
chatInstance.messages = [...chatInstance.messages, newMessage];
```

```js title="@ai-sdk/svelte v2"
// Must use setter methods
chatInstance.setMessages([...chatInstance.messages, newMessage]);
```

##### 移除托管输入 {#removed-managed-input}

与 React 和 Vue 一样，Svelte 集成也移除了输入管理。

```js title="@ai-sdk/svelte v1"
// Input was managed internally
const { messages, input, handleSubmit } = chatInstance;
```

```js title="@ai-sdk/svelte v2"
// Must manage input state manually
let input = '';
const { messages, sendMessage } = chatInstance;

const handleSubmit = () => {
  sendMessage({ text: input });
  input = '';
};
```

#### 移除 `@ai-sdk/ui-utils` 包 {#ai-sdkui-utils-package-removal}

`@ai-sdk/ui-utils` 包已移除，原有导出移至主要的 `ai` 包。

```tsx title="AI SDK 4.0"
import { getTextFromDataUrl } from '@ai-sdk/ui-utils';
```

```tsx title="AI SDK 5.0"
import { getTextFromDataUrl } from 'ai';
```

**注意：** `processDataStream` 已在 v5.0 中彻底移除。处理 UI 消息流时，请改用 `readUIMessageStream`；在多数使用场景中，可使用配置能力更强的 Chat/useChat API。

### useCompletion 的变化 {#usecompletion-changes}

`useCompletion` Hook 已移除 `data` 属性。

```tsx title="AI SDK 4.0"
const {
  completion,
  handleSubmit,
  data, // No longer available
} = useCompletion();
```

```tsx title="AI SDK 5.0"
const {
  completion,
  handleSubmit,
  // data property removed entirely
} = useCompletion();
```

### 移除 useAssistant {#useassistant-removal}

`useAssistant` Hook 已移除。

```tsx title="AI SDK 4.0"
import { useAssistant } from '@ai-sdk/react';
```

```tsx title="AI SDK 5.0"
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';

function Chat() {
  const { messages, sendMessage } = useChat({
    transport: new DefaultChatTransport({
      api: '/api/chat',
    }),
  });

  // ...
}
```

`useAssistant` Hook 专用于 OpenAI Assistants API。OpenAI 已弃用该 API，改用 Responses API。按照上面的示例为路由配置 `useChat`，随后从路由返回 UI 消息流：

```tsx title="app/api/chat/route.ts"
import { openai } from '@ai-sdk/openai';
import { convertToModelMessages, streamText, type UIMessage } from 'ai';

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: openai.responses('gpt-4o-mini'),
    prompt: convertToModelMessages(messages),
  });

  return result.toUIMessageStreamResponse();
}
```

有关持久化对话状态和内置工具，参见 [OpenAI Responses API 指南](https://ai-sdk.dev/cookbook/guides/openai-responses)。

如果需要将 `useChat` 连接到其他后端，参见[传输层文档](/zh-doc-ai-sdk/docs/ai-sdk-ui/transport/)和[流协议](/zh-doc-ai-sdk/docs/ai-sdk-ui/stream-protocol/)。迁移现有 OpenAI Assistants 数据和 API 调用，请参见 OpenAI 的 [Assistants 迁移指南](https://platform.openai.com/docs/assistants/migration)。

#### 附件 → 文件片段 {#attachments--file-parts}

`experimental_attachments` 属性已被 parts 数组取代。

```tsx title="AI SDK 4.0"
{
  messages.map(message => (
    <div className="flex flex-col gap-2">
      {message.content}

      <div className="flex flex-row gap-2">
        {message.experimental_attachments?.map((attachment, index) =>
          attachment.contentType?.includes('image/') ? (
            <img src={attachment.url} alt={attachment.name} />
          ) : attachment.contentType?.includes('text/') ? (
            <div className="w-32 h-24 p-2 overflow-hidden text-xs border rounded-md ellipsis text-zinc-500">
              {getTextFromDataUrl(attachment.url)}
            </div>
          ) : null,
        )}
      </div>
    </div>
  ));
}
```

```tsx title="AI SDK 5.0"
{
  messages.map(message => (
    <div>
      {message.parts.map((part, index) => {
        if (part.type === 'text') {
          return <div key={index}>{part.text}</div>;
        }

        if (part.type === 'file' && part.mediaType?.startsWith('image/')) {
          return (
            <div key={index}>
              <img src={part.url} />
            </div>
          );
        }
      })}
    </div>
  ));
}
```

某些模型不支持将文本文件（text/plain、text/markdown、text/csv 等）作为文件片段。对于文本文件，可以改为读取内容并作为文本片段发送：

```tsx
// Instead of this:
{ type: 'file', data: buffer, mediaType: 'text/plain' }

// Do this:
{ type: 'text', text: buffer.toString('utf-8') }
```

### 嵌入的变化 {#embedding-changes}

#### 嵌入的供应商选项 {#provider-options-for-embeddings}

嵌入模型设置现在使用供应商选项而非模型参数。

```tsx title="AI SDK 4.0"
const { embedding } = await embed({
  model: openai('text-embedding-3-small', {
    dimensions: 10,
  }),
});
```

```tsx title="AI SDK 5.0"
const { embedding } = await embed({
  model: openai('text-embedding-3-small'),
  providerOptions: {
    openai: {
      dimensions: 10,
    },
  },
});
```

#### Raw Response → Response {#raw-response--response}

`rawResponse` 属性已重命名为 `response`。

```tsx title="AI SDK 4.0"
const { rawResponse } = await embed(/* */);
```

```tsx title="AI SDK 5.0"
const { response } = await embed(/* */);
```

#### embedMany 中的并行请求 {#parallel-requests-in-embedmany}

`embedMany` 现在会并行发起请求，并提供可配置的 `maxParallelCalls` 选项。

```tsx title="AI SDK 5.0"
const { embeddings, usage } = await embedMany({
  maxParallelCalls: 2, // Limit parallel requests
  model: 'openai/text-embedding-3-small',
  values: [
    'sunny day at the beach',
    'rainy afternoon in the city',
    'snowy night in the mountains',
  ],
});
```

#### LangChain 适配器移至 `@ai-sdk/langchain` {#langchain-adapter-moved-to-ai-sdklangchain}

`LangChainAdapter` 已移至 `@ai-sdk/langchain`，API 也已更新为使用 UI 消息流。

```tsx title="AI SDK 4.0"
import { LangChainAdapter } from 'ai';

const response = LangChainAdapter.toDataStreamResponse(stream);
```

```tsx title="AI SDK 5.0"
import { toUIMessageStream } from '@ai-sdk/langchain';
import { createUIMessageStreamResponse } from 'ai';

const response = createUIMessageStreamResponse({
  stream: toUIMessageStream(stream),
});
```

别忘了安装新包：`npm install @ai-sdk/langchain`。

#### LlamaIndex 适配器移至 `@ai-sdk/llamaindex` {#llamaindex-adapter-moved-to-ai-sdkllamaindex}

`LlamaIndexAdapter` 已提取到独立的 `@ai-sdk/llamaindex` 包中，并遵循同样的 UI 消息流模式。

```tsx title="AI SDK 4.0"
import { LlamaIndexAdapter } from 'ai';

const response = LlamaIndexAdapter.toDataStreamResponse(stream);
```

```tsx title="AI SDK 5.0"
import { toUIMessageStream } from '@ai-sdk/llamaindex';
import { createUIMessageStreamResponse } from 'ai';

const response = createUIMessageStreamResponse({
  stream: toUIMessageStream(stream),
});
```

别忘了安装新包：`npm install @ai-sdk/llamaindex`。

## 流式传输架构 {#streaming-architecture}

v5 完全重新设计了流式传输架构，以更好地区分内容、并发传输多个片段，并改善实时用户体验。

### 流协议的变化 {#stream-protocol-changes}

#### 流协议：单个数据块 → Start/Delta/End 模式 {#stream-protocol-single-chunks--startdeltaend-pattern}

基本的流式传输模式从单个数据块改为三个阶段的模式，并为每个内容块提供唯一 ID。

```tsx title="AI SDK 4.0"
for await (const chunk of result.fullStream) {
  switch (chunk.type) {
    case 'text-delta': {
      process.stdout.write(chunk.textDelta);
      break;
    }
  }
}
```

```tsx title="AI SDK 5.0"
for await (const chunk of result.fullStream) {
  switch (chunk.type) {
    case 'text-start': {
      // New: Initialize a text block with unique ID
      console.log(`Starting text block: ${chunk.id}`);
      break;
    }
    case 'text-delta': {
      // Changed: Now includes ID and uses 'delta' property
      process.stdout.write(chunk.delta); // Changed from 'textDelta'
      break;
    }
    case 'text-end': {
      // New: Finalize the text block
      console.log(`Completed text block: ${chunk.id}`);
      break;
    }
  }
}
```

#### 推理流式传输模式 {#reasoning-streaming-pattern}

推理内容现在也遵循相同的 start/delta/end 模式：

```tsx title="AI SDK 4.0"
for await (const chunk of result.fullStream) {
  switch (chunk.type) {
    case 'reasoning': {
      // Single chunk with full reasoning text
      console.log('Reasoning:', chunk.text);
      break;
    }
  }
}
```

```tsx title="AI SDK 5.0"
for await (const chunk of result.fullStream) {
  switch (chunk.type) {
    case 'reasoning-start': {
      console.log(`Starting reasoning block: ${chunk.id}`);
      break;
    }
    case 'reasoning-delta': {
      process.stdout.write(chunk.delta);
      break;
    }
    case 'reasoning-end': {
      console.log(`Completed reasoning block: ${chunk.id}`);
      break;
    }
  }
}
```

#### 工具输入流式传输 {#tool-input-streaming}

现在可以在工具输入生成时同步进行流式传输：

```tsx title="AI SDK 5.0"
for await (const chunk of result.fullStream) {
  switch (chunk.type) {
    case 'tool-input-start': {
      console.log(`Starting tool input for ${chunk.toolName}: ${chunk.id}`);
      break;
    }
    case 'tool-input-delta': {
      // Stream the JSON input as it's being generated
      process.stdout.write(chunk.delta);
      break;
    }
    case 'tool-input-end': {
      console.log(`Completed tool input: ${chunk.id}`);
      break;
    }
    case 'tool-call': {
      // Final tool call with complete input
      console.log('Tool call:', chunk.toolName, chunk.input);
      break;
    }
  }
}
```

#### onChunk 回调的变化 {#onchunk-callback-changes}

`onChunk` 回调现在接收带有 ID 并采用 start/delta/end 模式的新流数据块类型。

```tsx title="AI SDK 4.0"
const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Write a story',
  onChunk({ chunk }) {
    switch (chunk.type) {
      case 'text-delta': {
        // Single property with text content
        console.log('Text delta:', chunk.textDelta);
        break;
      }
    }
  },
});
```

```tsx title="AI SDK 5.0"
const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Write a story',
  onChunk({ chunk }) {
    switch (chunk.type) {
      case 'text-delta': {
        // Text chunks now use single 'text' type
        console.log('Text chunk:', chunk.text);
        break;
      }
      case 'reasoning': {
        // Reasoning chunks use single 'reasoning' type
        console.log('Reasoning chunk:', chunk.text);
        break;
      }
      case 'source': {
        console.log('Source chunk:', chunk);
        break;
      }
      case 'tool-call': {
        console.log('Tool call:', chunk.toolName, chunk.input);
        break;
      }
      case 'tool-input-start': {
        console.log(
          `Tool input started for ${chunk.toolName}:`,
          chunk.toolCallId,
        );
        break;
      }
      case 'tool-input-delta': {
        console.log(`Tool input delta for ${chunk.toolCallId}:`, chunk.delta);
        break;
      }
      case 'tool-result': {
        console.log('Tool result:', chunk.output);
        break;
      }
      case 'raw': {
        console.log('Raw chunk:', chunk);
        break;
      }
    }
  },
});
```

#### 文件流片段结构调整 {#file-stream-parts-restructure}

流中的文件片段已扁平化。

```tsx title="AI SDK 4.0"
for await (const chunk of result.fullStream) {
  switch (chunk.type) {
    case 'file': {
      console.log('Media type:', chunk.file.mediaType);
      console.log('File data:', chunk.file.data);
      break;
    }
  }
}
```

```tsx title="AI SDK 5.0"
for await (const chunk of result.fullStream) {
  switch (chunk.type) {
    case 'file': {
      console.log('Media type:', chunk.mediaType);
      console.log('File data:', chunk.data);
      break;
    }
  }
}
```

#### 来源流片段结构调整 {#source-stream-parts-restructure}

来源流片段已扁平化。

```tsx title="AI SDK 4.0"
for await (const part of result.fullStream) {
  if (part.type === 'source' && part.source.sourceType === 'url') {
    console.log('ID:', part.source.id);
    console.log('Title:', part.source.title);
    console.log('URL:', part.source.url);
  }
}
```

```tsx title="AI SDK 5.0"
for await (const part of result.fullStream) {
  if (part.type === 'source' && part.sourceType === 'url') {
    console.log('ID:', part.id);
    console.log('Title:', part.title);
    console.log('URL:', part.url);
  }
}
```

#### 完成事件的变化 {#finish-event-changes}

为保持一致，流完成事件已重命名。

```tsx title="AI SDK 4.0"
for await (const part of result.fullStream) {
  switch (part.type) {
    case 'step-finish': {
      console.log('Step finished:', part.finishReason);
      break;
    }
    case 'finish': {
      console.log('Usage:', part.usage);
      break;
    }
  }
}
```

```tsx title="AI SDK 5.0"
for await (const part of result.fullStream) {
  switch (part.type) {
    case 'finish-step': {
      // Renamed from 'step-finish'
      console.log('Step finished:', part.finishReason);
      break;
    }
    case 'finish': {
      console.log('Total Usage:', part.totalUsage); // Changed from 'usage'
      break;
    }
  }
}
```

### 流协议的变化 {#stream-protocol-changes-1}

#### 专有协议 → Server-Sent Events {#proprietary-protocol---server-sent-events}

数据流协议已更新为使用 Server-Sent Events（SSE）。

```tsx title="AI SDK 4.0"
import { createDataStream, formatDataStreamPart } from 'ai';

const dataStream = createDataStream({
  execute: writer => {
    writer.writeData('initialized call');
    writer.write(formatDataStreamPart('text', 'Hello'));
    writer.writeSource({
      type: 'source',
      sourceType: 'url',
      id: 'source-1',
      url: 'https://example.com',
      title: 'Example Source',
    });
  },
});
```

```tsx title="AI SDK 5.0"
import { createUIMessageStream } from 'ai';

const stream = createUIMessageStream({
  execute: ({ writer }) => {
    writer.write({ type: 'data', value: ['initialized call'] });
    writer.write({ type: 'text', value: 'Hello' });
    writer.write({
      type: 'source-url',
      value: {
        type: 'source',
        id: 'source-1',
        url: 'https://example.com',
        title: 'Example Source',
      },
    });
  },
});
```

#### 数据流响应辅助函数重命名 {#data-stream-response-helper-functions-renamed}

流式传输 API 已完全重构，从数据流过渡为 UI 消息流。

```tsx title="AI SDK 4.0"
// Express/Node.js servers
app.post('/stream', async (req, res) => {
  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    prompt: 'Generate content',
  });

  result.pipeDataStreamToResponse(res);
});

// Next.js API routes
const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Generate content',
});

return result.toDataStreamResponse();
```

```tsx title="AI SDK 5.0"
// Express/Node.js servers
app.post('/stream', async (req, res) => {
  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    prompt: 'Generate content',
  });

  result.pipeUIMessageStreamToResponse(res);
});

// Next.js API routes
const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Generate content',
});

return result.toUIMessageStreamResponse();
```

#### 流转换函数重命名 {#stream-transform-function-renaming}

为保持一致，各种流相关函数已重命名。

```tsx title="AI SDK 4.0"
import { DataStreamToSSETransformStream } from 'ai';
```

```tsx title="AI SDK 5.0"
import { JsonToSseTransformStream } from 'ai';
```

#### 错误处理：getErrorMessage → onError {#error-handling-geterrormessage--onerror}

`toDataStreamResponse` 中的 `getErrorMessage` 选项已被 `toUIMessageStreamResponse` 中的 `onError` 取代，以更灵活地控制向客户端转发错误。

默认情况下，错误消息**不会**发送给客户端，以防泄露敏感信息。`onError` 回调允许显式控制向客户端转发哪些错误信息。

```tsx title="AI SDK 4.0"
return result.toDataStreamResponse({
  getErrorMessage: error => {
    // Return sanitized error data to send to client
    // Only return what you want the client to see!
    return {
      errorCode: 'STREAM_ERROR',
      message: 'An error occurred while processing your request',
      // In production, avoid sending error.message directly to prevent information leakage
    };
  },
});
```

```tsx title="AI SDK 5.0"
return result.toUIMessageStreamResponse({
  onError: error => {
    // Return sanitized error data to send to client
    // Only return what you want the client to see!
    return {
      errorCode: 'STREAM_ERROR',
      message: 'An error occurred while processing your request',
      // In production, avoid sending error.message directly to prevent information leakage
    };
  },
});
```

### 工具函数的变化 {#utility-changes}

#### ID 生成的变化 {#id-generation-changes}

`createIdGenerator()` 函数现在要求提供 `size` 参数。

```tsx title="AI SDK 4.0"
const generator = createIdGenerator({ prefix: 'msg' });
const id = generator(16); // Custom size at call time
```

```tsx title="AI SDK 5.0"
const generator = createIdGenerator({ prefix: 'msg', size: 16 });
const id = generator(); // Fixed size from creation
```

#### IDGenerator → IdGenerator {#idgenerator--idgenerator}

类型名称已更新。

```tsx title="AI SDK 4.0"
import { IDGenerator } from 'ai';
```

```tsx title="AI SDK 5.0"
import { IdGenerator } from 'ai';
```

### 供应商接口的变化 {#provider-interface-changes}

#### Language Model V2 导入 {#language-model-v2-import}

`LanguageModelV3` 现在必须从 `@ai-sdk/provider` 导入。

```tsx title="AI SDK 4.0"
import { LanguageModelV3 } from 'ai';
```

```tsx title="AI SDK 5.0"
import { LanguageModelV3 } from '@ai-sdk/provider';
```

#### 中间件重命名 {#middleware-rename}

`LanguageModelV1Middleware` 已重命名并移动。

```tsx title="AI SDK 4.0"
import { LanguageModelV1Middleware } from 'ai';
```

```tsx title="AI SDK 5.0"
import { LanguageModelV3Middleware } from '@ai-sdk/provider';
```

#### Token 用量属性 {#usage-token-properties}

为保持一致，Token 用量属性已重命名。

```tsx title="AI SDK 4.0"
// In language model implementations
{
  usage: {
    promptTokens: 10,
    completionTokens: 20
  }
}
```

```tsx title="AI SDK 5.0"
// In language model implementations
{
  usage: {
    inputTokens: 10,
    outputTokens: 20,
    totalTokens: 30 // Now required
  }
}
```

#### 流片段类型的变化 {#stream-part-type-changes}

`LanguageModelV3StreamPart` 类型已扩展，以支持包含 start/delta/end 模式及 ID 的新流架构。

```tsx title="AI SDK 4.0"
// V4: Simple stream parts
type LanguageModelV3StreamPart =
  | { type: 'text-delta'; textDelta: string }
  | { type: 'reasoning'; text: string }
  | { type: 'tool-call'; toolCallId: string; toolName: string; input: string };
```

```tsx title="AI SDK 5.0"
// V5: Enhanced stream parts with IDs and lifecycle events
type LanguageModelV3StreamPart =
  // Text blocks with start/delta/end pattern
  | {
      type: 'text-start';
      id: string;
      providerMetadata?: SharedV2ProviderMetadata;
    }
  | {
      type: 'text-delta';
      id: string;
      delta: string;
      providerMetadata?: SharedV2ProviderMetadata;
    }
  | {
      type: 'text-end';
      id: string;
      providerMetadata?: SharedV2ProviderMetadata;
    }

  // Reasoning blocks with start/delta/end pattern
  | {
      type: 'reasoning-start';
      id: string;
      providerMetadata?: SharedV2ProviderMetadata;
    }
  | {
      type: 'reasoning-delta';
      id: string;
      delta: string;
      providerMetadata?: SharedV2ProviderMetadata;
    }
  | {
      type: 'reasoning-end';
      id: string;
      providerMetadata?: SharedV2ProviderMetadata;
    }

  // Tool input streaming
  | {
      type: 'tool-input-start';
      id: string;
      toolName: string;
      providerMetadata?: SharedV2ProviderMetadata;
    }
  | {
      type: 'tool-input-delta';
      id: string;
      delta: string;
      providerMetadata?: SharedV2ProviderMetadata;
    }
  | {
      type: 'tool-input-end';
      id: string;
      providerMetadata?: SharedV2ProviderMetadata;
    }

  // Enhanced tool calls
  | {
      type: 'tool-call';
      toolCallId: string;
      toolName: string;
      input: string;
      providerMetadata?: SharedV2ProviderMetadata;
    }

  // Stream lifecycle events
  | { type: 'stream-start'; warnings: Array<SharedV3Warning> }
  | {
      type: 'finish';
      usage: LanguageModelV3Usage;
      finishReason: LanguageModelV3FinishReason;
      providerMetadata?: SharedV2ProviderMetadata;
    };
```

#### Raw Response → Response {#raw-response--response-1}

供应商响应对象已更新。

```tsx title="AI SDK 4.0"
// In language model implementations
{
  rawResponse: {
    /* ... */
  }
}
```

```tsx title="AI SDK 5.0"
// In language model implementations
{
  response: {
    /* ... */
  }
}
```

#### `wrapLanguageModel` 已稳定 {#wraplanguagemodel-now-stable}

```tsx title="AI SDK 4.0"
import { experimental_wrapLanguageModel } from 'ai';
```

```tsx title="AI SDK 5.0"
import { wrapLanguageModel } from 'ai';
```

#### `activeTools` 不再是实验性功能 {#activetools-no-longer-experimental}

```tsx title="AI SDK 4.0"
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  messages,
  tools: { weatherTool, locationTool },
  experimental_activeTools: ['weatherTool'],
});
```

```tsx title="AI SDK 5.0"
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  messages,
  tools: { weatherTool, locationTool },
  activeTools: ['weatherTool'], // No longer experimental
});
```

#### `prepareStep` 不再是实验性功能 {#preparestep-no-longer-experimental}

`experimental_prepareStep` 选项已升为稳定功能，不再需要实验性前缀。

```tsx title="AI SDK 4.0"
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  messages,
  tools: { weatherTool, locationTool },
  experimental_prepareStep: ({ steps, stepNumber, model }) => {
    console.log('Preparing step:', stepNumber);
    return {
      activeTools: ['weatherTool'],
      system: 'Be helpful and concise.',
    };
  },
});
```

```tsx title="AI SDK 5.0"
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  messages,
  tools: { weatherTool, locationTool },
  prepareStep: ({ steps, stepNumber, model }) => {
    console.log('Preparing step:', stepNumber);
    return {
      activeTools: ['weatherTool'],
      system: 'Be helpful and concise.',
      // Can also configure toolChoice, model, etc.
    };
  },
});
```

`prepareStep` 函数接收 `{ steps, stepNumber, model }`，可以返回：

- `model`：当前步骤使用的不同模型
- `activeTools`：哪些工具可用
- `toolChoice`：工具选择策略
- `system`：当前步骤的系统消息
- `undefined`：使用默认设置

### 移除默认 Temperature 值 {#temperature-default-removal}

Temperature 不再默认设置为 `0`。

```tsx title="AI SDK 4.0"
await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Write a creative story',
  // Implicitly temperature: 0
});
```

```tsx title="AI SDK 5.0"
await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Write a creative story',
  temperature: 0, // Must explicitly set
});
```

## 消息持久化的变化 {#message-persistence-changes}

如果已经将消息持久化到数据库中，参见[数据迁移指南](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-5-0-data/)，获取如何将已存储的消息数据迁移至 v5 格式的完整指导。

在 v4 中，通常会在 `streamText` 的 `onFinish` 回调中使用 `appendResponseMessages` 或 `appendClientMessage` 等辅助函数来格式化消息：

```tsx title="AI SDK 4.0"
import {
  streamText,
  convertToModelMessages,
  appendClientMessage,
  appendResponseMessages,
} from 'ai';

const updatedMessages = appendClientMessage({
  messages,
  message: lastUserMessage,
});

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  messages: updatedMessages,
  experimental_generateMessageId: () => generateId(), // ID generation on streamText
  onFinish: async ({ responseMessages, usage }) => {
    // Use helper functions to format messages
    const finalMessages = appendResponseMessages({
      messages: updatedMessages,
      responseMessages,
    });

    // Save formatted messages to database
    await saveMessages(finalMessages);
  },
});
```

在 v5 中，现在通过 `toUIMessageStreamResponse` 方法处理消息持久化，该方法会自动将响应消息格式化为 `UIMessage` 格式：

```tsx title="AI SDK 5.0"
import { streamText, convertToModelMessages, UIMessage } from 'ai';

const messages: UIMessage[] = [
  // Your existing messages in UIMessage format
];

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  messages: convertToModelMessages(messages),
  // experimental_generateMessageId removed from here
});

return result.toUIMessageStreamResponse({
  originalMessages: messages, // IMPORTANT: Required to prevent duplicate messages
  generateMessageId: () => generateId(), // IMPORTANT: Required for proper message ID generation
  onFinish: ({ messages, responseMessage }) => {
    // messages contains all messages (original + response) in UIMessage format
    saveChat({ chatId, messages });

    // responseMessage contains just the generated message in UIMessage format
    saveMessage({ chatId, message: responseMessage });
  },
});
```

**重要：** 使用 `toUIMessageStreamResponse` 时，应始终提供 `originalMessages` 和 `generateMessageId` 两个参数。如果不提供，UI 中可能出现重复或反复出现的助手消息。更多详细信息参见[故障排查：重复的助手消息](/zh-doc-ai-sdk/docs/troubleshooting/repeated-assistant-messages/)。

### 消息 ID 生成 {#message-id-generation}

`experimental_generateMessageId` 选项已从 `streamText` 配置移至 `toUIMessageStreamResponse`，因为它针对的是 `UIMessage` 而非 `ModelMessage`。

```tsx title="AI SDK 4.0"
const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  messages,
  experimental_generateMessageId: () => generateId(),
});
```

```tsx title="AI SDK 5.0"
const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  messages: convertToModelMessages(messages),
});

return result.toUIMessageStreamResponse({
  generateMessageId: () => generateId(), // No longer experimental
  // ...
});
```

有关消息 ID 和持久化的详细信息，参见[聊天机器人消息持久化指南](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-message-persistence/#message-ids)。

### 使用 createUIMessageStream {#using-createuimessagestream}

对于更复杂的场景，尤其是需要使用数据片段时，可以使用 `createUIMessageStream`：

```tsx title="AI SDK 5.0 - Advanced"
import {
  createUIMessageStream,
  createUIMessageStreamResponse,
  streamText,
  convertToModelMessages,
  UIMessage,
} from 'ai';

const stream = createUIMessageStream({
  originalMessages: messages,
  generateId: generateId, // Required for proper message ID generation
  execute: ({ writer }) => {
    // Write custom data parts
    writer.write({
      type: 'data',
      data: { status: 'processing', timestamp: Date.now() },
    });

    // Stream the AI response
    const result = streamText({
      model: "anthropic/claude-sonnet-5.5",
      messages: convertToModelMessages(messages),
    });

    writer.merge(result.toUIMessageStream());
  },
  onFinish: ({ messages }) => {
    // messages contains all messages (original + response + data parts) in UIMessage format
    saveChat({ chatId, messages });
  },
});

return createUIMessageStreamResponse({ stream });
```

## 供应商和模型的变化 {#provider--model-changes}

### OpenAI {#openai}

#### 默认供应商实例使用 Responses API {#default-provider-instance-uses-responses-api}

在 AI SDK 5 中，默认 OpenAI 供应商实例使用 Responses API，而 AI SDK 4 使用 Chat Completions API。Chat Completions API 仍受到完整支持，可以通过 `openai.chat(...)` 使用它。

```tsx title="AI SDK 4.0"
import { openai } from '@ai-sdk/openai';

const defaultModel = openai('gpt-4.1-mini'); // Chat Completions API
```

```tsx title="AI SDK 5.0"
import { openai } from '@ai-sdk/openai';

const defaultModel = openai('gpt-4.1-mini'); // Responses API

// Specify a specific API when needed:
const chatCompletionsModel = openai.chat('gpt-4.1-mini');
const responsesModel = openai.responses('gpt-4.1-mini');
```

Responses API 和 Chat Completions API 具有不同的行为和默认值。如果依赖 Chat Completions API，请将模型实例切换为 `openai.chat(...)`，并检查配置。

#### Responses API 的严格 Schema（strictSchemas） {#strict-schemas-strictschemas-with-responses-api}

在 AI SDK 4.0 中，可以在 Responses 模型上设置 `strictSchemas` 选项（默认值为 `true`）。AI SDK 5.0 中，该选项已重命名为 `strictJsonSchema`，且现在默认为 `false`。

```tsx title="AI SDK 4.0"
import { z } from 'zod';
import { generateObject } from 'ai';
import { openai, type OpenAIResponsesProviderOptions } from '@ai-sdk/openai';

const result = await generateObject({
  model: openai.responses('gpt-4.1'),
  schema: z.object({
    // ...
  }),
  providerOptions: {
    openai: {
      strictSchemas: true, // default behavior in AI SDK 4
    } satisfies OpenAIResponsesProviderOptions,
  },
});
```

```tsx title="AI SDK 5.0"
import { z } from 'zod';
import { generateObject } from 'ai';
import { openai, type OpenAIResponsesProviderOptions } from '@ai-sdk/openai';

const result = await generateObject({
  model: openai('gpt-4.1-2024'), // uses Responses API
  schema: z.object({
    // ...
  }),
  providerOptions: {
    openai: {
      strictJsonSchema: true, // defaults to false, opt back in to the AI SDK 4 strict behavior
    } satisfies OpenAIResponsesProviderOptions,
  },
});
```

如果调用 `openai.chat(...)` 直接使用 Chat Completions API，可以使用 `OpenAIChatLanguageModelOptions` 为其标注类型。AI SDK 5 也在那里添加了同样的 `strictJsonSchema` 选项。

#### 结构化输出 {#structured-outputs}

`structuredOutputs` 选项现在通过供应商选项配置，而非作为模型实例上的设置。

```tsx title="AI SDK 4.0"
import { z } from 'zod';
import { generateObject } from 'ai';
import { openai } from '@ai-sdk/openai';

const result = await generateObject({
  model: openai('gpt-4.1', { structuredOutputs: true }), // use Chat Completions API
  schema: z.object({ name: z.string() }),
});
```

```tsx title="AI SDK 5.0 (Chat Completions API)"
import { z } from 'zod';
import { generateObject } from 'ai';
import { openai, type OpenAIChatLanguageModelOptions } from '@ai-sdk/openai';

const result = await generateObject({
  model: openai.chat('gpt-4.1'), // use Chat Completions API
  schema: z.object({ name: z.string() }),
  providerOptions: {
    openai: {
      structuredOutputs: true,
    } satisfies OpenAIChatLanguageModelOptions,
  },
});
```

#### 移除 compatibility 选项 {#compatibility-option-removal}

`compatibility` 选项已移除；严格兼容模式现在是默认模式。

```tsx title="AI SDK 4.0"
const openai = createOpenAI({
  compatibility: 'strict',
});
```

```tsx title="AI SDK 5.0"
const openai = createOpenAI({
  // strict compatibility is now the default
});
```

#### 移除旧版函数调用选项 {#legacy-function-calls-removal}

`useLegacyFunctionCalls` 选项已移除。

```tsx title="AI SDK 4.0"
const result = streamText({
  model: openai('gpt-4.1', { useLegacyFunctionCalls: true }),
});
```

```tsx title="AI SDK 5.0"
const result = streamText({
  model: openai('gpt-4.1'),
});
```

#### 模拟流式传输 {#simulate-streaming}

`simulateStreaming` 模型选项已被中间件取代。

```tsx title="AI SDK 4.0"
const result = generateText({
  model: openai('gpt-4.1', { simulateStreaming: true }),
  prompt: 'Hello, world!',
});
```

```tsx title="AI SDK 5.0"
import { simulateStreamingMiddleware, wrapLanguageModel } from 'ai';

const model = wrapLanguageModel({
  model: openai('gpt-4.1'),
  middleware: simulateStreamingMiddleware(),
});

const result = generateText({
  model,
  prompt: 'Hello, world!',
});
```

### Google {#google}

#### Search Grounding 变为供应商定义的工具 {#search-grounding-is-now-a-provider-defined-tool}

Search Grounding 现在称为 “Google Search”，并成为供应商定义的工具。

```tsx title="AI SDK 4.0"
const { text, providerMetadata } = await generateText({
  model: google('gemini-1.5-pro', {
    useSearchGrounding: true,
  }),
  prompt: 'List the top 5 San Francisco news from the past week.',
});
```

```tsx title="AI SDK 5.0"
import { google } from '@ai-sdk/google';
const { text, sources, providerMetadata } = await generateText({
  model: google('gemini-1.5-pro'),
  prompt:
    'List the top 5 San Francisco news from the past week.'
  tools: {
    google_search: google.tools.googleSearch({}),
  },
});
```

### Amazon Bedrock {#amazon-bedrock}

#### 下划线命名 → 驼峰命名 {#snake-case--camel-case}

供应商选项已更新为 camelCase 命名。

```tsx title="AI SDK 4.0"
const result = await generateText({
  model: bedrock('amazon.titan-tg1-large'),
  prompt: 'Hello, world!',
  providerOptions: {
    bedrock: {
      reasoning_config: {
        /* ... */
      },
    },
  },
});
```

```tsx title="AI SDK 5.0"
const result = await generateText({
  model: bedrock('amazon.titan-tg1-large'),
  prompt: 'Hello, world!',
  providerOptions: {
    bedrock: {
      reasoningConfig: {
        /* ... */
      },
    },
  },
});
```

### Provider-Utils 的变化 {#provider-utils-changes}

已弃用的 `CoreTool*` 类型已移除。

```tsx title="AI SDK 4.0"
import {
  CoreToolCall,
  CoreToolResult,
  CoreToolResultUnion,
  CoreToolCallUnion,
  CoreToolChoice,
} from '@ai-sdk/provider-utils';
```

```tsx title="AI SDK 5.0"
import {
  ToolCall,
  ToolResult,
  TypedToolResult,
  TypedToolCall,
  ToolChoice,
} from '@ai-sdk/provider-utils';
```

## 故障排查 {#troubleshooting}

### 使用 Zod 时的 TypeScript 性能问题 {#typescript-performance-issues-with-zod}

如果在 AI SDK 5.0 中使用 Zod 时遇到 TypeScript 服务崩溃、类型检查缓慢，或 “Type instantiation is excessively deep and possibly infinite”（类型实例化过深、可能无限递归）之类的错误：

1. **首先，确保使用 Zod 4.1.8 或更高版本**：该版本包含对导致 TypeScript 性能问题的模块解析问题的修复。

2. 如果问题仍然存在，将 `tsconfig.json` 更新为使用 `moduleResolution: "nodenext"`：

```json
{
  "compilerOptions": {
    "moduleResolution": "nodenext"
    // ... other options
  }
}
```

这能够解决 TypeScript 性能问题，同时允许继续使用标准 Zod 导入方式。如果问题仍未解决，也可以尝试带有特定版本的导入路径作为替代方案。详细的故障排查步骤参见[使用 Zod 时的 TypeScript 性能问题](/zh-doc-ai-sdk/docs/troubleshooting/typescript-performance-zod/)。

## Codemod 表格 {#codemod-table}

下表列出了 AI SDK 5.0 升级过程中可用的 Codemod。更多信息参见 [Codemod](#codemods) 一节。

| 变更 | Codemod |
| --- | --- |
| **AI SDK Core 变更** |  |
| 扁平化 streamText 文件属性 | `v5/flatten-streamtext-file-properties` |
| ID 生成的变化 | `v5/require-createIdGenerator-size-argument` |
| IDGenerator → IdGenerator | `v5/rename-IDGenerator-to-IdGenerator` |
| 从 provider 包导入 LanguageModelV3 | `v5/import-LanguageModelV3-from-provider-package` |
| 迁移到数据流协议 v2 | `v5/migrate-to-data-stream-protocol-v2` |
| 移动图像模型 maxImagesPerCall | `v5/move-image-model-maxImagesPerCall` |
| 移动 LangChain 适配器 | `v5/move-langchain-adapter` |
| 将 maxSteps 迁移到 stopWhen | `v5/move-maxsteps-to-stopwhen` |
| 移动供应商选项 | `v5/move-provider-options` |
| 将 React 移到 AI SDK | `v5/move-react-to-ai-sdk` |
| 将 UI 工具函数移到 ai | `v5/move-ui-utils-to-ai` |
| 移除 wrap language model 的实验性前缀 | `v5/remove-experimental-wrap-language-model` |
| 移除 activeTools 的实验性前缀 | `v5/remove-experimental-activetools` |
| 移除 prepareStep 的实验性前缀 | `v5/remove-experimental-preparestep` |
| 移除实验性的 continueSteps | `v5/remove-experimental-continuesteps` |
| 移除实验性的 temperature | `v5/remove-experimental-temperature` |
| 移除实验性的 truncate | `v5/remove-experimental-truncate` |
| 移除实验性的 OpenAI compatibility | `v5/remove-experimental-openai-compatibility` |
| 移除实验性的 OpenAI 旧版函数调用 | `v5/remove-experimental-openai-legacy-function-calls` |
| 移除实验性的 OpenAI 结构化输出 | `v5/remove-experimental-openai-structured-outputs` |
| 移除实验性的 OpenAI store | `v5/remove-experimental-openai-store` |
| 移除实验性的 OpenAI user | `v5/remove-experimental-openai-user` |
| 移除实验性的 OpenAI 并行工具调用 | `v5/remove-experimental-openai-parallel-tool-calls` |
| 移除实验性的 OpenAI 响应格式 | `v5/remove-experimental-openai-response-format` |
| 移除实验性的 OpenAI logit bias | `v5/remove-experimental-openai-logit-bias` |
| 移除实验性的 OpenAI logprobs | `v5/remove-experimental-openai-logprobs` |
| 移除实验性的 OpenAI seed | `v5/remove-experimental-openai-seed` |
| 移除实验性的 OpenAI service tier | `v5/remove-experimental-openai-service-tier` |
| 移除实验性的 OpenAI top logprobs | `v5/remove-experimental-openai-top-logprobs` |
| 移除实验性的 OpenAI transform | `v5/remove-experimental-openai-transform` |
| 移除实验性的 OpenAI 流选项 | `v5/remove-experimental-openai-stream-options` |
| 移除实验性的 OpenAI prediction | `v5/remove-experimental-openai-prediction` |
| 移除实验性的 Anthropic 缓存 | `v5/remove-experimental-anthropic-caching` |
| 移除实验性的 Anthropic 计算机使用 | `v5/remove-experimental-anthropic-computer-use` |
| 移除实验性的 Anthropic PDF 支持 | `v5/remove-experimental-anthropic-pdf-support` |
| 移除实验性的 Anthropic 提示词缓存 | `v5/remove-experimental-anthropic-prompt-caching` |
| 移除实验性的 Google Search Grounding | `v5/remove-experimental-google-search-grounding` |
| 移除实验性的 Google 代码执行 | `v5/remove-experimental-google-code-execution` |
| 移除实验性的 Google 缓存内容 | `v5/remove-experimental-google-cached-content` |
| 移除实验性的 Google 自定义请求头 | `v5/remove-experimental-google-custom-headers` |
| 重命名流片段格式化函数 | `v5/rename-format-stream-part` |
| 重命名流片段解析函数 | `v5/rename-parse-stream-part` |
| 用文件类型替换图像类型 | `v5/replace-image-type-with-file-type` |
| 替换 LlamaIndex 适配器 | `v5/replace-llamaindex-adapter` |
| 用 onFinal 替换 onCompletion | `v5/replace-oncompletion-with-onfinal` |
| 用供应商选项替换供应商元数据 | `v5/replace-provider-metadata-with-provider-options` |
| 用 response 替换 rawResponse | `v5/replace-rawresponse-with-response` |
| 替换已遮盖的推理类型 | `v5/replace-redacted-reasoning-type` |
| 替换模拟流式传输选项 | `v5/replace-simulate-streaming` |
| 用 text 替换 textDelta | `v5/replace-textdelta-with-text` |
| 替换 Token 用量属性 | `v5/replace-usage-token-properties` |
| 重构文件流片段 | `v5/restructure-file-stream-parts` |
| 重构来源流片段 | `v5/restructure-source-stream-parts` |
| RSC 包 | `v5/rsc-package` |

## v5 Beta 版本之间的变化 {#changes-between-v5-beta-versions}

本节记录 AI SDK 5.0 不同 Beta 版本之间的破坏性变更。如果正在从较早的 v5 Beta 版本升级到较新的版本，请检查本节中可能影响代码的变更。

### fullStream 类型重命名：text/reasoning → text-delta/reasoning-delta {#fullstream-type-rename-textreasoning--text-deltareasoning-delta}

为与 UI 流和语言模型流保持一致，`fullStream` 中的数据块类型已重命名。

```tsx title="AI SDK 5.0 (before beta.26)"
for await (const chunk of result.fullStream) {
  switch (chunk.type) {
    case 'text-delta': {
      process.stdout.write(chunk.text);
      break;
    }
    case 'reasoning': {
      console.log('Reasoning:', chunk.text);
      break;
    }
  }
}
```

```tsx title="AI SDK 5.0 (beta.26 and later)"
for await (const chunk of result.fullStream) {
  switch (chunk.type) {
    case 'text-delta': {
      process.stdout.write(chunk.text);
      break;
    }
    case 'reasoning-delta': {
      console.log('Reasoning:', chunk.text);
      break;
    }
  }
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [将 AI SDK 4.0 升级到 4.1](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-4-1/)：了解如何从 AI SDK 4.0 升级到 4.1。
- [将 AI SDK 3.4 迁移到 4.0](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-4-0/)：了解如何从 AI SDK 3.4 升级到 4.0。
- [将 AI SDK 3.3 迁移到 3.4](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-3-4/)：了解如何从 AI SDK 3.3 升级到 3.4。
- [将 AI SDK 3.2 迁移到 3.3](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-3-3/)：了解如何从 AI SDK 3.2 升级到 3.3。
