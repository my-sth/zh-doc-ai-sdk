---
title: "提示词"
slug: "docs/foundations/prompts"
original: "https://ai-sdk.dev/docs/foundations/prompts"
sourceHash: "a67ebbbc60f2cbc86c89c550f579c8bbcd6449ac2cc6842915d1d83115fd65d5"
---

提示词（Prompt）是你给予[大语言模型（LLM）](/zh-doc-ai-sdk/docs/foundations/overview/#large-language-models)的指令，用来告诉模型该做什么。这就像向别人问路一样：你的问题描述得越清楚，就越容易得到准确的指路信息。

许多 LLM 供应商提供了复杂的提示词接口，涉及不同的角色与消息类型。虽然这些接口功能强大，但使用和理解起来可能不太容易。

为了简化提示词的使用，AI SDK 支持文本提示词、消息提示词和系统提示词。

## 文本提示词 {#text-prompts}

文本提示词就是字符串。它非常适合简单的内容生成场景，例如根据同一个提示词文本的不同变体反复生成内容。

可以通过 AI SDK 函数（例如 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 或 [`generateText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/)）提供的 `prompt` 属性设置文本提示词。你可以自由组织文本的结构，并插入变量，例如使用模板字面量。

```ts {3}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Invent a new holiday and describe its traditions.',
});
```

你还可以使用模板字面量为提示词提供动态数据。

```ts {3-5}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt:
    `I am planning a trip to ${destination} for ${lengthOfStay} days. ` +
    `Please suggest the best tourist activities for me to do.`,
});
```

## 系统提示词 {#system-prompts}

系统提示词是提供给模型的一组初始指令，用于引导并约束模型的行为与响应。可以通过 `instructions` 属性设置系统提示词。系统提示词既适用于 `prompt` 属性，也适用于 `messages` 属性。

默认情况下，`prompt` 或 `messages` 中的系统消息会被拒绝。请通过 `instructions` 属性提供系统指令；如果需要发送已经包含系统消息的历史消息记录，请设置 `allowSystemInMessages: true`。

:::warning[安全警告]
显式开启 `allowSystemInMessages` 可能引入提示词注入（prompt injection）风险：用户可以通过注入系统消息来覆盖或设置系统提示词。大多数情况下，只有可信的服务端代码才应该通过 `instructions` 属性设置系统指令。
:::

```ts {3-6}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  instructions:
    `You help plan travel itineraries. ` +
    `Respond to the users' request with a list ` +
    `of the best stops to make in their destination.`,
  prompt:
    `I am planning a trip to ${destination} for ${lengthOfStay} days. ` +
    `Please suggest the best tourist activities for me to do.`,
});
```

## 消息提示词 {#message-prompts}

消息提示词是由用户消息、助手消息和工具消息构成的数组。这种方式非常适合聊天界面以及更加复杂的多模态提示词。可以通过 `messages` 属性设置消息提示词。

每条消息都有一个 `role` 属性与一个 `content` 属性。消息内容既可以是文本（适用于用户消息和助手消息），也可以是包含该消息类型相关内容部分（数据）的数组。

```ts {3-7}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  messages: [
    { role: 'user', content: 'Hi!' },
    { role: 'assistant', content: 'Hello, how can I help?' },
    { role: 'user', content: 'Where can I buy the best Currywurst in Berlin?' },
  ],
});
```

除了在 `content` 属性中发送文本，还可以发送由多个内容部分组成的数组，其中可以混合文本与其他类型的内容。

并非所有语言模型都支持全部的消息和内容类型。例如，有些模型可能无法处理多模态输入或工具消息。[了解部分模型的能力](/zh-doc-ai-sdk/docs/foundations/providers-and-models/#model-capabilities)。

### 供应商选项 {#provider-options}

为了启用供应商特有的功能，可以在以下三个层级传递额外的供应商专属元数据。

#### 函数调用层级 {#function-call-level}

[`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/#provider-options) 或 [`generateText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/#provider-options) 等函数都接受 `providerOptions` 属性。

当不需要精细控制供应商选项的适用位置时，应该在函数调用层级添加供应商选项。

```ts
const { text } = await generateText({
  model: azure('your-deployment-name'),
  providerOptions: {
    openai: {
      reasoningEffort: 'low',
    },
  },
});
```

#### 消息层级 {#message-level}

