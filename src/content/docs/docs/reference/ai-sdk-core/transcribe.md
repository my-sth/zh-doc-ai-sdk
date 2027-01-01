---
title: "transcribe"
slug: "docs/reference/ai-sdk-core/transcribe"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/transcribe"
sourceHash: "8f3b06b5196339fd58e7e2ff51b739e5e056164f72d5c17c5a4365688a40e1c3"
---

根据音频文件生成转录文本。

```ts
import { transcribe } from 'ai';
import { openai } from '@ai-sdk/openai';
import { readFile } from 'fs/promises';

const { text: transcript } = await transcribe({
  model: openai.transcription('gpt-4o-transcribe'),
  audio: await readFile('audio.mp3'),
});

console.log(transcript);
```

## 导入 {#import}

```
import { transcribe } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `model` (`TranscriptionModelV4`)：要使用的转录模型。
- `audio` (`DataContent (string | Uint8Array | ArrayBuffer | Buffer) | URL`)：用于生成转录文本的音频文件。对于原生支持 URL 的模型，HTTP(S) URL 会直接发送给模型，除非提供了自定义下载函数；对于其他模型，音频会下载到本地。
- `timestampGranularities?` (`Array<'word' | 'segment'>`)：请求的词级及片段级时间信息。OpenAI、Azure Speech、Vertex Gemini 和 xAI 适配器支持此选项。显式供应商选项具有更高优先级；无法提供请求的时间信息时，这些适配器会发出警告。AI Gateway 会警告它不会转发该选项；请使用供应商选项或直接使用供应商模型。省略该选项以保留供应商默认值。空数组表示不请求额外的时间信息，但不会抑制默认返回的时间信息。
- `providerOptions?` (`Record<string, JSONObject>`)：其他供应商专属选项。
- `maxRetries?` (`number`)：最大重试次数。默认值：2。
- `abortSignal?` (`AbortSignal`)：用于取消调用的可选中止信号。
- `headers?` (`Record<string, string>`)：请求的额外 HTTP 请求头。
- `telemetry?` (`TelemetryOptions`)：遥测配置。支持 functionId、recordInputs、recordOutputs、isEnabled 及单次调用的集成。
- `download?` (`(options: { url: URL; abortSignal?: AbortSignal }) => Promise<{ data: Uint8Array; mediaType: string | undefined }>`)：用于从 URL 获取音频的自定义下载函数。提供此选项会强制本地下载，即使模型原生支持 URL。使用 `ai` 中的 `createDownload()` 可创建带自定义大小限制（例如 `createDownload({ maxBytes: 50 * 1024 * 1024 })`）或 fetch 传输方式的下载函数（例如在 Node.js 上，针对不受信任的 URL，将 `createDownload({ fetch })` 与 `guarded-fetch` 配合使用）。默认行为：支持时使用原生 URL 转录，否则使用限制为 2 GiB 的内置下载功能。

### 返回值 {#returns}

- `text` (`string`)：根据音频输入生成的完整转录文本。
- `segments` (`Array<{ text: string; startSecond: number; endSecond: number }>`)：转录片段数组，每个片段包含部分转录文本及其以秒为单位的开始、结束时间。
- `words?` (`Array<{ text: string; startSecond: number; endSecond: number }>`)：适配器暴露的词级时间信息，包括默认返回的时间信息。不可用时为 undefined。保留现有 segments 的行为：部分供应商也会将词级时间信息放入 segments。
- `language` (`string | undefined`)：ISO-639-1 格式的转录文本语言，例如英语为 "en"。
- `durationInSeconds` (`number | undefined`)：转录文本的时长（秒）。
- `warnings` (`Warning[]`)：模型供应商发出的警告（例如不支持的设置）。
- `providerMetadata?` (`Record<string, JSONObject>`)：来自供应商的可选元数据。外层键为供应商名称，内层值为元数据。具体内容取决于供应商。
- `responses` (`Array<TranscriptionModelResponseMetadata>`)：供应商的响应元数据。如果进行了多次模型调用，可能存在多个响应。
  - `TranscriptionModelResponseMetadata`
    - `timestamp` (`Date`)：生成响应开始的时间戳。
    - `modelId` (`string`)：用于生成响应的响应模型 ID。
    - `headers?` (`Record<string, string>`)：响应头。

## 延伸阅读 {#ai-sdk-read-more}

- [experimental_streamSpeech](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-speech/)：experimental_streamSpeech 的 API 参考。
- [experimental_generateVideo](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-video/)：experimental_generateVideo 的 API 参考。
- [experimental_decide](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/decide/)：使用决策模型，根据共享状态回答带类型的问题。
- [experimental_extract](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/extract/)：使用提取模型，从共享状态提取带类型的字段值。
