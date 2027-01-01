---
title: "将 AI SDK 6.x 迁移到 7.0"
slug: "docs/migration-guides/migration-guide-7-0"
original: "https://ai-sdk.dev/docs/migration-guides/migration-guide-7-0"
sourceHash: "89e87d027ce4bf6ac494d7e111c9e477a81e93c2b0608a58c4f385d17abb2f10"
---

使用以下命令添加迁移 Skill：

```bash
npx skills add vercel/ai --skill migrate-ai-sdk-v6-to-v7
```

随后向你的 Agent 提出请求：

```txt
Use the migrate-ai-sdk-v6-to-v7 skill and migrate my app from AI SDK v6 to v7.
```

## 推荐的迁移流程 {#recommended-migration-process}

1. 备份项目。如果使用版本控制系统，确保此前的所有版本都已提交。
2. 升级至 AI SDK 7.0。
3. 按照下文的破坏性变更指南操作。
4. 验证项目是否按预期运行。
5. 提交变更。

升级命令示例：

```
pnpm install ai @ai-sdk/react @ai-sdk/openai @ai-sdk/otel
```

## Codemod {#codemods}

当功能被弃用、移除或发生其他变化时，AI SDK 提供 Codemod 转换工具帮助升级代码库。

Codemod 是自动作用于代码库的转换工具。使用它，可以轻松应用大量变更，而不必逐个手动检查文件。

在项目根目录运行以下命令，即可执行所有 v7 Codemod（v6 → v7 迁移）：

```sh
npx @ai-sdk/codemod v7
```

指定 Codemod 名称可以单独运行某个转换：

```sh
npx @ai-sdk/codemod <codemod-name> <path>
```

例如，运行某个特定的 v7 Codemod：

```sh
npx @ai-sdk/codemod v7/rename-system-to-instructions src/
```

Codemod 旨在辅助升级过程，可能无法覆盖所需的所有变更，你可能还需要手动进行额外修改。

## Codemod 表格 {#codemod-table}

| Codemod 名称 | 说明 |
| --- | --- |
| `remove-experimental-custom-provider` | 用 `customProvider` 替换 `experimental_customProvider` |
| `remove-experimental-generate-image` | 用稳定名称替换 `experimental_generateImage` 和 `Experimental_GenerateImageResult` |
| `replace-experimental-output-with-output` | 用 `output` 替换 `experimental_output` 选项和结果访问 |
| `remove-experimental-prepare-step` | 用 `prepareStep` 替换 `experimental_prepareStep` |
| `replace-cached-input-tokens` | 用 `usage.inputTokenDetails.cacheReadTokens` 替换 `usage.cachedInputTokens` |
| `replace-reasoning-tokens` | 用 `usage.outputTokenDetails.reasoningTokens` 替换 `usage.reasoningTokens` |
| `remove-experimental-active-tools` | 用 `activeTools` 替换 `experimental_activeTools` |
| `remove-tool-call-options-type` | 用 `ToolExecutionOptions` 替换已移除的 `ToolCallOptions` 类型 |
| `remove-is-tool-or-dynamic-tool-uipart` | 用 `isToolUIPart` 替换 `isToolOrDynamicToolUIPart` |
| `remove-media-content-part-type` | 将 `type: 'media'` 的工具结果内容片段替换为 `type: 'file-data'` |
| `replace-anthropic-cache-creation-input-tokens` | 使用标准用量字段替换对 Anthropic `cacheCreationInputTokens` 元数据的访问 |
| `rename-experimental-transcribe` | 将 `experimental_transcribe` 和 `Experimental_TranscriptionResult` 重命名为稳定名称 |
| `rename-experimental-generate-speech` | 将 `experimental_generateSpeech` 和 `Experimental_SpeechResult` 重命名为稳定名称 |
| `rename-call-settings-type` | 用 `LanguageModelCallOptions & Omit<RequestOptions, 'timeout'>` 替换 `CallSettings` |
| `rename-step-count-is` | 将 `stepCountIs` 重命名为 `isStepCount` |
| `rename-system-to-instructions` | 将 `system` 提示词选项、生命周期字段和工具调用修复字段重命名为 `instructions` |
| `rename-experimental-on-start-to-on-start` | 将 `experimental_onStart` 重命名为 `onStart` |
| `rename-experimental-on-step-start-to-on-step-start` | 将 `experimental_onStepStart` 重命名为 `onStepStart` |
| `rename-on-finish-to-on-end` | 将 `onFinish` 回调重命名为 `onEnd` |
| `rename-on-step-finish-to-on-step-end` | 将 `onStepFinish` 回调重命名为 `onStepEnd` |
| `rename-experimental-on-finish-to-on-end` | 将 `experimental_onFinish` 回调重命名为 `onEnd` |
| `rename-experimental-telemetry-to-telemetry` | 将 `experimental_telemetry` 选项重命名为 `telemetry` |
| `rename-on-rerank-finish-to-on-rerank-end` | 将遥测 `onRerankFinish` 回调重命名为 `onRerankEnd` |
| `rename-on-embed-finish-to-on-embed-end` | 将遥测 `onEmbedFinish` 回调重命名为 `onEmbedEnd` |
| `rename-full-stream-to-stream` | 将 `streamText` 结果的 `fullStream` 访问重命名为 `stream` |
| `move-include-raw-chunks-to-include` | 将 `includeRawChunks` 移至 `include.rawChunks` |
| `rename-experimental-include-to-include` | 将 `experimental_include` 重命名为 `include` |
| `rename-experimental-on-tool-call-start-to-on-tool-execution-start` | 将 `experimental_onToolCallStart` 重命名为 `onToolExecutionStart` |
| `rename-experimental-on-tool-call-finish-to-on-tool-execution-end` | 将 `experimental_onToolCallFinish` 重命名为 `onToolExecutionEnd` |
| `rename-experimental-context-to-context` | 将工具回调中对 `experimental_context` 的访问重命名为 `context` |
| `rename-google-generative-ai-to-google` | 将 Google 的具名导入和重新导出迁移为新 API 名称，同时将本地名称及导出名称作为别名保留 |
| `replace-image-message-part-with-file` | 用带有 `mediaType: 'image'` 的文件片段替换图像消息片段 |

## 所有软件包 {#all-packages}

### 最低 Node.js 版本 {#minimum-nodejs-version}

AI SDK 7.0 要求使用 **Node.js 22** 或更新版本。SDK 在 Node.js **22**、**24** 和 **26** 上进行测试。