要在消息层级精细控制供应商选项的应用方式，可以将 `providerOptions` 传入消息对象：

```ts
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  instructions: {
    role: 'system',
    content: 'Cached system message',
    providerOptions: {
      // Sets a cache control breakpoint on the system message
      anthropic: { cacheControl: { type: 'ephemeral' } },
    },
  },
  prompt: 'Invent a new holiday and describe its traditions.',
});
```

#### 消息内容部分层级 {#message-part-level}

某些供应商专属的选项需要在消息内容部分层级配置：

```ts
import { ModelMessage } from 'ai';

const messages: ModelMessage[] = [
  {
    role: 'user',
    content: [
      {
        type: 'text',
        text: 'Describe the image in detail.',
        providerOptions: {
          openai: { imageDetail: 'low' },
        },
      },
      {
        type: 'file',
        mediaType: 'image',
        data: 'https://github.com/vercel/ai/blob/main/examples/ai-functions/data/comic-cat.png?raw=true',
        // Sets image detail configuration for image part:
        providerOptions: {
          openai: { imageDetail: 'low' },
        },
      },
    ],
  },
];
```

[`useChat`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/) 等 AI SDK UI Hook 返回 `UIMessage` 对象的数组，而 `UIMessage` 不支持供应商选项。建议先使用 [`convertToModelMessages`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/convert-to-model-messages/) 函数将 `UIMessage` 对象转换成 [`ModelMessage`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/model-message/) 对象，然后再添加带有 `providerOptions` 的消息或消息内容部分，或者为它们应用该选项。

### 用户消息 {#user-messages}

#### 文本部分 {#text-parts}

文本内容是最常见的内容类型，即传递给模型的一个字符串。

如果只需要在消息中发送文本内容，`content` 属性可以是字符串，也可以用于发送多个内容部分。

```ts {7-10}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  messages: [
    {
      role: 'user',
      content: [
        {
          type: 'text',
          text: 'Where can I buy the best Currywurst in Berlin?',
        },
      ],
    },
  ],
});
```

#### 图像部分 {#image-parts}

用户消息可以包含图像部分。图像可以采用以下任意一种形式：

- Base64 编码的图像：
  - 包含 Base64 编码内容的 `string`
  - 数据 URL 字符串 `string`，例如 `data:image/png;base64,...`
- 二进制图像：
  - `ArrayBuffer`
  - `Uint8Array`
  - `Buffer`
- URL：
  - HTTP(S) URL 字符串 `string`，例如 `https://example.com/image.png`
  - `URL` 对象，例如 `new URL('https://example.com/image.png')`

##### 示例：二进制图像（Buffer） {#example-binary-image-buffer}

```ts {8-11}
const result = await generateText({
  model,
  messages: [
    {
      role: 'user',
      content: [
        { type: 'text', text: 'Describe the image in detail.' },
        {
          type: 'file',
          mediaType: 'image',
          data: fs.readFileSync('./data/comic-cat.png'),
        },
      ],
    },
  ],
});
```

##### 示例：Base64 编码图像（string） {#example-base-64-encoded-image-string}

```ts {8-11}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  messages: [
    {
      role: 'user',
      content: [
        { type: 'text', text: 'Describe the image in detail.' },
        {
          type: 'file',
          mediaType: 'image',
          data: fs.readFileSync('./data/comic-cat.png').toString('base64'),
        },
      ],
    },
  ],
});
```

##### 示例：图像 URL（string） {#example-image-url-string}

