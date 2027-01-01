---
title: "experimental_extract"
slug: "docs/reference/ai-sdk-core/extract"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/extract"
sourceHash: "30f16282484ba00109a10d48af6df678f630a70ed1adda73ea23493ac9562504"
---

```ts
import { experimental_extract } from 'ai';
```

从同一个状态中提取由带类型字段组成的非空映射。示例及语义请参见 [提取](/zh-doc-ai-sdk/docs/ai-sdk-core/extractions/)。

## 参数 {#parameters}

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `model` | `Experimental_ExtractionModel` | 必填。实验性 v4 提取模型实例，或由默认供应商解析的字符串 ID（如果未配置供应商，则使用 AI Gateway）。 |
| `state` | `Experimental_ExtractionState` | 必填。字符串、JSON 对象，或由文本、文件和 JSON 部分组成的有序数组。 |
| `fields` | `Record<string, Experimental_ExtractionField>` | 必填。非空的字段映射。 |
| `referenceDate` | `string` | 可选的 `YYYY-MM-DD` 日期，用于确定相对日期的基准。 |
| `maxOutputTokens` | `number` | 可选的最大输出 token 数，必须为大于等于 1 的整数。 |
| `reasoning` | `'provider-default' \| 'none' \| 'minimal' \| 'low' \| 'medium' \| 'high' \| 'xhigh' \| 'max'` | 支持该能力的模型可选的推理强度。 |
| `maxRetries` | `number` | 非负整数，默认值为 2。 |
| `abortSignal` | `AbortSignal` | 取消提取请求。 |
| `experimental_download` | `Experimental_DownloadFunction` | 若状态中包含远程文件 URL，则为必填项。处理不可信 URL 时，使用带 DNS 防护传输层的 `createDownload({ fetch })`。 |
| `headers` | `Record<string, string>` | 额外的 HTTP 请求头。 |
| `providerOptions` | `ProviderOptions` | 供应商专属选项。 |
| `telemetry` | `TelemetryOptions` | 遥测配置，包括单次调用集成、输入/输出记录及函数 ID。 |
| `runtimeContext` | `Record<string, unknown>` | 生命周期回调可用的上下文，可通过 `telemetry.includeRuntimeContext` 选择性地纳入遥测。 |
| `onStart` | `(event: Experimental_ExtractStartEvent) => void` | 提取操作开始时调用。 |
| `onEnd` | `(event: Experimental_ExtractEndEvent) => void` | 提取操作成功完成时调用。 |

如果未提供 `experimental_download`，远程文件 URL 会被拒绝，并抛出 `DownloadError`。模型的 `fetch` 选项不适用于这些下载。请参阅 [安全 URL 请求](/zh-doc-ai-sdk/docs/advanced/secure-url-fetching/#core-file-downloads)。

有关 `onStart` 与 `onEnd` 的完整事件字段，请参见 [生命周期回调](/zh-doc-ai-sdk/docs/ai-sdk-core/lifecycle-callbacks/#experimental_extract)。

## 字段 {#fields}

| 类型 | 选项 |
| --- | --- |
| `text` | 无 |
| `number` | `unit`、`integer`、`decimals`（0 到 6） |
| `date` | 无 |
| `time` | 无 |
| `datetime` | 无 |
| `duration` | `unit`（`seconds`、`minutes`、`hours`、`days`、`weeks`、`months`、`years`）、`integer`、`decimals` |
| `list` | 必填 `items`（`text`、`number` 或 `date`）、`integer`、`decimals` |

每个字段均接受可选的 `instructions`，可以是字符串、JSON 对象或 JSON 数组。请参见 [字段类型](/zh-doc-ai-sdk/docs/ai-sdk-core/extractions/#field-types)。

## 结果 {#result}

返回 `Promise<Experimental_ExtractionResult<FIELDS>>`：

- `answers`：每个字段 ID 对应一个带类型的答案，其 `value` 的类型由字段决定。
- `usage`：`inputTokens`、`outputTokens` 与 `totalTokens`，各字段均可能为 `undefined`。
- `warnings`：供应商警告，也会传递给 SDK 的警告日志记录器。
- `providerMetadata`：可选的供应商专属元数据。
- `response`：时间戳、模型 ID，以及可选的响应 ID、响应头和响应体。

## 错误 {#errors}

不支持的字段类型会抛出 [`Experimental_ExtractionUnsupportedFieldTypeError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-extraction-unsupported-field-type-error/)，发生于供应商 I/O 之前；对于 AI Gateway 模型，则在 Gateway 拒绝该字段后抛出。无效输入会抛出 `InvalidArgumentError`，格式不正确的答案会抛出 `InvalidResponseDataError`。模型拒绝处理的字段会抛出 [`Experimental_ExtractionRefusalError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-extraction-refusal-error/)。模型实例必须实现 v4；其他版本会抛出 `UnsupportedModelVersionError`。

## 延伸阅读 {#ai-sdk-read-more}

- [uploadSkill](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/upload-skill/)：uploadSkill API 参考。
- [Agent (Interface)](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/agent/)：Agent 接口的 API 参考。
- [ToolLoopAgent](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool-loop-agent/)：ToolLoopAgent 类的 API 参考。
- [createAgentUIStream](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-agent-ui-stream/)：createAgentUIStream 工具函数的 API 参考。
