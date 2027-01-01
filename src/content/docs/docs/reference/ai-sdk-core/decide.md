---
title: "experimental_decide"
slug: "docs/reference/ai-sdk-core/decide"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/decide"
sourceHash: "6decb7ccb176987b2ed81bf7f0f444367a80a50aac16490fba5dcb6c7ab08ae9"
---

```ts
import { experimental_decide } from 'ai';
```

针对同一个状态，对由 `choice`、`score`、`boolean` 和 `box` 问题组成的非空映射做出决策。示例及语义请参阅 [决策](/zh-doc-ai-sdk/docs/ai-sdk-core/decisions/)。

## 参数 {#parameters}

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `model` | `Experimental_DecisionModel` | 必填。实验性 v4 模型实例，或由 Gateway 或显式配置且支持决策的默认供应商解析的字符串 ID。 |
| `state` | `Experimental_DecisionState` | 必填。字符串、JSON 对象，或由文本、文件和 JSON 部分组成的有序数组。 |
| `questions` | `Record<string, Experimental_DecisionQuestion>` | 必填。非空的问题映射。 |
| `maxOutputTokens` | `number` | 可选。最大输出 token 数，为大于等于 1 的整数。 |
| `reasoning` | `'provider-default' \| 'none' \| 'minimal' \| 'low' \| 'medium' \| 'high' \| 'xhigh' \| 'max'` | 可选。推理强度。语言模型适配器默认为 `'none'`。原生决策供应商会返回不支持该设置的警告。 |
| `maxRetries` | `number` | 非负整数；默认为 2。 |
| `abortSignal` | `AbortSignal` | 取消决策请求。 |
| `experimental_download` | `Experimental_DownloadFunction` | 状态中包含远程文件 URL 时必填。对于不可信 URL，请搭配具有 DNS 防护的传输层使用 `createDownload({ fetch })`。 |
| `headers` | `Record<string, string>` | 附加 HTTP 请求头。 |
| `providerOptions` | `ProviderOptions` | 供应商专属选项。 |
| `telemetry` | `TelemetryOptions` | 遥测配置，包括单次调用的集成、输入/输出记录和函数 ID。 |
| `runtimeContext` | `Record<string, unknown>` | 生命周期回调可访问的上下文，并可通过 `telemetry.includeRuntimeContext` 选择性地纳入遥测。 |
| `onStart` | `(event: Experimental_DecideStartEvent) => void` | 决策操作开始时调用。 |
| `onEnd` | `(event: Experimental_DecideEndEvent) => void` | 决策操作成功完成时调用。 |

设置 `reasoning: 'provider-default'`，即可使用底层语言模型的默认推理强度，而非适配器默认的 `'none'`。

除非提供 `experimental_download`，否则远程文件 URL 将被拒绝，并抛出 `DownloadError`。模型的 `fetch` 选项不适用于这些下载。请参阅 [安全获取 URL](/zh-doc-ai-sdk/docs/advanced/secure-url-fetching/#core-file-downloads)。

有关 `onStart` 和 `onEnd` 事件的完整字段，请参阅 [生命周期回调](/zh-doc-ai-sdk/docs/ai-sdk-core/lifecycle-callbacks/#experimental_decide)。

## 问题 {#questions}

每个问题都有一个 `type`，并且可以包含如下所述的 `instructions` 和 `criteria`。指令和评判标准的描述接受字符串、JSON 对象或 JSON 数组。

| 类型 | 指令 | 评判标准 |
| --- | --- | --- |
| `choice` | 可选；可以为 `null` | 必填。选项名称到描述的非空映射 |
| `score` | 可选；可以为 `null` | 必填。等级组成的非空数组，索引从零开始 |
| `boolean` | 可选；可以为 `null` | 可选对象或 `null`，包含 `true` 和/或 `false` 的描述；没有指令时至少一个必须非空 |
| `box` | 可选；可以为 `null` | 无 |

共享类型允许评判标准的描述为 `null`，但供应商可以施加更严格的限制。TypeSafe 和 Perplexity 要求 Score 等级非空，并接受 1–10 个等级；仅一个等级时，得分为 `0`，概率为 `1`。其他供应商可能要求至少两个等级。可选指令也仍受供应商 API 契约的约束。

请参阅 [问题语义](/zh-doc-ai-sdk/docs/ai-sdk-core/decisions/#question-types) 和 [Perplexity 决策示例](https://ai-sdk.dev/providers/ai-sdk-providers/perplexity#decision-models)。

## 结果 {#result}

返回 `Promise<Experimental_DecisionResult<QUESTIONS>>`：

- `answers`：每个问题 ID 对应一个具有类型的答案，支持 Choice 选项字面量的类型推断。
- `usage`：`inputTokens`、`outputTokens` 和 `totalTokens`，每项均可能为 undefined。
- `warnings`：供应商警告，也会传递给 SDK 的警告日志记录器。
- `rounding`：可选，由供应商声明的概率和得分的小数精度。
- `providerMetadata`：可选，供应商专属元数据。
- `response`：时间戳、模型 ID，以及可选的响应 ID、响应头和响应体。

## 供应商规范 {#provider-specification}

`Experimental_DecisionModelV4` 由 `@ai-sdk/provider` 导出，声明了 `specificationVersion: 'v4'`、`provider`、`modelId`、`supportedQuestionTypes` 和 `doDecide(options)`。决策模型与稳定版 `ProviderV4` 相互隔离。

对外公开的核心类型包括 `Experimental_DecisionModel`、`Experimental_DecisionState`、`Experimental_DecisionStatePart`、`Experimental_DecisionQuestion`、`Experimental_DecisionAnswer` 和 `Experimental_DecisionResult`。所有决策专属类均使用 `Decision` 前缀，并在包边界处提供 `Experimental_` 别名。

## 错误 {#errors}

不支持的问题类型会在供应商 I/O 之前抛出 `Experimental_DecisionUnsupportedQuestionTypeError`。无效输入抛出 `InvalidArgumentError`；格式错误的答案抛出 `InvalidResponseDataError`。模型拒绝回答的问题会抛出 `Experimental_DecisionRefusalError`。无效答案和拒绝回答不会重试。不支持部分结果，也不支持合成缺失的概率值。

## 模型解析 {#model-resolution}

使用 `registry.decisionModel('provider:model')` 或 `customProvider({ decisionModels: { alias: model } }).decisionModel('alias')` 解析模型。如果已配置默认供应商，直接传给 `experimental_decide` 的字符串由 `globalThis.AI_SDK_DEFAULT_PROVIDER.decisionModel(id)` 解析；未配置时则由 Gateway 解析。

解析错误使用现有的 `NoSuchModelError` 和 `NoSuchProviderError` 类，且 `modelType: 'decisionModel'`。模型实例与解析后的模型必须实现 v4；其他版本会抛出 `UnsupportedModelVersionError`。请参阅 [模型解析示例](/zh-doc-ai-sdk/docs/ai-sdk-core/decisions/#model-aliases-and-registries)。

## 延伸阅读 {#ai-sdk-read-more}

- [uploadFile](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/upload-file/)：uploadFile API 参考。
- [uploadSkill](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/upload-skill/)：uploadSkill API 参考。
- [Agent（接口）](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/agent/)：Agent 接口的 API 参考。
- [ToolLoopAgent](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool-loop-agent/)：ToolLoopAgent 类的 API 参考。