不再支持 Node.js 18 和 20。Node.js 22 于 **2026 年 4 月 30 日**达到维护期结束日期；对于生产工作负载，推荐使用 **Node.js 24 (LTS)** 或 **Node.js 26**。有关当前状态和支持时间表，参见 [Node.js 发布计划](https://nodejs.org/en/about/previous-releases)。

如果对 Node.js 最低版本有强制要求，请更新 `package.json` 中的 `engines` 字段：

```json title="package.json"
{
  "engines": {
    "node": ">=22"
  }
}
```

### 仅支持 ESM，移除 CommonJS 支持 {#esm-only--commonjs-support-removed}

所有 AI SDK 软件包现在都仅支持 ESM，不再支持 `require()` 函数。

如果项目使用 CommonJS（`require()`），请切换到 ESM 的 `import` 语法：

```tsx title="Before (CommonJS)"
const { generateText } = require('ai');
const { openai } = require('@ai-sdk/openai');
```

```tsx title="After (ESM)"
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';
```

如果 `package.json` 尚未包含 `"type": "module"`，请添加该配置或将文件重命名为 `.mjs` 扩展名。

## AI SDK Core {#ai-sdk-core}

### Core API 的重命名和移除 {#core-api-renames-and-removals}

#### 供应商管理：移除已弃用的 `experimental_customProvider` {#provider-management-remove-deprecated-experimental_customprovider}

AI SDK 7 已移除此前弃用的 `experimental_customProvider` 导出。请使用 `customProvider` 取代它。

```tsx title="AI SDK 6"
import { experimental_customProvider } from 'ai';

export const myProvider = experimental_customProvider({
  languageModels: {
    // ...
  },
});
```

```tsx title="AI SDK 7"
import { customProvider } from 'ai';

export const myProvider = customProvider({
  languageModels: {
    // ...
  },
});
```

这只是导入项和符号的重命名，`customProvider` 的选项和行为没有改变。

#### 移除已弃用的 `experimental_generateImage` 导出 {#remove-deprecated-experimental_generateimage-export}

AI SDK 7 已移除此前弃用的 `experimental_generateImage` 导出。请使用 `generateImage` 取代它。

此前弃用的 `Experimental_GenerateImageResult` 类型导出也已移除。请改用 `GenerateImageResult`。

```tsx title="AI SDK 6"
import {
  experimental_generateImage,
  type Experimental_GenerateImageResult,
} from 'ai';

const result: Experimental_GenerateImageResult =
  await experimental_generateImage({
    model: yourImageModel,
    prompt: 'A red panda eating bamboo',
  });
```

```tsx title="AI SDK 7"
import { generateImage, type GenerateImageResult } from 'ai';

const result: GenerateImageResult = await generateImage({
  model: yourImageModel,
  prompt: 'A red panda eating bamboo',
});
```

#### `experimental_transcribe` 重命名为 `transcribe` {#experimental_transcribe-renamed-to-transcribe}

语音转录 API 已脱离实验阶段并重命名为 `transcribe`。`Experimental_TranscriptionResult` 类型也已重命名为 `TranscriptionResult`。

```tsx title="AI SDK 6"
import {
  experimental_transcribe as transcribe,
  type Experimental_TranscriptionResult,
} from 'ai';

const result: Experimental_TranscriptionResult = await transcribe({
  model: yourTranscriptionModel,
  audio,
});
```

```tsx title="AI SDK 7"
import { transcribe, type TranscriptionResult } from 'ai';

const result: TranscriptionResult = await transcribe({
  model: yourTranscriptionModel,
  audio,
});
```

旧名称在 AI SDK 7 中仍作为已弃用的别名可用，并将在未来的主版本中移除。

#### `experimental_generateSpeech` 重命名为 `generateSpeech` {#experimental_generatespeech-renamed-to-generatespeech}

语音生成函数已脱离实验阶段并重命名为 `generateSpeech`。`Experimental_SpeechResult` 类型也已重命名为 `SpeechResult`。

```tsx title="AI SDK 6"
import { experimental_generateSpeech as generateSpeech } from 'ai';

const result = await generateSpeech({
  model: yourSpeechModel,
  text: 'Hello',
});
```

```tsx title="AI SDK 7"
import { generateSpeech } from 'ai';

const result = await generateSpeech({
  model: yourSpeechModel,
  text: 'Hello',
});
```

旧的 `experimental_generateSpeech` 与 `Experimental_SpeechResult` 导出在 AI SDK 7 中仍作为已弃用的别名可用，并将在未来的主版本中移除。

#### 结构化输出：移除已弃用的 `experimental_output` 选项及结果属性 {#structured-outputs-remove-deprecated-experimental_output-option-and-result}

AI SDK 7 已移除此前弃用的 `experimental_output` 选项。请将剩余使用全部替换为 `output`。

`generateText()` 中此前弃用的结果属性 `experimental_output` 也已移除。请改为读取 `result.output`。

此名称在 AI SDK 6 中已被弃用，因此如果已迁移至 `output`，则无需改动。否则，请更新调用选项和所有读取结果的位置：

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  experimental_output: Output.object({
    schema: recipeSchema,
  }),
  prompt: 'Generate a recipe.',
});

console.log(result.experimental_output);
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  output: Output.object({
    schema: recipeSchema,
  }),
  prompt: 'Generate a recipe.',
});

console.log(result.output);
```

#### `CallSettings` 拆分为 `LanguageModelCallOptions` 和 `RequestOptions` {#callsettings-renamed-to-languagemodelcalloptions-and-requestoptions}

`CallSettings` 已拆分为 `LanguageModelCallOptions`（模型侧选项）和 `RequestOptions`（传输层选项）。请替换自定义封装或辅助函数中的相关用法：

- `CallSettings` → `LanguageModelCallOptions & Omit<RequestOptions, 'timeout'>`（注意：`CallSettings` 从未包含 `timeout`）。

已弃用的 `CallSettings` 类型在 AI SDK 7 中仍然可用。

#### 停止条件辅助函数重命名：`stepCountIs` → `isStepCount` {#stop-condition-helper-rename-stepcountis---isstepcount}

重命名工具循环停止条件中的导入和使用：

```tsx title="Before"
import { stepCountIs } from 'ai';

stopWhen: stepCountIs(3);
```

```tsx title="After"
import { isStepCount } from 'ai';

stopWhen: isStepCount(3);
```

### 提示词和步骤准备 {#prompts-and-step-preparation}

#### `system` 重命名为 `instructions` {#system-renamed-to-instructions}

用于系统指令的顶层提示词选项已从 `system` 重命名为 `instructions`。

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  system: 'You are a helpful assistant.',
  prompt: 'Hello!',
});
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  instructions: 'You are a helpful assistant.',
  prompt: 'Hello!',
});
```

这适用于接受 `prompt` 或 `messages` 的 AI SDK 函数，包括 `generateText`、`streamText`、`generateObject`、`streamObject` 和 `streamUI`。

`generateText` 和 `streamText` 的 `prepareStep` 返回值，以及传入 `experimental_repairToolCall` 的选项，同样进行了此重命名：

```tsx title="AI SDK 6"
const result = streamText({
  model: yourModel,
  prompt: 'Hello!',
  prepareStep: () => ({
    system: 'Use concise answers for this step.',
  }),
});
```

```tsx title="AI SDK 7"
const result = streamText({
  model: yourModel,
  prompt: 'Hello!',
  prepareStep: () => ({
    instructions: 'Use concise answers for this step.',
  }),
});
```

`system` 选项仍被接受，作为已弃用的兜底选项。如果同时提供 `instructions` 和 `system`，则 `instructions` 优先。

#### `prepareStep` 指令延续到后续步骤 {#preparestep-instructions-carry-forward}

在 AI SDK 7 中，`prepareStep` 返回的指令会用于后续步骤，直至 `prepareStep` 再次返回 `instructions` 或 `system` 覆盖值。这与 `prepareStep` 返回的 `messages` 延续到后续步骤的方式相同。

在 AI SDK 6 中，`prepareStep` 的指令覆盖仅作用于当前步骤。后续步骤如果没有返回自己的覆盖值，就会回退到顶层 `system` 指令。

如果 `prepareStep` 逻辑依赖仅当前步骤生效的指令覆盖，请显式返回每个步骤所需的指令：

```tsx title="AI SDK 7"
const result = streamText({
  model: yourModel,
  instructions: 'Use the default behavior.',
  prompt: 'Hello!',
  prepareStep: ({ stepNumber, initialInstructions }) => ({
    instructions:
      stepNumber === 0
        ? 'Use special instructions for the first step.'
        : initialInstructions,
  }),
});
```

`prepareStep` 回调同时接收 `instructions`（当前步骤的指令状态）和 `initialInstructions`（原始调用中的顶层指令值）。

如果工具调用修复函数会将当前系统指令转发给另一个模型调用，现在应该读取并传入 `instructions`，而非 `system`：

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  tools,
  prompt: 'Hello!',
  experimental_repairToolCall: async ({ system, messages }) => {
    return repairWithModel({ system, messages });
  },
});
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  tools,
  prompt: 'Hello!',
  experimental_repairToolCall: async ({ instructions, messages }) => {
    return repairWithModel({ instructions, messages });
  },
});
```

`generateText`、`streamText` 和 Agent 的生命周期回调事件也改用 `instructions` 取代 `system`：

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  prompt: 'Hello!',
  experimental_onStart: ({ system }) => {
    console.log(system);
  },
});
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  prompt: 'Hello!',
  onStart: ({ instructions }) => {
    console.log(instructions);
  },
});
```

#### 提示词消息：默认拒绝 `prompt` 或 `messages` 中的系统消息 {#prompt-messages-system-messages-in-prompt-or-messages-are-rejected-by-default}

AI SDK 7 默认拒绝 `prompt` 或 `messages` 字段中的系统消息。系统指令通常应通过顶层 `instructions` 选项传递。

这可能破坏包含 `{ role: 'system' }` 消息的旧持久化聊天记录或自定义提示词数组：

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  messages: [
    { role: 'system', content: 'You are a helpful assistant.' },
    { role: 'user', content: 'Hello!' },
  ],
});
```

尽可能将系统指令移到 `instructions` 选项中：

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  instructions: 'You are a helpful assistant.',
  messages: [{ role: 'user', content: 'Hello!' }],
});
```

