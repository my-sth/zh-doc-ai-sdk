---
title: "uploadFile"
slug: "docs/reference/ai-sdk-core/upload-file"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/upload-file"
sourceHash: "cba550a27c276c098bf5cf1266c3b7f3b5dd9a88941df6a4b27c2647328ff8bb"
---

向供应商上传文件，并返回一个结果。其中的 `providerReference`（`ProviderReference` 类型）可用于后续 API 调用，例如用于传给 `generateText` 或 `streamText` 的消息内容组成部分。

```ts
import { uploadFile } from 'ai';
import { openai } from '@ai-sdk/openai';
import fs from 'node:fs';

const { providerReference } = await uploadFile({
  api: openai.files(),
  data: fs.readFileSync('./photo.png'),
  filename: 'photo.png',
});
```

## 导入 {#import}

```
import { uploadFile } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `api` (`FilesV4 | ProviderV4`)：用于上传的文件 API 接口。可以是 `FilesV4` 实例（例如 `openai.files()`），也可以直接是供应商实例（例如 `openai`），此时会自动调用 `.files()`。
- `data` (`DataContent | { type: "stream"; stream: ReadableStream<Uint8Array> }`)：要上传的文件数据。可以是 `Uint8Array`、base64 编码字符串、`ArrayBuffer`、`Buffer`，对于支持流式上传的供应商，也可以是带标记的 `{ type: "stream", stream }` 结构（不经过缓冲直接发送；其他供应商会以 `UnsupportedFunctionalityError` 拒绝）。供应商负责消费此流，任何上传失败（包括请求发送前的验证失败）都会取消该流，因此不得复用。URL 不受支持：请先获取内容并传入字节数据。
- `mediaType?` (`string`)：文件的 IANA 媒体类型（例如 `image/png`、`application/pdf`）。未提供时从文件字节自动检测；流数据无法进行内容嗅探，默认为 `application/octet-stream`。
- `filename?` (`string`)：上传文件的文件名。省略时，基于 multipart 的供应商默认使用 `"blob"`。
- `abortSignal?` (`AbortSignal`)：用于取消上传的信号。
- `headers?` (`Record<string, string>`)：随请求发送的额外 HTTP 请求头。
- `providerOptions?` (`ProviderOptions`)：其他供应商专属选项。例如，OpenAI 接受 `purpose` 字段，其默认值为 `"assistants"`。

### 返回值 {#returns}

- `providerReference` (`ProviderReference`)：一个 `Record<string, string>`，将供应商名称映射到供应商专属的文件标识符。将其作为消息内容组成部分中的 `data` 或 `image` 字段传入。
- `byteSize?` (`number`)：已上传文件的字节大小（如果供应商报告）。
- `createdAt?` (`Date`)：文件的创建时间（如果供应商报告）。
- `expiresAt?` (`Date`)：供应商将删除文件的时间（保留期限届满，例如根据请求的上传 TTL 决定），如果供应商报告。
- `providerMetadata?` (`ProviderMetadata`)：上传时返回的额外供应商专属元数据。
- `warnings` (`Warning[]`)：供应商发出的警告（例如不支持的设置）。

## 延伸阅读 {#ai-sdk-read-more}

- [Agent（接口）](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/agent/)：Agent 接口的 API 参考。
- [ToolLoopAgent](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool-loop-agent/)：ToolLoopAgent 类的 API 参考。
- [createAgentUIStream](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-agent-ui-stream/)：createAgentUIStream 工具函数的 API 参考。
- [createAgentUIStreamResponse](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-agent-ui-stream-response/)：createAgentUIStreamResponse 工具函数的 API 参考。
