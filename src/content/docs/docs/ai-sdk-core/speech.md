---
title: "语音生成"
slug: "docs/ai-sdk-core/speech"
original: "https://ai-sdk.dev/docs/ai-sdk-core/speech"
sourceHash: "440f83bb23e0220861a2f9f5cb4a42d41d5ffa76506cc041610d901391542c78"
---

AI SDK 提供 [`generateSpeech`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-speech/) 函数，用于调用语音模型从文本生成语音。

```ts
import { generateSpeech } from 'ai';
import { openai } from '@ai-sdk/openai';

const result = await generateSpeech({
  model: openai.speech('gpt-4o-mini-tts'),
  text: 'Hello, world!',
  voice: 'alloy',
});
```

## 遥测 {#telemetry}

`generateSpeech` 接受标准 `telemetry` 选项。注册的集成会收到开始、结束和错误事件，包含供应商和模型、源文本、生成音频的字节长度、媒体类型和格式、警告、响应元数据、供应商元数据，以及供应商报告的用量。遥测事件不包含生成的原始音频。

```ts {5-7}
const result = await generateSpeech({
  model: openai.speech('gpt-4o-mini-tts'),
  text: 'Hello from the AI SDK!',
  telemetry: {
    functionId: 'speak-greeting',
  },
});
```

当不应由遥测集成记录文本或输出元数据时，请使用 `recordInputs: false` 或 `recordOutputs: false`。

获取生成的音频：

```ts
const audioData = result.audio.uint8Array; // audio data as Uint8Array
// or
const audioBase64 = result.audio.base64; // audio data as base64 string
```

## 流式语音生成 {#streaming-speech}

流式语音生成是一项实验性功能。

当希望在全文完成合成前获取音频，或者文本本身就是逐步到达的（例如来自 `streamText`）时，请使用 `experimental_streamSpeech`。该函数使用支持流式传输的语音模型。

```ts
import { elevenLabs } from '@ai-sdk/elevenlabs';
import { experimental_streamSpeech as streamSpeech, streamText } from 'ai';

const { textStream } = streamText({
  model: 'openai/gpt-5-mini',
  prompt: 'Tell me a short story.',
});

const result = streamSpeech({
  model: elevenLabs.speech('eleven_flash_v2_5'),
  text: textStream, // a string, or an array or stream of strings and/or text parts
  voice: '21m00Tcm4TlvDq8ikWAM',
  outputFormat: { type: 'audio/mpeg' },
});

for await (const chunk of result.audioStream) {
  // chunk is a Uint8Array of audio bytes in generation order
}

console.log(await result.usage); // e.g. { inputCharacters: 512 }
```

`text` 接受完整的字符串或文本增量流。支持增量文本传输的供应商会在增量到达时进行合成；其他供应商则会先完整读取文本流。文本流结束即输入结束。

`text` 也可包含文本部分 `{ type: 'text', text, voice?, providerOptions? }`。在支持单条流内使用多种音色的供应商中，这样能够为不同文本部分分配各自的音色（例如对话）。对于仅支持单音色的供应商，如果某个部分的 `voice` 与调用中的 `voice` 不同，就会导致流出错。预先已知的剧本可以作为数组传入：

```ts
const result = streamSpeech({
  model,
  text: [
    { type: 'text', text: 'Did you hear? ', voice: alice },
    { type: 'text', text: 'No, what?', voice: bob },
  ],
});
```

供应商发出的 `error` 部分不是致命错误：`fullStream` 包含它们，`audioStream` 跳过它们，每个错误部分还会传给 `onError`（默认为 `console.error`）。

需要逐块元数据时，请使用 `fullStream` 而非 `audioStream`：每个 `audio` 部分携带该块的 `audioFormat`（例如 `{ type: 'audio/pcm', rate: 24000 }`）及可选的 `providerMetadata`。音频块不是独立文件，应按顺序拼接。

`audioStream` 和 `fullStream` 共享一个实时流，因此两者只能选其一，而且只能访问一次。请在等待 `usage`、`warnings`、`responses` 或 `providerMetadata` 之前访问该流；先访问结果 Promise 会在内部消费它。

## 设置 {#settings}

### 供应商专属设置 {#provider-specific-settings}

可以使用 `providerOptions` 参数设置模型专属选项。

```ts {7-11}
import { generateSpeech } from 'ai';
import { openai } from '@ai-sdk/openai';

const audio = await generateSpeech({
  model: openai.speech('gpt-4o-mini-tts'),
  text: 'Hello, world!',
  providerOptions: {
    openai: {
      // ...
    },
  },
});
```