如果需要保留已包含系统消息的聊天记录，可设置 `allowSystemInMessages: true`，显式启用先前的行为：

请仅对可信消息使用 `allowSystemInMessages`。如果用户能够提交或编辑这些消息，他们可能会注入系统消息，覆盖或设置系统提示词。大多数情况下，应仅由可信服务端代码通过 `instructions` 属性设置系统指令。

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  allowSystemInMessages: true,
  messages: persistedMessages,
});
```

这适用于接受 `prompt` 或 `messages` 的 AI SDK 函数，包括 `generateText`、`streamText`、`generateObject`、`streamObject` 和 `streamUI`。

#### 移除已弃用的 `experimental_prepareStep` 选项 {#remove-deprecated-experimental_preparestep-option}

AI SDK 7 已移除此前弃用的 `experimental_prepareStep` 选项。请将剩余使用全部替换为 `prepareStep`。

此选项在 AI SDK 5 中就已被弃用。如果已迁移至 `prepareStep`，则无需改动。否则，请更新 `generateText` 调用：

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  tools: { weather },
  experimental_prepareStep: ({ stepNumber }) => {
    console.log('Preparing step', stepNumber);
    return {
      activeTools: ['weather'],
    };
  },
});
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  tools: { weather },
  prepareStep: ({ stepNumber }) => {
    console.log('Preparing step', stepNumber);
    return {
      activeTools: ['weather'],
    };
  },
});
```

#### `prepareStep` 消息覆盖延续到后续步骤 {#preparestep-message-overrides-carry-forward}

当 `prepareStep` 返回 `messages` 时，这些消息现在会作为后续步骤的基础。下一步骤收到这些消息，并附加上一步骤产生的响应消息。

在 AI SDK 6 中，`messages` 覆盖仅作用于当前步骤。若要保留此前的行为，请在 `prepareStep` 中基于 `initialMessages` 和 `responseMessages` 重建当前步骤的消息：

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  tools: { weather },
  prepareStep: ({ initialMessages, responseMessages }) => {
    return {
      messages: [
        ...initialMessages,
        ...responseMessages,
        // add any one-step-only message changes here
      ],
    };
  },
});
```

### 生命周期事件 {#lifecycle-events}

#### `experimental_onStart` 重命名为 `onStart` {#experimental_onstart-renamed-to-onstart}

`generateText`、`streamText` 和 Agent 的生成开始回调已从 `experimental_onStart` 重命名为 `onStart`。

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  prompt: 'Hello!',
  experimental_onStart: () => {
    console.log('Generation started');
  },
});
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  prompt: 'Hello!',
  onStart: () => {
    console.log('Generation started');
  },
});
```

#### `experimental_onStepStart` 重命名为 `onStepStart` {#experimental_onstepstart-renamed-to-onstepstart}

`generateText`、`streamText` 和 Agent 的逐步骤开始回调已从 `experimental_onStepStart` 重命名为 `onStepStart`。

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  prompt: 'Hello!',
  experimental_onStepStart: ({ stepNumber }) => {
    console.log(`Step ${stepNumber} started`);
  },
});
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  prompt: 'Hello!',
  onStepStart: ({ stepNumber }) => {
    console.log(`Step ${stepNumber} started`);
  },
});
```

#### `onFinish` 重命名为 `onEnd` {#onfinish-renamed-to-onend}

`generateText`、`streamText` 和 Agent 的最终生命周期回调已从 `onFinish` 重命名为 `onEnd`。

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  prompt: 'Hello!',
  onFinish: ({ text }) => {
    console.log(text);
  },
});
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  prompt: 'Hello!',
  onEnd: ({ text }) => {
    console.log(text);
  },
});
```

同样的重命名适用于 `streamText`、`Agent.generate()`、`Agent.stream()` 和 `ToolLoopAgent` 设置。`onFinish` 选项仍被接受，作为已弃用的别名。如果同时提供 `onEnd` 和 `onFinish`，则 `onEnd` 优先。

#### `onStepFinish` 重命名为 `onStepEnd` {#onstepfinish-renamed-to-onstepend}

逐步骤生命周期回调已从 `onStepFinish` 重命名为 `onStepEnd`。

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  prompt: 'Hello!',
  onStepFinish: ({ stepNumber, usage }) => {
    console.log(`Step ${stepNumber} used ${usage.totalTokens} tokens`);
  },
});
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  prompt: 'Hello!',
  onStepEnd: ({ stepNumber, usage }) => {
    console.log(`Step ${stepNumber} used ${usage.totalTokens} tokens`);
  },
});
```

这适用于 `generateText`、`streamText`、`generateObject`、`streamObject`、Agent、工作流 Agent 和 UI 消息流辅助函数。遥测集成应实现 `onStepEnd`。

对于面向使用方的回调，`onStepFinish` 选项仍被接受，作为已弃用的别名。如果同时提供 `onStepEnd` 和 `onStepFinish`，则 `onStepEnd` 优先。

#### Embed 回调 {#embed-callbacks}

`embed` 和 `embedMany` 操作完成时逐次调用的回调选项已从 `experimental_onFinish` 重命名为 `onEnd`。

```tsx title="AI SDK 6"
const result = await embed({
  model: yourEmbeddingModel,
  value,
  experimental_onFinish(event) {
    console.log('Embedding finished:', event.usage.tokens);
  },
});
```

```tsx title="AI SDK 7"
const result = await embed({
  model: yourEmbeddingModel,
  value,
  onEnd(event) {
    console.log('Embedding ended:', event.usage.tokens);
  },
});
```

#### Rerank 回调 {#rerank-callback}

`rerank` 操作完成时逐次调用的回调选项已从 `experimental_onFinish` 重命名为 `onEnd`。

```tsx title="AI SDK 6"
const result = await rerank({
  model: yourRerankingModel,
  documents,
  query,
  experimental_onFinish(event) {
    console.log('Rerank finished:', event.ranking.length);
  },
});
```

```tsx title="AI SDK 7"
const result = await rerank({
  model: yourRerankingModel,
  documents,
  query,
  onEnd(event) {
    console.log('Rerank ended:', event.ranking.length);
  },
});
```

### 用量及结果结构变化 {#usage-and-result-shape-changes}

#### 从 `LanguageModelUsage` 移除 `cachedInputTokens` 和 `reasoningTokens` {#cachedinputtokens-and-reasoningtokens-removed-from-languagemodelusage}

`LanguageModelUsage` 中此前已弃用的顶层 `cachedInputTokens` 和 `reasoningTokens` 字段已移除。

请改用 `inputTokenDetails.cacheReadTokens` 和 `outputTokenDetails.reasoningTokens`：

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  prompt: 'Hello!',
});

console.log(result.usage.cachedInputTokens);
console.log(result.usage.reasoningTokens);
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  prompt: 'Hello!',
});

console.log(result.usage.inputTokenDetails.cacheReadTokens);
console.log(result.usage.outputTokenDetails.reasoningTokens);
```

### 遥测 {#telemetry}

#### OpenTelemetry 移至 `@ai-sdk/otel` {#opentelemetry-moved-to-ai-sdkotel}

OpenTelemetry span 采集不再内置于 `ai` 包中。要继续接收 OpenTelemetry trace，必须安装新的 `@ai-sdk/otel` 包，并全局注册 `OpenTelemetry` 实例。

```bash
pnpm install @ai-sdk/otel
```

此前，当启用 `experimental_telemetry` 时，会自动发出 OpenTelemetry span：

```tsx title="AI SDK 6"
import { generateText } from 'ai';

const result = await generateText({
  model: yourModel,
  prompt: 'Hello',
  experimental_telemetry: { isEnabled: true },
});
```

现在必须安装 `@ai-sdk/otel`，并在应用启动时注册一次 `OpenTelemetry` 实例。对于 Next.js，请在 `instrumentation.ts` 文件中与 OpenTelemetry provider 的设置一起进行：

```tsx title="instrumentation"
import { registerTelemetry } from 'ai';
import { OpenTelemetry } from '@ai-sdk/otel';

registerTelemetry(new OpenTelemetry());

// ... your OpenTelemetry provider setup (e.g. registerOTel, NodeTracerProvider)
```

对于没有使用 Next.js 的 Node.js 应用，请在入口文件的顶层注册集成。

这适用于所有接受 `experimental_telemetry` 的 AI SDK 函数，包括 `generateText`、`streamText`、`ToolLoopAgent`、`embed`、`embedMany` 和 `rerank`。

