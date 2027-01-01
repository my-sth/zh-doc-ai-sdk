---
title: "图像生成"
slug: "docs/ai-sdk-core/image-generation"
original: "https://ai-sdk.dev/docs/ai-sdk-core/image-generation"
sourceHash: "6201ace046776eb6b17908cde53930f6f944a80fae934df6e9ed736557a4a0cf"
---

AI SDK 提供 [`generateImage`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-image/) 函数，用于根据给定提示词调用图像模型生成图像。

```tsx
import { generateImage } from 'ai';

const { image } = await generateImage({
  model: "openai/gpt-image-2.5-sunburst",
  prompt: 'Santa Claus driving a Cadillac',
});
```

可以通过 `base64` 或 `uint8Array` 属性访问图像数据：

```tsx
const base64 = image.base64; // base64 image data
const uint8Array = image.uint8Array; // Uint8Array image data
```

## 设置 {#settings}

### 尺寸与宽高比 {#size-and-aspect-ratio}

根据模型的不同，可以指定图像尺寸或宽高比。

##### 尺寸 {#size}

尺寸使用 `{width}x{height}` 格式的字符串指定。模型仅支持有限的几种尺寸，具体支持情况因模型和供应商而异。

```tsx {7}
import { generateImage } from 'ai';

const { image } = await generateImage({
  model: "openai/gpt-image-2.5-sunburst",
  prompt: 'Santa Claus driving a Cadillac',
  size: '1024x1024',
});
```

##### 宽高比 {#aspect-ratio}

宽高比使用 `{width}:{height}` 格式的字符串指定。模型仅支持有限的几种宽高比，具体支持情况因模型和供应商而异。

```tsx {7}
import { generateImage } from 'ai';

const { image } = await generateImage({
  model: "openai/gpt-image-2.5-sunburst",
  prompt: 'Santa Claus driving a Cadillac',
  aspectRatio: '16:9',
});
```

### 生成多张图像 {#generating-multiple-images}

`generateImage` 还支持一次生成多张图像：

```tsx {7}
import { generateImage } from 'ai';

const { images } = await generateImage({
  model: "openai/gpt-image-2.5-sunburst",
  prompt: 'Santa Claus driving a Cadillac',
  n: 4, // number of images to generate
});
```

`generateImage` 会根据需要自动并行调用模型，生成请求数量的图像。

每个图像模型对单次 API 调用可生成的图像数量都有内部限制。使用 `n` 参数请求多张图像时，AI SDK 会自动管理此限制并适当地分批发起请求。默认情况下，SDK 使用供应商文档中规定的限制（例如 DALL-E 3 每次调用只能生成 1 张图像，而 DALL-E 2 最多支持 10 张）。

如有需要，可在生成图像时通过 `maxImagesPerCall` 设置覆盖此行为。这在使用新模型或自定义模型时尤其有用，因为默认批次大小可能不是最优的：

```tsx
const { images } = await generateImage({
  model: "openai/gpt-image-2.5-sunburst",
  prompt: 'Santa Claus driving a Cadillac',
  maxImagesPerCall: 5, // Override the default batch size
  n: 10, // Will make 2 calls of 5 images each
});
```

### 检查是否支持图像编辑 {#checking-image-editing-support}

图像模型实例可以声明是否支持参考图像文件和蒙版。在为图像编辑请求选择模型前，请检查这些能力：

```ts
import { openai } from '@ai-sdk/openai';

const model = openai.image('gpt-image-1');
const needsMask = true;

if ((await model.supportsFileInputs) !== true) {
  throw new Error(
    'The selected model does not advertise image editing support.',
  );
}

if (needsMask && (await model.supportsMaskInputs) !== true) {
  throw new Error('The selected model does not advertise mask support.');
}
```

`supportsFileInputs` 和 `supportsMaskInputs` 可以为 `true`、`false` 或 `undefined`（未知），供应商也可能异步提供这些值。为编辑任务选择模型时，仅将 `true` 视为已确认支持。文件与蒙版支持是相互独立的，因为部分模型接受参考图像，但不接受蒙版。

这些能力描述的是模型对 SDK 标准化图像及蒙版输入的支持，包括供应商的请求映射。模型名称类似于某个受支持的模型系列，并不足以证明支持。某些模型仍可能要求供应商特定选项，或者对输入格式和数量施加限制。

AI SDK 不会根据这些能力自动拒绝编辑输入。如果支持情况为 false 或未知，应用可以自行决定拒绝请求、让用户选择其他模型，或使用后备方案。

