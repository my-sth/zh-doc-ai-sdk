---
title: "将 AI SDK 3.4 迁移到 4.0"
slug: "docs/migration-guides/migration-guide-4-0"
original: "https://ai-sdk.dev/docs/migration-guides/migration-guide-4-0"
sourceHash: "006ff51ef8e9d9c5fde544590af9bea7721c08dd2c3d4861731b71f081ec9768"
---

有关该版本的更多信息，请查看 [AI SDK 4.0 发布博客](https://vercel.com/blog/ai-sdk-4-0)。

## 推荐的迁移流程 {#recommended-migration-process}

1. 备份项目。如果使用版本控制系统，请确保此前的所有版本均已提交。
2. [迁移到 AI SDK 3.4](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-3-4/)。
3. 升级到 AI SDK 4.0。
4. 使用 [codemod](#codemods) 自动迁移代码。
   > 如果不想使用 codemod，建议先解决所有弃用警告，再升级到 AI SDK 4.0。
5. 按照下方破坏性变更指南进行操作。
6. 验证项目是否按预期运行。
7. 提交变更。

## AI SDK 4.0 包版本 {#ai-sdk-40-package-versions}

需要在 `package.json` 文件中将以下软件包更新到对应版本：

- `ai` 包：`4.0.*`
- `@ai-sdk/provider-utils` 包：`2.0.*`
- `@ai-sdk/*` 包：`1.0.*`（其他 `@ai-sdk/*` 包）

## Codemod {#codemods}

AI SDK 提供 Codemod 转换工具，可在功能弃用、移除或发生其他变化时帮助升级代码库。

Codemod 是通过程序在代码库上运行的转换。它们让你无需手动逐一检查每个文件，就能轻松应用大量变更。

Codemod 旨在协助升级过程，可能无法覆盖所有需要进行的变更。你可能需要手动完成额外修改。

在项目根目录运行以下命令，可运行 4.0 升级流程提供的所有 codemod：

```sh
npx @ai-sdk/codemod upgrade
```

仅运行 v4 codemod：

```sh
npx @ai-sdk/codemod v4
```

指定 codemod 名称可以单独运行：

```sh
npx @ai-sdk/codemod <codemod-name> <path>
```

例如，运行特定的 v4 codemod：

```sh
npx @ai-sdk/codemod v4/replace-baseurl src/
```

另见 [codemod 表](#codemod-table)。此外，可以在 [`@ai-sdk/codemod`](https://github.com/vercel/ai/tree/main/packages/codemod/src/codemods) 仓库找到最新的 codemod 集合。

## 供应商变更 {#provider-changes}

### 移除 `baseUrl` 选项 {#removed-baseurl-option}

所有供应商均已移除 `baseUrl` 选项，请改用 `baseURL` 选项。

```ts title="AI SDK 3.4"
const perplexity = createOpenAI({
  // ...
  baseUrl: 'https://api.perplexity.ai/',
});
```

```ts title="AI SDK 4.0"
const perplexity = createOpenAI({
  // ...
  baseURL: 'https://api.perplexity.ai/',
});
```

### Anthropic 供应商 {#anthropic-provider}

#### 移除 `Anthropic` 外观接口 {#removed-anthropic-facade}

Anthropic 供应商已移除 `Anthropic` 外观接口，请改用 `anthropic` 对象或 `createAnthropic` 函数。

```ts title="AI SDK 3.4"
const anthropic = new Anthropic({
  // ...
});
```

```ts title="AI SDK 4.0"
const anthropic = createAnthropic({
  // ...
});
```

#### 移除 `topK` 设置 {#removed-topk-setting}

此变更没有可用的 codemod。请手动检查并更新代码。

Anthropic 供应商已移除模型专属的 `topK` 设置，可以改用标准的 `topK` 设置。

```ts title="AI SDK 3.4"
const result = await generateText({
  model: anthropic('claude-3-5-sonnet-latest', {
    topK: 0.5,
  }),
});
```

```ts title="AI SDK 4.0"
const result = await generateText({
  model: anthropic('claude-3-5-sonnet-latest'),
  topK: 0.5,
});
```

### Google Generative AI 供应商 {#google-generative-ai-provider}

#### 移除 `Google` 外观接口 {#removed-google-facade}

Google Generative AI 供应商已移除 `Google` 外观接口，请改用 `google` 对象或 `createGoogleGenerativeAI` 函数。

```ts title="AI SDK 3.4"
const google = new Google({
  // ...
});
```

```ts title="AI SDK 4.0"
const google = createGoogleGenerativeAI({
  // ...
});
```

#### 移除 `topK` 设置 {#removed-topk-setting-1}

此变更没有可用的 codemod。请手动检查并更新代码。

Google Generative AI 供应商已移除模型专属的 `topK` 设置，可以改用标准的 `topK` 设置。

```ts title="AI SDK 3.4"
const result = await generateText({
  model: google('gemini-1.5-flash', {
    topK: 0.5,
  }),
});
```

```ts title="AI SDK 4.0"
const result = await generateText({
  model: google('gemini-1.5-flash'),
  topK: 0.5,
});
```

### Google Vertex 供应商 {#google-vertex-provider}

#### 移除 `topK` 设置 {#removed-topk-setting-2}

此变更没有可用的 codemod。请手动检查并更新代码。

Google Vertex 供应商已移除模型专属的 `topK` 设置，可以改用标准的 `topK` 设置。

```ts title="AI SDK 3.4"
const result = await generateText({
  model: vertex('gemini-1.5-flash', {
    topK: 0.5,
  }),
});
```

```ts title="AI SDK 4.0"
const result = await generateText({
  model: vertex('gemini-1.5-flash'),
  topK: 0.5,
});
```

### Mistral 供应商 {#mistral-provider}

#### 移除 `Mistral` 外观接口 {#removed-mistral-facade}

Mistral 供应商已移除 `Mistral` 外观接口，请改用 `mistral` 对象或 `createMistral` 函数。

```ts title="AI SDK 3.4"
const mistral = new Mistral({
  // ...
});
```

```ts title="AI SDK 4.0"
const mistral = createMistral({
  // ...
});
```

### OpenAI 供应商 {#openai-provider}

#### 移除 `OpenAI` 外观接口 {#removed-openai-facade}

OpenAI 供应商已移除 `OpenAI` 外观接口，请改用 `openai` 对象或 `createOpenAI` 函数。

```ts title="AI SDK 3.4"
const openai = new OpenAI({
  // ...
});
```

```ts title="AI SDK 4.0"
const openai = createOpenAI({
  // ...
});
```

### LangChain 适配器 {#langchain-adapter}

#### 移除 `toAIStream` {#removed-toaistream}

LangChain 适配器已移除 `toAIStream` 函数，请改用 `toDataStream` 函数。

```ts title="AI SDK 3.4"
LangChainAdapter.toAIStream(stream);
```

```ts title="AI SDK 4.0"
LangChainAdapter.toDataStream(stream);
```

## AI SDK Core 变更 {#ai-sdk-core-changes}

### `streamText` 立即返回 {#streamtext-returns-immediately}

`streamText` 函数现在会立即返回，而不再返回 Promise。不需要等待 `streamText` 的结果。

```ts title="AI SDK 3.4"
const result = await streamText({
  // ...
});
```

```ts title="AI SDK 4.0"
const result = streamText({
  // ...
});
```

### `streamObject` 立即返回 {#streamobject-returns-immediately}

`streamObject` 函数现在会立即返回，而不再返回 Promise。不需要等待 `streamObject` 的结果。

```ts title="AI SDK 3.4"
const result = await streamObject({
  // ...
});
```

```ts title="AI SDK 4.0"
const result = streamObject({
  // ...
});
```

### 移除往返次数设置 {#remove-roundtrips}

`generateText` 和 `streamText` 函数已移除 `maxToolRoundtrips` 和 `maxAutomaticRoundtrips` 选项，请改用 `maxSteps` 选项。

`GenerateTextResult` 类型已移除 `roundtrips` 属性，请改用 `steps` 属性。

```ts title="AI SDK 3.4"
const { text, roundtrips } = await generateText({
  maxToolRoundtrips: 1, // or maxAutomaticRoundtrips
  // ...
});
```

```ts title="AI SDK 4.0"
const { text, steps } = await generateText({
  maxSteps: 2,
  // ...
});
```

### 移除 `nanoid` 导出 {#removed-nanoid-export}

`nanoid` 导出已移除，请改用 [`generateId`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-id/)。

```ts title="AI SDK 3.4"
import { nanoid } from 'ai';
```

```ts title="AI SDK 4.0"
import { generateId } from 'ai';
```

### 增加生成 ID 的默认长度 {#increased-default-size-of-generated-ids}

此变更没有可用的 codemod。请手动检查并更新代码。

[`generateId`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-id/) 函数现在生成 16 字符的 ID，此前默认长度为 7 字符。

例如，如果限制了 ID 长度，可能需要更新数据库 schema。

```ts title="AI SDK 4.0"
import { generateId } from 'ai';

const id = generateId(); // now 16 characters
```

### 移除 `ExperimentalMessage` 类型 {#removed-experimentalmessage-types}

以下类型已移除：

- `ExperimentalMessage`（改用 `ModelMessage`）
- `ExperimentalUserMessage`（改用 `CoreUserMessage`）
- `ExperimentalAssistantMessage`（改用 `CoreAssistantMessage`）
- `ExperimentalToolMessage`（改用 `CoreToolMessage`）

```ts title="AI SDK 3.4"
import {
  ExperimentalMessage,
  ExperimentalUserMessage,
  ExperimentalAssistantMessage,
  ExperimentalToolMessage,
} from 'ai';
```

```ts title="AI SDK 4.0"
import {
  ModelMessage,
  CoreUserMessage,
  CoreAssistantMessage,
  CoreToolMessage,
} from 'ai';
```

### 移除 `ExperimentalTool` 类型 {#removed-experimentaltool-type}

`ExperimentalTool` 类型已移除，请改用 `CoreTool` 类型。

```ts title="AI SDK 3.4"
import { ExperimentalTool } from 'ai';
```

```ts title="AI SDK 4.0"
import { CoreTool } from 'ai';
```

### 移除实验性 AI 函数导出 {#removed-experimental-ai-function-exports}

以下导出已移除：

- `experimental_generateText`（改用 `generateText`）
- `experimental_streamText`（改用 `streamText`）
- `experimental_generateObject`（改用 `generateObject`）
- `experimental_streamObject`（改用 `streamObject`）

```ts title="AI SDK 3.4"
import {
  experimental_generateText,
  experimental_streamText,
  experimental_generateObject,
  experimental_streamObject,
} from 'ai';
```

```ts title="AI SDK 4.0"
import { generateText, streamText, generateObject, streamObject } from 'ai';
```

### 从 `streamText` 移除 AI 流相关方法 {#removed-ai-stream-related-methods-from-streamtext}

`streamText` 的结果已移除以下方法：

- `toAIStream`
- `pipeAIStreamToResponse`
- `toAIStreamResponse`

请改用 `toDataStream`、`pipeDataStreamToResponse` 和 `toDataStreamResponse` 函数。

```ts title="AI SDK 3.4"
const result = await streamText({
  // ...
});

result.toAIStream();
result.pipeAIStreamToResponse(response);
result.toAIStreamResponse();
```

```ts title="AI SDK 4.0"
const result = streamText({
  // ...
});

result.toDataStream();
result.pipeDataStreamToResponse(response);
result.toDataStreamResponse();
```

### 将 "formatStreamPart" 重命名为 "formatDataStreamPart" {#renamed-formatstreampart-to-formatdatastreampart}

`formatStreamPart` 函数已重命名为 `formatDataStreamPart`。

```ts title="AI SDK 3.4"
formatStreamPart('text', 'Hello, world!');
```

```ts title="AI SDK 4.0"
formatDataStreamPart('text', 'Hello, world!');
```

### 将 "parseStreamPart" 重命名为 "parseDataStreamPart" {#renamed-parsestreampart-to-parsedatastreampart}

`parseStreamPart` 函数已重命名为 `parseDataStreamPart`。

```ts title="AI SDK 3.4"
const part = parseStreamPart(line);
```

```ts title="AI SDK 4.0"
const part = parseDataStreamPart(line);
```

### 重命名 `TokenUsage`、`CompletionTokenUsage` 和 `EmbeddingTokenUsage` 类型 {#renamed-tokenusage-completiontokenusage-and-embeddingtokenusage-types}

`TokenUsage`、`CompletionTokenUsage` 和 `EmbeddingTokenUsage` 类型已重命名为 `LanguageModelUsage`（前两项）和 `EmbeddingModelUsage`（最后一项）。

```ts title="AI SDK 3.4"
import { TokenUsage, CompletionTokenUsage, EmbeddingTokenUsage } from 'ai';
```

```ts title="AI SDK 4.0"
import { LanguageModelUsage, EmbeddingModelUsage } from 'ai';
```

### 移除已弃用的遥测数据 {#removed-deprecated-telemetry-data}

此变更没有可用的 codemod。请手动检查并更新代码。

以下遥测数据值已移除：

- `ai.finishReason`（现位于 `ai.response.finishReason`）
- `ai.result.object`（现位于 `ai.response.object`）
- `ai.result.text`（现位于 `ai.response.text`）
- `ai.result.toolCalls`（现位于 `ai.response.toolCalls`）
- `ai.stream.msToFirstChunk`（现位于 `ai.response.msToFirstChunk`）

该变更会影响可观测性供应商及你用于处理遥测数据的任何脚本或自动化。

### 供应商注册表 {#provider-registry}

#### 移除 experimental_Provider、experimental_ProviderRegistry 和 experimental_ModelRegistry {#removed-experimental_provider-experimental_providerregistry-and-experimental_modelregistry}

`experimental_Provider` 接口、`experimental_ProviderRegistry` 接口和 `experimental_ModelRegistry` 接口已移除，请改用 `Provider` 接口。

```ts title="AI SDK 3.4"
import { experimental_Provider, experimental_ProviderRegistry } from 'ai';
```

```ts title="AI SDK 4.0"
import { Provider } from 'ai';
```

模型注册表已不可用。请改为[注册供应商](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/provider-registry/#setup)。

#### 移除 `experimental_createModelRegistry` 函数 {#removed-experimental_createmodelregistry-function}

`experimental_createModelRegistry` 函数已移除，请改用 `experimental_createProviderRegistry` 函数。

```ts title="AI SDK 3.4"
import { experimental_createModelRegistry } from 'ai';
```

```ts title="AI SDK 4.0"
import { experimental_createProviderRegistry } from 'ai';
```

模型注册表已不可用。请改为[注册供应商](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/provider-registry/#setup)。

### 从结果中移除 `rawResponse` {#removed-rawresponse-from-results}

此变更没有可用的 codemod。请手动检查并更新代码。

`generateText`、`streamText`、`generateObject` 和 `streamObject` 的结果已移除 `rawResponse` 属性。可以改用 `response` 属性。

```ts title="AI SDK 3.4"
const { text, rawResponse } = await generateText({
  // ...
});
```

```ts title="AI SDK 4.0"
const { text, response } = await generateText({
  // ...
});
```

### 从 `pipeDataStreamToResponse` 和 `toDataStreamResponse` 移除 `init` 选项 {#removed-init-option-from-pipedatastreamtoresponse-and-todatastreamresponse}

此变更没有可用的 codemod。请手动检查并更新代码。

`pipeDataStreamToResponse` 和 `toDataStreamResponse` 函数已移除 `init` 选项。可以将 `init` 中的值直接设置到 `options` 对象中。

```ts title="AI SDK 3.4"
const result = await streamText({
  // ...
});

result.pipeDataStreamToResponse(response, {
  init: {
    headers: {
      'X-Custom-Header': 'value',
    },
  },
  // ...
});
```

```ts title="AI SDK 4.0"
const result = streamText({
  // ...
});

result.pipeDataStreamToResponse(response, {
  headers: {
    'X-Custom-Header': 'value',
  },
  // ...
});
```

### 从 `generateText` 和 `streamText` 移除 `responseMessages` {#removed-responsemessages-from-generatetext-and-streamtext}

此变更没有可用的 codemod。请手动检查并更新代码。

`generateText` 和 `streamText` 的结果已移除 `responseMessages` 属性，其中也包括 `onFinish` 回调。请改用 `response.messages` 属性。

```ts title="AI SDK 3.4"
const { text, responseMessages } = await generateText({
  // ...
});
```

```ts title="AI SDK 4.0"
const { text, response } = await generateText({
  // ...
});

const responseMessages = response.messages;
```

### 移除 `experimental_continuationSteps` 选项 {#removed-experimental_continuationsteps-option}

`generateText` 函数已移除 `experimental_continuationSteps` 选项，请改用 `experimental_continueSteps` 选项。

```ts title="AI SDK 3.4"
const result = await generateText({
  experimental_continuationSteps: true,
  // ...
});
```

```ts title="AI SDK 4.0"
const result = await generateText({
  experimental_continueSteps: true,
  // ...
});
```

### 移除 `LanguageModelResponseMetadataWithHeaders` 类型 {#removed-languagemodelresponsemetadatawithheaders-type}

`LanguageModelResponseMetadataWithHeaders` 类型已移除，请改用 `LanguageModelResponseMetadata` 类型。

```ts title="AI SDK 3.4"
import { LanguageModelResponseMetadataWithHeaders } from 'ai';
```

```ts title="AI SDK 4.0"
import { LanguageModelResponseMetadata } from 'ai';
```

#### 将 `streamText` 的 warnings 结果改为 Promise {#changed-streamtext-warnings-result-to-promise}

此变更没有可用的 codemod。请手动检查并更新代码。

`StreamTextResult` 类型的 `warnings` 属性现在是 Promise。

```ts title="AI SDK 3.4"
const result = await streamText({
  // ...
});

const warnings = result.warnings;
```

```ts title="AI SDK 4.0"
const result = streamText({
  // ...
});

const warnings = await result.warnings;
```

#### 将 `streamObject` 的 warnings 结果改为 Promise {#changed-streamobject-warnings-result-to-promise}

此变更没有可用的 codemod。请手动检查并更新代码。

`StreamObjectResult` 类型的 `warnings` 属性现在是 Promise。

```ts title="AI SDK 3.4"
const result = await streamObject({
  // ...
});

const warnings = result.warnings;
```

```ts title="AI SDK 4.0"
const result = streamObject({
  // ...
});

const warnings = await result.warnings;
```

#### 将 `simulateReadableStream` 的 `values` 重命名为 `chunks` {#renamed-simulatereadablestream-values-to-chunks}

此变更没有可用的 codemod。请手动检查并更新代码。

`ai/test` 中 `simulateReadableStream` 函数的 `values` 选项已重命名为 `chunks`。

```ts title="AI SDK 3.4"
import { simulateReadableStream } from 'ai/test';

const stream = simulateReadableStream({
  values: [1, 2, 3],
  chunkDelayInMs: 100,
});
```

```ts title="AI SDK 4.0"
import { simulateReadableStream } from 'ai/test';

const stream = simulateReadableStream({
  chunks: [1, 2, 3],
  chunkDelayInMs: 100,
});
```

## AI SDK RSC 变更 {#ai-sdk-rsc-changes}

本节所有变更均无可用的 codemod。请手动检查并更新代码。

### 移除 `render` 函数 {#removed-render-function}

AI SDK RSC 3.0 的 `render` 函数已移除。请改用 `streamUI` 函数或[切换到 AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。

```ts title="AI SDK 3.0"
import { render } from '@ai-sdk/rsc';
```

```ts title="AI SDK 4.0"
import { streamUI } from '@ai-sdk/rsc';
```

## AI SDK UI 变更 {#ai-sdk-ui-changes}

### 移除 Svelte、Vue 和 SolidJS 导出 {#removed-svelte-vue-and-solidjs-exports}

此 codemod 仅处理 `.ts` 和 `.tsx` 文件。如果代码位于其他后缀的文件中，请手动检查并更新代码。

`ai` 包不再导出 Svelte、Vue 和 SolidJS UI 集成。需要直接安装 `@ai-sdk/svelte`、`@ai-sdk/vue` 和 `@ai-sdk/solid` 包。

```ts title="AI SDK 3.4"
import { useChat } from 'ai/svelte';
```

```ts title="AI SDK 4.0"
import { useChat } from '@ai-sdk/svelte';
```

### 移除 `experimental_StreamData` {#removed-experimental_streamdata}

`experimental_StreamData` 导出已移除，请改用 `StreamData` 导出。

```ts title="AI SDK 3.4"
import { experimental_StreamData } from 'ai';
```

```ts title="AI SDK 4.0"
import { StreamData } from 'ai';
```

### `useChat` Hook {#usechat-hook}

本节所有变更均无可用的 codemod。请手动检查并更新代码。

#### 移除 `streamMode` 设置 {#removed-streammode-setting}

`useChat` Hook 已移除 `streamMode` 选项，请改用 `streamProtocol` 参数。

```ts title="AI SDK 3.4"
const { messages } = useChat({
  streamMode: 'text',
  // ...
});
```

```ts title="AI SDK 4.0"
const { messages } = useChat({
  streamProtocol: 'text',
  // ...
});
```

#### 用 `maxSteps` 取代往返次数设置 {#replaced-roundtrip-setting-with-maxsteps}

`useChat` Hook 已移除以下选项：

- `experimental_maxAutomaticRoundtrips`
- `maxAutomaticRoundtrips`
- `maxToolRoundtrips`

请改用 [`maxSteps`](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/#multi-step-calls-using-stopwhen) 选项。`maxSteps` 的值等于往返次数 + 1。

```ts title="AI SDK 3.4"
const { messages } = useChat({
  experimental_maxAutomaticRoundtrips: 2,
  // or maxAutomaticRoundtrips
  // or maxToolRoundtrips
  // ...
});
```

```ts title="AI SDK 4.0"
const { messages } = useChat({
  maxSteps: 3, // 2 roundtrips + 1
  // ...
});
```

#### 移除 `options` 设置 {#removed-options-setting}

`useChat` Hook 中的 `options` 参数已移除，请改用 `headers` 和 `body` 参数。

```ts title="AI SDK 3.4"
const { messages } = useChat({
  options: {
    headers: {
      'X-Custom-Header': 'value',
    },
  },
  // ...
});
```

```ts title="AI SDK 4.0"
const { messages } = useChat({
  headers: {
    'X-Custom-Header': 'value',
  },
  // ...
});
```

#### 移除 `experimental_addToolResult` 方法 {#removed-experimental_addtoolresult-method}

`useChat` Hook 已移除 `experimental_addToolResult` 方法，请改用 `addToolResult` 方法。

```ts title="AI SDK 3.4"
const { messages, experimental_addToolResult } = useChat({
  // ...
});
```

```ts title="AI SDK 4.0"
const { messages, addToolResult } = useChat({
  // ...
});
```

#### 将 `keepLastMessageOnError` 默认值改为 true 并弃用该选项 {#changed-default-value-of-keeplastmessageonerror-to-true-and-deprecated-the-option}

`keepLastMessageOnError` 选项的默认值已改为 `true`。该选项将在下一个主要版本中移除。

```ts title="AI SDK 3.4"
const { messages } = useChat({
  keepLastMessageOnError: true,
  // ...
});
```

```ts title="AI SDK 4.0"
const { messages } = useChat({
  // ...
});
```

### `useCompletion` Hook {#usecompletion-hook}

本节所有变更均无可用的 codemod。请手动检查并更新代码。

#### 移除 `streamMode` 设置 {#removed-streammode-setting-1}

`useCompletion` Hook 已移除 `streamMode` 选项，请改用 `streamProtocol` 参数。

```ts title="AI SDK 3.4"
const { text } = useCompletion({
  streamMode: 'text',
  // ...
});
```

```ts title="AI SDK 4.0"
const { text } = useCompletion({
  streamProtocol: 'text',
  // ...
});
```

### `useAssistant` Hook {#useassistant-hook}

#### 移除 `experimental_useAssistant` 导出 {#removed-experimental_useassistant-export}

`useAssistant` Hook 已移除 `experimental_useAssistant` 导出，请改为直接使用 `useAssistant` Hook。

```ts title="AI SDK 3.4"
import { experimental_useAssistant } from '@ai-sdk/react';
```

```ts title="AI SDK 4.0"
import { useAssistant } from '@ai-sdk/react';
```

#### 从 `AssistantResponse` 移除 `threadId` 和 `messageId` {#removed-threadid-and-messageid-from-assistantresponse}

此变更没有可用的 codemod。请手动检查并更新代码。

传入 `AssistantResponse` 回调的参数已移除 `threadId` 和 `messageId` 属性。传递给 `AssistantResponse` 的初始响应选项仍然需要这两个 ID。请改用外层作用域中的 `threadId` 和 `messageId` 变量。

```ts title="AI SDK 3.4"
return AssistantResponse(
  { threadId: myThreadId, messageId: myMessageId },
  async ({ forwardStream, sendDataMessage, threadId, messageId }) => {
    // use threadId and messageId here
  },
);
```

```ts title="AI SDK 4.0"
return AssistantResponse(
  { threadId: myThreadId, messageId: myMessageId },
  async ({ forwardStream, sendDataMessage }) => {
    // use myThreadId and myMessageId here
  },
);
```

#### 移除 `experimental_AssistantResponse` 导出 {#removed-experimental_assistantresponse-export}

此变更没有可用的 codemod。请手动检查并更新代码。

`experimental_AssistantResponse` 导出已移除，请直接使用 `AssistantResponse` 函数。

```ts title="AI SDK 3.4"
import { experimental_AssistantResponse } from 'ai';
```

```ts title="AI SDK 4.0"
import { AssistantResponse } from 'ai';
```

### `experimental_useObject` Hook {#experimental_useobject-hook}

本节所有变更均无可用的 codemod。请手动检查并更新代码。

`experimental_useObject` Hook 已移除 `setInput` 辅助函数，请改用 `submit` 辅助函数。

```ts title="AI SDK 3.4"
const { object, setInput } = useObject({
  // ...
});
```

```ts title="AI SDK 4.0"
const { object, submit } = useObject({
  // ...
});
```

## AI SDK 错误 {#ai-sdk-errors}

### 移除 `isXXXError` 静态方法 {#removed-isxxxerror-static-methods}

AI SDK 错误已移除 `isXXXError` 静态方法，请改用相应错误类的 `isInstance` 方法。

```ts title="AI SDK 3.4"
import { APICallError } from 'ai';

APICallError.isAPICallError(error);
```

```ts title="AI SDK 4.0"
import { APICallError } from 'ai';

APICallError.isInstance(error);
```

### 移除 `toJSON` 方法 {#removed-tojson-method}

此变更没有可用的 codemod。请手动检查并更新代码。

AI SDK 错误已移除 `toJSON` 方法。

## AI SDK 2.x 旧版变更 {#ai-sdk-2x-legacy-changes}

本节所有变更均无可用的 codemod。请手动检查并更新代码。

### 移除 2.x 旧版供应商 {#removed-2x-legacy-providers}

AI SDK 2.x 的旧版供应商已移除，请改用新的 [AI SDK 供应商架构](/zh-doc-ai-sdk/docs/foundations/providers-and-models/)。

#### 移除 2.x 旧版函数及工具调用 {#removed-2x-legacy-function-and-tool-calling}

`useChat` 和 `Message` 已移除旧版 `function_call` 和 `tools` 选项。`Message` 类型的 `name` 属性已移除。请改用 [AI SDK Core 工具调用](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)。

### 移除 2.x 提示词辅助函数 {#removed-2x-prompt-helpers}

使用 AI SDK 供应商架构后不再需要构造消息提示词的辅助函数，因此已移除。

### 移除 2.x `AIStream` {#removed-2x-aistream}

`AIStream` 函数及相关导出已移除，请改用 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 函数及其 `toDataStream()` 方法。

### 移除 2.x `StreamingTextResponse` {#removed-2x-streamingtextresponse}

`StreamingTextResponse` 函数已移除，请改用 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 函数及其 `toDataStreamResponse()` 方法。

### 移除 2.x `streamToResponse` {#removed-2x-streamtoresponse}

`streamToResponse` 函数已移除，请改用 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 函数及其 `pipeDataStreamToResponse()` 方法。

### 移除 2.x RSC `Tokens` 流式传输 {#removed-2x-rsc-tokens-streaming}

2.x 中旧版的 RSC `Tokens` 流式传输已移除。`Tokens` 在 AI SDK RSC 之前实现，现在不再需要。

## Codemod 表 {#codemod-table}

下表列出了 AI SDK 4.0 升级流程中可用的 codemod。请注意，codemod 的 `upgrade` 命令会为你运行全部 codemod。此列表用于明确哪些迁移支持一定程度的自动化。当希望仅运行部分 codemod 时，它也有助于查找相应名称。更多信息参见 [Codemod](#codemods) 小节。

| 变更 | Codemod |
| --- | --- |
| **供应商变更** |  |
| 移除 baseUrl 选项 | `v4/replace-baseurl` |
| **Anthropic 供应商** |  |
| 移除 Anthropic 外观接口 | `v4/remove-anthropic-facade` |
| 移除 topK 设置 | *不适用* |
| **Google Generative AI 供应商** |  |
| 移除 Google 外观接口 | `v4/remove-google-facade` |
| 移除 topK 设置 | *不适用* |
| **Google Vertex 供应商** |  |
| 移除 topK 设置 | *不适用* |
| **Mistral 供应商** |  |
| 移除 Mistral 外观接口 | `v4/remove-mistral-facade` |
| **OpenAI 供应商** |  |
| 移除 OpenAI 外观接口 | `v4/remove-openai-facade` |
| **LangChain 适配器** |  |
| 移除 toAIStream | `v4/replace-langchain-toaistream` |
| **AI SDK Core 变更** |  |
| streamText 立即返回 | `v4/remove-await-streamtext` |
| streamObject 立即返回 | `v4/remove-await-streamobject` |
| 移除往返次数设置 | `v4/replace-roundtrips-with-maxsteps` |
| 移除 nanoid 导出 | `v4/replace-nanoid` |
| 增加生成 ID 默认长度 | *不适用* |
| 移除 ExperimentalMessage 类型 | `v4/remove-experimental-message-types` |
| 移除 ExperimentalTool 类型 | `v4/remove-experimental-tool` |
| 移除实验性 AI 函数导出 | `v4/remove-experimental-ai-fn-exports` |
| 从 streamText 移除 AI 流相关方法 | `v4/remove-ai-stream-methods-from-stream-text-result` |
| 将 "formatStreamPart" 重命名为 "formatDataStreamPart" | `v4/rename-format-stream-part` |
| 将 "parseStreamPart" 重命名为 "parseDataStreamPart" | `v4/rename-parse-stream-part` |
| 重命名 TokenUsage、CompletionTokenUsage 和 EmbeddingTokenUsage 类型 | `v4/replace-token-usage-types` |
| 移除已弃用的遥测数据 | *不适用* |
| **供应商注册表** |  |
| → 移除 experimental\_Provider、experimental\_ProviderRegistry 和 experimental\_ModelRegistry | `v4/remove-deprecated-provider-registry-exports` |
| → 移除 experimental\_createModelRegistry 函数 | *不适用* |
| 从结果中移除 rawResponse | *不适用* |
| 从 pipeDataStreamToResponse 和 toDataStreamResponse 移除 init 选项 | *不适用* |
| 从 generateText 和 streamText 移除 responseMessages | *不适用* |
| 移除 experimental\_continuationSteps 选项 | `v4/replace-continuation-steps` |
| 移除 LanguageModelResponseMetadataWithHeaders 类型 | `v4/remove-metadata-with-headers` |
| 将 streamText 的 warnings 结果改为 Promise | *不适用* |
| 将 streamObject 的 warnings 结果改为 Promise | *不适用* |
| 将 simulateReadableStream 的 values 重命名为 chunks | *不适用* |
| **AI SDK RSC 变更** |  |
| 移除 render 函数 | *不适用* |
| **AI SDK UI 变更** |  |
| 移除 Svelte、Vue 和 SolidJS 导出 | `v4/rewrite-framework-imports` |
| 移除 experimental\_StreamData | `v4/remove-experimental-streamdata` |
| **useChat Hook** |  |
| 移除 streamMode 设置 | *不适用* |
| 用 maxSteps 取代往返次数设置 | `v4/replace-roundtrips-with-maxsteps` |
| 移除 options 设置 | *不适用* |
| 移除 experimental\_addToolResult 方法 | *不适用* |
| 将 keepLastMessageOnError 默认值改为 true 并弃用该选项 | *不适用* |
| **useCompletion Hook** |  |
| 移除 streamMode 设置 | *不适用* |
| **useAssistant Hook** |  |
| 移除 experimental\_useAssistant 导出 | `v4/remove-experimental-useassistant` |
| 从 AssistantResponse 移除 threadId 和 messageId | *不适用* |
| 移除 experimental\_AssistantResponse 导出 | *不适用* |
| **experimental\_useObject Hook** |  |
| 移除 setInput 辅助函数 | *不适用* |
| **AI SDK 错误** |  |
| 移除 isXXXError 静态方法 | `v4/remove-isxxxerror` |
| 移除 toJSON 方法 | *不适用* |
| **AI SDK 2.x 旧版变更** |  |
| 移除 2.x 旧版供应商 | *不适用* |
| 移除 2.x 旧版函数及工具调用 | *不适用* |
| 移除 2.x 提示词辅助函数 | *不适用* |
| 移除 2.x AIStream | *不适用* |
| 移除 2.x StreamingTextResponse | *不适用* |
| 移除 2.x streamToResponse | *不适用* |
| 移除 2.x RSC Tokens 流式传输 | *不适用* |

## 延伸阅读 {#ai-sdk-read-more}

- [将 AI SDK 3.2 迁移到 3.3](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-3-3/)：了解如何将 AI SDK 3.2 升级到 3.3。
- [将 AI SDK 3.1 迁移到 3.2](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-3-2/)：了解如何将 AI SDK 3.1 升级到 3.2。
- [将 AI SDK 3.0 迁移到 3.1](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-3-1/)：了解如何将 AI SDK 3.0 升级到 3.1。
- [迁移指南](/zh-doc-ai-sdk/docs/migration-guides/)：了解如何在 Vercel AI 版本之间升级。
