---
title: "处理大量图像时内存占用过高"
slug: "docs/troubleshooting/high-memory-usage-with-images"
original: "https://ai-sdk.dev/docs/troubleshooting/high-memory-usage-with-images"
sourceHash: "599727e366ed8eab12d6194737c02cc747f4afa6009f32b89eefb5199791afc6"
---

## 问题 {#issue}

使用 `generateText` 或 `streamText` 处理大量图像（例如循环或批处理）时，可能发现：

- 内存占用持续增加且不下降。
- 应用最终耗尽内存。
- 即使经过垃圾回收，内存也没有被释放。

使用 `experimental_download` 处理 URL 中的图像，或在提示词中发送 Base64 编码图像时尤其明显。

## 背景 {#background}

通过 `include` 选项启用后，AI SDK 会在步骤结果中包含完整的请求消息以及请求体和响应体。处理图像时，请求消息和请求体可能包含 Base64 编码的图像数据，其体积可能非常大（单张图像经过 Base64 编码后可能超过 1 MB）。如果处理许多图像且保持对结果的引用，这些数据就会在内存中累计。

例如，处理 100 张大小为 500 KB 的图像，会使内存包含约 50 MB 以上的请求体数据。

## 解决方案 {#solution}

使用 `include` 选项，禁用对请求消息和/或请求体与响应体的包含：

```ts
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

const result = await generateText({
  model: openai('gpt-6-astra'),
  messages: [
    {
      role: 'user',
      content: [
        { type: 'text', text: 'Describe this image' },
        { type: 'file', mediaType: 'image', data: imageUrl },
      ],
    },
  ],
  // Request and response bodies are excluded by default.
  include: {
    requestBody: false,
    responseBody: false,
  },
});
```

### 选项 {#options}

`include` 选项接受：

- `requestBody`：设置为 `true` 时，在步骤结果中包含请求体。请求体通常是 Base64 编码图像的存储位置。默认值：`false`。`generateText` 和 `streamText` 均可用。
- `requestMessages`：设置为 `true` 时，在步骤结果中包含请求消息。请求消息可能包含图像和文件等体积较大的消息内容。默认值：`false`。`generateText` 和 `streamText` 均可用。
- `rawChunks`：设置为 `true` 时，在流中包含供应商的原始数据块。默认值：`false`。仅在 `streamText` 中可用。
- `responseBody`：设置为 `true` 时，在步骤结果中包含响应体。默认值：`false`。仅在 `generateText` 中可用。

### 何时使用 {#when-to-use}

- **批量处理图像**：循环处理大量图像时。
- **长时间运行的 Agent**：Agent 在其生命周期中可能处理大量图像时。
- **内存受限的环境**：在内存有限的环境中运行时。

### 取舍 {#trade-offs}

禁用对请求体和响应体的包含时：

- 无法访问 `result.request.body` 或 `result.response.body`。
- 除非启用 `requestMessages`，否则无法访问 `result.request.messages`。
- 由于无法检查原始请求和响应，调试可能更困难。
- 如果需要这些请求体或响应体来进行日志记录或调试，考虑在下一次循环前先提取所需数据。

## 示例：处理多张图像 {#example-processing-multiple-images}

```ts
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

const imageUrls = [
  /* array of image URLs */
];
const results = [];

for (const imageUrl of imageUrls) {
  const result = await generateText({
    model: openai('gpt-6-astra'),
    messages: [
      {
        role: 'user',
        content: [
          { type: 'text', text: 'Describe this image' },
          { type: 'file', mediaType: 'image', data: imageUrl },
        ],
      },
    ],
    include: {
      requestBody: false,
    },
  });

  // Only store the text result, not the full result object
  results.push(result.text);
}
```

## 进一步了解 {#learn-more}

- [`generateText` API 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/)
- [`streamText` API 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/)
