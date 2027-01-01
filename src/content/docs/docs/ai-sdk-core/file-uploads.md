---
title: "文件上传"
slug: "docs/ai-sdk-core/file-uploads"
original: "https://ai-sdk.dev/docs/ai-sdk-core/file-uploads"
sourceHash: "0942c287635123d6ab7d8e8d6f52630953e2cfe94f511e1c7d79040e5611c858"
---

AI SDK 提供了 [`uploadFile`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/upload-file/) 函数，用于向供应商上传文件，并返回一个可以在后续 API 调用中使用的 `ProviderReference`。

在 AI SDK 中，上传的文件由 `ProviderReference` 标识，它是一个将供应商名称映射到供应商专属标识符的 `Record<string, string>`。其他供应商专属资源（例如上传的技能）也使用同样的概念。

```ts
import { uploadFile, generateText } from 'ai';
import { openai } from '@ai-sdk/openai';
import fs from 'node:fs';

const { providerReference } = await uploadFile({
  api: openai.files(),
  data: fs.readFileSync('./photo.png'),
  filename: 'photo.png',
});

const { text } = await generateText({
  model: openai.responses('gpt-6-luna'),
  messages: [
    {
      role: 'user',
      content: [
        { type: 'text', text: 'Describe what you see in this image.' },
        { type: 'file', mediaType: 'image', data: providerReference },
      ],
    },
  ],
});
```

作为简写，你可以直接将供应商实例传给 `api`，而不必显式调用 `.files()`。SDK 会自动为你调用 `.files()`：

```ts {3}
const { providerReference } = await uploadFile({
  api: openai, // shorthand for openai.files()
  data: fs.readFileSync('./photo.png'),
  filename: 'photo.png',
});
```

## 支持的文件类型 {#supported-file-types}

根据供应商的能力，你可以上传图像、PDF、文本文件以及其他文档。如果没有显式指定媒体类型，SDK 会根据文件的字节内容自动检测：

```ts {4}
const { providerReference } = await uploadFile({
  api: anthropic.files(),
  data: fs.readFileSync('./document.pdf'),
  mediaType: 'application/pdf', // optional, auto-detected if omitted
  filename: 'document.pdf',
});
```

在文件内容片段中，将 `providerReference` 与其媒体类型一同使用：

```ts
{
  role: 'user',
  content: [
    { type: 'text', text: 'Summarize this document.' },
    { type: 'file', data: providerReference, mediaType: 'application/pdf' },
  ],
}
```

## 供应商专属选项 {#provider-specific-options}

某些供应商通过 `providerOptions` 接受额外选项。例如，OpenAI 要求提供 `purpose` 字段：

```ts {5-9}
import { openai, type OpenAIFilesOptions } from '@ai-sdk/openai';

const { providerReference } = await uploadFile({
  api: openai.files(),
  data: fs.readFileSync('./photo.png'),
  providerOptions: {
    openai: {
      purpose: 'assistants',
    } satisfies OpenAIFilesOptions,
  },
});
```

## 流式上传 {#streaming-uploads}

支持流式上传的供应商（例如 OpenAI、xAI）接受带有类型标记的 `{ type: 'stream', stream }` 结构，无须将整个文件缓冲到内存即可发送字节。不支持流式上传的供应商会拒绝流数据，并抛出 `UnsupportedFunctionalityError`。

```ts
const { providerReference } = await uploadFile({
  api: openai.files(),
  data: { type: 'stream', stream: fileStream },
  mediaType: 'application/jsonl',
  filename: 'batch.jsonl',
});
```

流由供应商消费：任何上传失败，甚至在发出请求之前的校验失败，都会取消该流，因此不得重复使用它。流数据无法进行内容嗅探，所以省略 `mediaType` 时默认为 `application/octet-stream`；采用 multipart 上传的供应商默认将文件名设为 `"blob"`。

可以通过 `abortSignal` 取消上传，也可以通过 `headers` 携带该请求专属的标头。如果供应商提供相应信息，返回结果将包含 `byteSize`、`createdAt` 和 `expiresAt`（供应商设置的保留期限截止时间）。

## 供应商引用 {#provider-references}

`ProviderReference` 是一个 `Record<string, string>`，用于将供应商名称映射到该供应商专属的文件标识符：

```ts
// Example ProviderReference
{
  openai: 'file-abc123',
}
```

将 `ProviderReference` 作为消息内容片段的 `data` 或 `image` 字段传入时，供应商会从该引用中查找自己的文件 ID。如果没有当前供应商对应的条目，就会抛出错误。

### 在聊天路由中复用已上传文件 {#reuse-an-upload-in-a-chat-route}

在 Next.js 应用中，在 `app/api/upload/route.ts` 调用 `uploadFile`，并将返回的 `providerReference` 和媒体类型随用户文件记录一起保存。向客户端返回这条记录的 ID。在 `app/api/chat/route.ts` 中，先检查用户是否有权访问该记录，然后再加载引用。不要直接接受客户端传来的供应商文件 ID。

例如，要以流式方式生成前面上传到 Anthropic 的 PDF 摘要，可以使用 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 和已保存的引用：

```ts
import { anthropic } from '@ai-sdk/anthropic';
import { streamText } from 'ai';

const result = streamText({
  model: anthropic('claude-sonnet-4-6'),
  messages: [
    {
      role: 'user',
      content: [
        { type: 'text', text: 'Summarize this document.' },
        { type: 'file', data: providerReference, mediaType: 'application/pdf' },
      ],
    },
  ],
});
```

在聊天路由中返回 `result.toTextStreamResponse()`。此处只有模型响应以流式方式传输，不需要再次上传 PDF。

## 多供应商用法 {#multi-provider-usage}

如果在对话中途切换供应商（例如用 Anthropic 继续一段由 OpenAI 开始的聊天），则需要把文件上传给两个供应商并合并引用：

```ts
const openaiResult = await uploadFile({
  api: openai.files(),
  data: imageBytes,
  filename: 'photo.png',
});

const anthropicResult = await uploadFile({
  api: anthropic.files(),
  data: imageBytes,
  filename: 'photo.png',
});

const mergedReference = {
  ...openaiResult.providerReference,
  ...anthropicResult.providerReference,
};

// mergedReference: { openai: 'file-abc123', anthropic: 'file-xyz789' }
```

无论请求由哪个供应商处理，随后都可以在消息中使用合并后的引用。每个供应商都会找到自己的文件 ID。

## 支持的供应商 {#supported-providers}

以下供应商支持 `files()` 和文件上传：

| 供应商 | 工厂方法 |
| --- | --- |
| Anthropic | `anthropic.files()` |
| Google | `google.files()` |
| OpenAI | `openai.files()` |
| xAI | `xai.files()` |

不支持文件上传的供应商如果在消息中遇到供应商引用，将抛出 `UnsupportedFunctionalityError`。

## 延伸阅读 {#ai-sdk-read-more}

- [技能上传](/zh-doc-ai-sdk/docs/ai-sdk-core/skill-uploads/)：学习如何使用 AI SDK 上传技能并使用供应商引用。
- [批处理](/zh-doc-ai-sdk/docs/ai-sdk-core/batch/)：学习如何使用 AI SDK 处理异步批量任务。
- [供应商与模型管理](/zh-doc-ai-sdk/docs/ai-sdk-core/provider-management/)：学习如何使用多个供应商与模型。
- [错误处理](/zh-doc-ai-sdk/docs/ai-sdk-core/error-handling/)：学习如何在 AI SDK Core 中处理错误。
