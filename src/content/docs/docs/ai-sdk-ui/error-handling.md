---
title: "错误处理"
slug: "docs/ai-sdk-ui/error-handling"
original: "https://ai-sdk.dev/docs/ai-sdk-ui/error-handling"
sourceHash: "200e31e77fbaf7c212750b8c83d78948f3d1fafa919f55b7f6460fc426d1ad0a"
---

## 警告 {#warnings}

当某些功能可能无法按预期工作时，AI SDK 会发出警告。这些警告有助于你在问题引发错误之前修复它们。

### 何时出现警告 {#when-warnings-appear}

如果可用，警告会使用 Node.js 的 `process.emitWarning`，在浏览器及 Edge 运行环境中则使用 `console.warn`。以下情况会出现警告：

- **不支持的功能**：使用了 AI 模型不支持的功能或设置（例如某些选项或参数）。
- **兼容性警告**：某项功能以兼容模式使用，可能表现不同于预期，或无法达到最佳效果。
- **弃用**：使用了已弃用的 API、选项或消息格式。
- **其他警告**：AI 模型报告了其他类型的问题，例如一般性问题或建议消息。

### 警告消息 {#warning-messages}

所有警告都包含“AI SDK Warning”，便于查找。例如：

```
AI SDK Warning: The feature "temperature" is not supported by this model
```

### 关闭警告 {#turning-off-warnings}

默认情况下，警告会显示在控制台中。你可以控制此行为：

#### 关闭所有警告 {#turn-off-all-warnings}

设置一个全局变量即可完全关闭警告：

```ts
globalThis.AI_SDK_LOG_WARNINGS = false;
```

#### 自定义警告处理函数 {#custom-warning-handler}

你还可以提供自己的函数来处理警告。该函数接收警告列表以及可选的供应商 ID 和模型 ID。自定义处理函数会收到每条警告，包括重复的弃用警告。

```ts
globalThis.AI_SDK_LOG_WARNINGS = ({ warnings, provider, model }) => {
  // Handle warnings your own way
};
```

如果应用在同一个运行环境中加载了多个 AI SDK 版本，那么它们会共享 `globalThis.AI_SDK_LOG_WARNINGS`。每个版本都会使用自己的参数和警告类型调用日志记录器。合并后的全局类型声明可以避免 TypeScript 声明冲突，但不会在运行时转换这些参数。因此，只针对某个版本定义类型的处理函数在被另一个版本调用时可能会失败。

从每个可能调用日志记录器的已安装版本中导入 `LogWarningsFunction`，并接受它们参数类型的联合类型。例如，将 AI SDK 7 安装为 `ai`，将 AI SDK 6 以包别名 `ai-v6`（`npm:ai@6`）安装：

```ts
import type { LogWarningsFunction as LogWarningsFunctionV7 } from 'ai';
import type { LogWarningsFunction as LogWarningsFunctionV6 } from 'ai-v6';

type LoggerOptions =
  | Parameters<LogWarningsFunctionV7>[0]
  | Parameters<LogWarningsFunctionV6>[0];

const logger = ({ warnings, provider, model }: LoggerOptions) => {
  for (const warning of warnings) {
    console.warn('AI SDK Warning:', warning, { provider, model });
  }
};

globalThis.AI_SDK_LOG_WARNINGS = logger;
```

在访问特定版本的字段之前，请检查参数的结构和警告类型。如果同时安装了 AI SDK 5，还需要包含其 `Experimental_LogWarningsFunction` 参数类型，并使用 `Array.isArray` 先处理它的警告数组，再访问 AI SDK 6 和 7 使用的选项对象。

#### 单次调用的警告处理函数 {#per-call-warning-handler}

你可以向 `generateText`、`streamText` 或 `ToolLoopAgent` 传入 `onWarning`，以处理单次调用的警告，例如在终端 UI 中展示警告，而不是将其写入 stderr。设置 `onWarning` 后，此次调用产生的警告不会发送给全局警告日志记录器。

