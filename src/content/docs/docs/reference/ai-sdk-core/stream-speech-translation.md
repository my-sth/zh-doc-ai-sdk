---
title: "streamSpeechTranslation"
slug: "docs/reference/ai-sdk-core/stream-speech-translation"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/stream-speech-translation"
sourceHash: "a6e31d353b9de85f39f5e52f5ecf2c4b03e9d5260364f28af7e6f34f29d701be"
---

从实时原始音频流式生成语音到语音的翻译。模型会将实时源音频翻译为目标语言的音频和文本。

`streamSpeechTranslation` 基于语音翻译模型规范（`Experimental_SpeechTranslationModelV4`）构建。供应商对于该规范的实现单独发布。有关可用的翻译模型，请查阅供应商文档。

```ts
import { streamSpeechTranslation } from 'ai';

const result = streamSpeechTranslation({
  // any provider model instance that implements the experimental
  // speech translation model specification (Experimental_SpeechTranslationModelV4):
  model: translationModel,
  audio: audioStream, // ReadableStream<Uint8Array | string>
  inputAudioFormat: { type: 'audio/pcm', rate: 24000 },
  targetLanguage: 'es',
});

for await (const part of result.fullStream) {
  if (part.type === 'output-text-delta') {
    process.stdout.write(part.delta);
  }
}

console.log(await result.translationText);
```

## 导入 {#import}

```
import { streamSpeechTranslation } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `model` (`Experimental_SpeechTranslationModelV4`)：要使用的语音翻译模型。翻译是一种仅支持流式传输的模态。请传入实现实验性语音翻译模型规范的供应商模型实例，例如 `openai.speechTranslation("gpt-realtime-translate")`。只有全局默认供应商（`AI_SDK_DEFAULT_PROVIDER`）实现 `speechTranslationModel` 时，字符串形式的模型 ID 才能通过该供应商解析。AI Gateway 不支持语音翻译模型。
- `audio` (`ReadableStream<Uint8Array | string>`)：待翻译的原始音频数据块。`Uint8Array` 数据块包含原始音频字节；`string` 数据块包含经过 base64 编码的原始音频字节。
- `inputAudioFormat` (`{ type: string; rate?: number }`)：原始音频数据块的输入音频格式，例如 `{ type: "audio/pcm", rate: 24000 }`。支持的类型取决于供应商（例如 `audio/pcm`、`audio/pcmu`、`audio/pcma`）。
- `targetLanguage` (`string`)：将音频翻译成的目标语言，以 BCP-47 风格的语言标签表示（例如 `en`、`es`、`fr-CA`）。支持的值取决于供应商，并由供应商验证。
- `sourceLanguage?` (`string`)：源音频的语言，以 BCP-47 风格的语言标签表示。省略时，供应商会自动检测源语言。
- `outputAudioFormat?` (`{ type: string; rate?: number }`)：期望的翻译音频数据块格式。省略时，使用供应商默认的输出格式。
- `providerOptions?` (`Record<string, JSONObject>`)：其他供应商专属选项。
- `abortSignal?` (`AbortSignal`)：用于取消调用的可选中止信号。
- `headers?` (`Record<string, string>`)：额外的 HTTP/WebSocket 请求头（如果供应商支持）。
- `includeRawChunks?` (`boolean`)：为 true 时，供应商会在流中将原始供应商数据块作为 `raw` 组成部分包含进来。

### 返回值 {#returns}

- `fullStream` (`AsyncIterableStream<SpeechTranslationStreamPart>`)：由翻译组成部分构成的单消费者实时流，包括 `audio`、`output-text-delta`、`output-text-final`、`source-transcript-delta`、`source-transcript-partial`、`source-transcript-final`、`raw` 和 `error`。同时需要流组成部分和最终结果时，请在访问任何结果 Promise 之前访问此流一次。如果先访问结果 Promise，流会在内部被消费，导致 `fullStream` 无法使用。
- `sourceText` (`Promise<string>`)：输入音频最终的源语言转录文本。
- `translationText` (`Promise<string>`)：目标语言的最终翻译文本。对于仅生成音频输出的供应商，可能兑现为空字符串。
- `durationInSeconds` (`Promise<number | undefined>`)：源音频的时长（秒，如果可用）。
- `usage` (`Promise<Experimental_SpeechTranslationModelV4Usage | undefined>`)：翻译调用的用量信息（如果供应商报告）：`inputAudioSeconds`、`inputAudioTokens`、`outputAudioTokens`、`inputTextTokens`、`outputTextTokens`（均为可选数字）。
- `warnings` (`Promise<Warning[]>`)：调用中的警告，例如不支持的设置。在流开始时兑现，如果未发出流开始信号，则在结束时以空数组兑现。
- `response` (`Promise<SpeechTranslationModelResponseMetadata>`)：响应元数据（时间戳、模型 ID、响应头）。
- `providerMetadata` (`Promise<Record<string, JSONObject>>`)：其他供应商专属元数据。

结果 Promise 随流的消费而敲定。如果提前停止消费 `fullStream`（例如使用 `break` 跳出循环），底层供应商连接会关闭，尚未敲定的结果 Promise 会拒绝。

## 延伸阅读 {#ai-sdk-read-more}

- [transcribe](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/transcribe/)：transcribe 的 API 参考。
- [generateSpeech](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-speech/)：generateSpeech 的 API 参考。
- [experimental_streamSpeech](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-speech/)：experimental_streamSpeech 的 API 参考。
- [experimental_generateVideo](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-video/)：experimental_generateVideo 的 API 参考。