对于来源不可信的图像 URL，请在服务器下载它们之前，配置[受保护的下载传输机制](#custom-download-function-experimental)。

```ts {8-12}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  messages: [
    {
      role: 'user',
      content: [
        { type: 'text', text: 'Describe the image in detail.' },
        {
          type: 'file',
          mediaType: 'image',
          data: 'https://github.com/vercel/ai/blob/main/examples/ai-functions/data/comic-cat.png?raw=true',
        },
      ],
    },
  ],
});
```

#### 文件部分 {#file-parts}

目前只有少数供应商与模型支持文件部分：[Google Generative AI](https://ai-sdk.dev/providers/ai-sdk-providers/google)、[Google Vertex AI](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex)、[OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)（使用 `gpt-4o-audio-preview` 处理 `wav` 和 `mp3` 音频）、[Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic)、[OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)（处理 `pdf` 文件）。

用户消息可以包含文件部分。文件可以采用以下任意一种形式：

- Base64 编码的文件：
  - 包含 Base64 编码内容的 `string`
  - 数据 URL 字符串 `string`，例如 `data:image/png;base64,...`
- 二进制数据：
  - `ArrayBuffer`
  - `Uint8Array`
  - `Buffer`
- URL：
  - HTTP(S) URL 字符串 `string`，例如 `https://example.com/some.pdf`
  - `URL` 对象，例如 `new URL('https://example.com/some.pdf')`

需要明确指定所发送文件的 MIME 类型。

服务器下载远程文件部分时，同样需要应用[URL 下载保护措施](#custom-download-function-experimental)。

##### 示例：来自 Buffer 的 PDF 文件 {#example-pdf-file-from-buffer}

```ts {12-15}
import { google } from '@ai-sdk/google';
import { generateText } from 'ai';

const result = await generateText({
  model: google('gemini-4-hydrogen'),
  messages: [
    {
      role: 'user',
      content: [
        { type: 'text', text: 'What is the file about?' },
        {
          type: 'file',
          mediaType: 'application/pdf',
          data: fs.readFileSync('./data/example.pdf'),
          filename: 'example.pdf', // optional, not used by all providers
        },
      ],
    },
  ],
});
```

##### 示例：来自 Buffer 的 MP3 音频文件 {#example-mp3-audio-file-from-buffer}

```ts {12-14}
import { openai } from '@ai-sdk/openai';
import { generateText } from 'ai';

const result = await generateText({
  model: openai('gpt-4o-audio-preview'),
  messages: [
    {
      role: 'user',
      content: [
        { type: 'text', text: 'What is the audio saying?' },
        {
          type: 'file',
          mediaType: 'audio/mpeg',
          data: fs.readFileSync('./data/galileo.mp3'),
        },
      ],
    },
  ],
});
```

#### 自定义下载函数（实验性） {#custom-download-function-experimental}

默认下载实现只验证 URL 本身，不检查主机名解析后指向的地址。如果你的 Node.js 服务器需要下载由用户、模型或工具提供的 URL，请通过 `experimental_download: createDownload({fetch})` 传入 `guarded-fetch` 传输机制。参阅[安全的 URL 获取方式](/zh-doc-ai-sdk/docs/advanced/secure-url-fetching/#core-file-downloads)。

可以使用自定义下载函数实现限流、重试、身份验证、缓存等功能。

默认下载实现会在模型不支持相应文件时自动并行下载文件。

可以通过 `experimental_download` 属性传入自定义下载函数：

```ts
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  experimental_download: async (
    requestedDownloads: Array<{
      url: URL;
      isUrlSupportedByModel: boolean;
      abortSignal?: AbortSignal;
    }>,
  ): PromiseLike<
    Array<{
      data: Uint8Array;
      mediaType: string | undefined;
    } | null>
  > => {
    // Forward each abortSignal to your fetch implementation, and return the
    // downloaded files in the same order.
  },
  messages: [
    {
      role: 'user',
      content: [
        {
          type: 'file',
          data: new URL('https://api.company.com/private/document.pdf'),
          mediaType: 'application/pdf',
        },
      ],
    },
  ],
});
```

`experimental_download` 是一个实验性选项，未来版本可能会发生变化。

### 助手消息 {#assistant-messages}

助手消息是 `role` 为 `assistant` 的消息。通常代表助手此前生成的响应，可以包含文本、推理（reasoning）和工具调用部分。

#### 示例：包含文本内容的助手消息 {#example-assistant-message-with-text-content}

```ts {5}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  messages: [
    { role: 'user', content: 'Hi!' },
    { role: 'assistant', content: 'Hello, how can I help?' },
  ],
});
```

#### 示例：以数组形式包含文本内容的助手消息 {#example-assistant-message-with-text-content-in-array}

```ts {7}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  messages: [
    { role: 'user', content: 'Hi!' },
    {
      role: 'assistant',
      content: [{ type: 'text', text: 'Hello, how can I help?' }],
    },
  ],
});
```

#### 示例：包含工具调用内容的助手消息 {#example-assistant-message-with-tool-call-content}

```ts {7-14}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  messages: [
    { role: 'user', content: 'How many calories are in this block of cheese?' },
    {
      role: 'assistant',
      content: [
        {
          type: 'tool-call',
          toolCallId: '12345',
          toolName: 'get-nutrition-data',
          input: { cheese: 'Roquefort' },
        },
      ],
    },
  ],
});
```

#### 示例：包含文件内容的助手消息 {#example-assistant-message-with-file-content}

这一内容部分用于模型生成的文件。只有少数模型支持它，而且仅限模型能够生成的那些文件类型。

```ts {9-11}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  messages: [
    { role: 'user', content: 'Generate an image of a roquefort cheese!' },
    {
      role: 'assistant',
      content: [
        {
          type: 'file',
          mediaType: 'image/png',
          data: fs.readFileSync('./data/roquefort.jpg'),
        },
      ],
    },
  ],
});
```

### 工具消息 {#tool-messages}

[工具](/zh-doc-ai-sdk/docs/foundations/tools/)（也称为函数调用）是可以提供给 LLM 以扩展其内置功能的程序。例如，可以调用外部 API，或者调用用户界面内部的函数。将在[下一节](/zh-doc-ai-sdk/docs/foundations/tools/)进一步介绍工具。

对于支持[工具](/zh-doc-ai-sdk/docs/foundations/tools/)调用的模型，助手消息可以包含工具调用部分，工具消息则可以包含工具输出部分。一条助手消息可以调用多个工具，一条工具消息也可以包含多个工具的结果。

```ts {14-42}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  messages: [
    {
      role: 'user',
      content: [
        {
          type: 'text',
          text: 'How many calories are in this block of cheese?',
        },
        {
          type: 'file',
          mediaType: 'image',
          data: fs.readFileSync('./data/roquefort.jpg'),
        },
      ],
    },
    {
      role: 'assistant',
      content: [
        {
          type: 'tool-call',
          toolCallId: '12345',
          toolName: 'get-nutrition-data',
          input: { cheese: 'Roquefort' },
        },
        // there could be more tool calls here (parallel calling)
      ],
    },
    {
      role: 'tool',
      content: [
        {
          type: 'tool-result',
          toolCallId: '12345', // needs to match the tool call id
          toolName: 'get-nutrition-data',
          output: {
            type: 'json',
            value: {
              name: 'Cheese, roquefort',
              calories: 369,
              fat: 31,
              protein: 22,
            },
          },
        },
        // there could be more tool results here (parallel calling)
      ],
    },
  ],
});
```

#### 多模态工具结果 {#multi-modal-tool-results}

工具结果可以由多个部分组成，并且可以采用多模态形式，例如同时包含文本和图像。可以通过 `output: { type: 'content', value: [...] }` 指定多部分工具结果。

```ts {14-27}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  messages: [
    // ...
    {
      role: 'tool',
      content: [
        {
          type: 'tool-result',
          toolCallId: '12345', // needs to match the tool call id
          toolName: 'get-nutrition-data',
          // for models that do not support multi-part tool results,
          // you can include a regular output part:
          output: {
            type: 'json',
            value: {
              name: 'Cheese, roquefort',
              calories: 369,
              fat: 31,
              protein: 22,
            },
          },
        },
        {
          type: 'tool-result',
          toolCallId: '12345', // needs to match the tool call id
          toolName: 'get-nutrition-data',
          // for models that support multi-part tool results,
          // you can include a multi-part content part:
          output: {
            type: 'content',
            value: [
              {
                type: 'text',
                text: 'Here is the nutrition data for the cheese:',
              },
              {
                type: 'file-data',
                data: fs
                  .readFileSync('./data/roquefort-nutrition-data.png')
                  .toString('base64'),
                mediaType: 'image/png',
              },
            ],
          },
        },
      ],
    },
  ],
});
```

### 系统消息 {#system-messages}

系统消息是在用户消息之前发送给模型的消息，用于引导助手的行为。通过 `messages` 发送系统消息需要设置 `allowSystemInMessages: true`。也可以使用 `instructions` 属性来提供系统指令。

```ts {3,5}
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  allowSystemInMessages: true,
  messages: [
    { role: 'system', content: 'You help plan travel itineraries.' },
    {
      role: 'user',
      content:
        'I am planning a trip to Berlin for 3 days. Please suggest the best tourist activities for me to do.',
    },
  ],
});
```
