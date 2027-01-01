---
title: "AI SDK 错误"
slug: "docs/reference/ai-sdk-errors"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors"
sourceHash: "d73b691b19f780d45c8b993d6cdb14ce2bce3ef2389b04fbbbfae2892cb1d761"
---

AI SDK 提供具有明确类型的错误，使应用程序可以处理预期的故障情形，无需匹配错误消息字符串。

## 导入错误 {#importing-errors}

应用程序使用的包名是 `ai`，而非 `@ai-sdk/ai`。它重新导出了 `@ai-sdk/provider` 中常见的供应商层错误，以及 AI SDK Core 抛出的更高层错误：

```typescript
import { APICallError, NoObjectGeneratedError } from 'ai';
```

直接依赖 `@ai-sdk/provider` 的供应商实现，则可直接从该包导入供应商层错误：

```typescript
import { APICallError, InvalidResponseDataError } from '@ai-sdk/provider';
```

## 迁移到类型化错误处理 {#migrating-to-typed-error-handling}

将错误消息匹配或无条件采用通用 `catch` 块的写法，替换为最具体的可用静态 `isInstance` 类型守卫。若需要兜底处理任意 AI SDK 错误，最后再检查 `AISDKError`：

```typescript
import { AISDKError, APICallError, generateText } from 'ai';

try {
  await generateText({
    model,
    prompt: 'Write a vegetarian lasagna recipe for 4 people.',
  });
} catch (error) {
  if (APICallError.isInstance(error)) {
    console.error('Provider request failed:', error.statusCode);
    return;
  }

  if (AISDKError.isInstance(error)) {
    console.error('AI SDK error:', error.name);
    return;
  }

  throw error;
}
```

若错误类提供 `ErrorClass.isInstance(error)`，应优先使用它，而不是 `error instanceof ErrorClass`。即使加载了多个版本的 AI SDK 包，静态类型守卫也能正常工作。

## 常见故障情形 {#common-failure-modes}

| 故障情形                                                                           | 应检查的错误                                                                                                                                                                                                                                                                              |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 供应商请求因网络错误或非成功响应而失败            | [`APICallError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-api-call-error/)                                                                                                                                                                                                                           |
| 自动重试次数耗尽                                                        | [`RetryError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-retry-error/)                                                                                                                                                                                                                                |
| 供应商在响应流开始后报告错误                        | [`StreamProviderError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-stream-provider-error/)                                                                                                                                                                                                             |
| 无法解析或校验结构化输出                                      | [`NoObjectGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-object-generated-error/); 检查其 `cause` 是否为 [`JSONParseError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-json-parse-error/) 或 [`TypeValidationError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-type-validation-error/)                    |
| 生成调用没有返回可用输出                                             | [`NoOutputGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-output-generated-error/) 或特定模态的 `No*GeneratedError`                                                                                                                                                         |
| 模型调用不存在的工具或提供了无效工具输入                            | [`NoSuchToolError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-tool-error/) 或 [`InvalidToolInputError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-input-error/)                                                                                                                            |
| 工具调用修复失败                                                                 | [`ToolCallRepairError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-call-repair-error/)                                                                                                                                                                                                            |
| 响应违反强制指定的 `toolChoice`                                           | [`ToolChoiceViolationError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-choice-violation-error/)                                                                                                                                                                                                  |
| 消息历史存在尚未处理的工具调用或无效审批                    | [`MissingToolResultsError`](/zh-doc-ai-sdk/docs/troubleshooting/missing-tool-results-error/), [`InvalidToolApprovalError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-approval-error/), 或 [`InvalidToolApprovalSignatureError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-approval-signature-error/) |
| 无法解析供应商或模型                                                 | [`NoSuchProviderError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-provider-error/), [`NoSuchModelError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-model-error/), 或 [`NoSuchProviderReferenceError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-provider-reference-error/)                        |
| 供应商响应为空、格式错误或无效                                    | [`EmptyResponseBodyError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-empty-response-body-error/), [`JSONParseError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-json-parse-error/), 或 [`InvalidResponseDataError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-response-data-error/)                                |
| 请求的模型或供应商不支持某项能力或规范版本 | [`UnsupportedFunctionalityError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-unsupported-functionality-error/) 或 [`UnsupportedModelVersionError`](/zh-doc-ai-sdk/docs/troubleshooting/unsupported-model-version/)                                                                                                    |
| 无法转换 UI 消息或 UI 消息流无效                      | [`MessageConversionError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-message-conversion-error/) 或 [`UIMessageStreamError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-ui-message-stream-error/)                                                                                                                 |

