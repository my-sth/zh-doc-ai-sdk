---
title: "simulateStreamingMiddleware"
slug: "docs/reference/ai-sdk-core/simulate-streaming-middleware"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/simulate-streaming-middleware"
sourceHash: "3eaff4fe4312149ba972c2e36714f8c3c0c462869dd2a572798f2cb7145efcce"
---

`simulateStreamingMiddleware` 是一个中间件函数，用于将非流式语言模型的响应模拟成流式响应。如果希望即使使用只能返回完整响应的模型，也能维持一致的流式接口，这个中间件就很有用。

```ts
import { simulateStreamingMiddleware } from 'ai';

const middleware = simulateStreamingMiddleware();
```

## 导入 {#import}

```
import { simulateStreamingMiddleware } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

此中间件不接受任何参数。

### 返回值 {#returns}

返回一个中间件对象，它会：

- 接收语言模型的完整响应。
- 将其转换为模拟的分块数据流。
- 正确处理响应的各种组成部分，包括：
  - 文本内容
  - 推理内容（字符串或对象数组）
  - 工具调用
  - 元数据与用量信息
  - 警告

### 使用示例 {#usage-example}

```ts
import { streamText } from 'ai';
import { wrapLanguageModel } from 'ai';
import { simulateStreamingMiddleware } from 'ai';

// Example with a non-streaming model
const result = streamText({
  model: wrapLanguageModel({
    model: nonStreamingModel,
    middleware: simulateStreamingMiddleware(),
  }),
  prompt: 'Your prompt here',
});

// Now you can use the streaming interface
for await (const chunk of result.stream) {
  // Process streaming chunks
}
```

## 工作原理 {#how-it-works}

该中间件：

1. 等待语言模型的完整响应。
2. 创建一个按照正确顺序发出数据块的 `ReadableStream`。
3. 将响应拆分为适当类型的数据块，模拟流式传输。
4. 保留所有元数据、推理内容、工具调用及其他响应属性。

## 延伸阅读 {#ai-sdk-read-more}

- [defaultSettingsMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/default-settings-middleware/)：为语言模型应用默认设置的中间件。
- [addToolInputExamplesMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/add-tool-input-examples-middleware/)：在工具描述末尾附加工具输入示例的中间件。
- [extractJsonMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/extract-json-middleware/)：通过剥离 Markdown 代码围栏来从文本内容提取 JSON 的中间件。
- [isStepCount](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/is-step-count/)：isStepCount 的 API 参考。
