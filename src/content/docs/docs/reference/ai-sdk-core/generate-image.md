---
title: "generateImage"
slug: "docs/reference/ai-sdk-core/generate-image"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/generate-image"
sourceHash: "4e9c062fdf962cb286a1c50abc0f4dacb6adb11fbc67e0e20f2fa2d576a373d0"
---

使用图像模型，根据给定的提示词生成图像。

非常适合需要以编程方式生成图像的场景，例如创作视觉内容或生成用于数据增强的图像。

```ts
import { generateImage } from 'ai';

const { images } = await generateImage({
  model: "openai/gpt-image-2.5-sunburst",
  prompt: 'A futuristic cityscape at sunset',
  n: 3,
  size: '1024x1024',
});

console.log(images);
```

## 导入 {#import}

```
import { generateImage } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `model` (`ImageModelV4`)：使用的图像模型。
- `prompt` (`string | GenerateImagePrompt`)：用于生成图像的输入提示词。
  - `object`
    - `images` (`Array<DataContent>`)：每个图像项可以是 Base64 编码的字符串、`Uint8Array`、`ArrayBuffer` 或 `Buffer`。
    - `text` (`string`)：文本提示词。
    - `mask` (`DataContent`)：Base64 编码的字符串、`Uint8Array`、`ArrayBuffer` 或 `Buffer`。
- `n?` (`number`)：要生成的图像数量。
- `size?` (`string`)：所生成图像的尺寸。格式：`{width}x{height}`。
- `aspectRatio?` (`string`)：所生成图像的宽高比。格式：`{width}:{height}`。
- `seed?` (`number`)：图像生成使用的随机种子。
- `providerOptions?` (`ProviderOptions`)：额外的供应商专属选项。
- `maxImagesPerCall?` (`number`)：每次 API 调用最多生成的图像数量。如果 n 超过此值，会发起多次 API 调用。
- `maxRetries?` (`number`)：每次图像模型调用的最大重试次数，包括未分类空响应后的重试。供应商标记为不可重试的空响应不会重试。默认值：2。
- `abortSignal?` (`AbortSignal`)：用于取消调用的可选中止信号。
- `headers?` (`Record<string, string>`)：请求使用的额外 HTTP 请求头。

### 返回值 {#returns}

- `image` (`GeneratedFile`)：生成的第一张图像。
  - `GeneratedFile`
    - `base64` (`string`)：以 Base64 编码字符串表示的图像。
    - `uint8Array` (`Uint8Array`)：以 Uint8Array 表示的图像。
    - `text?` (`string | undefined`)：将图像解码为 UTF-8 字符串（适用于 SVG）。SDK 返回的文件始终填充此字段。
    - `mediaType` (`string`)：图像的 IANA 媒体类型。
- `images` (`Array<GeneratedFile>`)：生成的所有图像。
  - `GeneratedFile`
    - `base64` (`string`)：以 Base64 编码字符串表示的图像。
    - `uint8Array` (`Uint8Array`)：以 Uint8Array 表示的图像。
    - `text?` (`string | undefined`)：将图像解码为 UTF-8 字符串（适用于 SVG）。SDK 返回的文件始终填充此字段。
    - `mediaType` (`string`)：图像的 IANA 媒体类型。
- `warnings` (`Warning[]`)：模型供应商发出的警告（例如不支持的设置）。
- `usage` (`ImageModelUsage`)：图像生成的用量统计。
  - `ImageModelUsage`
    - `imagesGenerated` (`number`)：生成的图像总数。
- `providerMetadata?` (`ImageModelProviderMetadata`)：供应商提供的可选元数据。外层键为供应商名称，内层值为元数据。元数据中始终包含一个 `images` 键，它对应一个与顶层 `images` 数组长度相同的数组。具体内容取决于供应商。
- `responses` (`Array<ImageModelResponseMetadata>`)：供应商提供的响应元数据。如果对模型进行了多次调用，可能存在多个响应。
  - `ImageModelResponseMetadata`
    - `timestamp` (`Date`)：开始生成响应的时间戳。
    - `modelId` (`string`)：用于生成响应的模型 ID。
    - `headers?` (`Record<string, string>`)：响应头。

## 延伸阅读 {#ai-sdk-read-more}

- [streamTranscription](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-transcription/)：streamTranscription API 参考。
- [transcribe](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/transcribe/)：transcribe API 参考。
- [generateSpeech](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-speech/)：generateSpeech API 参考。
- [experimental_streamSpeech](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-speech/)：experimental_streamSpeech API 参考。
