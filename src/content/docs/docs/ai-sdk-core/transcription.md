---
title: "语音转录"
slug: "docs/ai-sdk-core/transcription"
original: "https://ai-sdk.dev/docs/ai-sdk-core/transcription"
sourceHash: "7ee59c9bd4247f54c34f760688636d4e27eb28833fca2bb60283d95aee383861"
---

AI SDK 提供 [`transcribe`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/transcribe/) 函数，用于调用转录模型进行音频转录。

```ts
import { transcribe } from 'ai';
import { openai } from '@ai-sdk/openai';
import { readFile } from 'fs/promises';

const transcript = await transcribe({
  model: openai.transcription('whisper-1'),
  audio: await readFile('audio.mp3'),
});
```

`audio` 属性可以是 `Uint8Array`、`ArrayBuffer`、`Buffer`、`string`（Base64 编码的音频数据）或 `URL`。

获取生成的转录文本：

```ts
const text = transcript.text; // transcript text e.g. "Hello, world!"
const segments = transcript.segments; // array of segments with start and end times, if available
const words = transcript.words; // word timings, when the provider returns them separately from segments
const language = transcript.language; // language of the transcript e.g. "en", if available
const durationInSeconds = transcript.durationInSeconds; // duration of the transcript in seconds, if available
```

## 单词和片段的时间戳 {#word-and-segment-timings}

使用 `timestampGranularities` 请求用于高亮的单词级时间戳，以及用于字幕的片段级时间戳：

```ts
const transcript = await transcribe({
  model: openai.transcription('whisper-1'),
  audio: await readFile('audio.mp3'),
  timestampGranularities: ['word', 'segment'],
});

console.log(transcript.words);
console.log(transcript.segments);
console.log(transcript.warnings);
```

OpenAI、Azure Speech、Vertex Gemini、xAI 和 Cohere 适配器支持此选项。显式供应商设置优先于通用请求。当请求的粒度不可用，或被供应商设置禁用时，这些适配器会发出警告。其他适配器可独立进行更新；在支持通用选项之前，请使用各自的供应商选项进行时间戳控制。

`words` 是可选的，仅在适配器提供单词时间戳时包含相应信息。即使未显式请求，时间戳也可能默认返回。`segments` 保持已有的供应商特定行为：Vertex Gemini 和 xAI 在此返回单词，OpenAI 在未返回片段时回退到单词。SDK 不会根据单词级时间戳构造字幕片段。

省略 `timestampGranularities` 会保留供应商默认设置。空数组表示不请求额外的时间戳细节，但不会阻止供应商默认返回的时间戳。旧版 V2 和 V3 模型适配器会警告不支持此通用选项。

目前 AI Gateway 会发出警告，说明它不会转发这个通用时间戳选项。请使用 `providerOptions` 中的供应商特定时间戳控制，或直接使用供应商模型实例。当 Gateway 的响应包含标准化单词时间戳时，它将公开 `words`。

## 遥测 {#telemetry}

`transcribe` 和 `streamTranscription` 接受标准 `telemetry` 选项。注册的集成会收到开始、结束和错误事件，其中包含供应商和模型、音频字节长度和媒体类型、最终转录文本、警告、响应元数据、供应商元数据，以及供应商报告的用量。自定义集成通过仍处于实验阶段的 `experimental_onStreamTranscriptionStart` 和 `experimental_onStreamTranscriptionEnd` 回调接收流式转录生命周期；错误仍使用 `onError`。
包装或委托其他遥测集成的集成必须显式转发这些实验性回调，才能观测流式转录。

```ts {5-7}
const transcript = await transcribe({
  model: openai.transcription('gpt-4o-transcribe'),
  audio: await readFile('audio.mp3'),
  telemetry: {
    functionId: 'transcribe-customer-call',
  },
});
```

遥测事件不包含原始音频。对于流式转录，最终字节长度仅在输入流消费完毕且转录结束后发出。使用 `recordInputs: false` 或 `recordOutputs: false`，防止集成记录敏感的输入或输出字段。

对于 SDK 下载的 URL 音频，下载得到的媒体类型会传给供应商，并在成功的遥测事件中报告。当供应商原生获取 URL 时，音频字节长度和媒体类型为 undefined，因为 SDK 不会检查音频。如果下载或解码输入音频失败，仍然会在关联的错误事件前发出开始事件，但由于准备工作尚未完成，音频字节长度和媒体类型可能为 undefined。

