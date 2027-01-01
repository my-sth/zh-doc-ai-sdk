---
title: "streamTranscription"
slug: "docs/reference/ai-sdk-core/stream-transcription"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/stream-transcription"
sourceHash: "857381900f13d6da507c666c8a0bf36e3c8192ab787b51c1f970afbbc0bcebf4"
---

使用支持流式传输的转录模型，将实时原始音频流式转换为转录文本。

```ts
import { streamTranscription } from 'ai';
import { openai } from '@ai-sdk/openai';

const result = streamTranscription({
  model: openai.transcription('gpt-realtime-whisper'),
  audio: audioStream, // ReadableStream<Uint8Array | string>
  inputAudioFormat: { type: 'audio/pcm', rate: 24000 },
});

for await (const part of result.fullStream) {
  if (part.type === 'transcript-delta') {
    process.stdout.write(part.delta);
  }
}

console.log(await result.text);
```

## 导入 {#import}

```
import { streamTranscription } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `model` (`TranscriptionModelV4`)：要使用的转录模型。模型必须支持流式传输（`doStream`）。字符串形式的模型 ID 通过全局供应商（默认 AI Gateway）解析，全局供应商支持使用受支持的模型（例如 `openai/gpt-realtime-whisper`、`xai/grok-stt`）进行流式转录：`streamTranscription({ model: 'openai/gpt-realtime-whisper', ... })`。
- `audio` (`ReadableStream<Uint8Array | string>`)：待转录的原始音频数据块。`Uint8Array` 数据块包含原始音频字节；`string` 数据块包含经过 base64 编码的原始音频字节。
- `inputAudioFormat` (`{ type: string; rate?: number }`)：原始音频数据块的输入音频格式，例如 `{ type: "audio/pcm", rate: 24000 }`。支持的类型取决于供应商（例如 `audio/pcm`、`audio/pcmu`、`audio/pcma`）。
- `providerOptions?` (`Record<string, JSONObject>`)：其他供应商专属选项。
- `abortSignal?` (`AbortSignal`)：用于取消调用的可选中止信号。
- `headers?` (`Record<string, string>`)：额外的 HTTP/WebSocket 请求头（如果供应商支持）。
- `includeRawChunks?` (`boolean`)：为 true 时，供应商会在流中将原始供应商数据块作为 `raw` 组成部分包含进来。
- `telemetry?` (`TelemetryOptions`)：遥测配置。实验性生命周期回调使用 experimental_onStreamTranscriptionStart 和 experimental_onStreamTranscriptionEnd。音频流消费完成后发出结束事件，其中包含最终输入的字节长度。

### 返回值 {#returns}

- `fullStream` (`AsyncIterableStream<TranscriptionStreamPart>`)：由转录组成部分构成的单消费者实时流，包括 `transcript-delta`、`transcript-partial`、`transcript-final`、`raw` 和 `error`。同时需要流组成部分和最终结果时，请在访问任何结果 Promise 之前访问此流一次。如果先访问结果 Promise，流会在内部被消费，导致 `fullStream` 无法使用。
- `text` (`Promise<string>`)：音频输入的完整转录文本。
- `segments` (`Promise<Array<{ text: string; startSecond: number; endSecond: number }>>`)：带时间信息的最终转录片段（如果可用）。
- `language` (`Promise<string | undefined>`)：ISO-639-1 格式的转录文本语言（如果可用）。
- `durationInSeconds` (`Promise<number | undefined>`)：转录文本的时长（秒，如果可用）。
- `warnings` (`Promise<Warning[]>`)：调用中的警告，例如不支持的设置。在供应商发出流开始信号时兑现。
- `responses` (`Promise<Array<TranscriptionModelResponseMetadata>>`)：响应元数据（时间戳、模型 ID、响应头）。
- `providerMetadata` (`Promise<Record<string, JSONObject>>`)：其他供应商专属元数据。

结果 Promise 随流的消费而敲定。如果提前停止消费 `fullStream`（例如使用 `break` 跳出循环），底层供应商连接会关闭，尚未敲定的结果 Promise 会拒绝。

## 传输格式（实验性） {#wire-format-experimental}

通过 WebSocket 传输流式转录时，使用 `@ai-sdk/provider-utils` 中定义的实验性转录流封装格式（`experimental_parseTranscriptionStreamClientFrame`、`experimental_serializeTranscriptionStreamPart`、`experimental_parseTranscriptionStreamPart`）进行序列化：客户端发送一个 `transcription-stream.start` TEXT 帧，以 BINARY 帧发送音频，再发送一个 `transcription-stream.audio-done` TEXT 帧。服务器的每个 TEXT 帧都是一个经过 JSON 序列化的转录流组成部分。AI Gateway 实现了该封装格式的服务端。

## 延伸阅读 {#ai-sdk-read-more}

- [generateSpeech](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-speech/)：generateSpeech 的 API 参考。
- [experimental_streamSpeech](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-speech/)：experimental_streamSpeech 的 API 参考。
- [experimental_generateVideo](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-video/)：experimental_generateVideo 的 API 参考。
- [experimental_decide](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/decide/)：使用决策模型，根据共享状态回答带类型的问题。