#### 注册集成后默认启用 {#enabled-by-default-when-an-integration-is-registered}

在 AI SDK 6 中，遥测需要主动启用：必须在每次调用时设置 `experimental_telemetry: { isEnabled: true }` 才能发出事件。在 AI SDK 7 中，遥测改为主动退出模式：注册遥测集成（例如 `OpenTelemetry` 或 `DevToolsTelemetry`）后，所有 AI SDK 调用默认都会发出遥测事件。

```tsx title="AI SDK 6"
import { generateText } from 'ai';

const result = await generateText({
  model: yourModel,
  prompt: 'Hello',
  experimental_telemetry: { isEnabled: true },
});
```

```tsx title="AI SDK 7"
import { generateText } from 'ai';
import { registerTelemetry } from 'ai';
import { OpenTelemetry } from '@ai-sdk/otel';

registerTelemetry(new OpenTelemetry());

const result = await generateText({
  model: yourModel,
  prompt: 'Hello',
});
```

你可以安全地从所有调用中移除 `experimental_telemetry: { isEnabled: true }`。如果已传递 `functionId` 或 `integrations` 等其他字段，请保留它们，只有 `isEnabled: true` 是多余的：

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  prompt: 'Hello',
  experimental_telemetry: {
    isEnabled: true,
    functionId: 'my-awesome-function',
  },
});
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  prompt: 'Hello',
  experimental_telemetry: {
    functionId: 'my-awesome-function',
  },
});
```

如需禁用特定调用的遥测，请设置 `isEnabled: false`：

```tsx
const result = await generateText({
  model: yourModel,
  prompt: 'Hello',
  experimental_telemetry: { isEnabled: false },
});
```

如果希望在全局禁用遥测，不要注册任何遥测集成。

这适用于所有接受 `experimental_telemetry` 的 AI SDK 函数，包括 `generateText`、`streamText`、`ToolLoopAgent`、`embed`、`embedMany` 和 `rerank`。

#### 从 `experimental_telemetry` 移除 `tracer` 属性 {#tracer-property-removed-from-experimental_telemetry}

`experimental_telemetry` 上的 `tracer` 属性已移除。如果此前传入的是自定义的 OpenTelemetry `Tracer`，请改为将其传入 `OpenTelemetry` 构造函数：

```tsx title="AI SDK 6"
import { generateText } from 'ai';
import { trace } from '@opentelemetry/api';

const result = await generateText({
  model: yourModel,
  prompt: 'Hello',
  experimental_telemetry: {
    isEnabled: true,
    tracer: trace.getTracer('my-app'),
  },
});
```

```tsx title="AI SDK 7"
import { registerTelemetry } from 'ai';
import { OpenTelemetry } from '@ai-sdk/otel';
import { trace } from '@opentelemetry/api';

registerTelemetry(
  new OpenTelemetry({
    tracer: trace.getTracer('my-app'),
  }),
);
```

这适用于所有接受 `experimental_telemetry` 的 AI SDK 函数，包括 `streamText`、`generateObject`、`streamObject`、`embed` 和 `embedMany`。

如果此前并未传递自定义 `tracer`（依赖默认的全局 tracer），则无需改动；`OpenTelemetry` 默认全局注册，且未提供自定义 tracer 时使用 `trace.getTracer('ai')`。

#### `experimental_telemetry` 重命名为 `telemetry` {#experimental_telemetry-renamed-to-telemetry}

遥测选项已脱离实验阶段并重命名为 `telemetry`。旧名称 `experimental_telemetry` 在 AI SDK 7 中仍作为已弃用的别名可用，并将在未来的主版本中移除。

```tsx title="AI SDK 6"
import { generateText } from 'ai';

const result = await generateText({
  model: yourModel,
  prompt: 'Hello',
  experimental_telemetry: {
    functionId: 'story-agent',
  },
});
```

```tsx title="AI SDK 7"
import { generateText } from 'ai';

const result = await generateText({
  model: yourModel,
  prompt: 'Hello',
  telemetry: {
    functionId: 'story-agent',
  },
});
```

这适用于所有接受遥测配置的 AI SDK 函数和 Agent，包括 `generateText`、`streamText`、`generateObject`、`streamObject`、`embed`、`embedMany`、`rerank`、`ToolLoopAgent` 和 `WorkflowAgent`。

除重命名外，没有行为变化。可以增量迁移，在弃用过渡期内支持同一代码库中混用 `telemetry` 和 `experimental_telemetry`。

#### `onRerankFinish` 重命名为 `onRerankEnd` {#onrerankfinish-renamed-to-onrerankend}

单次重排序模型调用对应的遥测集成回调已从 `onRerankFinish` 重命名为 `onRerankEnd`。

这也适用于 `AI_SDK_TELEMETRY_TRACING_CHANNEL` 发出的 `type` 字段：追踪频道订阅方现在接收 `onRerankEnd`，而非 `onRerankFinish`。

更新遥测集成和追踪频道订阅方，使其使用 `onRerankEnd`。

```tsx title="AI SDK 6"
import type { Telemetry } from 'ai';

const telemetry: Telemetry = {
  onRerankFinish(event) {
    console.log('Rerank finished:', event.ranking.length);
  },
};
```

```tsx title="AI SDK 7"
import type { Telemetry } from 'ai';

const telemetry: Telemetry = {
  onRerankEnd(event) {
    console.log('Rerank ended:', event.ranking.length);
  },
};
```

#### `onEmbedFinish` 重命名为 `onEmbedEnd` {#onembedfinish-renamed-to-onembedend}

单次嵌入模型调用对应的遥测集成回调已从 `onEmbedFinish` 重命名为 `onEmbedEnd`。

这也适用于 `AI_SDK_TELEMETRY_TRACING_CHANNEL` 发出的 `type` 字段：追踪频道订阅方现在接收 `onEmbedEnd`，而非 `onEmbedFinish`。

更新遥测集成和追踪频道订阅方，使其使用 `onEmbedEnd`。

```tsx title="AI SDK 6"
import type { Telemetry } from 'ai';

const telemetry: Telemetry = {
  onEmbedFinish(event) {
    console.log('Embedding finished:', event.embeddings.length);
  },
};
```

```tsx title="AI SDK 7"
import type { Telemetry } from 'ai';

const telemetry: Telemetry = {
  onEmbedEnd(event) {
    console.log('Embedding ended:', event.embeddings.length);
  },
};
```

### 流式传输和 Include 选项 {#streaming-and-include-options}

#### `StreamTextResult.fullStream` 重命名为 `stream` {#streamtextresultfullstream-renamed-to-stream}

`streamText` 返回的完整事件流已从 `fullStream` 重命名为 `stream`。

```tsx title="AI SDK 6"
const result = streamText({
  model: yourModel,
  prompt: 'Hello!',
});

for await (const part of result.fullStream) {
  console.log(part);
}
```

```tsx title="AI SDK 7"
const result = streamText({
  model: yourModel,
  prompt: 'Hello!',
});

for await (const part of result.stream) {
  console.log(part);
}
```

`fullStream` 属性仍作为 `stream` 已弃用的别名可用。

#### `streamText` 的 `onChunk` 接收全部流片段 {#streamtext-onchunk-receives-all-stream-parts}

在 AI SDK 7 中，`streamText` 会对流发出的每个 `TextStreamPart` 调用 `onChunk`。在 AI SDK 6 中，`onChunk` 只接收流片段的子集，例如文本增量、推理增量、来源、工具调用、工具输入增量、工具结果、自定义片段和原始数据块。

请更新那些假设只接收旧子集的处理函数，对需要处理的数据块类型进行判断：

```tsx title="AI SDK 7"
const result = streamText({
  model: yourModel,
  prompt: 'Hello',
  onChunk({ chunk }) {
    if (chunk.type === 'text-delta') {
      console.log(chunk.text);
    }
  },
});
```

`onChunk` 现在还可以接收生命周期、边界和终止片段，例如 `start`、`start-step`、`text-start`、`text-end`、`reasoning-start`、`reasoning-end`、`tool-input-end`、`finish-step`、`finish`、`abort` 和 `error`。

#### 将 `includeRawChunks` 移至 `include.rawChunks` {#move-includerawchunks-to-includerawchunks}

`streamText` 的顶层 `includeRawChunks` 选项在 AI SDK 7 中已弃用。请将其移到 `include` 选项对象中，命名为 `rawChunks`。

```tsx title="AI SDK 6"
const result = streamText({
  model: yourModel,
  prompt: 'Hello',
  includeRawChunks: true,
});
```

```tsx title="AI SDK 7"
const result = streamText({
  model: yourModel,
  prompt: 'Hello',
  include: {
    rawChunks: true,
  },
});
```

已弃用的顶层选项在 AI SDK 7 中仍可用，因此可以增量迁移。

#### `experimental_include` 重命名为 `include` {#rename-experimental_include-to-include}

`generateText`、`streamText` 和 `ToolLoopAgent` 的 `experimental_include` 选项现已稳定，并重命名为 `include`。

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  prompt: 'Hello',
  experimental_include: {
    requestBody: false,
  },
});
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  prompt: 'Hello',
  include: {
    requestBody: false,
  },
});
```

