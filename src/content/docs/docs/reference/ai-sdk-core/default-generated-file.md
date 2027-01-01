---
title: "DefaultGeneratedFile"
slug: "docs/reference/ai-sdk-core/default-generated-file"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/default-generated-file"
sourceHash: "901143f465da38934345c4bf936c2da63152faf224a30551eb7442ee209429fd"
---

`GeneratedFile` 接口的一个具体实现，支持在 base64、Uint8Array 和 UTF-8 文本格式之间进行惰性转换。

```ts
import { DefaultGeneratedFile } from 'ai';

const file = new DefaultGeneratedFile({
  data: uint8ArrayData,
  mediaType: 'image/svg+xml',
});

console.log(file.base64); // Automatically converted to base64
console.log(file.uint8Array); // Original Uint8Array
console.log(file.text); // Lazily decoded as UTF-8 text
```

## 导入 {#import}

```
import { DefaultGeneratedFile } from "ai"
```

## 构造函数 {#constructor}

### 参数 {#parameters}

- `data`（`string | Uint8Array`）：采用 base64 编码字符串或 Uint8Array 表示的文件数据。
- `mediaType`（`string`）：文件的 IANA 媒体类型。

## 属性 {#properties}

- `base64`（`string`）：以 base64 编码字符串表示的文件。需要时从 Uint8Array 惰性转换。
- `uint8Array`（`Uint8Array`）：以 Uint8Array 表示的文件。需要时从 base64 惰性转换。
- `text`（`string`）：解码为 UTF-8 字符串的文件。需要时从 Uint8Array 惰性解码。对 SVG 等文本文件很有用。
- `mediaType`（`string`）：文件的 IANA 媒体类型。

## 延伸阅读 {#ai-sdk-read-more}

- [AI SDK Core](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/)：AI SDK Core 参考文档。
- [generateText](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/)：generateText API 参考。
- [streamText](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/)：streamText API 参考。
- [experimental_streamTextLowMemory](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text-low-memory/)：使用 streamText 执行引擎进行流式输出，不使用重放缓冲区，也不保留未使用的最终结果。
