---
title: "批处理"
slug: "docs/ai-sdk-core/batch"
original: "https://ai-sdk.dev/docs/ai-sdk-core/batch"
sourceHash: "d19cef4b0e7ded85c4d3123587e55d78f8a34aef116611028f12e5de77b4efe2"
---

:::warning[实验性功能]
批处理支持仍处于实验阶段，API 可能在补丁版本中发生变化。
:::

批处理允许你提交多个独立请求，由供应商异步处理。供应商在后台处理批次，因此在模型生成结果期间，你的应用不必保持请求连接。这对于分类、摘要和内容生成等无须即时响应的工作负载非常有用。

批处理 API 支持使用 `type: 'text'` 进行文本生成，以及使用 `type: 'image'` 进行图像生成。

AI SDK 提供了五个函数，覆盖批处理的整个生命周期：

- [`experimental_startBatch`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/start-batch/)：提交批次，返回初始状态及可序列化的引用。
- [`experimental_getBatchStatus`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/get-batch-status/)：获取最新状态及请求数量统计。
- [`experimental_getBatchResults`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/get-batch-results/)：异步遍历每个请求的终态结果。
- [`experimental_cancelBatch`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/cancel-batch/)：请求取消批次。
- [`experimental_listBatches`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/list-batches/)：列出批次及其最新状态。

这五个函数均由 `ai` 导出。以下示例使用别名，以便在应用代码中使用更简短的名称：

```ts
import {
  experimental_cancelBatch as cancelBatch,
  experimental_getBatchResults as getBatchResults,
  experimental_getBatchStatus as getBatchStatus,
  experimental_listBatches as listBatches,
  experimental_startBatch as startBatch,
} from 'ai';
```

取消和列表查询是供应商的可选能力。对没有实现相应能力的供应商调用任一函数，会抛出 `UnsupportedFunctionalityError`。在下方的取消与列表查询示例中，`provider` 表示实现了相应能力的批处理供应商。

## 支持的供应商 {#supported-providers}

批处理需要供应商实现批处理接口。支持情况取决于具体供应商和模型。支持该功能的第一方供应商如下：