为保持向后兼容，已弃用的 `experimental_include` 名称仍可使用。如果同时提供 `include` 和 `experimental_include`，则 `include` 优先。

#### 默认不包含请求体和响应体 {#request-and-response-bodies-are-excluded-by-default}

在 AI SDK 7 中，`generateText` 和 `streamText` 默认不再在步骤结果中包含请求体。`generateText` 默认也不再包含响应体。这可减少内存使用，特别是在提示词或供应商响应包含图像、文件等大型数据载荷时。

如果应用读取 `result.request.body`、`step.request.body`、`result.response.body` 或 `step.response.body`，请通过 `include` 显式启用：

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  prompt: 'Hello',
  include: {
    requestBody: true,
    responseBody: true,
  },
});
```

对于 `streamText`，仅可使用 `requestBody`：

```tsx title="AI SDK 7"
const result = streamText({
  model: yourModel,
  prompt: 'Hello',
  include: {
    requestBody: true,
  },
});
```

### 结果消息的变化 {#result-message-changes}

#### 步骤响应消息不再累计 {#step-response-messages-are-no-longer-accumulated}

在 AI SDK 7 中，每个 `StepResult` 的 `step.response.messages` 仅包含该特定步骤产生的响应消息。

在 AI SDK 6 中，`step.response.messages` 会累计此前所有步骤的响应消息。如果应用读取中间或最终步骤的 `step.response.messages` 并期望得到完整的助手/工具消息历史，请改用顶层 `result.responseMessages`。

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  prompt: 'Use tools if needed',
  tools,
  stopWhen: isStepCount(5),
});

// Accumulated response messages from all steps:
const responseMessages = result.responseMessages;

// Response messages produced by each individual step:
const stepMessages = result.steps.map(step => step.response.messages);
```

如果确实需要根据步骤结果重建响应消息，请将每步骤的消息数组扁平化：

```tsx title="AI SDK 7"
const responseMessages = result.steps.flatMap(step => step.response.messages);
```

如果需要完整的响应消息历史，优先使用 `result.responseMessages`。它还包括第一个模型步骤之前产生的响应消息，例如输入消息中已获批准的工具调用所产生的工具结果。

### 工具和工具执行 {#tools-and-tool-execution}

#### 工具执行回调 {#tool-execution-callbacks}

`generateText` 和 `streamText` 的工具执行回调选项已重命名：

- `experimental_onToolCallStart` 现为 `onToolExecutionStart`。
- `experimental_onToolCallFinish` 现为 `onToolExecutionEnd`。

旧名称在 AI SDK 7 中仍作为已弃用的别名可用，并将在未来的主版本中移除。只有未提供新的回调名称时，才会将其作为兜底选项使用。

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  tools,
  prompt: 'Hello',
  experimental_onToolCallStart(event) {
    console.log('Tool starting:', event.toolCall.toolName);
  },
  experimental_onToolCallFinish(event) {
    console.log('Tool finished:', event.toolCall.toolName);
  },
});
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  tools,
  prompt: 'Hello',
  onToolExecutionStart(event) {
    console.log('Tool starting:', event.toolCall.toolName);
  },
  onToolExecutionEnd(event) {
    console.log('Tool finished:', event.toolCall.toolName);
  },
});
```

#### 上下文：`experimental_context` 变为工具 `context`，共享运行时数据移至 `runtimeContext` {#context-experimental_context-became-tool-context-and-shared-runtime-data-moved-to-runtimecontext}

在 AI SDK 7 中，此前以 `experimental_context` 公开的工具回调选项已重命名为 `context`，且现已稳定。

更大的行为变化是，AI SDK 现在将以下两类数据分开：

- 工具专属的 `context`，通过 `toolsContext` 传入工具回调。
- 共享的生成/Agent 运行时数据，通过 `runtimeContext` 传递。

AI SDK 6 中，工具通常从一个通用的运行时上下文对象读取数据。AI SDK 7 中，每个工具具有自己的作用域限定的 `context`，通过以工具名称为键的 `toolsContext` 提供这些值。

`tool()` 根据工具的 `contextSchema` 推断其 `context` 的类型，因此每个工具只能看到专为该工具声明的字段。

在 AI SDK 6 中，工具代码通常访问 `experimental_context` 并需要手动进行类型断言：

```tsx title="AI SDK 6"
const weather = tool({
  inputSchema: z.object({
    location: z.string(),
  }),
  execute: async ({ location }, { experimental_context }) => {
    const { weatherApiKey } = experimental_context as {
      weatherApiKey: string;
    };

    return getWeather(location, weatherApiKey);
  },
});
```

在 AI SDK 7 中，将 `experimental_context` 重命名为 `context`，使用 `contextSchema` 声明工具专属上下文，并通过 `toolsContext` 提供各工具的值。这样，`execute` 回调、审批回调和工具输入生命周期 Hook 会自动接收具有类型的 `context`：

```tsx title="AI SDK 7"
const weather = tool({
  inputSchema: z.object({
    location: z.string(),
  }),
  contextSchema: z.object({
    apiKey: z.string(),
  }),
  execute: async ({ location }, { context: { apiKey } }) => {
    return getWeather(location, apiKey);
  },
});

const result = await generateText({
  model: yourModel,
  tools: { weather },
  runtimeContext: {
    requestId: 'req-123',
  },
  toolsContext: {
    weather: {
      apiKey: process.env.WEATHER_API_KEY!,
    },
  },
  prepareStep: async ({ runtimeContext, toolsContext }) => {
    console.log(runtimeContext.requestId);
    console.log(toolsContext.weather.apiKey);

    return {};
  },
});
```

使用 `runtimeContext` 存储需要在 `prepareStep`、事件和步骤结果中可见的共享生成状态或 Agent 状态。工具回调不再从该共享对象读取数据。工具的 `context` 现在来自 `toolsContext` 中该工具自己的条目，因此仅包含该工具在 `contextSchema` 中声明的字段。

潜在的破坏性问题：

- 如果仍在工具回调中解构 `experimental_context`，请将其重命名为 `context`。
- 如果此前编排和工具都使用同一个共享运行时对象，请将其拆分为 `runtimeContext` 和 `toolsContext`。
- 将工具专属值移到 `toolsContext` 中相匹配的工具名称下。
- 将 `generateText`、`streamText` 和 `ToolLoopAgent` 中共享的顶层 `context` 改为 `runtimeContext`。
- 将 `prepareStep` 中使用的 `context` 改为 `runtimeContext`。
- 如果工具回调访问未在其 `contextSchema` 中声明的字段，TypeScript 现在会报错。请将相应字段添加到该工具的 Schema 中。
- 如果辅助类型或封装曾假设 `experimental_context` 或 `context` 是 `unknown`，请更新它们，使其接收泛型 `CONTEXT` 类型。
- 如果至少有一个工具声明了 `contextSchema`，则 `toolsContext` 变为必填项，且仅包含实际声明了上下文数据的工具。
- 如果此前依赖所有工具回调都能看到同一完整运行时对象，请将共享步骤数据移到 `runtimeContext`，或在每个工具的 `toolsContext` 条目中显式提供其所需的专属数据。

#### 将已弃用的 `needsApproval` 迁移到 `toolApproval` {#migrate-deprecated-needsapproval-to-toolapproval}

对于 `generateText`、`streamText` 和 `ToolLoopAgent`，AI SDK 7 已弃用 `tool()` 和 `dynamicTool()` 上的 `needsApproval` 属性。

请改为将审批逻辑移到调用或 Agent 上的 `toolApproval` 设置中。这样审批策略与生成或 Agent 配置紧密关联，并且可以按请求改变策略。

```tsx title="AI SDK 6"
const deleteFile = tool({
  inputSchema: z.object({
    path: z.string(),
  }),
  needsApproval: async ({ path }) => !path.startsWith('/tmp/'),
  execute: async ({ path }) => {
    await removeFile(path);
    return { success: true };
  },
});