### 中止信号和超时 {#abort-signals-and-timeouts}

`generateSpeech` 接受可选的 [`AbortSignal`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) 类型的 `abortSignal` 参数，可以用它中止语音生成过程或设置超时。

```ts {7}
import { openai } from '@ai-sdk/openai';
import { generateSpeech } from 'ai';

const audio = await generateSpeech({
  model: openai.speech('gpt-4o-mini-tts'),
  text: 'Hello, world!',
  abortSignal: AbortSignal.timeout(1000), // Abort after 1 second
});
```

### 自定义请求标头 {#custom-headers}

`generateSpeech` 接受可选的 `Record<string, string>` 类型的 `headers` 参数，可用于向语音生成请求添加自定义标头。

```ts {7}
import { openai } from '@ai-sdk/openai';
import { generateSpeech } from 'ai';

const audio = await generateSpeech({
  model: openai.speech('gpt-4o-mini-tts'),
  text: 'Hello, world!',
  headers: { 'X-Custom-Header': 'custom-value' },
});
```

### 警告 {#warnings}

警告（例如参数不受支持）可以通过 `warnings` 属性获取。

```ts
import { openai } from '@ai-sdk/openai';
import { generateSpeech } from 'ai';

const audio = await generateSpeech({
  model: openai.speech('gpt-4o-mini-tts'),
  text: 'Hello, world!',
});

const warnings = audio.warnings;
```

### 错误处理 {#error-handling}