## 流式转录 {#streaming-transcription}

当拥有实时原始音频，并且需要在完整音频流结束前获得转录更新时，请使用 `streamTranscription`。该函数使用支持流式传输的转录模型；供应商选项用于配置供应商特定行为，但流式操作由函数本身选择。

```ts
import { openai } from '@ai-sdk/openai';
import { streamTranscription } from 'ai';

const result = streamTranscription({
  model: openai.transcription('gpt-realtime-whisper'),
  audio: audioStream, // ReadableStream<Uint8Array | string>
  inputAudioFormat: { type: 'audio/pcm', rate: 24000 },
  providerOptions: {
    openai: {
      language: 'en',
      streaming: {
        delay: 'low',
      },
    },
  },
});

for await (const part of result.fullStream) {
  if (part.type === 'transcript-delta') {
    process.stdout.write(part.delta);
  }

  if (part.type === 'transcript-partial') {
    console.log('partial:', part.text);
  }

  if (part.type === 'transcript-final') {
    console.log('final:', part.text);
  }
}

console.log(await result.text);
```

`fullStream` 是一个单消费者实时流，只能访问一次。若同时需要流中的各个部分和最终结果，应先访问 `fullStream`，并在消费期间或之后等待结果 Promise。如果先访问结果 Promise，内部就会消费该流，此后 `fullStream` 将不再可用。这样可避免为实时音频保留无界的回放缓冲区。

获取最终转录元数据：

```ts
const text = await result.text; // final transcript text
const segments = await result.segments; // final segments with timing, if available
const language = await result.language; // language of the transcript, if available
const durationInSeconds = await result.durationInSeconds; // duration in seconds, if available
```

`audio` 流必须包含原始音频块。`Uint8Array` 块是原始字节；`string` 块是 Base64 编码的原始字节。请始终将 `inputAudioFormat` 设置为与发送的音频块匹配。

字符串模型 ID 通过全局供应商解析（默认为 AI Gateway）。AI Gateway 支持部分模型的流式转录（例如 `openai/gpt-realtime-whisper`、`elevenlabs/eleven-scribe-2-realtime`、`xai/grok-stt`），因此字符串 ID 可以正常使用：`streamTranscription({ model: 'openai/gpt-realtime-whisper', ... })`。也可以传入供应商模型实例（如 `openai.transcription('gpt-realtime-whisper')`）直接连接供应商进行流式转录。