await streamText({
  model: yourModel,
  tools: { deleteFile },
});
```

```tsx title="AI SDK 7"
const deleteFile = tool({
  inputSchema: z.object({
    path: z.string(),
  }),
  execute: async ({ path }) => {
    await removeFile(path);
    return { success: true };
  },
});

await streamText({
  model: yourModel,
  tools: { deleteFile },
  toolApproval: {
    deleteFile: async ({ path }) =>
      path.startsWith('/tmp/') ? undefined : 'user-approval',
  },
});
```

如果此前使用 `needsApproval: true`，请将其迁移为 `toolApproval: { myTool: 'user-approval' }`。如果此前使用 `needsApproval` 函数，请将相应逻辑移到单个工具的 `SingleToolApprovalFunction` 或通用 `toolApproval` 回调中。这适用于 `generateText`、`streamText` 和 `ToolLoopAgent`。

#### 移除已弃用的 `experimental_activeTools` 选项 {#remove-deprecated-experimental_activetools-option}

AI SDK 7 已移除此前弃用的 `experimental_activeTools` 选项。请将剩余使用全部替换为 `activeTools`。

此选项在 AI SDK 5 中已弃用。如果已迁移至 `activeTools`，则无需改动。否则，请更新 `generateText` 和 `streamText` 调用：

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  tools: { weather },
  experimental_activeTools: ['weather'],
});
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  tools: { weather },
  activeTools: ['weather'],
});
```

#### 移除已弃用的 `ToolCallOptions` 类型 {#remove-deprecated-toolcalloptions-type}

AI SDK 7 已移除此前弃用的 `ToolCallOptions` 类型。请将剩余使用全部替换为 `ToolExecutionOptions`。

如果已经在 AI SDK 6 中迁离已弃用的名称，则无需改动。否则，请更新导入和类型引用：

```tsx title="AI SDK 6"
import { ToolCallOptions } from 'ai';

function executeWithOptions(options: ToolCallOptions) {
  // ...
}
```

```tsx title="AI SDK 7"
import { ToolExecutionOptions } from 'ai';

function executeWithOptions(options: ToolExecutionOptions) {
  // ...
}
```

### UI 消息 {#ui-messages}

#### 移除已弃用的 `isToolOrDynamicToolUIPart` 函数 {#remove-deprecated-istoolordynamictooluipart-function}

AI SDK 7 已移除此前弃用的 `isToolOrDynamicToolUIPart` 函数。请将剩余使用全部替换为 `isToolUIPart`。

如果已经在 AI SDK 6 中迁离已弃用的名称，则无需改动。否则，请更新导入和调用：

```tsx title="AI SDK 6"
import { isToolOrDynamicToolUIPart } from 'ai';

if (isToolOrDynamicToolUIPart(part)) {
  console.log('Tool part found');
}
```

```tsx title="AI SDK 7"
import { isToolUIPart } from 'ai';

if (isToolUIPart(part)) {
  console.log('Tool part found');
}
```

### 工具和消息内容片段 {#tool-and-message-content-parts}

#### 移除已弃用的 `media` 内容片段类型 {#remove-deprecated-media-content-part-type}

AI SDK 7 已移除此前弃用的 `{ type: 'media' }` 工具结果内容片段。

如下文所述，请使用 `{ type: 'file', mediaType, data: { type: 'data', data } }` 表示内联工具结果文件内容，包括图像。旧版 `file-data` 变体仍可通过运行时自动迁移使用，但已弃用。

#### 工具结果内容：从 `image-*` 和 `file-*` 变体迁移到 `file` {#tool-result-content-migrate-away-from-image--and-file--variants-to-file}

AI SDK 7 已弃用 `toModelOutput` 结果中所有 `image-*` 和旧版 `file-*` 内容片段类型，改用单一规范化的 `file` 变体，它与顶层 `FilePart` 的结构一致。运行时会自动迁移，因此现有工具输出无需修改代码即可继续工作，但推荐更新为新结构。

新结构具有带标签的 `data` 可辨识联合类型，并始终包含 `mediaType`：

- `{ type: 'file-data', data, mediaType, filename? }` → `{ type: 'file', mediaType, filename, data: { type: 'data', data } }`
- `{ type: 'file-url', url, mediaType }` → `{ type: 'file', mediaType, data: { type: 'url', url: new URL(url) } }`
- `{ type: 'file-reference', providerReference }` → `{ type: 'file', mediaType, data: { type: 'reference', reference: providerReference } }`

图像就是具有图像媒体类型的文件，因此 `image-*` 别名合并为相同的结构，改为传入 `mediaType: 'image'`（或更具体的 `image/*` 子类型）：

- `{ type: 'image-data', data, mediaType }` → `{ type: 'file', mediaType, data: { type: 'data', data } }`
- `{ type: 'image-url', url }` → `{ type: 'file', mediaType: 'image', data: { type: 'url', url: new URL(url) } }`
- `{ type: 'image-file-reference', providerReference }` → `{ type: 'file', mediaType: 'image', data: { type: 'reference', reference: providerReference } }`

`-id` 内容片段类型（`file-id` 和 `image-file-id`）通常也已弃用，改用 `reference` 数据结构，其中包含完整的 `ProviderReference`（供应商到文件 ID 的映射，例如 `{ openai: 'file_123', anthropic: 'file_abc' }`），使同一个逻辑文件能够跨供应商复用。只有单个 ID 的 `-id` 变体要求运行时知道该 ID 属于哪个供应商；显式引用结构消除了这种歧义：

- `{ type: 'file-id', fileId }` → `{ type: 'file', mediaType, data: { type: 'reference', reference: { [provider]: fileId } } }`
- `{ type: 'image-file-id', fileId }` → `{ type: 'file', mediaType: 'image', data: { type: 'reference', reference: { [provider]: fileId } } }`

新 `file` 变体上的 `mediaType` 接受完整的 IANA 类型（例如 `'image/png'`），也接受仅顶层类型（例如 `'image'`、`'audio'`、`'video'`、`'text'`）。仅提供顶层类型时，会尽可能从内联字节自动检测子类型。请更新解析/校验和可辨识联合类型，以处理单一规范化的 `file` 变体。

#### 消息片段：迁离已弃用的 `image` 片段 {#message-parts-migrate-away-from-deprecated-image-part}

用户消息内容片段 `{ type: 'image', image, mediaType? }` 已弃用。请改用具有图像 `mediaType` 的 `{ type: 'file', data, mediaType }`。

```tsx title="AI SDK 6"
{ type: 'image', image: bytes }
```

```tsx title="AI SDK 7"
{ type: 'file', mediaType: 'image', data: bytes }
```

`FilePart` 的 `mediaType` 现在接受完整的 IANA 类型（例如 `'image/png'`），也接受仅顶层类型（例如 `'image'`）。仅提供顶层类型时，会尽可能从内联字节自动检测子类型。

#### 消息片段：处理新的 `reasoning-file` 内容类型 {#message-parts-handle-new-reasoning-file-content-type}

某些模型现在能够在推理轨迹中返回文件，与普通输出文件分开。这些文件此前使用 `file` 类型，现在属于独立的 `reasoning-file` 类型。

请更新所有穷尽式片段处理逻辑（TypeScript 联合类型、`switch` 语句、运行时校验器、渲染器、序列化器），使其支持 `type: 'reasoning-file'`。

还需检查从 `result.files` 或 `step.files` 读取生成文件的代码：推理中引用的文件现在表示为 `content` / `reasoning` 中的 `reasoning-file` 片段。实践中这应该很少需要更新，因为模型通常会在推理中引用随后以普通内容输出的同一个文件。在支持独立的 `reasoning-file` 类型之前，`result.files` 或 `step.files` 中会重复出现同样的文件。

### 推理 {#reasoning}

#### 推理配置：移除重叠设置 {#reasoning-configuration-remove-overlapping-settings}

新的顶层 `reasoning` 选项是与供应商无关的控制推理强度的方法。

迁移至顶层 `reasoning` 选项时，请从 `providerOptions` 中移除重叠的推理设置。

