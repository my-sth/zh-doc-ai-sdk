---
title: "将 AI SDK 5.x 迁移到 6.0"
slug: "docs/migration-guides/migration-guide-6-0"
original: "https://ai-sdk.dev/docs/migration-guides/migration-guide-6-0"
sourceHash: "41cfd804f6b231a0466a64c4abc7bfbf72930140e440a3807a491d26537951e5"
---

## 推荐的迁移流程 {#recommended-migration-process}

1. 备份项目。如果使用版本控制系统，确保此前的所有版本都已提交。
2. 升级至 AI SDK 6.0。
3. 按照下文的破坏性变更指南操作。
4. 验证项目是否按预期运行。
5. 提交变更。

## AI SDK 6.0 软件包版本 {#ai-sdk-60-package-versions}

需要在 `package.json` 文件中将以下包更新到最新版本：

- `ai` 包：`^6.0.0`
- `@ai-sdk/provider` 包：`^3.0.0`
- `@ai-sdk/provider-utils` 包：`^4.0.0`
- `@ai-sdk/*` 包：`^3.0.0`

升级命令示例：

```
pnpm install ai@latest @ai-sdk/react@latest @ai-sdk/openai@latest
```

## Codemod {#codemods}

当功能被弃用、移除或发生其他变化时，AI SDK 提供 Codemod 转换工具帮助升级代码库。

Codemod 是自动作用于代码库的转换工具。使用它，可以轻松应用大量变更，而不必逐个手动检查文件。

在项目根目录运行以下命令，即可执行所有 v6 Codemod（v5 → v6 迁移）：

```sh
npx @ai-sdk/codemod v6
```

还有一个 `npx @ai-sdk/codemod upgrade` 命令，但它会执行所有版本（v4、v5、v6）的 Codemod。从 v5 升级时，请使用 `v6`。

指定 Codemod 名称可以单独运行某个转换：

```sh
npx @ai-sdk/codemod <codemod-name> <path>
```

例如，运行某个特定的 v6 Codemod：

```sh
npx @ai-sdk/codemod v6/rename-text-embedding-to-embedding src/
```

Codemod 旨在辅助升级过程，可能无法覆盖所需的所有变更，你可能还需要手动进行额外修改。

## Codemod 表格 {#codemod-table}

| Codemod 名称 | 说明 |
| --- | --- |
| `rename-text-embedding-to-embedding` | 将供应商上的 `textEmbeddingModel` 重命名为 `embeddingModel`，将 `textEmbedding` 重命名为 `embedding` |
| `rename-mock-v2-to-v3` | 将 `ai/test` 中的 V2 mock 类重命名为 V3（例如 `MockLanguageModelV2` → `MockLanguageModelV3`） |
| `rename-tool-call-options-to-tool-execution-options` | 将 `ToolCallOptions` 类型重命名为 `ToolExecutionOptions` |
| `rename-core-message-to-model-message` | 将 `CoreMessage` 类型重命名为 `ModelMessage` |
| `rename-converttocoremessages-to-converttomodelmessages` | 将 `convertToCoreMessages` 函数重命名为 `convertToModelMessages` |
| `rename-vertex-provider-metadata-key` | 对于 Google Vertex 文件，将 `providerMetadata` 和 `providerOptions` 中的 `google` 重命名为 `vertex` |
| `wrap-tomodeloutput-parameter` | 对 `toModelOutput` 参数使用对象解构包装（`output` → `{ output }`） |
| `add-await-converttomodelmessages` | 为调用 `convertToModelMessages` 添加 `await`（它在 AI SDK 6 中变为异步函数） |

## AI SDK Core {#ai-sdk-core}

### `Experimental_Agent` → `ToolLoopAgent` 类 {#experimental_agent-to-toolloopagent-class}

`Experimental_Agent` 类已被 `ToolLoopAgent` 类取代。有两项关键变化：

1. `system` 参数已重命名为 `instructions`。
2. 默认的 `stopWhen` 从 `isStepCount(1)` 改为 `isStepCount(20)`。

