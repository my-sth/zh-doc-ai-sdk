---
title: "语音翻译"
slug: "docs/ai-sdk-core/translation"
original: "https://ai-sdk.dev/docs/ai-sdk-core/translation"
sourceHash: "72eb23d36c51415e7184a67155660f7e634d5a6cf7bf887308fe5c94ce7888be"
---

AI SDK 提供 [`streamSpeechTranslation`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-speech-translation/) 函数，将实时语音翻译为另一种语言。翻译是仅支持流式处理的模态：模型将实时源语言音频翻译为目标语言音频和文本。

`streamSpeechTranslation` 基于语音翻译模型规范（`Experimental_SpeechTranslationModelV4`）构建。

供应商针对语音翻译模型规范的实现独立发布。可以传入任何实现 `Experimental_SpeechTranslationModelV4` 的模型实例；可用的翻译模型请参阅供应商文档。

```ts
import { openai } from '@ai-sdk/openai';
import { streamSpeechTranslation } from 'ai';

const result = streamSpeechTranslation({
  model: openai.speechTranslation('gpt-realtime-translate'),
  audio: audioStream, // ReadableStream<Uint8Array | string>
  inputAudioFormat: { type: 'audio/pcm', rate: 24000 },
  targetLanguage: 'es',
});

for await (const part of result.fullStream) {
  if (part.type === 'output-text-delta') {
    process.stdout.write(part.delta);
  }

  if (part.type === 'audio') {
    // translated audio chunk (Uint8Array or base64 string)
  }

  if (part.type === 'source-transcript-final') {
    console.log('source:', part.text);
  }
}

console.log(await result.translationText);
```

`audio` 流必须包含原始音频块。`Uint8Array` 块是原始字节；`string` 块是 Base64 编码的原始字节。请始终将 `inputAudioFormat` 设置为与发送的音频块一致。

`targetLanguage`（以及可选的 `sourceLanguage`）采用 BCP-47 风格的语言标签（如 `en`、`es`、`fr-CA`）。支持的值取决于供应商，并由供应商校验。

如果未提供 `sourceLanguage`，供应商会自动检测源语言。

`fullStream` 是单消费者实时流，只能访问一次。需要同时获取流中的各个部分和最终结果时，应先访问 `fullStream`，并在消费期间或之后等待结果 Promise。若先访问结果 Promise，内部会消费该流，随后 `fullStream` 将不再可用。这可以避免为实时音频保留无界的回放缓冲区。

获取最终翻译元数据：

```ts
const sourceText = await result.sourceText; // final source-language transcript
const translationText = await result.translationText; // final translated text
const durationInSeconds = await result.durationInSeconds; // duration of the source audio in seconds, if available
const usage = await result.usage; // audio/text token usage, if reported
```

当翻译流至少发出了一个 `audio` 部分，或最终输出文本非空时，即视为成功。对于仅生成音频输出的供应商，`translationText` 可能解析为空字符串。

## 流的各个部分 {#stream-parts}

`fullStream` 产生以下部分类型：

- `audio`：目标语言的已翻译音频块。
- `output-text-delta`：仅追加的翻译文本增量。
- `output-text-final`：供应商定义的片段或语句的最终翻译文本。
- `source-transcript-delta`：仅追加的源语言转录文本增量。
- `source-transcript-partial`：非最终的源语言转录文本，后续部分可能会修正它。
- `source-transcript-final`：供应商定义的片段或语句的最终源语言转录文本。
- `raw`：启用 `includeRawChunks` 时返回的原始供应商数据块。
- `error`：流错误。

输出文本仅支持追加：供应商流式返回 `output-text-delta` 部分，并通过 `output-text-final` 完成每条语句。目前的设计没有为输出文本提供 partial/revision 部分。

## 设置 {#settings}

### 输出音频格式 {#output-audio-format}

使用 `outputAudioFormat` 为已翻译的音频块指定特定音频格式。省略时，使用供应商默认的输出格式。

