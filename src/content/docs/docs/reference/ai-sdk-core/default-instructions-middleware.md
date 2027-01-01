---
title: "defaultInstructionsMiddleware"
slug: "docs/reference/ai-sdk-core/default-instructions-middleware"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/default-instructions-middleware"
sourceHash: "76d8bcd8ec5754c9cd122724e678145a7421cf9208009737dfe4ce62d9fcca85"
---

`defaultInstructionsMiddleware` 为尚未包含系统消息的语言模型调用应用默认指令。这适合配置可复用的模型行为，同时允许每次调用时指定的 `instructions` 优先。

## 导入 {#import}

```
import { defaultInstructionsMiddleware } from "ai"
```

## API 签名 {#api-signature}

```ts
function defaultInstructionsMiddleware(options: {
  instructions: Instructions;
}): LanguageModelMiddleware;
```

### 参数 {#parameters}

- `instructions`（`string | SystemModelMessage | Array<SystemModelMessage>`）：调用尚未包含系统消息时，添加到开头的默认指令。

### 返回值 {#returns}

返回一个 [LanguageModelMiddleware](/zh-doc-ai-sdk/docs/ai-sdk-core/middleware/)，其行为如下：

- 将配置好的指令添加到没有系统消息的调用开头。
- 保留指令级别的 `providerOptions`。
- 不修改包含任何系统消息的调用，使调用级指令优先。
- 同时适用于非流式和流式语言模型调用。

## 使用示例 {#usage-example}

```ts
import {
  defaultInstructionsMiddleware,
  generateText,
  wrapLanguageModel,
} from 'ai';

const model = wrapLanguageModel({
  model: "anthropic/claude-sonnet-5.5",
  middleware: defaultInstructionsMiddleware({
    instructions: 'You are a concise technical assistant.',
  }),
});

const defaultResult = await generateText({
  model,
  prompt: 'Explain HTTP caching.',
});

const overriddenResult = await generateText({
  model,
  instructions: 'Explain concepts for a complete beginner.',
  prompt: 'Explain HTTP caching.',
});
```

可以通过使用 `SystemModelMessage` 为默认指令附加供应商选项：

```ts
const model = wrapLanguageModel({
  model: "anthropic/claude-sonnet-5.5",
  middleware: defaultInstructionsMiddleware({
    instructions: {
      role: 'system',
      content: 'You are a concise technical assistant.',
      providerOptions: {
        anthropic: {
          cacheControl: { type: 'ephemeral' },
        },
      },
    },
  }),
});
```

该中间件提供的是默认指令，而不是强制指令。规范化提示词中的任何系统消息都会抑制默认指令。仅在消息历史可信时使用 `allowSystemInMessages`，因为不可信的系统消息可能覆盖配置的默认指令。

## 延伸阅读 {#ai-sdk-read-more}

- [addToolInputExamplesMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/add-tool-input-examples-middleware/)：将工具输入示例追加到工具描述的中间件。
- [extractJsonMiddleware](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/extract-json-middleware/)：通过去掉 Markdown 代码围栏，从文本内容中提取 JSON 的中间件。
- [isStepCount](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/is-step-count/)：isStepCount API 参考。
- [hasToolCall](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/has-tool-call/)：hasToolCall API 参考。
