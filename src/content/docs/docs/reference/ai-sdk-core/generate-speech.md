---
title: "generateSpeech"
slug: "docs/reference/ai-sdk-core/generate-speech"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/generate-speech"
sourceHash: "954b29eec8abb6a03c8779cb2d8f92961ff236e66dea4ed58e40848a195d9dc3"
---

从文本生成语音音频。

```ts
import { generateSpeech } from 'ai';
import { openai } from '@ai-sdk/openai';

const { audio } = await generateSpeech({
  model: openai.speech('gpt-4o-mini-tts'),
  text: 'Hello from the AI SDK!',
  voice: 'alloy',
});

console.log(audio);
```

## 示例 {#examples}

### OpenAI {#openai}

```ts
import { generateSpeech } from 'ai';
import { openai } from '@ai-sdk/openai';

const { audio } = await generateSpeech({
  model: openai.speech('gpt-4o-mini-tts'),
  text: 'Hello from the AI SDK!',
  voice: 'alloy',
});
```

### ElevenLabs {#elevenlabs}

```ts
import { generateSpeech } from 'ai';
import { elevenLabs } from '@ai-sdk/elevenlabs';

const { audio } = await generateSpeech({
  model: elevenLabs.speech('eleven_multilingual_v2'),
  text: 'Hello from the AI SDK!',
  voice: 'your-voice-id', // Required: get this from your ElevenLabs account
});
```

## 导入 {#import}

```
import { generateSpeech } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `model` (`SpeechModelV4`)：要使用的语音模型。
- `text` (`string`)：用于生成语音的文本。
- `voice?` (`string`)：语音生成使用的音色。
- `outputFormat?` (`string`)：语音的输出格式，例如 `"mp3"`、`"wav"`，或无文件头的 `"audio/l16"`、`"audio/mulaw"` 和 `"audio/alaw"`。支持的格式和默认值因供应商及模型而异。
- `instructions?` (`string`)：语音生成指令。
- `speed?` (`number`)：生成语音的语速。
- `language?` (`string`)：语音生成语言。应使用 ISO 639-1 语言代码（如 `"en"`、`"es"`、`"fr"`），或使用 `"auto"` 自动检测语言。不同供应商的支持情况各异。
- `providerOptions?` (`Record<string, JSONObject>`)：额外的供应商专属选项。
- `maxRetries?` (`number`)：最大重试次数。默认值：2。
- `abortSignal?` (`AbortSignal`)：用于取消调用的可选中止信号。
- `headers?` (`Record<string, string>`)：请求使用的额外 HTTP 请求头。
- `telemetry?` (`TelemetryOptions`)：遥测配置，支持 `functionId`、`recordInputs`、`recordOutputs`、`isEnabled` 及单次调用的集成。

### 返回值 {#returns}

- `audio` (`GeneratedAudioFile`)：生成的音频。
  - `GeneratedAudioFile`
    - `base64` (`string`)：以 Base64 编码字符串表示的音频。
    - `uint8Array` (`Uint8Array`)：以 Uint8Array 表示的音频。
    - `mediaType` (`string`)：音频的媒体类型（如 `"audio/mpeg"`）。
    - `format` (`string`)：音频的格式（如 `"mp3"`）。
- `warnings` (`Warning[]`)：模型供应商发出的警告（例如不支持的设置）。
- `providerMetadata?` (`Record<string, JSONObject>`)：供应商提供的可选元数据。外层键为供应商名称，内层值为元数据。具体内容取决于供应商。
- `responses` (`Array<SpeechModelResponseMetadata>`)：供应商提供的响应元数据。如果对模型进行了多次调用，可能存在多个响应。
  - `SpeechModelResponseMetadata`
    - `timestamp` (`Date`)：开始生成响应的时间戳。
    - `modelId` (`string`)：用于生成响应的模型 ID。
    - `body?` (`unknown`)：可选的响应体。
    - `headers?` (`Record<string, string>`)：响应头。

## 延伸阅读 {#ai-sdk-read-more}

- [experimental_generateVideo](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-video/)：experimental_generateVideo API 参考。
- [experimental_decide](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/decide/)：使用决策模型，根据共享状态对带类型的问题做出决策。
- [experimental_extract](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/extract/)：使用提取模型从共享状态中提取带类型的字段值。
- [uploadFile](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/upload-file/)：uploadFile API 参考。
