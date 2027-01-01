---
title: "extractReasoningMiddleware"
slug: "docs/reference/ai-sdk-core/extract-reasoning-middleware"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/extract-reasoning-middleware"
sourceHash: "40477c37aab83fb2342b00555434b88df7c7facecdaab6a32b1b198f7fbfafa6"
---

`extractReasoningMiddleware` 是一个中间件函数，从生成的文本中提取由分隔符界定的推理片段，使其与主要文本内容分开。这特别适用于需要将 AI 模型的推理过程与最终输出区分开的场景。

```ts
import { extractReasoningMiddleware } from 'ai';

const middleware = extractReasoningMiddleware({
  tagName: 'reasoning',
  separator: '\n',
});
```

对于输出非 XML 分隔符的模型，请传入字面量 `opening` 和 `closing` 字符串。例如，Gemma 4 的原始思考通道输出，其起始分隔符中包含换行符：

```ts
const middleware = extractReasoningMiddleware({
  tagName: { opening: '<|channel>thought\n', closing: '<channel|>' },
});
```

自定义分隔符不能为空。它们按字面量进行匹配，包括 `|` 等字符，且可以跨越多个流式数据块。空的推理块也会从回答文本中移除。当服务器在文本中返回这些标记时使用此中间件；已经单独返回推理内容的供应商不需要它。

## 导入 {#import}

```
import { extractReasoningMiddleware } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `tagName` (`string | { opening: string; closing: string }`)：不带尖括号的 XML 标签名（例如 `"think"` 对应 `<think>` / `</think>`），或包含非空字面量起始和结束分隔符的对象。
- `separator?` (`string`)：用于分隔推理片段和文本片段的分隔符。默认值为 `"\n"`。
- `startWithReasoning?` (`boolean`)：从推理 token 开始。当响应总是以推理开头且省略起始分隔符时，设为 `true`。默认值为 `false`。

### 返回值 {#returns}

返回一个中间件对象，它会：

- 处理流式与非流式响应。
- 将指定分隔符之间的内容提取为推理内容。
- 从主要文本中移除分隔符与推理内容。
- 将推理内容部分与文本内容部分分别发出。
- 采用指定分隔符，保持文本片段之间的正确分隔。

### 类型参数 {#type-parameters}

对于流式响应，此中间件使用 `LanguageModelV4StreamPart` 类型。

## 延伸阅读 {#ai-sdk-read-more}

- [defaultInstructionsMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/default-instructions-middleware/)：为语言模型调用应用默认指令的中间件。
- [defaultSettingsMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/default-settings-middleware/)：为语言模型应用默认设置的中间件。
- [addToolInputExamplesMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/add-tool-input-examples-middleware/)：将工具输入示例追加到工具描述中的中间件。
- [extractJsonMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/extract-json-middleware/)：通过去除 Markdown 代码围栏从文本内容提取 JSON 的中间件。
