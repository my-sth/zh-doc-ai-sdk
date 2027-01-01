---
title: "experimental_generateVideo"
slug: "docs/reference/ai-sdk-core/generate-video"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/generate-video"
sourceHash: "2b9ca72a67a2e83af630bdb87e2017a119b5a44acf7ff31af946d63e275518bc"
---

视频生成是一项实验性功能。API 可能在未来的版本中发生变化。

使用视频模型，根据给定的提示词生成视频。

它非常适合需要以编程方式生成视频的场景，例如制作视觉内容、动画，或根据图片生成视频。

```ts
import { experimental_generateVideo as generateVideo } from 'ai';

const { videos } = await generateVideo({
  model: "google/veo-3.1-generate-001",
  prompt: 'A cat walking on a treadmill',
  aspectRatio: '16:9',
});

console.log(videos);
```

## 导入 {#import}

```
import { experimental_generateVideo } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `model` (`VideoModelV4`): 要使用的视频模型。
- `prompt` (`string | GenerateVideoPrompt`): 用于生成视频的输入提示词。
  - `object`
    - `image` (`DataContent`): 图生视频的输入图片。可以是 URL 字符串、Base64 编码的字符串、`Uint8Array`、`ArrayBuffer` 或 `Buffer`。
    - `text` (`string`): 文本提示词。
- `n?` (`number`): 要生成的视频数量。默认值：1。
- `aspectRatio?` (`string`): 要生成的视频的宽高比。格式为 `{width}:{height}`，或者使用 `'adaptive'` 继承输入媒体（例如首帧图片或源视频）的宽高比。是否支持 `'adaptive'` 取决于供应商。
- `resolution?` (`string`): 要生成的视频分辨率。格式为 `{width}x{height}`。
- `duration?` (`number`): 视频时长，单位为秒。
- `fps?` (`number`): 视频的每秒帧数。
- `seed?` (`number`): 视频生成使用的随机种子。
- `frameImages?` (`Array<{ image: DataContent; frameType: "first_frame" | "last_frame" }>`): 带有角色标记的输入图片，用于指定首尾帧的视频生成。
- `inputReferences?` (`Array<DataContent | { data: DataContent; mediaType?: string }>`): 用于参考生成视频的参考图片或视频输入。以 URL 提供视频参考时，请使用明确指定 `mediaType` 的对象形式。供应商根据每项参考素材的媒体类型进行分流，并在不支持某种参考素材时发出警告。
- `generateAudio?` (`boolean`): 模型是否在生成视频的同时生成音频。
- `providerOptions?` (`ProviderOptions`): 额外的供应商专属选项。
- `maxVideosPerCall?` (`number`): 每次 API 调用最多生成的视频数量。当 `n` 超过此值时，会发起多次 API 调用。
- `maxRetries?` (`number`): 最大重试次数。默认值：2。
- `abortSignal?` (`AbortSignal`): 可选的中止信号，用于取消调用。
- `headers?` (`Record<string, string>`): 请求的额外 HTTP 请求头。
- `download?` (`(options: { url: URL; abortSignal?: AbortSignal }) => Promise<{ data: Uint8Array; mediaType: string | undefined }>`): 用于从 URL 获取视频的自定义下载函数。可以通过 `ai` 中的 `createDownload()` 创建具有自定义大小限制（例如 `createDownload({ maxBytes: 50 * 1024 * 1024 })`）或自定义 fetch 传输方式的下载函数（例如在 Node.js 中处理不受信任的 URL 时，搭配 `guarded-fetch` 使用 `createDownload({ fetch })`）。默认值：内置下载函数，大小限制为 2 GiB。
- `poll?` (`object`): 异步启动/状态查询流程的轮询配置。
  - `object`
    - `intervalMs?` (`number`): 状态检查之间的间隔，单位为毫秒。默认值：5000。
    - `timeoutMs?` (`number`): 等待完成的最长时间，单位为毫秒，包含等待 webhook 通知的时间。默认值：600000（10 分钟）。
    - `delay?` (`(delayInMs: number, options?: { abortSignal?: AbortSignal }) => PromiseLike<void>`): 用于轮询间隔和 webhook 超时的自定义延迟实现。适用于持久化工作流的休眠函数。默认值：内置计时器实现的延迟。
- `webhook?` (`() => PromiseLike<{ url: string; received: PromiseLike<VideoModelV4OperationWebhook> }>`): 针对支持 webhook 通知的供应商所使用的 webhook 工厂函数。如果提供此函数且模型支持 webhook，SDK 将使用 webhook 代替轮询。该函数应返回一个供供应商发送通知的 URL，以及一个在收到通知时兑现的 `received` Promise。还可以提供 `poll` 选项来配置 webhook 超时和轮询回退。

### 返回值 {#returns}

- `video` (`GeneratedFile`): SDK 可获取的第一个视频。对于仅上传的结果，访问此属性会抛出 `NoVideoGeneratedError`；请改用 `uploadedVideos`。
  - `GeneratedFile`
    - `base64` (`string`): 以 Base64 编码的字符串形式表示的视频。
    - `uint8Array` (`Uint8Array`): 以 Uint8Array 形式表示的视频。
    - `mediaType` (`string`): 视频的 IANA 媒体类型（例如 video/mp4）。
- `videos` (`Array<GeneratedFile>`): 所有已生成的视频。
  - `GeneratedFile`
    - `base64` (`string`): 以 Base64 编码的字符串形式表示的视频。
    - `uint8Array` (`Uint8Array`): 以 Uint8Array 形式表示的视频。
    - `mediaType` (`string`): 视频的 IANA 媒体类型（例如 video/mp4）。
- `uploadedVideos` (`number`): 供应商直接交付到调用方管理的存储中的视频数量。这些视频不会被下载，也不包含在 `videos` 中。
- `warnings` (`Warning[]`): 来自模型供应商的警告（例如不受支持的配置）。
- `providerMetadata?` (`VideoModelProviderMetadata`): 来自供应商的可选元数据。外层键是供应商名称，内部值为元数据。元数据通常包含一个 `videos` 键，其值为与顶层 `videos` 键长度相同的数组。具体细节取决于供应商。
- `responses` (`Array<VideoModelResponseMetadata>`): 供应商返回的响应元数据。如果对模型进行了多次调用，就可能有多个响应。
  - `VideoModelResponseMetadata`
    - `timestamp` (`Date`): 生成响应开始时的时间戳。
    - `modelId` (`string`): 用于生成响应的响应模型 ID。
    - `headers?` (`Record<string, string>`): 响应头。
    - `providerMetadata?` (`VideoModelProviderMetadata`): 此次 API 调用专属的供应商元数据。当进行了多次调用时，可用于访问每次调用的元数据。
