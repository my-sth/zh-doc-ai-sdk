---
title: "决策"
slug: "docs/ai-sdk-core/decisions"
original: "https://ai-sdk.dev/docs/ai-sdk-core/decisions"
sourceHash: "bc16406e4f30c7871819701b5cbcb2f769188c32ed4e3fa708874999f71be86f"
---

`experimental_decide` 使用决策模型，针对同一份共享状态回答一组具名问题。状态可以是字符串、JSON 对象，也可以是由文本、文件和 JSON 部分按顺序组成的数组。

此 API 和决策模型规范均处于实验阶段，可能在补丁版本中发生变化。你可以传入决策模型实例、通过供应商注册表解析模型，或者使用字符串 ID。除非配置了支持决策的默认供应商，否则字符串将通过 Vercel AI Gateway 解析。

```ts
import { experimental_decide, type Experimental_DecisionModel } from 'ai';

async function triage(model: Experimental_DecisionModel, message: string) {
  return experimental_decide({
    model,
    state: { message },
    questions: {
      department: {
        type: 'choice',
        instructions: 'Which team should handle this?',
        criteria: {
          billing: 'Payments and refunds',
          support: 'Other requests',
        },
      },
      severity: {
        type: 'score',
        instructions: 'How severe is the issue?',
        criteria: ['Cosmetic', 'Workaround exists', 'Blocking; no workaround'],
      },
      requestsRefund: {
        type: 'boolean',
        instructions: 'Is the customer requesting money back?',
      },
    },
  });
}
```

## 多模态状态 {#multimodal-state}

将文本、结构化数据和图像组合在同一份状态中：

```ts
import { openai } from '@ai-sdk/openai';
import { experimental_decide } from 'ai';
import { readFile } from 'node:fs/promises';

const result = await experimental_decide({
  model: openai.decisionModel('gpt-6-luna'),
  state: [
    { type: 'text', text: 'Inspect this package for damage.' },
    { type: 'json', value: { product: 'glass vase', packaging: 'cardboard' } },
    {
      type: 'file',
      mediaType: 'image/png',
      data: await readFile('package.png'),
    },
  ],
  questions: {
    damaged: {
      type: 'boolean',
      instructions: 'Is the product visibly damaged?',
    },
  },
});
```

`Experimental_DecisionState` 和 `Experimental_DecisionStatePart` 由 `ai` 导出。每个部分采用以下形式之一：

- `TextPart`：`{ type: 'text', text: string }`。
- `FilePart`：`{ type: 'file', mediaType: string, data: ... }`，遵循 SDK 的文件约定。图像可以使用字节数据、Base64 字符串或 URL，也支持带标签的文件数据。远程 URL 需要配置 `experimental_download`，并在调用模型前下载。未配置该钩子时会抛出 `DownloadError`。
- JSON：`{ type: 'json', value: JSONValue }`。