### 提供随机种子 {#providing-a-seed}

可以向 `generateImage` 函数提供随机种子来控制图像生成过程的输出。如果模型支持，相同的种子总会生成相同的图像。

```tsx {7}
import { generateImage } from 'ai';

const { image } = await generateImage({
  model: "openai/gpt-image-2.5-sunburst",
  prompt: 'Santa Claus driving a Cadillac',
  seed: 1234567890,
});
```

### 供应商专属设置 {#provider-specific-settings}

图像模型通常有供应商专属设置，甚至有模型专属设置。可以通过 `providerOptions` 参数向 `generateImage` 传递这些设置。针对供应商（以下示例中的 `openai`）的选项将成为请求体中的属性。

```tsx {8-13}
import { generateImage } from 'ai';
import { openai, type OpenAIImageModelGenerationOptions } from '@ai-sdk/openai';

const { image } = await generateImage({
  model: openai.image('dall-e-3'),
  prompt: 'Santa Claus driving a Cadillac',
  size: '1024x1024',
  providerOptions: {
    openai: {
      style: 'vivid',
      quality: 'hd',
    } satisfies OpenAIImageModelGenerationOptions,
  },
});
```

### 中止信号和超时 {#abort-signals-and-timeouts}

`generateImage` 接受可选的 [`AbortSignal`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) 类型的 `abortSignal` 参数，可用于中止图像生成过程或设置超时。

```ts {7}
import { generateImage } from 'ai';

const { image } = await generateImage({
  model: "openai/gpt-image-2.5-sunburst",
  prompt: 'Santa Claus driving a Cadillac',
  abortSignal: AbortSignal.timeout(1000), // Abort after 1 second
});
```

### 自定义请求标头 {#custom-headers}

`generateImage` 接受可选的 `Record<string, string>` 类型的 `headers` 参数，可用于为图像生成请求添加自定义标头。

```ts {7}
import { generateImage } from 'ai';

const { image } = await generateImage({
  model: "openai/gpt-image-2.5-sunburst",
  prompt: 'Santa Claus driving a Cadillac',
  headers: { 'X-Custom-Header': 'custom-value' },
});
```

### 警告 {#warnings}

如果模型返回警告，例如参数不受支持，这些警告将出现在响应的 `warnings` 属性中。

```tsx
const { image, warnings } = await generateImage({
  model: "openai/gpt-image-2.5-sunburst",
  prompt: 'Santa Claus driving a Cadillac',
});
```

### 供应商元数据 {#provider-metadata}

某些供应商会公开单张图像的元数据。可以直接在生成的图像上访问这些信息：

```tsx
const prompt = 'Santa Claus driving a Cadillac';

const { image } = await generateImage({
  model: openai.image('dall-e-3'),
  prompt,
});

const revisedPrompt = image.providerMetadata?.openai?.revisedPrompt;

console.log({
  prompt,
  revisedPrompt,
});
```

`image.providerMetadata` 的外层键是供应商名称，内层值是相应图像的元数据。

### 底层调用 {#underlying-calls}

当一个请求拆分为多次供应商调用时，`calls` 会保留每次调用的图像、供应商元数据、响应元数据、警告及用量。与此同时，`images` 和 `usage` 分别提供便于使用的扁平化视图和汇总视图。

```ts
const { calls } = await generateImage({
  model,
  prompt: 'Santa Claus driving a Cadillac',
  n: 4,
  maxImagesPerCall: 1,
});

for (const call of calls) {
  console.log(call.providerMetadata, call.usage);
}
```

### 错误处理 {#error-handling}