如果二者同时存在，`providerOptions` 中的供应商特有推理设置会优先，这可能悄无声息地绕过新的顶层 `reasoning` 配置。

### 多步骤结果结构 {#multi-step-result-shape}

#### `generateText` 和 `streamText` 的 `usage` 现在包含所有步骤 {#generatetext-and-streamtext-usage-now-includes-all-steps}

`generateText` 和 `streamText` 结果上的 `usage` 属性现在返回所有步骤的 Token 总用量，与此前 `totalUsage` 所表示的内容一致。

若要得到以前 `usage` 的行为（只返回最终步骤的 Token 用量），请使用 `finalStep.usage`：

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  prompt: 'Write a haiku, then revise it.',
  stopWhen: stepCountIs(2),
});

console.log(result.usage);
console.log(result.totalUsage);
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  prompt: 'Write a haiku, then revise it.',
  stopWhen: isStepCount(2),
});

console.log(result.finalStep.usage); // final step only
console.log(result.usage); // all steps
```

`totalUsage` 已弃用。请用 `result.usage` 取代 `result.totalUsage`。

#### `generateText` 和 `streamText` 的结果属性现在包含所有步骤 {#generatetext-and-streamtext-result-properties-now-include-all-steps}

`generateText` 和 `streamText` 结果上的顶层 `content`、`toolCalls`、`staticToolCalls`、`dynamicToolCalls`、`toolResults`、`staticToolResults`、`dynamicToolResults`、`files`、`sources` 和 `warnings` 属性，现在返回所有步骤累计的值。

在 AI SDK 6 中，这些属性只返回最终步骤的值。若要获得先前的行为，请使用 `finalStep`：

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  prompt: 'Use a tool, then summarize the result.',
  stopWhen: stepCountIs(2),
});

console.log(result.toolCalls);
console.log(result.toolResults);
console.log(result.files);
console.log(result.sources);
console.log(result.warnings);
console.log(result.content);
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  prompt: 'Use a tool, then summarize the result.',
  stopWhen: isStepCount(2),
});

console.log(result.finalStep.toolCalls); // final step only
console.log(result.finalStep.toolResults); // final step only
console.log(result.finalStep.files); // final step only
console.log(result.finalStep.sources); // final step only
console.log(result.finalStep.warnings); // final step only
console.log(result.finalStep.content); // final step only
console.log(result.toolCalls); // all steps
console.log(result.toolResults); // all steps
console.log(result.files); // all steps
console.log(result.sources); // all steps
console.log(result.warnings); // all steps
console.log(result.content); // all steps
```

对于 `streamText`，当需要只包含最终步骤的值时，请先 await `finalStep`：

```tsx title="AI SDK 7"
const result = streamText({
  model: yourModel,
  prompt: 'Use a tool, then summarize the result.',
  stopWhen: isStepCount(2),
});

const finalStep = await result.finalStep;

console.log(finalStep.toolCalls); // final step only
console.log(finalStep.toolResults); // final step only
console.log(finalStep.files); // final step only
console.log(finalStep.sources); // final step only
console.log(finalStep.warnings); // final step only
console.log(finalStep.content); // final step only
console.log(await result.toolCalls); // all steps
console.log(await result.toolResults); // all steps
console.log(await result.files); // all steps
console.log(await result.sources); // all steps
console.log(await result.warnings); // all steps
console.log(await result.content); // all steps
```

#### 最终步骤结果属性移至 `finalStep` {#final-step-result-properties-moved-to-finalstep}

AI SDK 7 已弃用 `generateText` 和 `streamText` 结果上的顶层 `reasoning`、`reasoningText`、`request`、`response` 和 `providerMetadata` 属性。

需要最终步骤的推理或元数据时，请使用 `result.finalStep`：

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  prompt: 'Write a haiku, then revise it.',
  stopWhen: stepCountIs(2),
});

console.log(result.reasoningText);
console.log(result.request.body);
console.log(result.response.headers);
console.log(result.providerMetadata?.anthropic);
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  prompt: 'Write a haiku, then revise it.',
  stopWhen: isStepCount(2),
});

console.log(result.finalStep.reasoningText);
console.log(result.finalStep.request.body);
console.log(result.finalStep.response.headers);
console.log(result.finalStep.providerMetadata?.anthropic);
```

对于 `streamText`，请先 await `finalStep`：

```tsx title="AI SDK 7"
const result = streamText({
  model: yourModel,
  prompt: 'Write a haiku, then revise it.',
  stopWhen: isStepCount(2),
});

const finalStep = await result.finalStep;

console.log(finalStep.reasoningText);
console.log(finalStep.request.body);
console.log(finalStep.response.headers);
```

已弃用的顶层别名在 AI SDK 7 中仍可用，因此可以增量迁移。

#### `generateText` 和 `streamText` 的 `onEnd` 结果属性变化 {#generatetext-and-streamtext-onend-result-properties-changed}

`generateText`、`streamText` 和 Agent 的 `onEnd` 回调遵循与 `generateText`、`streamText` 结果相同的属性变化：

- `usage` 现在包含所有步骤的用量。`totalUsage` 已弃用，改用 `usage`。
- `content`、`toolCalls`、`toolResults`、`files`、`sources` 和 `warnings` 现在包含所有步骤的值。
- 仅限最终步骤的属性在 `finalStep` 上可用。顶层 `reasoning`、`reasoningText`、`request`、`response` 和 `providerMetadata` 属性已弃用。

```tsx title="AI SDK 6"
const result = await generateText({
  model: yourModel,
  prompt: 'Use a tool, then summarize the result.',
  stopWhen: stepCountIs(2),
  onFinish(event) {
    console.log(event.usage); // final step only
    console.log(event.totalUsage); // all steps
    console.log(event.toolCalls); // final step only
    console.log(event.providerMetadata);
  },
});
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: yourModel,
  prompt: 'Use a tool, then summarize the result.',
  stopWhen: isStepCount(2),
  onEnd(event) {
    console.log(event.finalStep.usage); // final step only
    console.log(event.usage); // all steps
    console.log(event.finalStep.toolCalls); // final step only
    console.log(event.toolCalls); // all steps
    console.log(event.finalStep.providerMetadata);
  },
});
```

`onEnd` 事件上已弃用的顶层别名在 AI SDK 7 中仍可用，因此可以增量迁移。

### 流响应辅助函数 {#stream-response-helpers}

#### 弃用 `streamText` 响应辅助方法，改用无状态辅助函数 {#streamtext-response-helpers-deprecated--use-stateless-helpers}

`streamText` 结果上的 `toUIMessageStream`、`toUIMessageStreamResponse`、`pipeUIMessageStreamToResponse`、`toTextStreamResponse` 和 `pipeTextStreamToResponse` 方法现已弃用。它们在 v7 中仍可用（伴随弃用警告），将在下一主版本中移除。

等效的无状态辅助函数位于顶层 `'ai'` 导出中。请直接使用它们，使相同的转换能够组合应用于任意 `stream` / `textStream`，而不仅限于 `streamText` 结果。

**UI 消息流**

```tsx title="AI SDK 6"
const result = streamText({ model, prompt });

const uiStream = result.toUIMessageStream({
  originalMessages,
  generateMessageId,
  onFinish,
});
```

```tsx title="AI SDK 7"
import { streamText, toUIMessageStream } from 'ai';

const result = streamText({ model, prompt });

const uiStream = toUIMessageStream({
  stream: result.stream,
  generateMessageId,
  originalMessages,
  onFinish,
});
```

**UI 消息流 `Response`**

```tsx title="AI SDK 6"
return result.toUIMessageStreamResponse({ originalMessages });
```

```tsx title="AI SDK 7"
import { createUIMessageStreamResponse, toUIMessageStream } from 'ai';

const uiStream = toUIMessageStream({
  stream: result.stream,
  generateMessageId,
  originalMessages,
  onFinish,
});

return createUIMessageStreamResponse({
  stream: uiStream,
});
```

**将 UI 消息流通过管道写入 Node.js 响应**

```tsx title="AI SDK 6"
result.pipeUIMessageStreamToResponse(response, { originalMessages });
```

```tsx title="AI SDK 7"
import { pipeUIMessageStreamToResponse, toUIMessageStream } from 'ai';

const uiStream = toUIMessageStream({
  stream: result.stream,
  generateMessageId,
  originalMessages,
  onFinish,
});