Deepgram Nova 和 Flux 模型通过 `deepgram.transcription('nova-3')` 和 `deepgram.transcription('flux-general-en')` 支持流式传输；关于音频格式和供应商选项，参见 [Deepgram 流式转录文档](https://ai-sdk.dev/providers/ai-sdk-providers/deepgram#streaming-transcription)。

OpenAI 流式转录使用 `openai.transcription('gpt-realtime-whisper')`。Cartesia 使用 `cartesia.transcription('ink-2')` 进行仅支持流式的 Ink 2 转录。ElevenLabs 为 Scribe v3 Live 使用 `elevenLabs.transcription('scribe_v3_live')`。Azure 为仅支持流式的 MAI-Transcribe-2-Streaming 使用 `azure.transcription('mai-transcribe-2-streaming')`。xAI 对请求/响应式转录和流式转录使用相同的 `xai.transcription()` 模型；`streamTranscription` 选择供应商的 WebSocket STT（语音转文本）传输方式。

```ts
import { xai } from '@ai-sdk/xai';
import { streamTranscription } from 'ai';

const result = streamTranscription({
  model: xai.transcription(),
  audio: audioStream,
  inputAudioFormat: { type: 'audio/pcm', rate: 16000 },
  providerOptions: {
    xai: {
      language: 'en',
      keyterm: ['AI SDK', 'Grok'],
      streaming: {
        interimResults: true,
        endpointing: 500,
      },
    },
  },
});
```

某些供应商的直连流式 STT 需要 WebSocket 标头。在对应运行时中，创建供应商时请提供该供应商专用的 `webSocket` 实现。

## 设置 {#settings}

### 供应商专属设置 {#provider-specific-settings}

转录模型通常具有供应商或模型专属设置，可以通过 `providerOptions` 参数配置。

```ts {8-12}
import { transcribe } from 'ai';
import { openai } from '@ai-sdk/openai';
import { readFile } from 'fs/promises';

const transcript = await transcribe({
  model: openai.transcription('whisper-1'),
  audio: await readFile('audio.mp3'),
  providerOptions: {
    openai: {
      timestampGranularities: ['word'],
    },
  },
});
```

### 下载大小限制 {#download-size-limits}

当 `audio` 为 HTTP(S) URL，且模型支持原生 URL 转录（如 Groq）时，供应商会直接获取音频。此时适用供应商的大小限制；SDK 不会下载或检查音频。URL 必须能被供应商访问。供应商可能拒绝不支持的 URL 并回退到本地下载。

否则，SDK 将以默认 **2 GiB** 的大小限制下载文件。可以通过 `createDownload` 自定义。提供 `download` 始终使用本地下载，即便模型支持原生 URL：

```ts {1,7}
import { transcribe, createDownload } from 'ai';
import { openai } from '@ai-sdk/openai';

const transcript = await transcribe({
  model: openai.transcription('whisper-1'),
  audio: new URL('https://example.com/audio.mp3'),
  download: createDownload({ maxBytes: 50 * 1024 * 1024 }), // 50 MB limit
});
```

也可以提供完全自定义的下载函数：

```ts {7-13}
import { transcribe } from 'ai';
import { openai } from '@ai-sdk/openai';

const transcript = await transcribe({
  model: openai.transcription('whisper-1'),
  audio: new URL('https://example.com/audio.mp3'),
  download: async ({ url }) => {
    const res = await myAuthenticatedFetch(url);
    return {
      data: new Uint8Array(await res.arrayBuffer()),
      mediaType: res.headers.get('content-type') ?? undefined,
    };
  },
});
```

如果下载超过大小限制，将抛出 `DownloadError`：

```ts
import { transcribe, DownloadError } from 'ai';
import { openai } from '@ai-sdk/openai';

try {
  await transcribe({
    model: openai.transcription('whisper-1'),
    audio: new URL('https://example.com/audio.mp3'),
  });
} catch (error) {
  if (DownloadError.isInstance(error)) {
    console.log('Download failed:', error.message);
  }
}
```

### 音频下载的 DNS 保护 {#dns-protection-for-audio-downloads}

音频下载使用 `download` 选项，而不是供应商的 `fetch`。对于 Node.js 上不可信的音频 URL，通过 `download: createDownload({ fetch })` 传入 `guarded-fetch` 传输层。参见[安全 URL 获取](/zh-doc-ai-sdk/docs/advanced/secure-url-fetching/#core-file-downloads)。

### 中止信号和超时 {#abort-signals-and-timeouts}

`transcribe` 接受可选的 [`AbortSignal`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) 类型的 `abortSignal` 参数，可用于中止转录过程或设置超时。

这在结合 URL 下载使用时尤其有用，可以防止请求持续过久：

```ts {7}
import { openai } from '@ai-sdk/openai';
import { transcribe } from 'ai';

const transcript = await transcribe({
  model: openai.transcription('whisper-1'),
  audio: new URL('https://example.com/audio.mp3'),
  abortSignal: AbortSignal.timeout(5000), // Abort after 5 seconds
});
```

### 自定义请求标头 {#custom-headers}

`transcribe` 接受可选的 `Record<string, string>` 类型的 `headers` 参数，可用于为转录请求添加自定义标头。

```ts {8}
import { openai } from '@ai-sdk/openai';
import { transcribe } from 'ai';
import { readFile } from 'fs/promises';

const transcript = await transcribe({
  model: openai.transcription('whisper-1'),
  audio: await readFile('audio.mp3'),
  headers: { 'X-Custom-Header': 'custom-value' },
});
```

### 警告 {#warnings}

警告（例如参数不受支持）可通过 `warnings` 属性获取。

```ts
import { openai } from '@ai-sdk/openai';
import { transcribe } from 'ai';
import { readFile } from 'fs/promises';

const transcript = await transcribe({
  model: openai.transcription('whisper-1'),
  audio: await readFile('audio.mp3'),
});

const warnings = transcript.warnings;
```

### 错误处理 {#error-handling}

`transcribe` 无法生成有效的转录文本时，会抛出 [`AI_NoTranscriptGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-transcript-generated-error/)。

此错误可能由以下任一原因引起：

- 模型未能生成响应。
- 模型生成的响应无法解析。

此错误保留以下信息，便于记录问题：

- `responses`：转录模型响应的元数据，包括时间戳、模型和标头。
- `cause`：错误的原因，可用于更详尽的错误处理。

```ts
import { transcribe, NoTranscriptGeneratedError } from 'ai';
import { openai } from '@ai-sdk/openai';
import { readFile } from 'fs/promises';

try {
  await transcribe({
    model: openai.transcription('whisper-1'),
    audio: await readFile('audio.mp3'),
  });
} catch (error) {
  if (NoTranscriptGeneratedError.isInstance(error)) {
    console.log('NoTranscriptGeneratedError');
    console.log('Cause:', error.cause);
    console.log('Responses:', error.responses);
  }
}
```

## 转录模型 {#transcription-models}

| 供应商 | 模型                          |
| ----------------------------------------------------------------------------------- | ------------------------------ |
| [OpenAI ](https://ai-sdk.dev/providers/ai-sdk-providers/openai#transcription-models)                   | `whisper-1`                    |
| [OpenAI ](https://ai-sdk.dev/providers/ai-sdk-providers/openai#transcription-models)                   | `gpt-4o-transcribe`            |
| [OpenAI ](https://ai-sdk.dev/providers/ai-sdk-providers/openai#transcription-models)                   | `gpt-4o-mini-transcribe`       |
| [OpenAI ](https://ai-sdk.dev/providers/ai-sdk-providers/openai#transcription-models)                   | `gpt-4o-transcribe-diarize`    |
| [ElevenLabs ](https://ai-sdk.dev/providers/ai-sdk-providers/elevenlabs#transcription-models)           | `scribe_v1`                    |
| [ElevenLabs ](https://ai-sdk.dev/providers/ai-sdk-providers/elevenlabs#transcription-models)           | `scribe_v1_experimental`       |
| [ElevenLabs ](https://ai-sdk.dev/providers/ai-sdk-providers/elevenlabs#transcription-models)           | `scribe_v2`                    |
| [ElevenLabs ](https://ai-sdk.dev/providers/ai-sdk-providers/elevenlabs#transcription-models)           | `scribe_v3`                    |
| [ElevenLabs ](https://ai-sdk.dev/providers/ai-sdk-providers/elevenlabs#streaming-transcription-models) | `scribe_v2_realtime`           |
| [ElevenLabs ](https://ai-sdk.dev/providers/ai-sdk-providers/elevenlabs#streaming-transcription-models) | `scribe_v3_live`               |
| [Groq ](https://ai-sdk.dev/providers/ai-sdk-providers/groq#transcription-models)                       | `whisper-large-v3-turbo`       |
| [Groq ](https://ai-sdk.dev/providers/ai-sdk-providers/groq#transcription-models)                       | `whisper-large-v3`             |
| [Mistral ](https://ai-sdk.dev/providers/ai-sdk-providers/mistral#transcription-models)                 | `voxtral-mini-transcribe-3-0`  |
| [Mistral ](https://ai-sdk.dev/providers/ai-sdk-providers/mistral#transcription-models)                 | `voxtral-small-transcribe-3-0` |
| [Azure OpenAI ](https://ai-sdk.dev/providers/ai-sdk-providers/azure#transcription-models)              | `whisper-1`                    |
| [Azure Speech ](https://ai-sdk.dev/providers/ai-sdk-providers/azure#mai-transcribe)                    | `mai-transcribe-2.5`           |
| [Azure Speech ](https://ai-sdk.dev/providers/ai-sdk-providers/azure#mai-transcribe)                    | `mai-transcribe-2`             |
| [Azure Speech ](https://ai-sdk.dev/providers/ai-sdk-providers/azure#mai-transcribe)                    | `mai-transcribe-1.5`           |
| [Azure MAI ](https://ai-sdk.dev/providers/ai-sdk-providers/azure#mai-transcribe-2-streaming)           | `mai-transcribe-2-streaming`   |
| [Azure OpenAI ](https://ai-sdk.dev/providers/ai-sdk-providers/azure#transcription-models)              | `gpt-4o-transcribe`            |
| [Azure OpenAI ](https://ai-sdk.dev/providers/ai-sdk-providers/azure#transcription-models)              | `gpt-4o-mini-transcribe`       |
| [Rev.ai ](https://ai-sdk.dev/providers/ai-sdk-providers/revai#transcription-models)                    | `machine`                      |
| [Rev.ai ](https://ai-sdk.dev/providers/ai-sdk-providers/revai#transcription-models)                    | `low_cost`                     |
| [Rev.ai ](https://ai-sdk.dev/providers/ai-sdk-providers/revai#transcription-models)                    | `fusion`                       |
| [Deepgram ](https://ai-sdk.dev/providers/ai-sdk-providers/deepgram#transcription-models)               | `base` （及其变体）            |
| [Deepgram ](https://ai-sdk.dev/providers/ai-sdk-providers/deepgram#transcription-models)               | `enhanced` （及其变体）        |
| [Deepgram ](https://ai-sdk.dev/providers/ai-sdk-providers/deepgram#transcription-models)               | `nova` （及其变体）            |
| [Deepgram ](https://ai-sdk.dev/providers/ai-sdk-providers/deepgram#transcription-models)               | `nova-2` （及其变体）          |
| [Deepgram ](https://ai-sdk.dev/providers/ai-sdk-providers/deepgram#transcription-models)               | `nova-3` （及其变体）          |
| [Deepgram ](https://ai-sdk.dev/providers/ai-sdk-providers/deepgram#flux-streaming-transcription)       | `flux-general-en`              |
| [Deepgram ](https://ai-sdk.dev/providers/ai-sdk-providers/deepgram#flux-streaming-transcription)       | `flux-general-multi`           |
| [Gladia ](https://ai-sdk.dev/providers/ai-sdk-providers/gladia#transcription-models)                   | `default`                      |
| [AssemblyAI ](https://ai-sdk.dev/providers/ai-sdk-providers/assemblyai#transcription-models)           | `assemblyai-stt-3-7`           |
| [AssemblyAI ](https://ai-sdk.dev/providers/ai-sdk-providers/assemblyai#transcription-models)           | `universal-2`                  |
| [Fal ](https://ai-sdk.dev/providers/ai-sdk-providers/fal#transcription-models)                         | `whisper`                      |
| [Fal ](https://ai-sdk.dev/providers/ai-sdk-providers/fal#transcription-models)                         | `wizper`                       |
| [Google Vertex ](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex#transcription-models)     | `chirp_2`                      |
| [Google Vertex ](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex#transcription-models)     | `chirp_3`                      |
| [Google Vertex ](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex#transcription-models)     | `telephony`                    |
| [xAI ](https://ai-sdk.dev/providers/ai-sdk-providers/xai#transcription-models)                         | `default`                      |
| [Cartesia ](https://ai-sdk.dev/providers/ai-sdk-providers/cartesia#transcription-models)               | `ink-whisper`                  |
| [Cartesia ](https://ai-sdk.dev/providers/ai-sdk-providers/cartesia#streaming-transcription-models)     | `ink-2`                        |
| [Fish Audio ](https://ai-sdk.dev/providers/ai-sdk-providers/fish-audio#transcription-models)           | `transcribe-1`                 |
| [Cohere ](https://ai-sdk.dev/providers/ai-sdk-providers/cohere#transcription-models)                   | `cohere-transcribe-2.0`        |
| [Cohere ](https://ai-sdk.dev/providers/ai-sdk-providers/cohere#transcription-models)                   | `cohere-transcribe-2.0-nano`   |
| [Inworld ](https://ai-sdk.dev/providers/ai-sdk-providers/inworld#transcription-models)                 | `inworld/inworld-stt-1`        |

以上仅列举了 AI SDK 供应商所支持的一小部分转录模型。如需了解更多，请参阅相应供应商的文档。

## 延伸阅读 {#ai-sdk-read-more}

- [语音生成](/zh-doc-ai-sdk/docs/ai-sdk-core/speech/)：了解如何将文本生成语音。
- [视频生成](/zh-doc-ai-sdk/docs/ai-sdk-core/video-generation/)：了解如何使用 AI SDK 生成视频。
- [文件上传](/zh-doc-ai-sdk/docs/ai-sdk-core/file-uploads/)：了解如何上传文件并使用供应商引用。
- [语言模型中间件](/zh-doc-ai-sdk/docs/ai-sdk-core/middleware/)：了解如何使用中间件增强语言模型的行为。