对于不可信的文件 URL，请使用 `experimental_download: createDownload({ fetch })`，并配合在建立连接时验证 DNS 的传输层，例如 Node.js 上的 `guarded-fetch`。模型的 `fetch` 不涵盖 Core 层的状态文件下载。参见[安全 URL 获取](/zh-doc-ai-sdk/docs/advanced/secure-url-fetching/#core-file-downloads)。

语言模型决策适配器仅接受图像文件，底层模型必须支持相应文件数据形式。Gateway 将图像文件转交给路由选中的决策模型，而该模型必须支持图像输入。TypeSafe AI 只接受文本和 JSON 状态。

直接作为 `state` 传入的数组包含的是各个部分。要发送 JSON 数组，请将它放入对象（`state: { records }`）或 JSON 部分（`state: [{ type: 'json', value: records }]`）中。空状态 `state: []` 包含零个部分。问题指令和判定标准仍然可以直接接受 JSON 数组。

## 供应商模型 {#provider-models}

使用供应商的 `decisionModel` 工厂方法：

| 供应商 | 模型示例 |
| --- | --- |
| TypeSafe AI | `typeSafeAi.decisionModel('jev-latest')` |
| Perplexity | `perplexity.decisionModel('pplx-decider-latest')` |
| OpenAI | `openai.decisionModel('gpt-6-luna')` |
| Anthropic | `anthropic.decisionModel('claude-haiku-4-5-20251001')` |
| Google | `google.decisionModel('gemini-decision-2')` |
| Google Vertex | `googleVertex.decisionModel('gemini-decision-2')` |
| HeyGen | `heygen.decisionModel('heygen-decision-1')` |
| Liquid | `liquid.decisionModel('d1.2')` |
| SubQ | `subquadratic.decisionModel('subq-snap-1.2')` |

TypeSafe AI 的 [Jev](https://vercel.com/i/what-is-jev)、OpenAI 的 [Decisions API](https://developers.openai.com/api/docs/guides/decisions)、[Perplexity 的决策模型](https://ai-sdk.dev/providers/ai-sdk-providers/perplexity#decision-models) 以及 [Google 的 Decisions API](https://ai-sdk.dev/providers/ai-sdk-providers/google#decision-models) 原生支持选择、评分和布尔决策。答案以问题 ID 为键，选择和评分答案还包含原生概率分布。

Anthropic 将结构化语言模型输出适配为上述三种类型，并在一次提示中评估所有问题。其布尔答案包含通过提示获得的 P(true) 估计值，选择和评分答案则不包含概率分布。应选择支持供应商结构化输出 API 的模型，并使用自己标注的样例评估质量，再决定具体任务使用哪个模型。

Anthropic 语言模型适配器默认请求 `reasoning: 'none'`。通过 `providerOptions` 传入受支持的推理设置即可覆盖默认值。OpenAI 和 Google 的决策模型使用原生 Decisions 端点，不接受语言模型的推理选项。Google 的端点要求在 `v1beta` 上使用 Gemini Decision 模型，例如 `gemini-decision-2`。

## 模型别名和注册表 {#model-aliases-and-registries}

使用 `customProvider` 为模型指定应用专属名称，再通过 `createProviderRegistry` 注册供应商：

```ts
import { typeSafeAi } from '@ai-sdk/typesafe-ai';
import { openai } from '@ai-sdk/openai';
import {
  customProvider,
  createProviderRegistry,
  experimental_decide,
} from 'ai';

const registry = createProviderRegistry({
  triage: customProvider({
    decisionModels: {
      native: typeSafeAi.decisionModel('jev-latest'),
      compact: openai.decisionModel('gpt-6-luna'),
    },
    fallbackProvider: typeSafeAi,
  }),
  openai,
});

const result = await experimental_decide({
  model: registry.decisionModel('triage:native'),
  state: 'I was charged twice.',
  questions: {
    department: {
      type: 'choice',
      instructions: 'Which team should handle this?',
      criteria: { billing: 'Charges and refunds', support: 'Other requests' },
    },
  },
});

result.answers.department.choice; // 'billing' | 'support'
```

注册表 ID 使用 `providerId:modelId` 格式，可通过 `separator` 更改分隔符。只使用第一个分隔符进行分割，因此模型 ID 本身也可以包含该分隔符。自定义别名优先于后备供应商。后备供应商仅负责解析未知模型 ID；它不会重试失败的决策，也不会在问题类型不受支持时替换模型。注册的供应商保留各自的凭据和配置。注册表中的语言或图像模型中间件不会包装决策模型。

### 默认供应商的字符串 ID {#default-provider-strings}

字符串 ID 默认使用 Vercel AI Gateway。通过 `AI_GATEWAY_API_KEY` 或 Vercel OIDC 配置 Gateway 身份验证，然后传入 Gateway 模型 ID：

```ts
import { experimental_decide } from 'ai';

const result = await experimental_decide({
  model: 'typesafe-ai/jev',
  state: 'I was charged twice. Please refund the extra charge.',
  questions: {
    refund: {
      type: 'boolean',
      instructions: 'Is the customer asking for a refund?',
    },
  },
});
```

若要通过自己的供应商或别名解析字符串，请在应用启动时配置一次默认供应商：

```ts
// Using the registry above, expose an alias through a custom provider:
globalThis.AI_SDK_DEFAULT_PROVIDER = customProvider({
  decisionModels: { native: registry.decisionModel('triage:native') },
});

const result = await experimental_decide({
  model: 'native',
  state: 'I was charged twice.',
  questions: {
    refund: {
      type: 'boolean',
      instructions: 'Is the customer asking for a refund?',
    },
  },
});
```

也可以直接将 `typeSafeAi` 等供应商设为默认供应商，然后使用不带前缀的模型 ID，例如 `'jev-latest'`。`decisionModels` 中的字符串值也通过这个全局默认供应商解析。为避免循环解析，建议在别名中使用模型实例。全局配置也会影响其他 AI SDK 函数，因此不要在共享进程中针对每个请求更改它。

显式配置的默认供应商必须提供 `decisionModel` 方法。只有在未配置默认供应商时才使用 Gateway。注册表缺少供应商会抛出 `NoSuchProviderError`；缺少模型或决策能力会抛出 `NoSuchModelError`，其 `modelType: 'decisionModel'`。不受支持的模型版本（包括注册表返回的模型）会抛出 `UnsupportedModelVersionError`。稳定版 `ProviderV4` 和 `ProviderRegistryProvider` 接口保持不变；保留推断出的注册表类型，或者使用 `Experimental_DecisionProviderRegistry`，以保留其试验性的 `decisionModel` 方法。

## 问题类型 {#question-types}

| 类型 | 判定标准 | 答案 |
| --- | --- | --- |
| `choice` | 非空的选项到描述的映射 | `choice`，推断为选项键的联合类型；可选 `probabilities` |
| `score` | 非空的有序等级描述数组 | 分数 `score`（可为小数），范围为 `[0, levels.length - 1]`；可选 `probabilities` |
| `box` | 无 | `box`，包含归一化的图像边界 `top`、`bottom`、`left`、`right` |
| `boolean` | 可选的 `true` 和 `false` 描述 | 必需的 `probability`，即模型估计为真的概率 |

`Experimental_DecisionQuestion` 由 `ai` 导出。指令和描述可以是字符串、JSON 对象或 JSON 数组。若供应商支持，描述也可以为 `null`。

任何问题类型的 `instructions` 都可以省略；若供应商支持，也可设为 `null`。布尔问题的 `criteria` 也可以为 `null`。没有指令的布尔问题必须至少描述 `true` 或 `false` 中的一项判定标准。供应商 API 可能施加额外要求，请参阅其文档。

Core 要求评分量表至少包含一个等级。TypeSafe 和 Perplexity 接受单一等级，返回分数 `0`、概率 `1`；其他供应商可能要求更多等级。参见 [TypeSafe 供应商文档](https://ai-sdk.dev/providers/ai-sdk-providers/typesafe-ai)和 [Perplexity 示例](https://ai-sdk.dev/providers/ai-sdk-providers/perplexity#single-level-score-rubrics)。

函数、类实例、循环引用、JSON 内容中的 undefined 值以及非有限数值均不兼容 JSON。

答案保留问题 ID，并与问题具有相同的 `type`。如果提供选择概率分布，则必须包含全部选项，且所选选项的概率最大。评分分布以从零开始的等级索引字符串为键，分数等于概率加权平均值。如果不提供分布，则分数表示模型对其在量表上所处位置的估计。

概率分布之和必须为 1，加权分数必须与分布一致。默认绝对容差为 `0.000001`。对输出进行舍入的供应商可以声明 `rounding.probabilityDecimals` 和 `rounding.scoreDecimals`（0 到 15 的整数）。校验还会对每个舍入的概率或分数允许末位小数的半个单位的误差，并在求和或加权平均时累积。例如，四舍五入到两位小数的概率之和可能是 `0.99`，即使未舍入的值之和为 1。结果包含此 `rounding` 信息。无效输出会被拒绝；原生值保留不变，绝不会被静默归一化。

## 概率和置信度 {#probabilities-and-confidence}
选择和评分分布是可选的。布尔概率则是必需的：`0.98` 表示很可能为真，`0.02` 表示很可能为假。它并不是对任一结果的置信度。SDK 不保证不同供应商之间的概率校准一致。结构化语言模型适配器通过提示让模型估计 P(true)，原生决策供应商则返回其 API 的概率。供应商特有的置信度统计信息应置于 `providerMetadata` 中。TypeSafe 在 `result.providerMetadata?.typesafe?.confidence` 中按问题 ID 提供其独立的选择、评分和边界框置信度统计。这既不是所选选项的概率，也不是可跨供应商通用的置信度指标。TypeSafe 的评分等级说明在 `result.providerMetadata?.typesafe?.legend` 中提供，同样以问题 ID 为键，并保留结构化描述。

Perplexity 在 `result.providerMetadata?.perplexity?.confidence` 提供选择和评分置信度，在 `result.providerMetadata?.perplexity?.legend` 提供评分等级说明，均以问题 ID 为键。

Google 在 `result.providerMetadata?.google?.confidence` 提供三种问题类型的置信度，在 `result.providerMetadata?.google?.legend` 提供评分等级说明，均以问题 ID 为键。

HeyGen 在 `result.providerMetadata?.heygen?.confidence` 提供选择和评分置信度，在 `result.providerMetadata?.heygen?.legend` 提供评分等级说明，均以问题 ID 为键。

Liquid 在 `result.providerMetadata?.liquid?.confidence` 提供选择、评分和边界框置信度，在 `result.providerMetadata?.liquid?.legend` 提供评分等级说明，均以问题 ID 为键。

SubQ 在 `result.providerMetadata?.subquadratic?.confidence` 提供选择和评分置信度，在 `result.providerMetadata?.subquadratic?.legend` 提供评分等级说明，均以问题 ID 为键。

在使用可选分布前应检查其是否存在。例如，应用可以只在供应商提供了足够高的所选选项概率时进行路由：

```ts
const answer = result.answers.department;
const selectedProbability = answer.probabilities?.[answer.choice];
if (selectedProbability != null && selectedProbability >= 0.9) {
  // Route automatically; otherwise use the application's review path.
}
```

应在应用代码中根据任务的标注数据选定布尔阈值，而不是假设同一阈值在不同供应商中有完全相同的表现：

```ts
if (result.answers.requestsRefund.probability >= 0.8) {
  // Route to the refunds queue.
}
```

## 错误和取消 {#errors-and-cancellation}

调用供应商前会检查模型的 `supportedQuestionTypes`。任何不支持的问题都将使整次调用失败，并抛出 `Experimental_DecisionUnsupportedQuestionTypeError`。成功的调用会返回每个问题的答案，不存在部分成功，Core 也不会自动替换模型。

无效输入抛出 `InvalidArgumentError`。缺少答案、答案类型不匹配、无效选项、分数或概率均抛出 `InvalidResponseDataError`。如果模型拒绝任何问题，调用将抛出包含被拒问题 ID 的 `Experimental_DecisionRefusalError`，且不重试。

供应商的暂时性故障采用正常重试策略（默认 `maxRetries: 2`）。使用 `abortSignal` 取消决策请求、`headers` 设置请求标头，以及 `providerOptions` 设置供应商专属选项。

结果包含 `usage`、`warnings`、`providerMetadata` 和 `response`。未知的 token 数量保持为 `undefined`；仅在输入和输出数量均已知时才有 `totalTokens`。

测试时请使用 `ai/test` 中的 `Experimental_DecisionMockModelV4`。

## 适用范围与示例 {#scope-and-examples}

目前 `experimental_decide` 针对一份共享状态返回一个完整结果。它不支持流式答案、多标签分类或批量处理互不相关的状态。不同状态应分别调用。供应商支持情况和判断质量取决于所选模型。Core 不会选择其他模型，但供应商可以通过其专属选项实现路由。例如，AI Gateway 支持通过 `providerOptions.gateway.models` 设置有条件的决策后备模型。

可运行的示例位于 [`examples/ai-functions/src/decide`](https://github.com/vercel/ai/tree/main/examples/ai-functions/src/decide)，包括 TypeSafe、OpenAI、Anthropic 和 Google 的基本示例、模型注册表、自定义别名、默认供应商字符串 ID，以及基于概率的路由。

## 相关资源 {#related-resources}

了解如何在 AI SDK 中使用 TypeSafe AI 的 Jev，包括使用场景、实现指南和可部署模板：

- [Jev 使用场景](https://vercel.com/i/jev-use-cases)：探索在应用中使用决策功能的思路。
- [使用 Jev 和 AI SDK 进行分类、路由和评分](https://vercel.com/kb/guide/typesafe-jev-and-ai-sdk)：了解如何提出类型化问题、按概率路由答案，以及使用模拟决策模型测试路由逻辑。
- [Jev 和 AI SDK 表单路由指南](https://vercel.com/kb/guide/jev-ai-sdk-form-router)：探索如何使用 Jev 和 AI SDK 对表单进行路由。
- [Jev 和 AI SDK 表单路由模板](https://vercel.com/templates/next.js/jev-and-ai-sdk)：部署一个使用 Jev 路由表单提交的 Next.js 应用，并在决策不确定或失败时使用语言模型作为后备。