```ts {8}
import { openai } from '@ai-sdk/openai';
import { streamSpeechTranslation } from 'ai';

const result = streamSpeechTranslation({
  model: openai.speechTranslation('gpt-realtime-translate'),
  audio: audioStream,
  inputAudioFormat: { type: 'audio/pcm', rate: 24000 },
  outputAudioFormat: { type: 'audio/pcm', rate: 24000 },
  targetLanguage: 'es',
});
```

### 供应商专属设置 {#provider-specific-settings}

翻译模型通常具有供应商或模型专属设置，可以通过 `providerOptions` 参数设置。

```ts {9-13}
import { openai } from '@ai-sdk/openai';
import { streamSpeechTranslation } from 'ai';

const result = streamSpeechTranslation({
  model: openai.speechTranslation('gpt-realtime-translate'),
  audio: audioStream,
  inputAudioFormat: { type: 'audio/pcm', rate: 24000 },
  targetLanguage: 'es',
  providerOptions: {
    openai: {
      // provider-specific options
    },
  },
});
```

### 中止信号 {#abort-signals}

传入 `abortSignal` 取消翻译：

```ts {9}
import { openai } from '@ai-sdk/openai';
import { streamSpeechTranslation } from 'ai';

const result = streamSpeechTranslation({
  model: openai.speechTranslation('gpt-realtime-translate'),
  audio: audioStream,
  inputAudioFormat: { type: 'audio/pcm', rate: 24000 },
  targetLanguage: 'es',
  abortSignal: AbortSignal.timeout(60_000), // abort after 1 minute
});
```

### 错误处理 {#error-handling}

如果 `streamSpeechTranslation` 无法生成翻译，即未发出任何 `audio` 部分且最终输出文本为空，或者流在没有完成事件的情况下结束，它会产生 [`AI_NoTranslationGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-translation-generated-error/) 错误。

此错误保留以下信息，便于记录问题：

- `response`：语音翻译模型响应的元数据，包括时间戳、模型和标头。
- `cause`：错误的原因，可用于更详尽的错误处理。

```ts
import { openai } from '@ai-sdk/openai';
import { NoTranslationGeneratedError, streamSpeechTranslation } from 'ai';

try {
  const result = streamSpeechTranslation({
    model: openai.speechTranslation('gpt-realtime-translate'),
    audio: audioStream,
    inputAudioFormat: { type: 'audio/pcm', rate: 24000 },
    targetLanguage: 'es',
  });

  console.log(await result.translationText);
} catch (error) {
  if (NoTranslationGeneratedError.isInstance(error)) {
    console.log('NoTranslationGeneratedError');
    console.log('Cause:', error.cause);
    console.log('Response:', error.response);
  }
}
```

## 翻译模型 {#translation-models}

| 供应商 | 模型                               |
| --------------------------------------------------------------- | ----------------------------------- |
| [OpenAI ](https://ai-sdk.dev/providers/ai-sdk-providers/openai#translation-models) | `gpt-realtime-translate`            |
| [Google ](https://ai-sdk.dev/providers/ai-sdk-providers/google#translation-models) | `gemini-3.5-live-translate-preview` |

以上仅列举了 AI SDK 供应商所支持的一小部分翻译模型。如需了解更多，请参阅相应供应商的文档。

## 延伸阅读 {#ai-sdk-read-more}

- [视频生成](/zh-doc-ai-sdk/docs/ai-sdk-core/video-generation/)：了解如何使用 AI SDK 生成视频。
- [文件上传](/zh-doc-ai-sdk/docs/ai-sdk-core/file-uploads/)：了解如何上传文件并使用供应商引用。
- [语言模型中间件](/zh-doc-ai-sdk/docs/ai-sdk-core/middleware/)：了解如何使用中间件增强语言模型的行为。
- [技能上传](/zh-doc-ai-sdk/docs/ai-sdk-core/skill-uploads/)：了解如何上传技能并使用供应商引用。