`generateImage` 无法生成有效图像时，会抛出 [`AI_NoImageGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-image-generated-error/)。未经分类的空图像响应在抛出此错误前将依据 `maxRetries` 进行重试。供应商可以将终止性的空响应（如内容审核拦截）标记为 `isRetryable: false`；此类响应不会重试。

当 AI 供应商未能生成图像时就会出现此错误，可能由以下原因引起：

- 模型未能生成响应。
- 模型生成的响应无法解析。

此错误保留以下信息，便于记录问题：

- `calls`：底层图像模型调用的结果，包括生成的图像、供应商元数据、响应元数据、警告和用量。
- `responses`：图像模型响应的元数据，包括时间戳、模型和标头。
- `cause`：错误发生的原因，可用于更详尽的错误处理。

```ts
import { generateImage, NoImageGeneratedError } from 'ai';

try {
  await generateImage({ model, prompt });
} catch (error) {
  if (NoImageGeneratedError.isInstance(error)) {
    console.log('NoImageGeneratedError');
    console.log('Cause:', error.cause);
    console.log('Responses:', error.responses);

    for (const call of error.calls ?? []) {
      console.log('Provider metadata:', call.providerMetadata);
      console.log('Warnings:', call.warnings);
      console.log('Usage:', call.usage);
    }
  }
}
```

## URL 下载保护 {#url-download-protection}

某些图像供应商会返回供 SDK 下载的 URL，图像编辑也可以下载 URL 输入。这些下载使用供应商的 `fetch` 选项；在 Node.js 上请传入 `guarded-fetch` 传输层来校验 DNS 结果。参见[安全 URL 获取](/zh-doc-ai-sdk/docs/advanced/secure-url-fetching/#opt-in-dns-protection-on-nodejs)。

## 图像中间件 {#image-middleware}

可以使用 `wrapImageModel` 和 `ImageModelV4Middleware` 增强图像模型，例如设置默认值或实现日志记录。

以下示例在没有提供尺寸时设置默认尺寸：

```ts
import { generateImage, wrapImageModel } from 'ai';

const model = wrapImageModel({
  model: "openai/gpt-image-2.5-sunburst",
  middleware: {
    specificationVersion: 'v4',
    transformParams: async ({ params }) => ({
      ...params,
      size: params.size ?? '1024x1024',
    }),
  },
});

const { image } = await generateImage({
  model,
  prompt: 'Santa Claus driving a Cadillac',
});
```

## 使用语言模型生成图像 {#generating-images-with-language-models}

部分语言模型（例如 Google `gemini-3.1-flash-image-preview`）支持包括图像在内的多模态输出。对于此类模型，可以通过响应的 `files` 属性访问生成的图像。

```ts
import { google } from '@ai-sdk/google';
import { generateText } from 'ai';

const result = await generateText({
  model: google('gemini-3.1-flash-image-preview'),
  prompt: 'Generate an image of a comic cat',
});

for (const file of result.files) {
  if (file.mediaType.startsWith('image/')) {
    // The file object provides multiple data formats:
    // Access images as base64 string, Uint8Array binary data, or check type
    // - file.base64: string (data URL format)
    // - file.uint8Array: Uint8Array (binary data)
    // - file.mediaType: string (e.g. "image/png")
  }
}
```

## 图像模型 {#image-models}

| 供应商 | 模型 | 支持的尺寸 (`width x height`) 或宽高比 (`width : height`)                                                                                                |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [xAI Grok](https://ai-sdk.dev/providers/ai-sdk-providers/xai#image-models)                        | `grok-imagine-image`                                         | `1:1`, `16:9`, `9:16`, `4:3`, `3:4`, `3:2`, `2:3`, `2:1`, `1:2`, `19.5:9`, `9:19.5`, `20:9`, `9:20`, `auto`                                                         |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai#image-models)                       | `gpt-image-2.5-flare`                                        | 1024x1024, 1536x1024, 1024x1536, 自定义                                                                                                                             |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai#image-models)                       | `gpt-image-2.5-sunburst`                                     | 1024x1024, 1536x1024, 1024x1536, 自定义                                                                                                                             |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai#image-models)                       | `gpt-image-2`                                                | 1024x1024, 1536x1024, 1024x1536                                                                                                                                     |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai#image-models)                       | `dall-e-3`                                                   | 1024x1024, 1792x1024, 1024x1792                                                                                                                                     |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai#image-models)                       | `dall-e-2`                                                   | 256x256, 512x512, 1024x1024                                                                                                                                         |
| [Amazon Bedrock](https://ai-sdk.dev/providers/ai-sdk-providers/amazon-bedrock#image-models)       | `amazon.nova-canvas-v1:0`                                    | 320-4096（16 的倍数）, 1:4 至 4:1，最多 420 万像素                                                                                                             |
| [Fal](https://ai-sdk.dev/providers/ai-sdk-providers/fal#image-models)                             | `fal-ai/flux/dev`                                            | 1:1, 3:4, 4:3, 9:16, 16:9, 9:21, 21:9                                                                                                                               |
| [Fal](https://ai-sdk.dev/providers/ai-sdk-providers/fal#image-models)                             | `fal-ai/flux-lora`                                           | 1:1, 3:4, 4:3, 9:16, 16:9, 9:21, 21:9                                                                                                                               |
| [Fal](https://ai-sdk.dev/providers/ai-sdk-providers/fal#image-models)                             | `fal-ai/fast-sdxl`                                           | 1:1, 3:4, 4:3, 9:16, 16:9, 9:21, 21:9                                                                                                                               |
| [Fal](https://ai-sdk.dev/providers/ai-sdk-providers/fal#image-models)                             | `fal-ai/flux-pro/v1.1-ultra`                                 | 1:1, 3:4, 4:3, 9:16, 16:9, 9:21, 21:9                                                                                                                               |
| [Fal](https://ai-sdk.dev/providers/ai-sdk-providers/fal#image-models)                             | `fal-ai/ideogram/v2`                                         | 1:1, 3:4, 4:3, 9:16, 16:9, 9:21, 21:9                                                                                                                               |
| [Fal](https://ai-sdk.dev/providers/ai-sdk-providers/fal#image-models)                             | `fal-ai/recraft-v3`                                          | 1:1, 3:4, 4:3, 9:16, 16:9, 9:21, 21:9                                                                                                                               |
| [Fal](https://ai-sdk.dev/providers/ai-sdk-providers/fal#image-models)                             | `fal-ai/stable-diffusion-3.5-large`                          | 1:1, 3:4, 4:3, 9:16, 16:9, 9:21, 21:9                                                                                                                               |
| [Fal](https://ai-sdk.dev/providers/ai-sdk-providers/fal#image-models)                             | `fal-ai/hyper-sdxl`                                          | 1:1, 3:4, 4:3, 9:16, 16:9, 9:21, 21:9                                                                                                                               |
| [DeepInfra](https://ai-sdk.dev/providers/ai-sdk-providers/deepinfra#image-models)                 | `stabilityai/sd3.5`                                          | 1:1, 16:9, 1:9, 3:2, 2:3, 4:5, 5:4, 9:16, 9:21                                                                                                                      |
| [DeepInfra](https://ai-sdk.dev/providers/ai-sdk-providers/deepinfra#image-models)                 | `black-forest-labs/FLUX-1.1-pro`                             | 256-1440（32 的倍数）                                                                                                                                          |
| [DeepInfra](https://ai-sdk.dev/providers/ai-sdk-providers/deepinfra#image-models)                 | `black-forest-labs/FLUX-1-schnell`                           | 256-1440（32 的倍数）                                                                                                                                          |
| [DeepInfra](https://ai-sdk.dev/providers/ai-sdk-providers/deepinfra#image-models)                 | `black-forest-labs/FLUX-1-dev`                               | 256-1440（32 的倍数）                                                                                                                                          |
| [DeepInfra](https://ai-sdk.dev/providers/ai-sdk-providers/deepinfra#image-models)                 | `black-forest-labs/FLUX-pro`                                 | 256-1440（32 的倍数）                                                                                                                                          |
| [DeepInfra](https://ai-sdk.dev/providers/ai-sdk-providers/deepinfra#image-models)                 | `stabilityai/sd3.5-medium`                                   | 1:1, 16:9, 1:9, 3:2, 2:3, 4:5, 5:4, 9:16, 9:21                                                                                                                      |
| [DeepInfra](https://ai-sdk.dev/providers/ai-sdk-providers/deepinfra#image-models)                 | `stabilityai/sdxl-turbo`                                     | 1:1, 16:9, 1:9, 3:2, 2:3, 4:5, 5:4, 9:16, 9:21                                                                                                                      |
| [Replicate](https://ai-sdk.dev/providers/ai-sdk-providers/replicate)                              | `black-forest-labs/flux-schnell`                             | 1:1, 2:3, 3:2, 4:5, 5:4, 16:9, 9:16, 9:21, 21:9                                                                                                                     |
| [Replicate](https://ai-sdk.dev/providers/ai-sdk-providers/replicate)                              | `recraft-ai/recraft-v3`                                      | 1024x1024, 1365x1024, 1024x1365, 1536x1024, 1024x1536, 1820x1024, 1024x1820, 1024x2048, 2048x1024, 1434x1024, 1024x1434, 1024x1280, 1280x1024, 1024x1707, 1707x1024 |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google#image-models)                       | `gemini-2.5-flash-image`                                     | 1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9                                                                                                                 |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google#image-models)                       | `gemini-3-pro-image-preview`                                 | 1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9                                                                                                                 |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google#image-models)                       | `gemini-3.1-flash-image-preview`                             | 1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9                                                                                                                 |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google#image-models)                       | `gemini-nano-banana-2.1`                                     | 1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9, 1:8, 8:1, 1:4, 4:1                                                                                             |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google#image-models)                       | `gemini-nano-banana-3`                                       | 1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9, 1:8, 8:1, 1:4, 4:1                                                                                             |
| [Google Vertex](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex#image-models)         | `gemini-2.5-flash-image`                                     | 1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9                                                                                                                 |
| [Google Vertex](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex#image-models)         | `gemini-3-pro-image-preview`                                 | 1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9                                                                                                                 |
| [Google Vertex](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex#image-models)         | `gemini-3.1-flash-image-preview`                             | 1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9                                                                                                                 |
| [Google Vertex](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex#image-models)         | `gemini-nano-banana-2.1`                                     | 1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9, 1:8, 8:1, 1:4, 4:1                                                                                             |
| [Fireworks](https://ai-sdk.dev/providers/ai-sdk-providers/fireworks#image-models)                 | `accounts/fireworks/models/flux-1-dev-fp8`                   | 1:1, 2:3, 3:2, 4:5, 5:4, 16:9, 9:16, 9:21, 21:9                                                                                                                     |
| [Fireworks](https://ai-sdk.dev/providers/ai-sdk-providers/fireworks#image-models)                 | `accounts/fireworks/models/flux-1-schnell-fp8`               | 1:1, 2:3, 3:2, 4:5, 5:4, 16:9, 9:16, 9:21, 21:9                                                                                                                     |
| [Fireworks](https://ai-sdk.dev/providers/ai-sdk-providers/fireworks#image-models)                 | `accounts/fireworks/models/playground-v2-5-1024px-aesthetic` | 640x1536, 768x1344, 832x1216, 896x1152, 1024x1024, 1152x896, 1216x832, 1344x768, 1536x640                                                                           |
| [Fireworks](https://ai-sdk.dev/providers/ai-sdk-providers/fireworks#image-models)                 | `accounts/fireworks/models/japanese-stable-diffusion-xl`     | 640x1536, 768x1344, 832x1216, 896x1152, 1024x1024, 1152x896, 1216x832, 1344x768, 1536x640                                                                           |
| [Fireworks](https://ai-sdk.dev/providers/ai-sdk-providers/fireworks#image-models)                 | `accounts/fireworks/models/playground-v2-1024px-aesthetic`   | 640x1536, 768x1344, 832x1216, 896x1152, 1024x1024, 1152x896, 1216x832, 1344x768, 1536x640                                                                           |
| [Fireworks](https://ai-sdk.dev/providers/ai-sdk-providers/fireworks#image-models)                 | `accounts/fireworks/models/SSD-1B`                           | 640x1536, 768x1344, 832x1216, 896x1152, 1024x1024, 1152x896, 1216x832, 1344x768, 1536x640                                                                           |
| [Fireworks](https://ai-sdk.dev/providers/ai-sdk-providers/fireworks#image-models)                 | `accounts/fireworks/models/stable-diffusion-xl-1024-v1-0`    | 640x1536, 768x1344, 832x1216, 896x1152, 1024x1024, 1152x896, 1216x832, 1344x768, 1536x640                                                                           |
| [Luma](https://ai-sdk.dev/providers/ai-sdk-providers/luma#image-models)                           | `photon-1`                                                   | 1:1, 3:4, 4:3, 9:16, 16:9, 9:21, 21:9                                                                                                                               |
| [Luma](https://ai-sdk.dev/providers/ai-sdk-providers/luma#image-models)                           | `photon-flash-1`                                             | 1:1, 3:4, 4:3, 9:16, 16:9, 9:21, 21:9                                                                                                                               |
| [Together.ai](https://ai-sdk.dev/providers/ai-sdk-providers/togetherai#image-models)              | `stabilityai/stable-diffusion-xl-base-1.0`                   | 512x512, 768x768, 1024x1024                                                                                                                                         |
| [Together.ai](https://ai-sdk.dev/providers/ai-sdk-providers/togetherai#image-models)              | `black-forest-labs/FLUX.1-dev`                               | 512x512, 768x768, 1024x1024                                                                                                                                         |
| [Together.ai](https://ai-sdk.dev/providers/ai-sdk-providers/togetherai#image-models)              | `black-forest-labs/FLUX.1-dev-lora`                          | 512x512, 768x768, 1024x1024                                                                                                                                         |
| [Together.ai](https://ai-sdk.dev/providers/ai-sdk-providers/togetherai#image-models)              | `black-forest-labs/FLUX.1-schnell`                           | 512x512, 768x768, 1024x1024                                                                                                                                         |
| [Together.ai](https://ai-sdk.dev/providers/ai-sdk-providers/togetherai#image-models)              | `black-forest-labs/FLUX.1-canny`                             | 512x512, 768x768, 1024x1024                                                                                                                                         |
| [Together.ai](https://ai-sdk.dev/providers/ai-sdk-providers/togetherai#image-models)              | `black-forest-labs/FLUX.1-depth`                             | 512x512, 768x768, 1024x1024                                                                                                                                         |
| [Together.ai](https://ai-sdk.dev/providers/ai-sdk-providers/togetherai#image-models)              | `black-forest-labs/FLUX.1-redux`                             | 512x512, 768x768, 1024x1024                                                                                                                                         |
| [Together.ai](https://ai-sdk.dev/providers/ai-sdk-providers/togetherai#image-models)              | `black-forest-labs/FLUX.1.1-pro`                             | 512x512, 768x768, 1024x1024                                                                                                                                         |
| [Together.ai](https://ai-sdk.dev/providers/ai-sdk-providers/togetherai#image-models)              | `black-forest-labs/FLUX.1-pro`                               | 512x512, 768x768, 1024x1024                                                                                                                                         |
| [Together.ai](https://ai-sdk.dev/providers/ai-sdk-providers/togetherai#image-models)              | `black-forest-labs/FLUX.1-schnell-Free`                      | 512x512, 768x768, 1024x1024                                                                                                                                         |
| [Black Forest Labs](https://ai-sdk.dev/providers/ai-sdk-providers/black-forest-labs#image-models) | `flux-2-pro`                                                 | 从 3:7（纵向）至 7:3（横向）                                                                                                                              |
| [Black Forest Labs](https://ai-sdk.dev/providers/ai-sdk-providers/black-forest-labs#image-models) | `flux-2-max`                                                 | 从 3:7（纵向）至 7:3（横向）                                                                                                                              |
| [Black Forest Labs](https://ai-sdk.dev/providers/ai-sdk-providers/black-forest-labs#image-models) | `flux-2-flex`                                                | 从 3:7（纵向）至 7:3（横向）                                                                                                                              |
| [Black Forest Labs](https://ai-sdk.dev/providers/ai-sdk-providers/black-forest-labs#image-models) | `flux-2-klein-9b`                                            | 从 3:7（纵向）至 7:3（横向）                                                                                                                              |
| [Black Forest Labs](https://ai-sdk.dev/providers/ai-sdk-providers/black-forest-labs#image-models) | `flux-2-klein-4b`                                            | 从 3:7（纵向）至 7:3（横向）                                                                                                                              |
| [Black Forest Labs](https://ai-sdk.dev/providers/ai-sdk-providers/black-forest-labs#image-models) | `flux-kontext-pro`                                           | 从 3:7（纵向）至 7:3（横向）                                                                                                                              |
| [Black Forest Labs](https://ai-sdk.dev/providers/ai-sdk-providers/black-forest-labs#image-models) | `flux-kontext-max`                                           | 从 3:7（纵向）至 7:3（横向）                                                                                                                              |
| [Black Forest Labs](https://ai-sdk.dev/providers/ai-sdk-providers/black-forest-labs#image-models) | `flux-pro-1.1-ultra`                                         | 从 3:7（纵向）至 7:3（横向）                                                                                                                              |
| [Black Forest Labs](https://ai-sdk.dev/providers/ai-sdk-providers/black-forest-labs#image-models) | `flux-pro-1.1`                                               | 从 3:7（纵向）至 7:3（横向）                                                                                                                              |
| [Black Forest Labs](https://ai-sdk.dev/providers/ai-sdk-providers/black-forest-labs#image-models) | `flux-pro-1.0-fill`                                          | 从 3:7（纵向）至 7:3（横向）                                                                                                                              |

以上仅列举了 AI SDK 供应商所支持的一小部分图像模型。如需了解更多，请参阅相应供应商的文档。

## 延伸阅读 {#ai-sdk-read-more}

- [转录](/zh-doc-ai-sdk/docs/ai-sdk-core/transcription/)：了解如何使用 AI SDK 转录音频。
- [翻译](/zh-doc-ai-sdk/docs/ai-sdk-core/translation/)：了解如何使用 AI SDK 翻译语音。
- [语音](/zh-doc-ai-sdk/docs/ai-sdk-core/speech/)：了解如何将文本生成语音。
- [视频生成](/zh-doc-ai-sdk/docs/ai-sdk-core/video-generation/)：了解如何使用 AI SDK 生成视频。
