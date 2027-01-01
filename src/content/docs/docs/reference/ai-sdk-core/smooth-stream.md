---
title: "smoothStream"
slug: "docs/reference/ai-sdk-core/smooth-stream"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/smooth-stream"
sourceHash: "a66917fb60dbf6b07481d36178587c7429605e6c405d980c7672ec685f6e50ea"
---

`smoothStream` 是一个工具函数，可为 `streamText` 的 `experimental_transform` 选项创建 TransformStream。该流通过缓冲内容并以可配置的延迟释放完整的数据块，平滑文本和推理内容的流式输出。

这能在流式输出文本和推理响应时营造更自然的阅读体验。

```ts {6-9}
import { smoothStream, streamText } from 'ai';

const result = streamText({
  model,
  prompt,
  experimental_transform: smoothStream({
    delayInMs: 20, // optional: defaults to 10ms
    chunking: 'line', // optional: defaults to 'word'
  }),
});
```

## 导入 {#import}

```
import { smoothStream } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `delayInMs?` (`number | null`)：每次输出数据块之间的延迟（毫秒）。默认为 10ms。设为 `null` 可禁用延迟。当文档处于隐藏状态时（例如浏览器后台标签页），会跳过延迟，以免定时器节流导致流停滞。
- `chunking?` (`"word" | "line" | RegExp | Intl.Segmenter | (buffer: string) => string | undefined | null`)：控制流式传输时文本和推理内容的切分方式。使用 "word" 逐词输出（默认值），"line" 逐行输出，使用 Intl.Segmenter 进行感知语言区域的词语切分（推荐用于中日韩语言），也可提供自定义回调或不匹配空字符串的 RegExp 模式进行自定义切分。

#### 非拉丁语言按词切分的注意事项 {#word-chunking-caveats-with-non-latin-languages}

基于词语的切分对于以下不以空格分隔词语的语言**效果不佳**：

- 中文
- 日语
- 韩语
- 越南语
- 泰语

#### 使用 Intl.Segmenter（推荐） {#using-intlsegmenter-recommended}

对于这些语言，我们推荐使用 `Intl.Segmenter` 进行正确的、感知语言区域的词语切分。

这是首选方法，因为它可以为中日韩等语言提供准确的词语边界。

`Intl.Segmenter` 可用于 Node.js 16+ 和所有现代浏览器（Chrome 87+、Firefox 125+、Safari 14.1+）。

```tsx title="Japanese example with Intl.Segmenter"
import { smoothStream, streamText } from 'ai';

const segmenter = new Intl.Segmenter('ja', { granularity: 'word' });

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Your prompt here',
  experimental_transform: smoothStream({
    chunking: segmenter,
  }),
});
```

```tsx title="Chinese example with Intl.Segmenter"
import { smoothStream, streamText } from 'ai';

const segmenter = new Intl.Segmenter('zh', { granularity: 'word' });

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'Your prompt here',
  experimental_transform: smoothStream({
    chunking: segmenter,
  }),
});
```

#### 基于正则表达式的切分 {#regex-based-chunking}

要使用基于正则表达式的切分，请向 `chunking` 选项传入 `RegExp`。支持全局匹配和粘滞匹配表达式。表达式不得匹配空字符串。

```ts
// To split on underscores:
smoothStream({
  chunking: /_+/,
});

// Also can do it like this, same behavior
smoothStream({
  chunking: /[^_]*_/,
});
```

#### 使用自定义回调进行切分 {#custom-callback-chunking}

要使用自定义回调进行切分，请向 `chunking` 选项传入一个函数。

```ts
smoothStream({
  chunking: text => {
    const findString = 'some string';
    const index = text.indexOf(findString);

    if (index === -1) {
      return null;
    }

    return text.slice(0, index) + findString;
  },
});
```

### 返回值 {#returns}

返回一个 `TransformStream`，它会：

- 缓冲传入的文本和推理数据块。
- 遇到切分模式时释放内容。
- 在数据块之间添加可配置的延迟，以实现平滑输出。
- 立即透传非文本/推理数据块（如工具调用、步骤结束事件）。

## 延伸阅读 {#ai-sdk-read-more}

- [createIdGenerator](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-id-generator/)：创建可定制的唯一标识符生成器（API 参考）。
- [DefaultGeneratedFile](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/default-generated-file/)：DefaultGeneratedFile 的 API 参考。
- [AI SDK Core](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/)：AI SDK Core 的参考文档。
- [generateText](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/)：generateText 的 API 参考。