```tsx title="AI SDK 5"
import { Experimental_Agent as Agent, isStepCount } from 'ai';

const agent = new Agent({
  model: "anthropic/claude-sonnet-5.5",
  system: 'You are a helpful assistant.',
  tools: {
    // your tools here
  },
  stopWhen: isStepCount(20), // Required for multi-step agent loops
});

const result = await agent.generate({
  prompt: 'What is the weather in San Francisco?',
});
```

```tsx title="AI SDK 6"
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: 'You are a helpful assistant.',
  tools: {
    // your tools here
  },
  // stopWhen defaults to isStepCount(20)
});

const result = await agent.generate({
  prompt: 'What is the weather in San Francisco?',
});
```

进一步了解[构建 Agent](/zh-doc-ai-sdk/docs/agents/building-agents/)。

### 移除 `CoreMessage` {#coremessage-removal}

此前已弃用的 `CoreMessage` 类型及相关函数已移除（[PR #10710](https://github.com/vercel/ai/pull/10710)）。请用 `convertToModelMessages` 取代 `convertToCoreMessages`。

```tsx title="AI SDK 5"
import { convertToCoreMessages, type CoreMessage } from 'ai';

const coreMessages = convertToCoreMessages(messages); // CoreMessage[]
```

```tsx title="AI SDK 6"
import { convertToModelMessages, type ModelMessage } from 'ai';

const modelMessages = await convertToModelMessages(messages); // ModelMessage[]
```

使用 `rename-core-message-to-model-message` 和 `rename-converttocoremessages-to-converttomodelmessages` Codemod 自动更新代码库。

### 弃用 `generateObject` 和 `streamObject` {#generateobject-and-streamobject-deprecation}

`generateObject` 和 `streamObject` 已被弃用（[PR #10754](https://github.com/vercel/ai/pull/10754)），将在未来版本移除。请改用带有 `output` 设置的 `generateText` 和 `streamText`。

```tsx title="AI SDK 5"
import { generateObject } from 'ai';
import { z } from 'zod';

const { object } = await generateObject({
  model: "anthropic/claude-sonnet-5.5",
  schema: z.object({
    recipe: z.object({
      name: z.string(),
      ingredients: z.array(z.object({ name: z.string(), amount: z.string() })),
      steps: z.array(z.string()),
    }),
  }),
  prompt: 'Generate a lasagna recipe.',
});
```

```tsx title="AI SDK 6"
import { generateText, Output } from 'ai';
import { z } from 'zod';

const { output } = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  output: Output.object({
    schema: z.object({
      recipe: z.object({
        name: z.string(),
        ingredients: z.array(
          z.object({ name: z.string(), amount: z.string() }),
        ),
        steps: z.array(z.string()),
      }),
    }),
  }),
  prompt: 'Generate a lasagna recipe.',
});
```

对于流式生成结构化数据，请用 `streamText` 替换 `streamObject`：

```tsx title="AI SDK 5"
import { streamObject } from 'ai';
import { z } from 'zod';

const { partialObjectStream } = streamObject({
  model: "anthropic/claude-sonnet-5.5",
  schema: z.object({
    recipe: z.object({
      name: z.string(),
      ingredients: z.array(z.object({ name: z.string(), amount: z.string() })),
      steps: z.array(z.string()),
    }),
  }),
  prompt: 'Generate a lasagna recipe.',
});

for await (const partialObject of partialObjectStream) {
  console.log(partialObject);
}
```

```tsx title="AI SDK 6"
import { streamText, Output } from 'ai';
import { z } from 'zod';

const { partialOutputStream } = streamText({
  model: "anthropic/claude-sonnet-5.5",
  output: Output.object({
    schema: z.object({
      recipe: z.object({
        name: z.string(),
        ingredients: z.array(
          z.object({ name: z.string(), amount: z.string() }),
        ),
        steps: z.array(z.string()),
      }),
    }),
  }),
  prompt: 'Generate a lasagna recipe.',
});

for await (const partialObject of partialOutputStream) {
  console.log(partialObject);
}
```

进一步了解[生成结构化数据](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-structured-data/)。

### 异步 `convertToModelMessages` {#async-converttomodelmessages}

为了支持异步的 `Tool.toModelOutput()`，`convertToModelMessages()` 在 AI SDK 6 中成为异步函数。

```tsx title="AI SDK 5"
import { convertToModelMessages } from 'ai';

const modelMessages = convertToModelMessages(uiMessages);
```

```tsx title="AI SDK 6"
import { convertToModelMessages } from 'ai';

const modelMessages = await convertToModelMessages(uiMessages);
```

使用 `add-await-converttomodelmessages` Codemod 自动更新代码库。

### `Tool.toModelOutput` 的变化 {#tooltomodeloutput-changes}

在 AI SDK 6 中，`toModelOutput()` 接收带有 `output` 属性的参数对象。在 AI SDK 5 中，`output` 自身就是传入的参数。

```tsx title="AI SDK 5"
import { tool } from 'ai';

const someTool = tool({
  // ...
  toModelOutput: output => {
    // ...
  },
});
```

```tsx title="AI SDK 6"
import { tool } from 'ai';

const someTool = tool({
  // ...
  toModelOutput: ({ output }) => {
    // ...
  },
});
```

使用 `wrap-tomodeloutput-parameter` Codemod 自动更新代码库。

### 从函数工具定义中移除 `name` {#remove-name-from-function-tool-definitions}

函数工具名称来自 `tools` 对象中的键。在 AI SDK 5 中，`name` 属性可以通过类型检查，因为它是 `Tool` 类型中供应商定义工具这一成员的一部分，但它不会设置函数工具的名称。AI SDK 6 的类型不再接受函数工具定义中的该属性。

从 `tool()` 移除 `name`，并将预期的名称用作 `tools` 对象中的键：

```tsx title="AI SDK 5"
import { tool } from 'ai';
import { z } from 'zod';

const tools = {
  getWeather: tool({
    name: 'getWeather',
    inputSchema: z.object({}),
    outputSchema: z.any(),
  }),
};
```

```tsx title="AI SDK 6"
import { tool } from 'ai';
import { z } from 'zod';

const tools = {
  getWeather: tool({
    inputSchema: z.object({}),
    outputSchema: z.any(),
  }),
};
```

### 弃用 `LanguageModelUsage` 中的 `cachedInputTokens` 和 `reasoningTokens` {#cachedinputtokens-and-reasoningtokens-in-languagemodelusage-deprecation}

`LanguageModelUsage` 中的 `cachedInputTokens` 和 `reasoningTokens` 已被弃用。

可以使用 `inputTokenDetails.cacheReadTokens` 取代 `cachedInputTokens`，使用 `outputTokenDetails.reasoningTokens` 取代 `reasoningTokens`。

### `ToolCallOptions` 重命名为 `ToolExecutionOptions` {#toolcalloptions-to-toolexecutionoptions-rename}

`ToolCallOptions` 类型已重命名为 `ToolExecutionOptions`，原名称现已弃用。

使用 `rename-tool-call-options-to-tool-execution-options` Codemod 自动更新代码库。

### 按工具设置严格模式 {#per-tool-strict-mode}

工具的严格模式现在通过在每个工具上设置 `strict` 来控制（[PR #10817](https://github.com/vercel/ai/pull/10817)）。这样可以更细粒度地控制严格工具调用，这一点很重要，因为严格模式取决于具体工具的输入 Schema。

```tsx title="AI SDK 5"
import { streamText, tool } from 'ai';
import { z } from 'zod';

// Tool strict mode was controlled by strictJsonSchema
const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    calculator: tool({
      description: 'A simple calculator',
      inputSchema: z.object({
        expression: z.string(),
      }),
      execute: async ({ expression }) => {
        const result = eval(expression);
        return { result };
      },
    }),
  },
  providerOptions: {
    openai: {
      strictJsonSchema: true, // Applied to all tools
    },
  },
});
```

```tsx title="AI SDK 6"
import { streamText, tool } from 'ai';
import { z } from 'zod';

const result = streamText({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    calculator: tool({
      description: 'A simple calculator',
      inputSchema: z.object({
        expression: z.string(),
      }),
      execute: async ({ expression }) => {
        const result = eval(expression);
        return { result };
      },
      strict: true, // Control strict mode per tool
    }),
  },
});
```

### 更灵活的工具内容 {#flexible-tool-content}

AI SDK 6 引入了更灵活的工具输出和结果内容支持（[PR #9605](https://github.com/vercel/ai/pull/9605)），使工具交互更加丰富，并更好地支持复杂的工具执行模式。

### `ToolCallRepairFunction` 签名 {#toolcallrepairfunction-signature}

`ToolCallRepairFunction` 类型中的 `system` 参数除 `string` 外，现在还接受 `SystemModelMessage`（[PR #10635](https://github.com/vercel/ai/pull/10635)）。这允许更灵活地配置系统消息，包括缓存等供应商特有选项。

```tsx title="AI SDK 5"
import type { ToolCallRepairFunction } from 'ai';

const repairToolCall: ToolCallRepairFunction<MyTools> = async ({
  system, // type: string | undefined
  messages,
  toolCall,
  tools,
  inputSchema,
  error,
}) => {
  // ...
};
```

```tsx title="AI SDK 6"
import type { ToolCallRepairFunction, SystemModelMessage } from 'ai';

const repairToolCall: ToolCallRepairFunction<MyTools> = async ({
  system, // type: string | SystemModelMessage | undefined
  messages,
  toolCall,
  tools,
  inputSchema,
  error,
}) => {
  // Handle both string and SystemModelMessage
  const systemText = typeof system === 'string' ? system : system?.content;
  // ...
};
```

### 嵌入模型方法重命名 {#embedding-model-method-rename}

供应商上的 `textEmbeddingModel` 和 `textEmbedding` 方法分别重命名为 `embeddingModel` 和 `embedding`。此外，已移除 `EmbeddingModel`、`embed` 和 `embedMany` 的泛型（[PR #10592](https://github.com/vercel/ai/pull/10592)）。

```tsx title="AI SDK 5"
import { openai } from '@ai-sdk/openai';
import { embed } from 'ai';

// Using the full method name
const model = openai.textEmbeddingModel('text-embedding-3-small');

// Using the shorthand
const model = openai.textEmbedding('text-embedding-3-small');

const { embedding } = await embed({
  model: openai.textEmbedding('text-embedding-3-small'),
  value: 'sunny day at the beach',
});
```

```tsx title="AI SDK 6"
import { openai } from '@ai-sdk/openai';
import { embed } from 'ai';

// Using the full method name
const model = openai.embeddingModel('text-embedding-3-small');

// Using the shorthand
const model = openai.embedding('text-embedding-3-small');

const { embedding } = await embed({
  model: openai.embedding('text-embedding-3-small'),
  value: 'sunny day at the beach',
});
```

使用 `rename-text-embedding-to-embedding` Codemod 自动更新代码库。

### 警告日志记录器 {#warning-logger}

AI SDK 6 引入了警告日志记录器，用于输出弃用警告和最佳实践建议（[PR #8343](https://github.com/vercel/ai/pull/8343)）。

若要禁用警告日志记录，请将环境变量 `AI_SDK_LOG_WARNINGS` 设置为 `false`：

```bash
export AI_SDK_LOG_WARNINGS=false
```

### 统一警告类型 {#warning-type-unification}

各个生成函数原本独立的警告类型，现已统一为从 `ai` 包导出的单一 `Warning` 类型（[PR #10631](https://github.com/vercel/ai/pull/10631)）。

```tsx title="AI SDK 5"
// Separate warning types for each generation function
import type {
  CallWarning,
  ImageModelCallWarning,
  SpeechWarning,
  TranscriptionWarning,
} from 'ai';
```

```tsx title="AI SDK 6"
// Single Warning type for all generation functions
import type { Warning } from 'ai';
```

### 完成原因 "unknown" 合并到 "other" {#finish-reason-unknown-merged-into-other}

`unknown` 完成原因已移除，现以 `other` 返回。

## AI SDK UI {#ai-sdk-ui}

### 工具 UI 片段审批状态 {#tool-ui-part-approval-states}

AI SDK 6 在工具 UI 片段的 `state` 联合类型中新增了 `approval-requested`、`approval-responded` 和 `output-denied`。请更新穷尽式 `switch` 语句及其他状态处理逻辑，以覆盖这三种审批状态。

```tsx title="AI SDK 6"
switch (part.state) {
  case 'input-streaming':
    return 'Loading input';
  case 'input-available':
    return 'Input ready';
  case 'approval-requested':
    return 'Approval requested';
  case 'approval-responded':
    return 'Approval response received';
  case 'output-available':
    return 'Output ready';
  case 'output-error':
    return part.errorText;
  case 'output-denied':
    return 'Tool call denied';
}
```

参见[工具执行审批](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-tool-usage/#tool-execution-approval)，了解如何在聊天 UI 中处理审批请求和响应。

### 工具 UI 片段辅助函数重命名 {#tool-ui-part-helper-functions-rename}

工具 UI 片段辅助函数已重命名，以更准确反映用途，并兼顾静态工具片段和动态工具片段（[PR #XXXX](https://github.com/vercel/ai/pull/XXXX)，原文链接为占位符）。

#### `isToolUIPart` → `isStaticToolUIPart` {#istooluipart--isstatictooluipart}

`isToolUIPart` 函数已重命名为 `isStaticToolUIPart`，以明确它只检查静态工具片段。

```tsx title="AI SDK 5"
import { isToolUIPart } from 'ai';

// Check if a part is a tool UI part
if (isToolUIPart(part)) {
  console.log(part.toolName);
}
```

```tsx title="AI SDK 6"
import { isStaticToolUIPart } from 'ai';

// Check if a part is a static tool UI part
if (isStaticToolUIPart(part)) {
  console.log(part.toolName);
}
```

#### `isToolOrDynamicToolUIPart` → `isToolUIPart` {#istoolordynamictooluipart--istooluipart}

`isToolOrDynamicToolUIPart` 函数已重命名为 `isToolUIPart`。旧名称已弃用，但仍然可用。

```tsx title="AI SDK 5"
import { isToolOrDynamicToolUIPart } from 'ai';

// Check if a part is either a static or dynamic tool UI part
if (isToolOrDynamicToolUIPart(part)) {
  console.log('Tool part found');
}
```

```tsx title="AI SDK 6"
import { isToolUIPart } from 'ai';

// Check if a part is either a static or dynamic tool UI part
if (isToolUIPart(part)) {
  console.log('Tool part found');
}
```

#### `getToolName` → `getStaticToolName` {#gettoolname--getstatictoolname}

`getToolName` 函数已重命名为 `getStaticToolName`，以明确它只返回静态工具片段中的工具名称。

```tsx title="AI SDK 5"
import { getToolName } from 'ai';

// Get the tool name from a tool part
const name = getToolName(toolPart);
```

```tsx title="AI SDK 6"
import { getStaticToolName } from 'ai';

// Get the tool name from a static tool part
const name = getStaticToolName(toolPart);
```

#### `getToolOrDynamicToolName` → `getToolName` {#gettoolordynamictoolname--gettoolname}

`getToolOrDynamicToolName` 函数已重命名为 `getToolName`。旧名称已弃用，但仍然可用。

```tsx title="AI SDK 5"
import { getToolOrDynamicToolName } from 'ai';

// Get the tool name from either a static or dynamic tool part
const name = getToolOrDynamicToolName(toolPart);
```

```tsx title="AI SDK 6"
import { getToolName } from 'ai';

// Get the tool name from either a static or dynamic tool part
const name = getToolName(toolPart);
```

## 供应商 {#providers}

### OpenAI {#openai}

#### `strictJsonSchema` 默认值为 True {#strictjsonschema-defaults-to-true}

用于 JSON 输出和工具调用的 `strictJsonSchema` 设置默认启用（[PR #10752](https://github.com/vercel/ai/pull/10752)）。这提高了稳定性，并确保生成符合你的 Schema 的有效 JSON 输出。

不过，严格模式对 Schema 有更严格的要求。如果收到 Schema 拒绝错误，请调整 Schema（例如用 `null` 代替 `undefined`）或禁用严格模式。

```tsx title="AI SDK 5"
import { openai } from '@ai-sdk/openai';
import { generateObject } from 'ai';
import { z } from 'zod';

// strictJsonSchema was false by default
const result = await generateObject({
  model: openai('gpt-5.1'),
  schema: z.object({
    name: z.string(),
  }),
  prompt: 'Generate a person',
});
```

```tsx title="AI SDK 6"
import { openai } from '@ai-sdk/openai';
import { generateObject } from 'ai';
import { z } from 'zod';

// strictJsonSchema is true by default
const result = await generateObject({
  model: openai('gpt-5.1'),
  schema: z.object({
    name: z.string(),
  }),
  prompt: 'Generate a person',
});

// Disable strict mode if needed
const resultNoStrict = await generateObject({
  model: openai('gpt-5.1'),
  schema: z.object({
    name: z.string(),
  }),
  prompt: 'Generate a person',
  providerOptions: {
    openai: {
      strictJsonSchema: false,
    } satisfies OpenAIResponsesProviderOptions,
  },
});
```

#### 聊天模型移除 `structuredOutputs` 选项 {#structuredoutputs-option-removed-from-chat-model}

聊天模型已移除 `structuredOutputs` 供应商选项（[PR #10752](https://github.com/vercel/ai/pull/10752)）。请改用 `strictJsonSchema`。

### Azure {#azure}

#### 默认供应商使用 Responses API {#default-provider-uses-responses-api}

现在调用 `azure()` 时，`@ai-sdk/azure` 供应商默认使用 Responses API（[PR #9868](https://github.com/vercel/ai/pull/9868)）。如要使用此前 Chat Completions API 的行为，请改用 `azure.chat()`。

```tsx title="AI SDK 5"
import { azure } from '@ai-sdk/azure';

// Used Chat Completions API
const model = azure('gpt-4o');
```

```tsx title="AI SDK 6"
import { azure } from '@ai-sdk/azure';

// Now uses Responses API by default
const model = azure('gpt-4o');

// Use azure.chat() for Chat Completions API
const chatModel = azure.chat('gpt-4o');

// Use azure.responses() explicitly for Responses API
const responsesModel = azure.responses('gpt-4o');
```

Responses API 和 Chat Completions API 具有不同的行为和默认值。如果依赖 Chat Completions API，请将模型实例切换为 `azure.chat()`，并检查配置。

#### Responses API 的 `providerMetadata` 和 `providerOptions` 键 {#responses-api-providermetadata-and-provideroptions-key}

对于 **Responses API**，`@ai-sdk/azure` 供应商现在使用 `azure` 作为 `providerMetadata` 和 `providerOptions` 的键，而非 `openai`。`providerOptions` 输入仍然支持 `openai` 键，但结果的 `providerMetadata` 输出现在使用 `azure`。

```tsx title="AI SDK 5"
import { azure } from '@ai-sdk/azure';
import { generateText } from 'ai';

const result = await generateText({
  model: azure.responses('gpt-5-mini'), // use your own deployment
  prompt: 'Hello',
  providerOptions: {
    openai: {
      // AI SDK 5: use `openai` key for Responses API options
      reasoningSummary: 'auto',
    },
  },
});

// Accessed metadata via 'openai' key
console.log(result.providerMetadata?.openai?.responseId);
```

```tsx title="AI SDK 6"
import { azure } from '@ai-sdk/azure';
import { generateText } from 'ai';

const result = await generateText({
  // azure() now uses the Responses API by default
  model: azure('gpt-5-mini'), // use your own deployment
  prompt: 'Hello',
  providerOptions: {
    azure: {
      // AI SDK 6: use `azure` key for Responses API options
      reasoningSummary: 'auto',
    },
  },
});

// Access metadata via 'azure' key
console.log(result.providerMetadata?.azure?.responseId);
```

### Anthropic {#anthropic}

#### 结构化输出模式 {#structured-outputs-mode}

Anthropic 已[为 Claude Sonnet 4.5 及更新模型引入原生结构化输出](https://www.claude.com/blog/structured-outputs-on-the-claude-developer-platform)。`@ai-sdk/anthropic` 供应商现在包含 `structuredOutputMode` 选项，用于控制结构化输出的生成方式（[PR #10502](https://github.com/vercel/ai/pull/10502)）。

可用的模式有：

- `'outputFormat'`：使用 Anthropic 原生的 `output_format` 参数。
- `'jsonTool'`：使用专门的 JSON 工具指定结构化输出格式。
- `'auto'`（默认）：模型支持时使用 `'outputFormat'`，否则回退到 `'jsonTool'`。

```tsx title="AI SDK 6"
import { anthropic } from '@ai-sdk/anthropic';
import { generateObject } from 'ai';
import { z } from 'zod';

const result = await generateObject({
  model: anthropic('claude-sonnet-4-5-20250929'),
  schema: z.object({
    name: z.string(),
    age: z.number(),
  }),
  prompt: 'Generate a person',
  providerOptions: {
    anthropic: {
      // Explicitly set the structured output mode (optional)
      structuredOutputMode: 'outputFormat',
    } satisfies AnthropicProviderOptions,
  },
});
```

### Google Vertex {#google-vertex}

#### `providerMetadata` 和 `providerOptions` 键 {#providermetadata-and-provideroptions-key}

`@ai-sdk/google-vertex` 供应商现在使用 `vertex` 作为 `providerMetadata` 和 `providerOptions` 的键，而非 `google`。`providerOptions` 输入仍然支持 `google` 键，但结果的 `providerMetadata` 输出现在使用 `vertex`。

```tsx title="AI SDK 5"
import { vertex } from '@ai-sdk/google-vertex';
import { generateText } from 'ai';

const result = await generateText({
  model: vertex('gemini-2.5-flash'),
  providerOptions: {
    google: {
      safetySettings: [
        /* ... */
      ],
    }, // Used 'google' key
  },
  prompt: 'Hello',
});

// Accessed metadata via 'google' key
console.log(result.providerMetadata?.google?.safetyRatings);
```

```tsx title="AI SDK 6"
import { vertex } from '@ai-sdk/google-vertex';
import { generateText } from 'ai';

const result = await generateText({
  model: vertex('gemini-2.5-flash'),
  providerOptions: {
    vertex: {
      safetySettings: [
        /* ... */
      ],
    }, // Now uses 'vertex' key
  },
  prompt: 'Hello',
});

// Access metadata via 'vertex' key
console.log(result.providerMetadata?.vertex?.safetyRatings);
```

使用 `rename-vertex-provider-metadata-key` Codemod 自动更新代码库。

## `ai/test` {#aitest}

### Mock 类 {#mock-classes}

`ai/test` 模块已移除 V2 mock 类。测试时请改用新的 V3 mock 类。

```tsx title="AI SDK 5"
import {
  MockEmbeddingModelV2,
  MockImageModelV2,
  MockLanguageModelV2,
  MockProviderV2,
  MockSpeechModelV2,
  MockTranscriptionModelV2,
} from 'ai/test';
```

```tsx title="AI SDK 6"
import {
  MockEmbeddingModelV3,
  MockImageModelV3,
  MockLanguageModelV3,
  MockProviderV3,
  MockSpeechModelV3,
  MockTranscriptionModelV3,
} from 'ai/test';
```

使用 `rename-mock-v2-to-v3` Codemod 自动更新代码库。

## 延伸阅读 {#ai-sdk-read-more}

- [将 AI SDK 4.x 迁移到 5.0](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-5-0/)：了解如何从 AI SDK 4.x 升级到 5.0。
- [将 AI SDK 4.1 升级到 4.2](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-4-2/)：了解如何从 AI SDK 4.1 升级到 4.2。
- [将 AI SDK 4.0 升级到 4.1](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-4-1/)：了解如何从 AI SDK 4.0 升级到 4.1。
- [将 AI SDK 3.4 迁移到 4.0](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-4-0/)：了解如何从 AI SDK 3.4 升级到 4.0。
