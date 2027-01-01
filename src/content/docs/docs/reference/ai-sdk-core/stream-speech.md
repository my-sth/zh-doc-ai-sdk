---
title: "experimental_streamSpeech"
slug: "docs/reference/ai-sdk-core/stream-speech"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/stream-speech"
sourceHash: "5e30ecad4b12b00e756f58aa68d79ea7cec705767373b3fe8d0360ecd13e143c"
---

`experimental_streamSpeech` 是一项实验性功能。

使用支持流式传输的语音模型，将文本，或者由文本增量和文本组成部分构成的数组或流，转换为流式语音音频。

```ts
import { experimental_streamSpeech as streamSpeech } from 'ai';
import { elevenLabs } from '@ai-sdk/elevenlabs';

const result = streamSpeech({
  model: elevenLabs.speech('eleven_flash_v2_5'),
  text: 'Hello, world!',
});

for await (const chunk of result.audioStream) {
  // Uint8Array audio bytes
}
```

## 导入 {#import}

```
import { experimental_streamSpeech as streamSpeech } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `model` (`SpeechModel`)：要使用的语音模型。模型必须实现实验性流式语音扩展（`Experimental_StreamingSpeechModelV4`）。
- `text` (`string | Iterable<string | Experimental_SpeechTextPart> | AsyncIterable<string | Experimental_SpeechTextPart> | ReadableStream<string | Experimental_SpeechTextPart>`)：要转换为语音的文本，可以是完整的字符串，也可以是由文本增量（例如 `streamText` 的 `textStream`）和/或文本组成部分 `{ type: 'text', text, voice?, providerOptions? }` 构成的数组、可迭代对象或流。对于支持单个流中使用多种声音的供应商，组成部分的 `voice` 用于选择说话人；对于仅支持单种声音的供应商，如果组成部分的 voice 与调用时指定的 voice 不同，则流会产生错误。流结束表示输入结束。
- `voice?` (`string`)：生成语音时使用的声音。
- `outputFormat?` (`{ type: string; rate?: number }`)：输出音频数据块的格式，例如 `{ type: 'audio/pcm', rate: 24000 }` 或 `{ type: 'audio/mpeg' }`。支持的格式取决于供应商。
- `instructions?` (`string`)：生成语音的指令。
- `speed?` (`number`)：生成语音的语速。
- `language?` (`string`)：生成语音的语言（ISO 639-1 代码），或 "auto"。各供应商的支持情况不同。
- `providerOptions?` (`Record<string, JSONObject>`)：其他供应商专属选项。
- `abortSignal?` (`AbortSignal`)：用于取消调用的可选中止信号。
- `headers?` (`Record<string, string>`)：额外的 HTTP/WebSocket 请求头（如果供应商支持）。
- `includeRawChunks?` (`boolean`)：为 true 时，供应商将原始供应商数据块以 `raw` 组成部分的形式包含在 `fullStream` 中。
- `onError?` (`(event: { error: unknown }) => void | PromiseLike<void>`)：每当供应商报告一个 `error` 组成部分时调用。默认为 `console.error`。

### 返回值 {#returns}

- `audioStream` (`AsyncIterableStream<Uint8Array>`)：按生成顺序排列的音频字节。与 `fullStream` 共享同一个实时流：只能在访问任何结果 Promise 之前访问两者之一，且只能访问一次。会跳过 `error` 组成部分（它们通过 `onError` 报告）；只有语音流本身失败时，该流才会出错。
- `fullStream` (`AsyncIterableStream<Experimental_SpeechStreamPart>`)：一个仅允许单个消费者读取的实时流，包含 `audio`（具有 `audio: Uint8Array` 和 `audioFormat`）、`raw` 和 `error` 组成部分。错误组成部分不是致命错误，流会在其后继续。
- `usage` (`Promise<{ inputCharacters?: number; inputTokens?: number; outputTokens?: number; raw?: JSONObject }>`)：调用的用量信息（如果已知）。
- `warnings` (`Promise<Warning[]>`)：调用中的警告，例如不支持的设置。在供应商发出流开始信号时兑现。
- `responses` (`Promise<Array<SpeechModelResponseMetadata>>`)：响应元数据（时间戳、模型 ID、响应头、响应体）。
- `providerMetadata` (`Promise<Record<string, JSONObject>>`)：其他供应商专属元数据。

结果 Promise 随流的消费而敲定。如果提前取消流（例如跳出 `for await` 循环）或中止调用，尚未敲定的结果 Promise 会立即拒绝，并通知供应商关闭连接。不读取流会使其因背压而停滞，导致供应商调用持续保持打开状态。

## 错误 {#errors}

- 当模型不支持流式语音时，会同步抛出 `UnsupportedFunctionalityError`。
- 当 `text` 既不是字符串、可迭代对象或异步可迭代对象，也不是可读流时，会同步抛出 `InvalidArgumentError`。
- 供应商的 `error` 组成部分不是致命错误。它们出现在 `fullStream` 中，被 `audioStream` 跳过，并传给 `onError`。
- 如果流结束时没有任何音频，结果会以 `NoSpeechGeneratedError` 拒绝，其 `cause` 是最后一个供应商错误组成部分。
- 如果流在输出音频后、中途尚未完成时停止，结果会以最后一个供应商错误组成部分或 `StreamProviderError` 拒绝。
- 如果供应商调用失败（例如身份验证错误），结果会以该错误拒绝。取消或中止时，会以相应的取消或中止原因拒绝。

## 传输格式（实验性） {#wire-format-experimental}

通过 WebSocket 传输流式语音时，使用 `@ai-sdk/provider-utils` 中定义的实验性语音流封装格式（`experimental_parseSpeechStreamClientFrame`、`experimental_serializeSpeechStreamPart`、`experimental_parseSpeechStreamPart`）进行序列化：客户端发送一个 `speech-stream.start` TEXT 帧，将输入文本作为 `speech-stream.text-delta` TEXT 帧发送（每个帧携带其文本组成部分的 `voice` 和 `providerOptions`），最后发送一个 `speech-stream.text-done` TEXT 帧；服务端的每个 TEXT 帧都是一个 JSON 序列化的、包含 base64 音频的语音流组成部分。AI Gateway 实现了此封装格式的服务端。

## 延伸阅读 {#ai-sdk-read-more}

- [experimental_decide](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/decide/)：使用决策模型，根据共享状态回答带类型的问题。
- [experimental_extract](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/extract/)：使用提取模型，从共享状态提取带类型的字段值。
- [uploadFile](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/upload-file/)：uploadFile 的 API 参考。
- [uploadSkill](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/upload-skill/)：uploadSkill 的 API 参考。
