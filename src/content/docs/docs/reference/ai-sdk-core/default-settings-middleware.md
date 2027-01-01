---
title: "defaultSettingsMiddleware"
slug: "docs/reference/ai-sdk-core/default-settings-middleware"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/default-settings-middleware"
sourceHash: "b9df2b1b39e9ab4b7802d8b34b40b438d9b00f8562abc72a676e0b3c1f737d29"
---

`defaultSettingsMiddleware` 是为语言模型调用应用默认设置的中间件函数。如果希望多次模型调用采用一致的默认参数，这个函数就很有用。

要应用默认系统指令，请使用 [`defaultInstructionsMiddleware`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/default-instructions-middleware/)。

```ts
import { defaultSettingsMiddleware } from 'ai';

const middleware = defaultSettingsMiddleware({
  settings: {
    temperature: 0.7,
    maxOutputTokens: 1000,
    // other settings...
  },
});
```

## 导入 {#import}

```
import { defaultSettingsMiddleware } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

中间件接受一个具有以下属性的配置对象：

- `settings`：包含要应用于语言模型调用的默认参数值的对象。可以包含任何有效的 `LanguageModelV4CallOptions` 属性和可选的供应商元数据。

### 返回值 {#returns}

返回一个中间件对象，其行为如下：

- 将默认设置与每次模型调用提供的参数合并。
- 确保显式提供的参数优先于默认值。
- 合并供应商元数据对象。

### 使用示例 {#usage-example}

```ts
import { streamText, wrapLanguageModel, defaultSettingsMiddleware } from 'ai';

// Create a model with default settings
const modelWithDefaults = wrapLanguageModel({
  model: gateway('anthropic/claude-sonnet-4.5'),
  middleware: defaultSettingsMiddleware({
    settings: {
      reasoning: 'high',
    },
  }),
});

// Use the model - default settings will be applied
const result = await streamText({
  model: modelWithDefaults,
  prompt: 'Your prompt here',
  // These parameters will override the defaults
  temperature: 0.8,
});
```

## 工作原理 {#how-it-works}

该中间件：

1. 接收一组默认设置作为配置。
2. 将这些默认值与每次模型调用中提供的参数合并。
3. 确保显式提供的参数优先于默认值。
4. 合并两个来源的供应商元数据对象。

## 延伸阅读 {#ai-sdk-read-more}

- [extractJsonMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/extract-json-middleware/)：通过去掉 Markdown 代码围栏，从文本内容中提取 JSON 的中间件。
- [isStepCount](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/is-step-count/)：isStepCount API 参考。
- [hasToolCall](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/has-tool-call/)：hasToolCall API 参考。
- [isLoopFinished](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/loop-finished/)：isLoopFinished API 参考。