```ts
const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Hello, world!',
  onWarning: ({ warnings, provider, model }) => {
    // Show the warnings in your UI
  },
});
```

`onWarning` 会接收每个步骤的警告，包括关于提示词的弃用警告，例如旧式的 `image` 内容 part。这些警告与 `step.warnings`、`result.warnings` 和 `start-step` 流 part 中的警告相同。

### 弃用警告 {#deprecation-warnings}

默认日志记录器对于每个已加载的 SDK 实例，只会发出一次具有同一代码的弃用警告。在 Node.js 中，这些警告具有 `DeprecationWarning` 类型和稳定的 `AISDK_DEP_*` 代码，可以通过 `process.on('warning', handler)` 中的 `warning.code` 获取。浏览器及 Edge 环境的控制台消息会在方括号中包含该代码。

| 代码 | 已弃用的用法 / 替代方案 |
| --- | --- |
| `AISDK_DEP_GENERATE_OBJECT` | 使用带有 `output` 的 `generateText` 替代 `generateObject`。 |
| `AISDK_DEP_STREAM_OBJECT` | 使用带有 `output` 的 `streamText` 替代 `streamObject`。 |
| `AISDK_DEP_EXPERIMENTAL_GENERATE_SPEECH` | 使用 `generateSpeech` 替代 `experimental_generateSpeech`。 |
| `AISDK_DEP_EXPERIMENTAL_TRANSCRIBE` | 使用 `transcribe` 替代 `experimental_transcribe`。 |
| `AISDK_DEP_EXPERIMENTAL_STREAM_TRANSCRIBE` | 使用 `streamTranscription` 替代 `experimental_streamTranscribe`。 |
| `AISDK_DEP_EXPERIMENTAL_STREAM_TRANSLATE` | 使用 `streamSpeechTranslation` 替代 `experimental_streamTranslate`。 |
| `AISDK_DEP_TOOL_RESULT_*` | 使用带有标记化 `data` 的 `file` 替代旧式工具结果内容类型。 |
| `AISDK_DEP_UI_MESSAGE_RAW_INPUT` | 在 UI 工具 part 中使用 `input` 替代 `rawInput`。 |
| `AISDK_DEP_IMAGE_CONTENT_PART` | 使用具有图片 `mediaType` 的 `file` 替代 `image` 消息 part。 |

运行 Node.js 时，可以使用 `--throw-deprecation` 使已弃用的用法引发错误，使用 `--no-deprecation` 抑制弃用警告，或使用 `--trace-deprecation` 获取堆栈跟踪。这些标志影响所有 `DeprecationWarning`，而不是单独的代码，并且只适用于 Node.js 默认日志记录器。

## 错误处理 {#error-handling}

### 错误辅助对象 {#error-helper-object}

