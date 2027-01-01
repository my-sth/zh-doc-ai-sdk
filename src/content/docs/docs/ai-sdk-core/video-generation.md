---
title: "视频生成"
slug: "docs/ai-sdk-core/video-generation"
original: "https://ai-sdk.dev/docs/ai-sdk-core/video-generation"
sourceHash: "71566aa974f0b244dced2abb48779fc7e54751ec7065d6f2b1a6ca82ad3bdcce"
---

视频生成是一项实验性功能。API 可能在未来版本中发生变化。

AI SDK 提供 [`experimental_generateVideo`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-video/) 函数，用于调用视频模型根据给定提示词生成视频。

```tsx
import { experimental_generateVideo as generateVideo } from 'ai';

const { video } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: 'A cat walking on a treadmill',
});
```

可以通过 `base64` 或 `uint8Array` 属性获取视频数据：

```tsx
const base64 = video.base64; // base64 video data
const uint8Array = video.uint8Array; // Uint8Array video data
```

## URL 下载保护 {#url-download-protection}

对供应商发起的轮询请求使用其 `fetch` 选项，最终视频的下载使用 `download` 选项。对于 Node.js 上不可信的 URL，应向两者传入 `guarded-fetch` 传输层（`download: createDownload({ fetch })`）。参见[安全 URL 获取](/zh-doc-ai-sdk/docs/advanced/secure-url-fetching/#core-file-downloads)。

## 设置 {#settings}

### 宽高比 {#aspect-ratio}

宽高比以 `{width}:{height}` 格式的字符串指定。模型仅支持有限的几种宽高比，具体支持情况因模型和供应商而异。

```tsx {7}
import { experimental_generateVideo as generateVideo } from 'ai';

const { video } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: 'A cat walking on a treadmill',
  aspectRatio: '16:9',
});
```

部分模型还接受 `'adaptive'`，使供应商从输入媒体推导输出宽高比，而不是使用固定值。图生视频、视频编辑和视频续写通常需要这种方式，因为输出继承输入的宽高比，显式给出宽高比将被拒绝。

```tsx {7}
import { experimental_generateVideo as generateVideo } from 'ai';

const { video } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: { image: firstFrame, text: 'A cat walking on a treadmill' },
  aspectRatio: 'adaptive',
});
```

### 分辨率 {#resolution}

分辨率以 `{width}x{height}` 格式的字符串指定。模型仅支持特定分辨率，具体支持情况因模型和供应商而异。

```tsx {7}
import { experimental_generateVideo as generateVideo } from 'ai';

const { video } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: 'A serene mountain landscape at sunset',
  resolution: '1280x720',
});
```

### 时长 {#duration}

部分视频模型支持以秒为单位指定生成视频的时长。

```tsx {7}
import { experimental_generateVideo as generateVideo } from 'ai';

const { video } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: 'A timelapse of clouds moving across the sky',
  duration: 5,
});
```

### 帧率（FPS） {#frames-per-second-fps}

部分视频模型允许指定生成视频的每秒帧数。

```tsx {7}
import { experimental_generateVideo as generateVideo } from 'ai';

const { video } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: 'A hummingbird in slow motion',
  fps: 24,
});
```

### 音频生成 {#audio-generation}

部分视频模型能够在生成视频的同时生成音频。通过 `generateAudio` 选项控制此行为：

```tsx {7}
import { experimental_generateVideo as generateVideo } from 'ai';

const { video } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: 'A jazz band playing in a cozy club',
  generateAudio: true,
});
```

### 生成多个视频 {#generating-multiple-videos}

`experimental_generateVideo` 支持一次生成多个视频：

```tsx {7}
import { experimental_generateVideo as generateVideo } from 'ai';

const { videos } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: 'A rocket launching into space',
  n: 3, // number of videos to generate
});
```

`experimental_generateVideo` 会根据需要自动并行调用模型，以生成请求数量的视频。

每个视频模型对单次 API 调用可生成的视频数量都有内部限制。使用 `n` 参数请求多个视频时，AI SDK 会自动管理此限制并适当地分批发起请求。由于计算成本较高，大多数视频模型每次调用仅支持生成 1 个视频。

如有需要，可以通过 `maxVideosPerCall` 设置覆盖该行为：

```tsx
const { videos } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: 'A rocket launching into space',
  maxVideosPerCall: 2, // Override the default batch size
  n: 4, // Will make 2 calls of 2 videos each
});
```

### 图生视频 {#image-to-video-generation}

部分视频模型支持根据输入图像生成视频。可以通过提示对象提供图像：

```tsx {6-9}
import { experimental_generateVideo as generateVideo } from 'ai';

const { video } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: {
    image: 'https://example.com/my-image.png',
    text: 'Animate this image with gentle motion',
  },
});
```

也可以将图像作为 Base64 编码的字符串或 `Uint8Array` 提供：

```tsx
const { video } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: {
    image: imageBase64String, // or imageUint8Array
    text: 'Animate this image',
  },
});
```

### 首帧和尾帧 {#first-and-last-frame}

部分视频模型支持首尾帧生成，即提供视频的起始帧和／或结束帧。使用 `frameImages` 选项，以不依赖供应商的方式传递带有角色标记的图像：

```tsx {4-13}
const { video } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: 'The cat walks across the scene and transforms into a dog by the end',
  frameImages: [
    {
      image: 'https://example.com/first-frame.png',
      frameType: 'first_frame',
    },
    {
      image: 'https://example.com/last-frame.png',
      frameType: 'last_frame',
    },
  ],
});
```

### 参考输入 {#reference-inputs}

部分视频模型支持参考素材生成视频，允许提供一张或多张参考图像或视频，让模型将这些参考素材融入生成的视频。通过 `inputReferences` 选项以不依赖供应商的方式传递这些输入：

```tsx {4-7}
const { video } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: 'The two characters meet in a bustling market',
  inputReferences: [
    'https://example.com/character-1.png',
    'https://example.com/character-2.png',
  ],
});
```

对于基于 URL 的参考视频，请使用对象形式，并显式指定 `mediaType`：

```tsx {4-9}
const { video } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: 'Match the motion in the reference clip',
  inputReferences: [
    {
      data: 'https://example.com/reference.mp4',
      mediaType: 'video/mp4',
    },
  ],
});
```

供应商根据媒体类型（图像或视频）路由各个参考对象。如果某种参考类型不受支持，会发出警告（例如仅接受参考图像的供应商会警告并忽略参考视频）。

### 提供随机种子 {#providing-a-seed}

可以向 `experimental_generateVideo` 函数提供随机种子来控制视频生成过程的输出。若模型支持，相同的种子总会产生相同的视频。

```tsx {7}
import { experimental_generateVideo as generateVideo } from 'ai';

const { video } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: 'A cat walking on a treadmill',
  seed: 1234567890,
});
```

### 供应商专属设置 {#provider-specific-settings}

视频模型通常具有供应商专属设置，甚至是模型专属设置。可以通过 `providerOptions` 参数将这些设置传递给 `experimental_generateVideo` 函数。对应供应商的选项会成为请求体属性。

```tsx {8-10}
import { experimental_generateVideo as generateVideo } from 'ai';
import { fal } from '@ai-sdk/fal';

const { video } = await generateVideo({
  model: fal.video('luma-dream-machine/ray-2'),
  prompt: 'A cat walking on a treadmill',
  aspectRatio: '16:9',
  providerOptions: {
    fal: { loop: true, motionStrength: 0.8 },
  },
});
```

### 中止信号和超时 {#abort-signals-and-timeouts}

`experimental_generateVideo` 接受可选的 [`AbortSignal`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) 类型的 `abortSignal` 参数，可以用于中止视频生成过程或设置超时。

```ts {7}
import { experimental_generateVideo as generateVideo } from 'ai';

const { video } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: 'A cat walking on a treadmill',
  abortSignal: AbortSignal.timeout(60000), // Abort after 60 seconds
});
```

视频生成通常比图像生成耗时更长。请根据模型及视频长度，考虑设置较长的超时（60 秒或更长）。

### 轮询 {#polling}

对于支持异步生成的模型，SDK 会轮询供应商，直到视频就绪。如果你在更新较早的 fal 示例，请将 `providerOptions.fal.pollTimeoutMs` 移到 `poll.timeoutMs`。设置 `poll.intervalMs` 可以控制 SDK 检查状态的频率：

```tsx {8-11}
import { experimental_generateVideo as generateVideo } from 'ai';
import { fal } from '@ai-sdk/fal';

const { video } = await generateVideo({
  model: fal.video('luma-dream-machine/ray-2'),
  prompt: 'A cinematic timelapse of a city from dawn to dusk',
  duration: 10,
  poll: {
    intervalMs: 5000, // Check every 5 seconds (default)
    timeoutMs: 600000, // Timeout after 10 minutes (default)
  },
});
```

对于提供自己 sleep 原语的持久化工作流，可将其传为 `poll.delay`。自定义延迟同时用于轮询间隔和 Webhook 超时。

### Webhook {#webhooks}

对于原生支持 Webhook 的模型，请传入一个 `webhook` 工厂函数，它返回一个公开 URL 和一个在应用收到 Webhook 请求时完成的 Promise：

```tsx {8-15}
import { fal } from '@ai-sdk/fal';
import { experimental_generateVideo as generateVideo } from 'ai';
import { createWebhook } from './create-webhook';

const { video } = await generateVideo({
  model: fal.video('luma-dream-machine/ray-2'),
  prompt: 'A cinematic timelapse of a city from dawn to dusk',
  poll: {
    timeoutMs: 600000, // Wait up to 10 minutes for the webhook
  },
  webhook: async () => {
    const { url, received } = await createWebhook();
    return { url, received };
  },
});
```

`createWebhook` 是应用专属的辅助函数，在返回之前注册一个 Webhook 监听器。其 `received` Promise 必须以请求的 `headers` 和 `body` 完成。SDK 将 `url` 发送给供应商，等待 `received`，然后获取已完成的视频。

可以同时提供 `poll` 和 `webhook`。对于原生支持 Webhook 的模型，`poll.timeoutMs` 限制 SDK 等待通知的时间。如果模型不支持 Webhook，SDK 会回退到轮询，并使用所提供的间隔和超时。

### 自定义请求标头 {#custom-headers}

`experimental_generateVideo` 接受可选的 `Record<string, string>` 类型的 `headers` 参数，可用于为视频生成请求添加自定义标头。

```ts {7}
import { experimental_generateVideo as generateVideo } from 'ai';

const { video } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: 'A cat walking on a treadmill',
  headers: { 'X-Custom-Header': 'custom-value' },
});
```

### 警告 {#warnings}

如果模型返回警告（例如参数不受支持），可在响应的 `warnings` 属性中获取。

```tsx
const { video, warnings } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: 'A cat walking on a treadmill',
});
```

### 额外的供应商元数据 {#additional-provider-specific-metadata}

某些供应商为整体结果或单个视频提供额外元数据。

```tsx
const prompt = 'A cat walking on a treadmill';

const { video, providerMetadata } = await generateVideo({
  model: fal.video('luma-dream-machine/ray-2'),
  prompt,
});

// Access provider-specific metadata
const videoMetadata = providerMetadata.fal?.videos[0];
console.log({
  duration: videoMetadata?.duration,
  fps: videoMetadata?.fps,
  width: videoMetadata?.width,
  height: videoMetadata?.height,
});
```

返回的 `providerMetadata` 外层键是供应商名称，内层值是元数据。元数据通常包含一个 `videos` 键，其值为与顶层 `videos` 键长度相同的数组。

当通过 `n > 1` 生成多个视频时，还可以通过 `responses` 数组访问每次调用的元数据：

```tsx
const { videos, responses } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: 'A rocket launching into space',
  n: 5, // May require multiple API calls
});

// Access metadata from each individual API call
for (const response of responses) {
  console.log({
    timestamp: response.timestamp,
    modelId: response.modelId,
    // Per-call provider metadata (lossless)
    providerMetadata: response.providerMetadata,
  });
}
```

### 错误处理 {#error-handling}

当 `experimental_generateVideo` 无法生成有效视频时，将抛出 [`AI_NoVideoGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-video-generated-error/)。

当 AI 供应商未能生成视频时，可能出现该错误，原因如下：

- 模型未能生成响应。
- 模型生成的响应无法解析。

此错误保留以下信息，便于记录问题：

- `responses`：视频模型响应的元数据，包括时间戳、模型和标头。
- `cause`：错误的原因，可用于更详尽的错误处理。

```ts
import {
  experimental_generateVideo as generateVideo,
  NoVideoGeneratedError,
} from 'ai';

try {
  await generateVideo({ model, prompt });
} catch (error) {
  if (NoVideoGeneratedError.isInstance(error)) {
    console.log('NoVideoGeneratedError');
    console.log('Cause:', error.cause);
    console.log('Responses:', error.responses);
  }
}
```

## 视频模型 {#video-models}

| 供应商                                                                        | 模型                         | 能力                                                                       |
| ------------------------------------------------------------------------------- | ----------------------------- | ------------------------------------------------------------------------------ |
| [Black Forest Labs](https://ai-sdk.dev/providers/ai-sdk-providers/black-forest-labs#video-models) | `flux-3.1-video`              | 文生视频, 图生视频, 图像/视频/音频参考, 生成音频  |
| [Black Forest Labs](https://ai-sdk.dev/providers/ai-sdk-providers/black-forest-labs#video-models) | `flux-3-video`                | 文生视频, 图生视频, 关键帧, 视频续写, 生成音频 |
| [FAL](https://ai-sdk.dev/providers/ai-sdk-providers/fal#video-models)                             | `luma-dream-machine/ray-2`    | 文生视频, 图生视频                                                  |
| [FAL](https://ai-sdk.dev/providers/ai-sdk-providers/fal#video-models)                             | `minimax-video`               | 文生视频                                                                  |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google#video-models)                       | `veo-2.0-generate-001`        | 文生视频, 每次调用最多4个视频                                         |
| [Google Vertex](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex#video-models)         | `veo-3.1-generate-001`        | 文生视频, 生成音频                                                |
| [Google Vertex](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex#video-models)         | `veo-3.1-fast-generate-001`   | 文生视频, 生成音频                                                |
| [Google Vertex](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex#video-models)         | `veo-3.0-generate-001`        | 文生视频, 生成音频                                                |
| [Google Vertex](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex#video-models)         | `veo-3.0-fast-generate-001`   | 文生视频, 生成音频                                                |
| [Google Vertex](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex#video-models)         | `veo-2.0-generate-001`        | 文生视频, 每次调用最多4个视频                                         |
| [Kling AI](https://ai-sdk.dev/providers/ai-sdk-providers/klingai#video-models)                    | `kling-v2.6-t2v`              | 文生视频                                                                  |
| [Kling AI](https://ai-sdk.dev/providers/ai-sdk-providers/klingai#video-models)                    | `kling-v2.6-i2v`              | 图生视频                                                                 |
| [Kling AI](https://ai-sdk.dev/providers/ai-sdk-providers/klingai#video-models)                    | `kling-v2.6-motion-control`   | 运动控制                                                                 |
| [Replicate](https://ai-sdk.dev/providers/ai-sdk-providers/replicate#video-models)                 | `minimax/video-01`            | 文生视频                                                                  |
| [xAI](https://ai-sdk.dev/providers/ai-sdk-providers/xai#video-models)                             | `grok-imagine-video`          | 文生视频, 图生视频, 编辑, 续写, 参考素材生成视频                         |
| [xAI](https://ai-sdk.dev/providers/ai-sdk-providers/xai#video-models)                             | `grok-imagine-video-1.5`      | 文生视频, 图生视频, 编辑, 续写, 参考素材生成视频 (支持参考音频)  |
| [xAI](https://ai-sdk.dev/providers/ai-sdk-providers/xai#video-models)                             | `grok-imagine-video-1.5-lite` | 文生视频, 图生视频                                                  |

以上仅列举了 AI SDK 供应商所支持的一小部分视频模型。如需了解更多，请参阅相应供应商的文档。

## 延伸阅读 {#ai-sdk-read-more}

- [语言模型中间件](/zh-doc-ai-sdk/docs/ai-sdk-core/middleware/)：了解如何使用中间件增强语言模型行为。
- [技能上传](/zh-doc-ai-sdk/docs/ai-sdk-core/skill-uploads/)：了解如何上传技能并使用供应商引用。
- [批处理](/zh-doc-ai-sdk/docs/ai-sdk-core/batch/)：了解如何处理异步批次。
- [供应商与模型管理](/zh-doc-ai-sdk/docs/ai-sdk-core/provider-management/)：了解如何使用多个供应商与模型。