pipeUIMessageStreamToResponse({
  stream: uiStream,
  response,
});
```

**文本流 `Response`**

```tsx title="AI SDK 6"
return result.toTextStreamResponse();
```

```tsx title="AI SDK 7"
import { createTextStreamResponse, toTextStream } from 'ai';

const textStream = toTextStream({
  stream: result.stream,
});

return createTextStreamResponse({ stream: textStream });
```

**将文本流通过管道写入 Node.js 响应**

```tsx title="AI SDK 6"
result.pipeTextStreamToResponse(response);
```

```tsx title="AI SDK 7"
import { pipeTextStreamToResponse, toTextStream } from 'ai';

const textStream = toTextStream({
  stream: result.stream,
});

pipeTextStreamToResponse({ response, stream: textStream });
```

## MCP 包 {#mcp-package}

### MCP 传输层：`redirect` 默认值从 `'follow'` 改为 `'error'` {#mcp-transport-redirect-default-changed-from-follow-to-error}

`MCPTransportConfig` 上的 `redirect` 选项（用于 HTTP 和 SSE 传输层）现在默认为 `'error'`，而非 `'follow'`。这意味着默认拒绝 HTTP 重定向，防止 MCP 服务器将请求重定向到非预期主机所导致的服务端请求伪造（SSRF）攻击。

如果 MCP 服务器依赖 HTTP 重定向，请在传输层配置中显式设置 `redirect: 'follow'`：

```tsx title="AI SDK 6"
const mcpClient = await createMCPClient({
  transport: {
    type: 'http',
    url: 'https://your-server.com/mcp',
  },
});
```

```tsx title="AI SDK 7"
const mcpClient = await createMCPClient({
  transport: {
    type: 'http',
    url: 'https://your-server.com/mcp',
    redirect: 'follow',
  },
});
```

如果使用的 MCP 服务器不发出重定向，则无需改动，新的默认行为更加安全。

## Vue 包 {#vue-package}

### 弃用 `Chat` 类，改用 `useChat` 组合式函数 {#chat-class-deprecated-in-favor-of-usechat-composable}

AI SDK 7 已弃用从 `@ai-sdk/vue` 导出的 `Chat` 类，改用新的 `useChat` 组合式函数。`useChat` 为 `messages`、`status` 和 `error` 提供响应式 ref，并在初始化对象变化时自动重新创建底层聊天实例，因此响应式输入（例如路由参数、选定的模型等）能够自动传递，无需手动编排。

```tsx title="AI SDK 6"
<script setup lang="ts">
import { Chat } from '@ai-sdk/vue';

const chat = new Chat({});
</script>

<template>
  <div v-for="m in chat.messages" :key="m.id">
    <!-- ... -->
  </div>
  <button @click="chat.sendMessage({ text: 'hi' })">Send</button>
</template>
```

```tsx title="AI SDK 7"
<script setup lang="ts">
import { useChat } from '@ai-sdk/vue';

const { messages, sendMessage } = useChat({
  id: chatId,
  transport: new DefaultChatTransport({
    api: `/api/chats/${chatId}`,
    body: { model: model.value },
  }),
});
</script>

<template>
  <div v-for="m in messages" :key="m.id">
    <!-- ... -->
  </div>
  <button @click="sendMessage({ text: 'hi' })">Send</button>
</template>
```

为了使初始化配置具有响应性（输入变化时重新创建聊天实例），请传入 getter 或 ref：

```tsx title="AI SDK 7"
const { messages, sendMessage } = useChat(() => ({
  id: chatId.value,
  transport: new DefaultChatTransport({
    api: `/api/chats/${chatId.value}`,
    body: { model: model.value },
  }),
}));
```

`Chat` 类仍作为已弃用的导出可用，因此可以增量迁移。

## OpenAI 供应商 {#openai-provider}

### Responses 推理摘要默认为 Detailed {#responses-reasoning-summary-defaults-to-detailed}

对于 OpenAI Responses 供应商，将 `reasoning` 或 `providerOptions.openai.reasoningEffort` 设置为非 `'none'` 的值，现在会使 `providerOptions.openai.reasoningSummary` 默认为 `'detailed'`。

如果希望继续禁用推理摘要，请将 `providerOptions.openai.reasoningSummary` 设置为 `null`。

## Anthropic 供应商 {#anthropic-provider}

### 移除 `providerMetadata.anthropic.cacheCreationInputTokens` {#providermetadataanthropiccachecreationinputtokens-removed}

`generateText` 和 `streamText` 的响应（以及 `@ai-sdk/google-vertex/anthropic` 子供应商的响应）中，已移除 `providerMetadata.anthropic` 上 Anthropic 特有的 `cacheCreationInputTokens` 字段。该字段与标准的、供应商无关的 `usage` 对象中已有的信息重复。

使用 `result.usage.inputTokenDetails.cacheWriteTokens` 读取写入缓存的 Token 数量，并使用 `result.usage.inputTokenDetails.cacheReadTokens` 读取由缓存提供的 Token 数量：

```tsx title="AI SDK 6"
const result = await generateText({
  model: anthropic('claude-sonnet-4-5'),
  messages: [
    /* ... messages with cacheControl ... */
  ],
});

console.log(result.providerMetadata?.anthropic?.cacheCreationInputTokens);
```

```tsx title="AI SDK 7"
const result = await generateText({
  model: anthropic('claude-sonnet-4-5'),
  messages: [
    /* ... messages with cacheControl ... */
  ],
});

console.log(result.usage.inputTokenDetails.cacheWriteTokens);
```

如果需要 Anthropic 原始格式的用量载荷（包括 `cache_creation_input_tokens`、`cache_read_input_tokens`、`cache_creation`、`service_tier` 等），仍可以在 `result.finalStep.providerMetadata?.anthropic?.usage` 中获得原始内容，未作修改。

## Google 供应商 {#google-provider}

### 类型、类和函数重命名：移除 `GenerativeAI` 字样 {#renamed-types-classes-and-functions-generativeai-affix-removed}

`@ai-sdk/google` 中原本包含 `GoogleGenerativeAI` 的每个类型、类和函数均已重命名为仅使用 `Google`，例如 `createGoogleGenerativeAI` → `createGoogle`，`GoogleGenerativeAIProvider` → `GoogleProvider`。

旧名称仍作为已弃用的别名可用，但如果目前引用的是这些名称，应迁移至新名称。

`rename-google-generative-ai-to-google` Codemod 将具名导入和直接重新导出更新为新 API 名称。它会将本地绑定名称和应用导出名称作为别名保留，使封装、属性名称和被遮蔽的变量继续正常工作。命名空间成员访问保持不变。

主要入口点常量 `google` 保持不变，因此如果只使用供应商中的这一项，则无需改动。

## xAI 供应商 {#xai-provider}

### 默认模型现在使用 Responses API {#default-model-now-uses-the-responses-api}

AI SDK 7 中，`xai(modelId)`（以及 `xai.languageModel(modelId)`）默认使用 xAI Responses API，而非 Chat Completions API。这两个 API 在 AI SDK 6 中已可通过 `xai.chat(modelId)` 和 `xai.responses(modelId)` 使用；AI SDK 7 仅改变 `xai(modelId)` 默认使用的 API。如需继续使用 Chat Completions API，请使用 `xai.chat(modelId)`。

```tsx title="AI SDK 6"
// used the Chat Completions API
const model = xai('grok-4.3');
```

```tsx title="AI SDK 7"
// now uses the Responses API
const model = xai('grok-4.3');

// use the Chat Completions API explicitly
const chatModel = xai.chat('grok-4.3');
```

## 迁移 Skill {#migration-skill}

使用下面的命令添加迁移 Skill，并指导你的 Agent：

```bash
npx skills add vercel/ai --skill migrate-ai-sdk-v6-to-v7
```

## 延伸阅读 {#ai-sdk-read-more}

- [将数据迁移到 AI SDK 5.0](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-5-0-data/)：了解如何将持久化消息和聊天数据从 AI SDK 4.x 迁移到 5.0。
- [将 AI SDK 4.x 迁移到 5.0](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-5-0/)：了解如何从 AI SDK 4.x 升级到 5.0。
- [将 AI SDK 4.1 升级到 4.2](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-4-2/)：了解如何从 AI SDK 4.1 升级到 4.2。
- [将 AI SDK 4.0 升级到 4.1](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-4-1/)：了解如何从 AI SDK 4.0 升级到 4.1。
