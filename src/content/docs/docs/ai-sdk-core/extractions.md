---
title: "提取"
slug: "docs/ai-sdk-core/extractions"
original: "https://ai-sdk.dev/docs/ai-sdk-core/extractions"
sourceHash: "e1ed2dafc929c6f11e39e3dff8c39eea85ee1db66bebf8c775ea82b795537f56"
---

`experimental_extract` 使用提取模型从同一份共享状态中提取具有类型的值，例如发票编号、总金额、到期日期或姓名列表。每个字段只需描述一次，就会得到一个具有相应类型的答案。与[决策](/zh-doc-ai-sdk/docs/ai-sdk-core/decisions/)一样，状态可以是字符串、JSON 对象，也可以是由文本、文件和 JSON 部分按顺序组成的数组。

此 API 和提取模型规范均处于实验阶段，可能在补丁版本中发生变化。可以传入提取模型实例，通过供应商注册表解析模型，或者使用由默认供应商解析的字符串 ID。

```ts
import { experimental_extract, type Experimental_ExtractionModel } from 'ai';

async function readInvoice(model: Experimental_ExtractionModel, text: string) {
  return experimental_extract({
    model,
    state: text,
    referenceDate: '2026-11-11',
    fields: {
      invoiceNumber: { type: 'text', instructions: 'The invoice number' },
      total: {
        type: 'number',
        instructions: 'Total amount due',
        unit: 'USD',
        decimals: 2,
      },
      dueDate: { type: 'date', instructions: 'Payment due date' },
      contacts: { type: 'list', items: 'text', instructions: 'Contact names' },
    },
  });
}

const { answers } = await readInvoice(
  model,
  'Invoice INV-2041, total due $1,250.00 by March 3. Contacts: Ana, Bo.',
);

answers.total.value; // number | null
answers.dueDate.value; // string | null, e.g. '2027-03-03'
answers.contacts.value; // string[] | null
```

`referenceDate` 是一个可选的 `YYYY-MM-DD` 格式的日期，用于确定相对日期和不含年份的日期。

## 文件 URL {#file-urls}

`state` 中的远程文件 URL 需要配置 `experimental_download`；否则，提取操作将在发起网络请求之前抛出 `DownloadError`。内联字节数据和 Data URL 不需要下载钩子即可使用。模型自定义的 `fetch` 不涵盖这些 Core 层的下载。

对于 Node.js 上用户提供的 URL，请配置具有 DNS 保护的传输层：

```ts
import { createGuardedFetch } from 'guarded-fetch';
import {
  createDownload,
  experimental_extract,
  type Experimental_ExtractionModel,
} from 'ai';

async function readInvoiceFile(model: Experimental_ExtractionModel, url: URL) {
  const fetch = createGuardedFetch();
  try {
    return await experimental_extract({
      model,
      state: [{ type: 'file', mediaType: 'application/pdf', data: url }],
      fields: { invoiceNumber: { type: 'text' } },
      experimental_download: createDownload({ fetch }),
    });
  } finally {
    await fetch.close();
  }
}
```

