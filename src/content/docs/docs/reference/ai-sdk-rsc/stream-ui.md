---
title: "streamUI"
slug: "docs/reference/ai-sdk-rsc/stream-ui"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-rsc/stream-ui"
sourceHash: "9411bb17143d2479e1054c77422518ca20ee8744537669bd1fde5d5176a7e789"
---

AI SDK RSC 目前处于实验阶段。我们建议在生产环境中使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移到 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。

用于根据 LLM 供应商创建可流式传输 UI 的辅助函数。此函数与 AI SDK Core API 类似，支持相同的模型接口。

要了解 streamUI 的实际使用，请查看[这些示例](#examples)。

## 导入 {#import}

```
import { streamUI } from "@ai-sdk/rsc"
```

## 参数 {#parameters}

- <span id="model"></span>`model` (`LanguageModel`): 要使用的语言模型。例如：openai("gpt-6-astra")。
- `initial?` (`ReactNode`): 要渲染的初始 UI。
- `instructions?` (`Instructions`): 用于指定模型行为的指令。
- `prompt` (`string`): 用于生成文本的输入提示词。
- <span id="messages"></span>`messages` (`Array<SystemModelMessage | UserModelMessage | AssistantModelMessage | ToolModelMessage> | Array<UIMessage>`): 表示对话的消息列表。自动转换 useChat Hook 的 UI 消息。
  - `SystemModelMessage`
    - `role` (`'system'`): 系统消息的角色。
    - `content` (`string`): 消息的内容。
  - `UserModelMessage`
    - `role` (`'user'`): 用户消息的角色。
    - `content` (`string | Array<TextPart | ImagePart | FilePart>`): 消息的内容。
      - `TextPart`
        - `type` (`'text'`): 消息部分的类型。
        - `text` (`string`): 消息部分的文本内容。
      - `ImagePart`
        - `type` (`'image'`): 消息部分的类型。
        - `image` (`string | Uint8Array | Buffer | ArrayBuffer | URL`): 消息部分的图片内容。字符串可以是 Base64 编码内容、Base64 Data URL 或 HTTP(S) URL。
        - `mediaType?` (`string`): 图片的 IANA 媒体类型。可选。
      - `FilePart`
        - `type` (`'file'`): 消息部分的类型。
        - `data` (`string | Uint8Array | Buffer | ArrayBuffer | URL`): 消息部分的文件内容。字符串可以是 Base64 编码内容、Base64 Data URL 或 HTTP(S) URL。
        - `mediaType` (`string`): 文件的 IANA 媒体类型。
  - `AssistantModelMessage`
    - `role` (`'assistant'`): 助手消息的角色。
    - `content` (`string | Array<TextPart | ToolCallPart>`): 消息的内容。
      - `TextPart`
        - `type` (`'text'`): 消息部分的类型。
        - `text` (`string`): 消息部分的文本内容。
      - `ToolCallPart`
        - `type` (`'tool-call'`): 消息部分的类型。
        - `toolCallId` (`string`): 工具调用的 ID。
        - `toolName` (`string`): 工具名称，通常就是函数名称。
        - `args` (`object based on zod schema`): 模型生成的供工具使用的参数。
  - `ToolModelMessage`
    - `role` (`'tool'`): 工具消息的角色。
    - `content` (`Array<ToolResultPart>`): 消息的内容。
      - `ToolResultPart`
        - `type` (`'tool-result'`): 消息部分的类型。
        - `toolCallId` (`string`): 该结果对应的工具调用 ID。
        - `toolName` (`string`): 该结果对应的工具名称。
        - `result` (`unknown`): 工具执行后返回的结果。
        - `isError?` (`boolean`): 结果是否为错误或错误消息。
- `allowSystemInMessages?` (`boolean`): 是否允许在 `prompt` 或 `messages` 字段中包含系统消息。默认为 false。`instructions` 选项中的系统消息始终允许。对于用户可以控制的消息，启用此项可能带来提示词注入风险。
- `maxOutputTokens?` (`number`): 生成的最大 token 数量。
- `temperature?` (`number`): 温度设置。该值直接传递给供应商，范围取决于供应商和模型。建议只设置 `temperature` 和 `topP` 中的一项，不要同时设置。
- `topP?` (`number`): 核采样。该值直接传递给供应商，范围取决于供应商和模型。建议只设置 `temperature` 和 `topP` 中的一项，不要同时设置。
- `topK?` (`number`): 对每个后续 token 只从前 K 个备选项中采样，用于去除低概率的“长尾”响应。仅建议在高级用途中使用。通常只需设置 temperature。
- `presencePenalty?` (`number`): 存在惩罚（presence penalty）设置。影响模型重复提示词中已有信息的可能性。该值直接传给供应商，范围取决于供应商和模型。
- `frequencyPenalty?` (`number`): 频率惩罚（frequency penalty）设置。影响模型反复使用相同词语或短语的可能性。该值直接传给供应商，范围取决于供应商和模型。
- `stopSequences?` (`string[]`): 使文本停止生成的序列。如果模型生成任意一个这样的序列，就会停止继续生成文本。
- `seed?` (`number`): 用于随机采样的整数种子。如果设置了该值且模型支持，调用将生成确定性的结果。
- `maxRetries?` (`number`): 最大重试次数。设为 0 可禁用重试。默认值：2。
- `abortSignal?` (`AbortSignal`): 可选的中止信号，可用于取消调用。
- `headers?` (`Record<string, string>`): 随请求发送的额外 HTTP 请求头，仅适用于基于 HTTP 的供应商。
- `tools` (`ToolSet`): 模型可以访问并调用的工具。
  - `Tool`
    - `description?` (`string`): 工具用途信息，包括模型何时使用以及如何使用该工具的详细说明。
    - `inputSchema` (`zod schema`): 描述工具参数的类型化 schema，也可用于验证和错误处理。
    - <span id="tools.tool.generate"></span>`generate?` (`(parameters) => ReactNode | Promise<ReactNode> | Generator<ReactNode, ReactNode, void> | AsyncGenerator<ReactNode, ReactNode, void>`): 函数或生成器函数，使用工具调用的参数执行，并产生作为 UI 的 React 节点。
- `toolChoice?` (`"auto" | "none" | "required" | { "type": "tool", "toolName": string }`): 工具选择设置，指定如何选择要执行的工具。默认是 `"auto"`。`"none"` 禁用工具执行；`"required"` 要求执行工具；`{ "type": "tool", "toolName": string }` 指定要执行的工具。
- `text?` (`(Text) => ReactNode`): 处理模型生成 token 的回调。
  - `Text`
    - `content` (`string`): 补全的完整内容。
    - `delta` (`string`): 增量内容。
    - `done` (`boolean`): 是否已完成。
- `providerOptions?` (`Record<string,JSONObject> | undefined`): 供应商专属选项。外层键为供应商名称，内层值为元数据。细节取决于供应商。
- `onFinish?` (`(result: OnFinishResult) => void`): 在 LLM 响应和请求中所有工具执行（具有 `generate` 函数的工具）结束后调用的回调。
  - `OnFinishResult`
    - `usage` (`LanguageModelUsage`): 生成文本的 token 用量。
      - `LanguageModelUsage`
        - `inputTokens` (`number | undefined`): 使用的输入（提示词）token 总数。
        - `inputTokenDetails` (`LanguageModelInputTokenDetails`): 输入（提示词）token 的详细信息。另请参阅：缓存 token 与未缓存 token。
          - `LanguageModelInputTokenDetails`
            - `noCacheTokens` (`number | undefined`): 使用的未缓存输入（提示词）token 数量。
            - `cacheReadTokens` (`number | undefined`): 读取的已缓存输入（提示词）token 数量。
            - `cacheWriteTokens` (`number | undefined`): 写入缓存的输入（提示词）token 数量。
        - `outputTokens` (`number | undefined`): 使用的输出（补全）token 总数。
        - `outputTokenDetails` (`LanguageModelOutputTokenDetails`): 输出（补全）token 的详细信息。
          - `LanguageModelOutputTokenDetails`
            - `textTokens` (`number | undefined`): 使用的文本 token 数量。
            - `reasoningTokens` (`number | undefined`): 使用的推理 token 数量。
        - `totalTokens` (`number | undefined`): 使用的 token 总数。
        - `raw?` (`object | undefined`): 供应商提供的原始用量信息。这是供应商原本的用量信息，可能包含额外字段。
    - `value` (`ReactNode`): 最终生成的 UI 节点。
    - `warnings` (`Warning[] | undefined`): 模型供应商发出的警告（例如不支持的设置）。
    - `response?` (`Response`): 可选的响应数据。
      - `Response`
        - `headers?` (`Record<string, string>`): 响应头。

## 返回值 {#returns}

- `value` (`ReactNode`): 基于流输出的用户界面。
- `response?` (`Response`): 可选的响应数据。
  - `Response`
    - `headers?` (`Record<string, string>`): 响应头。
- `warnings` (`Warning[] | undefined`): 模型供应商发出的警告（例如不支持的设置）。
- `stream` (`AsyncIterable<StreamPart> & ReadableStream<StreamPart>`): 包含所有事件的流，包括文本增量、工具调用、工具结果和错误。可将其用作 AsyncIterable 或 ReadableStream。发生错误时，流会抛出错误。
  - `StreamPart`
    - `type` (`'text-delta'`): 用于将对象标识为文本增量的类型。
    - `textDelta` (`string`): 文本增量。
  - `StreamPart`
    - `type` (`'tool-call'`): 用于将对象标识为工具调用的类型。
    - `toolCallId` (`string`): 工具调用的 ID。
    - `toolName` (`string`): 工具名称，通常就是函数名称。
    - `args` (`object based on zod schema`): 模型生成的供工具使用的参数。
  - `StreamPart`
    - `type` (`'error'`): 用于将对象标识为错误的类型。
    - `error` (`Error`): 描述执行期间可能发生的错误。
  - `StreamPart`
    - `type` (`'finish'`): 用于将对象标识为结束事件的类型。
    - `finishReason` (`'stop' | 'length' | 'content-filter' | 'tool-calls' | 'error' | 'interrupted' | 'other'`): 模型完成文本生成的原因。
    - `usage` (`LanguageModelUsage`): 生成文本的 token 用量。
      - `LanguageModelUsage`
        - `inputTokens` (`number | undefined`): 使用的输入（提示词）token 总数。
        - `inputTokenDetails` (`LanguageModelInputTokenDetails`): 输入（提示词）token 的详细信息。另请参阅：缓存 token 与未缓存 token。
          - `LanguageModelInputTokenDetails`
            - `noCacheTokens` (`number | undefined`): 使用的未缓存输入（提示词）token 数量。
            - `cacheReadTokens` (`number | undefined`): 读取的已缓存输入（提示词）token 数量。
            - `cacheWriteTokens` (`number | undefined`): 写入缓存的输入（提示词）token 数量。
        - `outputTokens` (`number | undefined`): 使用的输出（补全）token 总数。
        - `outputTokenDetails` (`LanguageModelOutputTokenDetails`): 输出（补全）token 的详细信息。
          - `LanguageModelOutputTokenDetails`
            - `textTokens` (`number | undefined`): 使用的文本 token 数量。
            - `reasoningTokens` (`number | undefined`): 使用的推理 token 数量。
        - `totalTokens` (`number | undefined`): 使用的 token 总数。
        - `raw?` (`object | undefined`): 供应商提供的原始用量信息。这是供应商原本的用量信息，可能包含额外字段。

## 示例 {#examples}

- [了解如何在 Next.js 中使用语言模型以函数调用形式渲染 React 组件](https://ai-sdk.dev/examples/next-app/state-management/ai-ui-states)
- [了解如何在 Next.js 中持久化和恢复 UI/AI 状态](https://ai-sdk.dev/examples/next-app/state-management/save-and-restore-states)
- [了解如何在 Next.js 中使用语言模型路由 React 组件](https://ai-sdk.dev/examples/next-app/interface/route-components)
- [了解如何在 Next.js 中将组件更新流式传输给客户端](https://ai-sdk.dev/examples/next-app/interface/stream-component-updates)

## 延伸阅读 {#ai-sdk-read-more}

- [createStreamableUI](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-ui/)：AI SDK RSC 中 createStreamableUI 函数的参考。
- [createStreamableValue](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-value/)：AI SDK RSC 中 createStreamableValue 函数的参考。
- [readStreamableValue](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/read-streamable-value/)：AI SDK RSC 中 readStreamableValue 函数的参考。
- [getAIState](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/get-ai-state/)：AI SDK RSC 中 getAIState 函数的参考。