| 供应商 | Provider 值 | 请求类型 | 供应商 API |
| --- | --- | --- | --- |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `anthropic` | 文本 | [Message Batches API](https://platform.claude.com/docs/en/build-with-claude/batch-processing) |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google) | `google` | 文本、图像 | [Gemini Batch API](https://ai.google.dev/gemini-api/docs/batch-api) |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai) | `openai` | 文本 | [Batch API](https://developers.openai.com/api/docs/guides/batch) |
| [xAI](https://ai-sdk.dev/providers/ai-sdk-providers/xai) | `xai` | 文本、图像 | [Batch API](https://docs.x.ai/developers/advanced-api-usage/batch-api) |
| [AI Gateway](https://ai-sdk.dev/providers/ai-sdk-providers/ai-gateway) | 全局默认 | 文本 | [批处理](https://vercel.com/docs/ai-gateway/models-and-providers/batch-processing) |

有关支持的模型、限制以及原生批处理行为，请参阅供应商文档。例如，OpenAI 通过 Responses API 支持批处理，而不是 `openai.chat()`。

## 启动批次 {#starting-a-batch}

向 `startBatch` 传入一个供应商及一个或多个具有唯一标识的请求。每个文本请求必须指定 `type: 'text'`、模型 ID，以及文本 `prompt` 或 `messages` 数组中的一种。如果供应商支持，请求可以采用不同的模型 ID。每个请求也可以使用常见的文本生成设置，例如 `instructions`、`maxOutputTokens`、`temperature`、`topP`、`topK`、`presencePenalty`、`frequencyPenalty`、`stopSequences`、`seed` 和 `reasoning`。

工具定义和工具设置以单个请求为单位提供。对于同名工具，凡使用该工具的请求必须采用相同的定义。

```ts
import { anthropic } from '@ai-sdk/anthropic';
import { experimental_startBatch as startBatch } from 'ai';

const provider = anthropic;

const batch = await startBatch({
  provider,
  requests: [
    {
      id: 'capital-france',
      type: 'text',
      model: 'claude-haiku-5-5',
      prompt: 'What is the capital of France?',
    },
    {
      id: 'capital-germany',
      type: 'text',
      model: 'claude-haiku-5-5',
      prompt: 'What is the capital of Germany?',
    },
  ],
});

console.log(batch.id, batch.status);
```

请求 ID 在同一个批次内必须非空且唯一。它们是输入请求与结果之间的关联标识。结果不保证按输入顺序到达，因此将结果与应用数据关联时，应使用 ID 而非数组位置。

可以使用批次级别的 `providerOptions` 传入供应商专属设置，也可以使用单个请求自身的 `providerOptions`。供应商在两个层级所支持的设置可能不同。启动结果中的 `warnings` 属性包含关于不受支持设置的警告。

`startBatch` 返回的批次引用可以序列化。如果将由其他进程完成批处理，或需要在之后完成它，请在进程退出前将引用持久化。检索批次时应传入同一个供应商。AI SDK 通过该引用确保不会使用不兼容的供应商读取批次。

### 图像请求 {#image-requests}

图像请求使用与 `generateImage` 相同的提示和生成设置：`prompt`、`n`、`size`、`aspectRatio`、`seed` 和 `providerOptions`。对于支持图像编辑的供应商，提示也可以包含输入图像和蒙版。供应商的批处理端点可能只支持这些选项中的一部分；不受支持的选项会产生警告或错误。

```ts
import { google } from '@ai-sdk/google';
import { experimental_startBatch as startBatch } from 'ai';

const batch = await startBatch({
  provider: google,
  requests: [
    {
      id: 'red-panda',
      type: 'image',
      model: 'gemini-3.1-flash-image-preview',
      prompt: 'A red panda reading beside a cabin window',
      aspectRatio: '16:9',
    },
  ],
});
```

成功的图像结果项包含由 `GeneratedFile` 值组成的 `images` 数组，并在供应商提供相关信息时包含图像警告、响应元数据、用量以及供应商元数据。成功的文本结果项包含 `text` 和 `content` 属性。使用 `type` 属性对混合类型的结果进行类型收窄：

```ts
for await (const item of getBatchResults({ provider: google, batch })) {
  if (item.type === 'image' && item.status === 'succeeded') {
    console.log(item.images);
  }
}
```

## 批处理中的工具 {#batch-tools}

批处理文本请求既支持客户端定义的工具，也支持供应商定义的工具。工具定义会随每个使用它们的请求发送，以便模型针对各请求独立调用工具。

客户端定义的工具在批处理中只提供定义，绝不会调用其 `execute` 函数。AI SDK 也不会在取回工具调用后提交工具结果或发起后续生成。请将相同的工具集合传给 `getBatchResults`，以验证和规范化返回的工具调用：

```ts
import { anthropic } from '@ai-sdk/anthropic';
import {
  experimental_getBatchResults as getBatchResults,
  experimental_startBatch as startBatch,
  tool,
} from 'ai';
import { z } from 'zod';

const tools = {
  get_weather: tool({
    description: 'Get the current weather for a location.',
    inputSchema: z.object({ location: z.string() }),
    execute: async ({ location }) => {
      // This function is not called by batch processing.
      return { location, temperature: 21, condition: 'sunny' };
    },
  }),
};

const batch = await startBatch({
  provider: anthropic,
  requests: [
    {
      id: 'weather-san-francisco',
      type: 'text',
      model: 'claude-haiku-4-5',
      prompt: 'Call get_weather for San Francisco, California.',
      tools,
      toolChoice: { type: 'tool', toolName: 'get_weather' },
    },
  ],
});

for await (const item of getBatchResults({
  provider: anthropic,
  batch,
  tools,
})) {
  if (item.status === 'succeeded') {
    console.log(item.id, item.content);
  }
}
```

如果供应商的批处理 API 支持，供应商定义的工具（例如网络搜索或代码执行）可在供应商一侧执行。其工具调用与结果会以规范化的 `content` 片段返回。有关批处理中可用的工具和模型，请参阅供应商文档。

## 结构化输出 {#structured-output}

`startBatch` 接受 `output` 选项，用于生成结构化输出。它适用于该批次中的每个文本请求。其他批处理格式（例如图像请求）会忽略此选项。

```ts
import {
  experimental_getBatchResults as getBatchResults,
  experimental_startBatch as startBatch,
  Output,
} from 'ai';
import { z } from 'zod';

const output = Output.object({
  schema: z.object({ translation: z.string() }),
});

const batch = await startBatch({
  output,
  requests: [
    {
      id: 'translate-1',
      type: 'text',
      model: 'openai/gpt-5-mini',
      prompt: 'Translate to English: Directeur commercial',
    },
  ],
});
```

由于结果由单独的调用取回，AI SDK 无法跨两次调用传递输出类型。请将相同的 `output` 传给 `getBatchResults`，以解析并校验每个成功的结果项：

```ts
for await (const item of getBatchResults({ batch, output })) {
  if (item.type === 'text' && item.status === 'succeeded') {
    if (item.outputError == null) {
      console.log(item.id, item.output); // typed from the schema
    } else {
      console.error(item.id, item.outputError.message, item.text);
    }
  }
}
```

解析或校验失败不会导致整个结果项失败。该项会包含 `outputError` 而不是 `output`。这样就能只重新提交响应无效的那些请求。如果未指定 `output`，则可以在 `text` 中获取原始 JSON。

由于 `output` 作用于整个批次，所有文本结果项都采用相同的规范进行解析。要使用不同的 Schema，请启动不同的批次。

## 查询批次状态 {#checking-batch-status}

启动结果包含初始状态。供应商处理批次期间，使用 `getBatchStatus` 获取最新状态：

```ts
import { setTimeout } from 'node:timers/promises';

let status = batch.status;
let error = batch.error;

while (status === 'pending') {
  await setTimeout(10_000);
  const latestStatus = await getBatchStatus({
    provider: anthropic,
    batch,
  });
  status = latestStatus.status;
  error = latestStatus.error;
}

if (status === 'failed') {
  throw new Error(error?.message ?? 'The batch failed.');
}
```

规范化的批次状态为以下之一：

- `pending`：供应商仍在处理该批次。
- `completed`：批次已达到终态，可以取回结果。
- `failed`：批次未能完成，`error` 属性可能包含更多详情。

状态响应还可能包含 `requestCounts`、`createdAt`、`expiresAt`、`rawStatus` 和供应商元数据。`requestCounts` 报告供应商已知的请求总数、待处理数、完成数及失败数。

对于支持 Webhook 的供应商，可向 `startBatch` 传入 `webhookUrl`，在批次进入终态时接收通知。Webhook 支持情况和载荷取决于供应商。上方链接的供应商页面介绍了各自的 Webhook 行为。不支持 Webhook 的供应商会返回不受支持的警告，然后在没有 Webhook 的情况下继续处理。

## 取消批次 {#cancelling-a-batch}

使用 `cancelBatch` 请求供应商停止处理批次：

```ts
const result = await cancelBatch({
  provider,
  batch,
});

console.log(result.providerMetadata);
```

调用成功意味着供应商已接受取消请求，但并不保证取消已完成，也不保证每个待处理请求都会被取消。发出取消请求后，应通过 `getBatchStatus` 获取最新状态。

返回结果可以包含供应商元数据，提供取消响应中的附加信息。

## 列出批次 {#listing-batches}

使用 `listBatches` 从供应商检索批次。结果按页返回，将返回的 `nextCursor` 作为 `cursor` 传入即可检索下一页：

```ts
let cursor: string | undefined;

do {
  const page = await listBatches({
    provider,
    limit: 20,
    cursor,
  });

  for (const batch of page.batches) {
    console.log(batch.id, batch.status);
  }

  cursor = page.nextCursor;
} while (cursor != null);
```

每个条目都是可序列化的批次引用，包含其最新的规范化状态，因此可以直接传给 `getBatchStatus`、`getBatchResults` 或 `cancelBatch`。游标是不透明的、供应商专属的值。应用应原样保存或传递，而不是检查其内部内容。

## 取回结果 {#retrieving-results}

批次处理完成后，`getBatchResults` 返回一个异步可迭代对象。每个结果项包含一个输入请求的 ID 和终态：

```ts
for await (const item of getBatchResults({ provider: anthropic, batch })) {
  if (item.status === 'succeeded') {
    console.log(item.id, item.text);
  } else {
    console.error(item.id, item.status, item.error);
  }
}
```

成功的结果项包含：

- `text`：拼接后的文本内容。结果不含文本片段时，可以是空字符串。
- `content`：有序、规范化的内容片段，包括文本、推理、文件、来源、工具调用、工具结果以及供应商支持的供应商专属内容。
- `finishReason` 和可选的 `rawFinishReason`。
- `usage` 和可选的 `response` 元数据。
- 可选的 `providerMetadata`。

失败、取消和过期的结果项包含它们的 `id` 和状态。失败项包含 `error`；取消与过期项也可能包含该字段。单个请求失败不一定意味着该批次内所有请求都失败，因此请独立处理每个结果项。

取回批处理结果时不会运行 AI SDK 工具循环，也不会调用客户端定义的 `execute` 函数。供应商定义的工具可能作为批处理的一部分在供应商侧执行。应将结果内容和供应商元数据视为不可信的模型输出，避免不加区分地记录这些内容，因为其中可能含有敏感数据。

## 请求控制 {#request-controls}

所有批处理生命周期函数都接受当前操作的 `providerOptions`、`headers`、`timeout` 和 `abortSignal`。`getBatchStatus`、`getBatchResults` 和 `listBatches` 还接受 `maxRetries`：

- `maxRetries` 控制状态查询、结果取回和列表查询的重试次数，不会重试批次创建或取消。默认值为 2；设为 0 可禁用重试。
- `abortSignal` 取消当前 API 请求。
- `timeout` 限制当前 HTTP 操作的时长。

这些控制项影响与供应商的通信。它们不会改变供应商处理批次的截止时间，也不会取消已经提交的批次。

## 延伸阅读 {#ai-sdk-read-more}

- [错误处理](/zh-doc-ai-sdk/docs/ai-sdk-core/error-handling/)：学习如何在 AI SDK Core 中处理错误。
- [测试](/zh-doc-ai-sdk/docs/ai-sdk-core/testing/)：学习如何使用 AI SDK Core 的模拟供应商进行测试。
- [遥测](/zh-doc-ai-sdk/docs/ai-sdk-core/telemetry/)：在 AI SDK Core 中使用 OpenTelemetry。
- [DevTools](/zh-doc-ai-sdk/docs/ai-sdk-core/devtools/)：使用 DevTools 调试和检查 AI SDK 应用。