安装方法及其他服务端运行时的传输要求参见[安全 URL 获取](/zh-doc-ai-sdk/docs/advanced/secure-url-fetching/#core-file-downloads)。

## 字段类型 {#field-types}

每个字段都有一个 `type` 以及可选的 `instructions`。指令接受字符串、JSON 对象或 JSON 数组。

| 类型 | 值 | 选项 |
| --- | --- | --- |
| `text` | `string` | 无 |
| `number` | 有限的 `number` | `unit`（如 `'USD'`）、`integer`、`decimals`（0 至 6） |
| `date` | `'YYYY-MM-DD'`，真实有效的日历日期 | 无 |
| `time` | `'HH:MM'` 或 `'HH:MM:SS'` | 无 |
| `datetime` | ISO 8601 日期和时间，在偏移量可用时包含偏移量 | 无 |
| `duration` | 以 `unit` 为单位的非负 `number` | `unit`（`seconds`、`minutes`、`hours`、`days`、`weeks`、`months`、`years`）、`integer`、`decimals` |
| `list` | `string[]` 或 `number[]` | 必需的 `items`（`'text'`、`'number'` 或 `'date'`），数字可使用 `integer` 和 `decimals` |

答案的值类型根据字段定义推断。

## 供应商模型 {#provider-models}

使用供应商的 `extractionModel` 工厂方法：

| 供应商 | 模型示例 |
| --- | --- |
| OpenAI | `openai.extractionModel('gpt-6.1-sol')` |
| Anthropic | `anthropic.extractionModel('claude-sonnet-5-5')` |
| Google | `google.extractionModel('gemini-4-hydrogen')` |

这些模型将结构化语言模型输出适配为提取结果，并在一次提示中提取所有字段。Anthropic 在字段超过 16 个时会发起并行调用，参见 [Anthropic 提取模型](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic#extraction-models)。它们对缺失值返回 `null`，但不提供 `pNull`、`confidence`、`guess` 或 `source`。在为任务选择模型之前，请使用自己标注的样例评估质量。

- 空字符串和空列表返回 `null`。
- 数字、时长和数字列表项按 `decimals` 舍入。
- 当供应商拒绝请求时，该请求中的字段会被报告为遭到拒绝，`experimental_extract` 则抛出 `Experimental_ExtractionRefusalError`。

[AI Gateway](https://ai-sdk.dev/providers/ai-sdk-providers/ai-gateway#extraction-models) 提供 `gateway.extractionModel('scaledown/extract-1')` 等提取模型，也提供 `gateway.extractionModel('openai/gpt-6-luna')` 等语言模型。受支持的字段类型取决于模型，因此 Gateway 会在请求发出后报告不受支持的字段。

## 模型别名和注册表 {#model-aliases-and-registries}

使用 `customProvider` 为提取模型指定应用专属名称，然后通过 `createProviderRegistry` 注册供应商：

```ts
import { anthropic } from '@ai-sdk/anthropic';
import { openai } from '@ai-sdk/openai';
import {
  createProviderRegistry,
  customProvider,
  experimental_extract,
} from 'ai';

const registry = createProviderRegistry({
  invoices: customProvider({
    extractionModels: {
      fast: openai.extractionModel('gpt-6.1-sol'),
      careful: anthropic.extractionModel('claude-sonnet-5-5'),
    },
    fallbackProvider: openai,
  }),
  anthropic,
});

const { answers } = await experimental_extract({
  model: registry.extractionModel('invoices:fast'),
  state: 'Invoice INV-2041, total due $1,250.00.',
  fields: { total: { type: 'number', decimals: 2 } },
});
```

注册表 ID 使用 `providerId:modelId` 格式。自定义别名优先于后备供应商，后备供应商仅解析未知的模型 ID。

直接传给 `experimental_extract` 的字符串 ID 通过默认供应商解析。除非设置了 `globalThis.AI_SDK_DEFAULT_PROVIDER`，否则默认供应商为 [AI Gateway](https://ai-sdk.dev/providers/ai-sdk-providers/ai-gateway#extraction-models)，因此无需导入供应商即可使用 `model: 'scaledown/extract-1'`。配置的默认供应商必须具有 `extractionModel` 方法。以下示例通过自定义供应商公开上述注册表中的一个别名：

```ts
globalThis.AI_SDK_DEFAULT_PROVIDER = customProvider({
  extractionModels: { careful: registry.extractionModel('invoices:careful') },
});

await experimental_extract({
  model: 'careful',
  state: 'Invoice INV-2041, total due $1,250.00.',
  fields: { total: { type: 'number', decimals: 2 } },
});
```

解析出错时会使用 `NoSuchModelError` 和 `NoSuchProviderError`，其 `modelType: 'extractionModel'`。

## 答案 {#answers}

每个答案都具有字段的 `type` 和一个 `value`。如果状态不包含该字段的值，`value` 为 `null`。模型可以额外提供：

- `pNull`：状态中不包含该值的概率，范围为 [0, 1]。
- `confidence`：对 `value` 正确性的置信度，范围为 [0, 1]。
- `guess`：最可能的值，即使 `value` 为 `null` 也可以提供。列表类型没有该项。
- `source`：值的来源。列表类型没有该项。
  - `{ type: 'text', part, start, end }`：`state[part].text.slice(start, end)`，偏移量使用 UTF-16 码元，因此可直接在 JavaScript 中切片。字符串状态对应第 `0` 个部分。
  - `{ type: 'file', part }`：从 `state[part]` 对应的文件读取该值。

列表答案可以包含 `items`，每个值对应一个 `{ confidence?, source? }` 条目。

## 错误 {#errors}

不受支持的字段类型会抛出 [`Experimental_ExtractionUnsupportedFieldTypeError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-extraction-unsupported-field-type-error/)，发生在供应商 I/O 之前，或在 AI Gateway 模型的情况下，发生在 Gateway 拒绝该字段之后。无效输入抛出 `InvalidArgumentError`；格式错误的答案抛出 `InvalidResponseDataError`。模型拒绝的字段会引发 [`Experimental_ExtractionRefusalError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-extraction-refusal-error/)。无效答案和拒绝不会重试，也不支持部分结果。

## 遥测 {#telemetry}

`experimental_extract` 接受标准的 `telemetry` 选项、`runtimeContext` 以及 [`onStart` 和 `onEnd` 回调](/zh-doc-ai-sdk/docs/ai-sdk-core/lifecycle-callbacks/#experimental_extract)。由于提取功能仍处于实验阶段，自定义集成通过 `experimental_onExtractStart`、`experimental_onExtractionModelCallStart`、`experimental_onExtractionModelCallEnd` 和 `experimental_onExtractEnd` 接收其生命周期事件；错误使用 `onError`。当 `recordInputs: false` 时，集成不会收到状态、字段或参考日期；当 `recordOutputs: false` 时，则不会收到答案。请求标头和供应商选项可能包含凭据，因此绝不会传给遥测系统；状态中的文件 URL 和引用也会被替换为 `[redacted]`。`onStart` 和 `onEnd` 仍会收到原始值。关于 OpenTelemetry span，参见[遥测](/zh-doc-ai-sdk/docs/ai-sdk-core/telemetry/#experimental_extract)。

## 测试 {#testing}

使用 `ai/test` 中的 `Experimental_ExtractionMockModelV4`：

```ts
import { experimental_extract } from 'ai';
import { Experimental_ExtractionMockModelV4 } from 'ai/test';

const result = await experimental_extract({
  model: new Experimental_ExtractionMockModelV4({
    doExtract: async () => ({
      answers: { total: { type: 'number', value: 1250 } },
      warnings: [],
    }),
  }),
  state: 'Total due: $1,250.00',
  fields: { total: { type: 'number', decimals: 2 } },
});
```

## 供应商规范 {#provider-specification}

`Experimental_ExtractionModelV4` 由 `@ai-sdk/provider` 导出，声明了 `specificationVersion: 'v4'`、`provider`、`modelId`、`supportedFieldTypes` 和 `doExtract(options)`。提取模型与稳定版 `ProviderV4` 相互隔离。

## 延伸阅读 {#ai-sdk-read-more}

- [实时](/zh-doc-ai-sdk/docs/ai-sdk-core/realtime/)：了解如何使用 AI SDK 构建实时语音对话。
- [转录](/zh-doc-ai-sdk/docs/ai-sdk-core/transcription/)：了解如何使用 AI SDK 转录音频。
- [翻译](/zh-doc-ai-sdk/docs/ai-sdk-core/translation/)：了解如何使用 AI SDK 翻译语音。
- [语音](/zh-doc-ai-sdk/docs/ai-sdk-core/speech/)：了解如何将文本生成语音。