每个 AI SDK UI Hook 都会返回一个 [`error`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/#error) 对象，你可以使用该对象在 UI 中呈现错误。可以使用它显示错误消息、禁用提交按钮，或显示重试按钮。

:::info
我们建议向用户展示通用的错误消息，例如“出错了”。这是一种避免泄露服务端信息的良好实践。
:::

```tsx title="app/page.tsx" {8,28-35,41}
'use client';

import { useChat } from '@ai-sdk/react';
import { useState } from 'react';

export default function Chat() {
  const [input, setInput] = useState('');
  const { messages, sendMessage, error, regenerate } = useChat();

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    sendMessage({ text: input });
    setInput('');
  };

  return (
    <div>
      {messages.map(m => (
        <div key={m.id}>
          {m.role}:{' '}
          {m.parts
            .filter(part => part.type === 'text')
            .map(part => part.text)
            .join('')}
        </div>
      ))}

      {error && (
        <>
          <div>An error occurred.</div>
          <button type="button" onClick={() => regenerate()}>
            Retry
          </button>
        </>
      )}

      <form onSubmit={handleSubmit}>
        <input
          value={input}
          onChange={e => setInput(e.target.value)}
          disabled={error != null}
        />
      </form>
    </div>
  );
}
```

#### 另一种方案：替换失败的消息 {#alternative-replace-the-failed-message}

也可以编写自定义提交处理函数，将失败的用户消息替换为新的输入。如果助手响应在错误发生之前已经开始流式传输，需要同时移除部分助手响应及其对应的用户消息。

```tsx title="app/page.tsx" {13-19,21-22,39}
'use client';

import { useChat } from '@ai-sdk/react';
import { useState } from 'react';

export default function Chat() {
  const [input, setInput] = useState('');
  const { sendMessage, error, messages, setMessages } = useChat();

  function customSubmit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault();

    if (error != null) {
      setMessages(messages =>
        messages.at(-1)?.role === 'assistant'
          ? messages.slice(0, -2)
          : messages.slice(0, -1),
      );
    }

    sendMessage({ text: input });
    setInput('');
  }

  return (
    <div>
      {messages.map(m => (
        <div key={m.id}>
          {m.role}:{' '}
          {m.parts
            .filter(part => part.type === 'text')
            .map(part => part.text)
            .join('')}
        </div>
      ))}

      {error && <div>An error occurred.</div>}

      <form onSubmit={customSubmit}>
        <input value={input} onChange={e => setInput(e.target.value)} />
      </form>
    </div>
  );
}
```

### 错误处理回调 {#error-handling-callback}

可以将 [`onError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/#on-error) 回调函数作为选项传给 [`useChat`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/) 或 [`useCompletion`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-completion/) Hook，以处理错误。该回调函数接收错误对象作为参数。

由 AI SDK 创建的客户端错误使用导出的错误类，这些类具有基于标记的 `.isInstance()` 类型守卫：

| 错误类 | AI SDK UI 中的故障 |
| --- | --- |
| [`APICallError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-api-call-error/) | 聊天传输或补全请求返回非成功 HTTP 响应。 |
| [`EmptyResponseBodyError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-empty-response-body-error/) | 成功的聊天传输响应或补全响应没有响应体。 |
| [`UIMessageStreamError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-ui-message-stream-error/) | 补全数据流报告错误，或 UIMessage 流中包含无效数据块。 |
| [`InvalidArgumentError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-argument-error/) | 使用了无效的流协议或消息 ID。 |
| [`UnsupportedFunctionalityError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-unsupported-functionality-error/) | 在不支持 `FileList` 的环境中使用了它。 |

由自定义 fetch 实现、回调及流解析器抛出的错误会继续原样传播。

```tsx title="app/page.tsx" {2,9-15}
import { useChat } from '@ai-sdk/react';
import { APICallError, EmptyResponseBodyError } from 'ai';

export default function Page() {
  const {
    /* ... */
  } = useChat({
    // handle error:
    onError: error => {
      if (APICallError.isInstance(error)) {
        console.error('Request failed with status:', error.statusCode);
      } else if (EmptyResponseBodyError.isInstance(error)) {
        console.error('The server returned no response body.');
      } else {
        console.error(error);
      }
    },
  });
}
```

对于 AI SDK UI 请求，`APICallError.requestBodyValues` 为 `undefined`，因此提示词和消息不会被复制到面向客户端的错误对象中。响应文本仍可通过 `message` 和 `responseBody` 获得；为了避免泄露服务端信息，请向用户显示通用消息。

### 注入错误进行测试 {#injecting-errors-for-testing}

你可能希望创建一些错误以进行测试。只需在路由处理函数中抛出错误即可轻松实现：

```ts title="app/api/chat/route.ts"
export async function POST(req: Request) {
  throw new Error('This is a test error');
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [读取 UIMessage 流](/zh-doc-ai-sdk/docs/ai-sdk-ui/reading-ui-message-streams/) — 学习如何读取 UIMessage 流。
- [消息元数据](/zh-doc-ai-sdk/docs/ai-sdk-ui/message-metadata/) — 学习如何在 AI SDK UI 中为消息附加和使用元数据。
- [流协议](/zh-doc-ai-sdk/docs/ai-sdk-ui/stream-protocol/) — 进一步了解 AI SDK 支持的流协议。
- [概览](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/) — AI SDK UI 概览。