`generateSpeech` 无法生成有效音频时，会抛出 [`AI_NoSpeechGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-speech-generated-error/)。

此错误可能由以下任一原因引起：

- 模型未能生成响应。
- 模型生成的响应无法解析。

此错误保留以下信息，便于记录问题：

- `responses`：语音模型响应的元数据，包括时间戳、模型和标头。
- `cause`：错误的原因，可用于更详尽的错误处理。

```ts
import { generateSpeech, NoSpeechGeneratedError } from 'ai';
import { openai } from '@ai-sdk/openai';

try {
  await generateSpeech({
    model: openai.speech('gpt-4o-mini-tts'),
    text: 'Hello, world!',
  });
} catch (error) {
  if (NoSpeechGeneratedError.isInstance(error)) {
    console.log('AI_NoSpeechGeneratedError');
    console.log('Cause:', error.cause);
    console.log('Responses:', error.responses);
  }
}
```

## 语音模型 {#speech-models}

| 供应商 | 模型                               |
| ------------------------------------------------------------------------ | ----------------------------------- |
| [OpenAI ](https://ai-sdk.dev/providers/ai-sdk-providers/openai#speech-models)               | `tts-1`                             |
| [OpenAI ](https://ai-sdk.dev/providers/ai-sdk-providers/openai#speech-models)               | `tts-1-hd`                          |
| [OpenAI ](https://ai-sdk.dev/providers/ai-sdk-providers/openai#speech-models)               | `gpt-4o-mini-tts`                   |
| [Mistral ](https://ai-sdk.dev/providers/ai-sdk-providers/mistral#speech-models)             | `voxtral-mini-tts-2603`             |
| [Mistral ](https://ai-sdk.dev/providers/ai-sdk-providers/mistral#speech-models)             | `voxtral-mini-tts-3-0`              |
| [Azure Speech ](https://ai-sdk.dev/providers/ai-sdk-providers/azure#mai-voice)              | `mai-voice-2.1-flash`               |
| [Azure Speech ](https://ai-sdk.dev/providers/ai-sdk-providers/azure#mai-voice)              | `mai-voice-2.1`                     |
| [Azure Speech ](https://ai-sdk.dev/providers/ai-sdk-providers/azure#mai-voice)              | `mai-voice-2-flash`                 |
| [Azure Speech ](https://ai-sdk.dev/providers/ai-sdk-providers/azure#mai-voice)              | `mai-voice-2`                       |
| [ElevenLabs ](https://ai-sdk.dev/providers/ai-sdk-providers/elevenlabs#speech-models)       | `eleven_v3`                         |
| [ElevenLabs ](https://ai-sdk.dev/providers/ai-sdk-providers/elevenlabs#speech-models)       | `eleven_multilingual_v2`            |
| [ElevenLabs ](https://ai-sdk.dev/providers/ai-sdk-providers/elevenlabs#speech-models)       | `eleven_flash_v2_5`                 |
| [ElevenLabs ](https://ai-sdk.dev/providers/ai-sdk-providers/elevenlabs#speech-models)       | `eleven_flash_v2`                   |
| [ElevenLabs ](https://ai-sdk.dev/providers/ai-sdk-providers/elevenlabs#speech-models)       | `eleven_turbo_v2_5`                 |
| [ElevenLabs ](https://ai-sdk.dev/providers/ai-sdk-providers/elevenlabs#speech-models)       | `eleven_turbo_v2`                   |
| [Hume ](https://ai-sdk.dev/providers/ai-sdk-providers/hume#speech-models)                   | `default`                           |
| [Google ](https://ai-sdk.dev/providers/ai-sdk-providers/google#speech-models)               | `gemini-2.5-flash-preview-tts`      |
| [Google ](https://ai-sdk.dev/providers/ai-sdk-providers/google#speech-models)               | `gemini-2.5-pro-preview-tts`        |
| [Google ](https://ai-sdk.dev/providers/ai-sdk-providers/google#speech-models)               | `gemini-3.1-flash-tts-preview`      |
| [Google ](https://ai-sdk.dev/providers/ai-sdk-providers/google#speech-models)               | `gemini-3.8-flash-tts`              |
| [Google ](https://ai-sdk.dev/providers/ai-sdk-providers/google#speech-models)               | `gemini-3.8-flash-lite-tts`         |
| [Google Vertex ](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex#speech-models) | `gemini-2.5-flash-tts`              |
| [Google Vertex ](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex#speech-models) | `gemini-2.5-pro-tts`                |
| [Google Vertex ](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex#speech-models) | `gemini-2.5-flash-lite-preview-tts` |
| [Google Vertex ](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex#speech-models) | `gemini-3.1-flash-tts-preview`      |
| [xAI ](https://ai-sdk.dev/providers/ai-sdk-providers/xai#speech-models)                     | `default`                           |
| [Cartesia ](https://ai-sdk.dev/providers/ai-sdk-providers/cartesia#speech-models)           | `sonic-3.5`                         |
| [Cartesia ](https://ai-sdk.dev/providers/ai-sdk-providers/cartesia#speech-models)           | `sonic-3`                           |
| [Cartesia ](https://ai-sdk.dev/providers/ai-sdk-providers/cartesia#speech-models)           | `sonic-2`                           |
| [Cartesia ](https://ai-sdk.dev/providers/ai-sdk-providers/cartesia#speech-models)           | `sonic-turbo`                       |
| [Deepgram ](https://ai-sdk.dev/providers/ai-sdk-providers/deepgram#speech-models)           | `flux`                              |
| [Deepgram ](https://ai-sdk.dev/providers/ai-sdk-providers/deepgram#speech-models)           | `aura-2`                            |
| [Fish Audio ](https://ai-sdk.dev/providers/ai-sdk-providers/fish-audio#speech-models)       | `s1`                                |
| [Fish Audio ](https://ai-sdk.dev/providers/ai-sdk-providers/fish-audio#speech-models)       | `s2-pro`                            |
| [Fish Audio ](https://ai-sdk.dev/providers/ai-sdk-providers/fish-audio#speech-models)       | `s2.1-pro`                          |
| [AssemblyAI ](https://ai-sdk.dev/providers/ai-sdk-providers/assemblyai#speech-models)       | `assemblyai-tts-1`                  |
| [Inworld ](https://ai-sdk.dev/providers/ai-sdk-providers/inworld#speech-models)             | `inworld-tts-2`                     |
| [Inworld ](https://ai-sdk.dev/providers/ai-sdk-providers/inworld#speech-models)             | `inworld-tts-2-flash`               |

以上仅列举了 AI SDK 供应商所支持的一小部分语音模型。如需了解更多，请参阅相应供应商的文档。

## 延伸阅读 {#ai-sdk-read-more}

- [文件上传](/zh-doc-ai-sdk/docs/ai-sdk-core/file-uploads/)：了解如何上传文件并使用供应商引用。
- [语言模型中间件](/zh-doc-ai-sdk/docs/ai-sdk-core/middleware/)：了解如何使用中间件增强语言模型行为。
- [技能上传](/zh-doc-ai-sdk/docs/ai-sdk-core/skill-uploads/)：了解如何上传技能并使用供应商引用。
- [批处理](/zh-doc-ai-sdk/docs/ai-sdk-core/batch/)：了解如何使用 AI SDK 处理异步批次。