## 错误参考 {#error-reference}

### 基础错误 {#base-error}

- `AISDKError`: AI SDK 错误的基类及通用类型守卫。

### 供应商请求与响应 {#provider-requests-and-responses}

- [`APICallError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-api-call-error/)
- [`DownloadError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-download-error/)
- [`EmptyResponseBodyError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-empty-response-body-error/)
- [`InvalidPromptError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-prompt-error/)
- [`InvalidResponseDataError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-response-data-error/)
- [`JSONParseError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-json-parse-error/)
- [`LoadAPIKeyError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-load-api-key-error/)
- [`LoadSettingError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-load-setting-error/)
- [`NoContentGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-content-generated-error/)
- [`NoSuchModelError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-model-error/)
- [`NoSuchProviderReferenceError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-provider-reference-error/)
- [`RetryError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-retry-error/)
- [`StreamProviderError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-stream-provider-error/)
- [`TooManyEmbeddingValuesForCallError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-too-many-embedding-values-for-call-error/)
- [`TypeValidationError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-type-validation-error/)
- [`UnsupportedFunctionalityError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-unsupported-functionality-error/)

### 输入与消息流 {#inputs-and-message-streams}

- [`InvalidArgumentError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-argument-error/)
- [`InvalidDataContentError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-data-content-error/)
- [`InvalidMessageRoleError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-message-role-error/)
- `InvalidStreamPartError`
- [`MessageConversionError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-message-conversion-error/)
- [`UIMessageStreamError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-ui-message-stream-error/)

### 生成输出 {#generated-output}

- [`NoImageGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-image-generated-error/)
- [`NoObjectGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-object-generated-error/)
- [`NoOutputGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-output-generated-error/)
- [`NoSpeechGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-speech-generated-error/)
- [`NoTranscriptGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-transcript-generated-error/)
- [`NoTranslationGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-translation-generated-error/)
- [`NoVideoGeneratedError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-video-generated-error/)

### 供应商与模型兼容性 {#providers-and-model-compatibility}

- [`NoSuchProviderError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-provider-error/)
- [`UnsupportedModelVersionError`](/zh-doc-ai-sdk/docs/troubleshooting/unsupported-model-version/)

### 工具与审批 {#tools-and-approvals}

- [`InvalidToolApprovalError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-approval-error/)
- [`InvalidToolApprovalSignatureError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-approval-signature-error/)
- [`InvalidToolInputError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-invalid-tool-input-error/)
- [`MissingToolResultsError`](/zh-doc-ai-sdk/docs/troubleshooting/missing-tool-results-error/)
- [`NoSuchToolError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-such-tool-error/)
- [`ToolCallNotFoundForApprovalError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-call-not-found-for-approval-error/)
- [`ToolCallRepairError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-call-repair-error/)
- [`ToolChoiceViolationError`](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-tool-choice-violation-error/)

## 延伸阅读 {#ai-sdk-read-more}

- [AI_DecisionRefusalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-decision-refusal-error/)：识别模型拒绝回答的决策问题。
- [AI_DecisionUnsupportedQuestionTypeError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-decision-unsupported-question-type-error/)：识别模型不支持的决策问题类型。
- [AI_DownloadError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-download-error/)：了解如何修复 AI_DownloadError。
- [AI_EmptyResponseBodyError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-empty-response-body-error/)：了解如何修复 AI_EmptyResponseBodyError。
