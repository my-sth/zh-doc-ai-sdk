---
title: "ToolLoopAgent"
slug: "docs/reference/ai-sdk-core/tool-loop-agent"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/tool-loop-agent"
sourceHash: "13461f1afe417630630e9089371673226472993d877bb5ca9154ac1f46e85893"
---

创建一个可复用的 AI Agent，能够生成文本、流式传输响应，并在多个步骤中使用工具（形成推理与行动循环）。`ToolLoopAgent` 非常适合构建自主的多步骤 Agent，它可以采取行动、调用工具并根据结果进行推理，直到达到停止条件。

与 `generateText()` 等单步调用不同，Agent 可以反复调用工具、收集工具结果并决定下一步行动，直至任务完成或需要用户审批。

```ts
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: 'You are a helpful assistant.',
  tools: {
    weather: weatherTool,
    calculator: calculatorTool,
  },
});

const result = await agent.generate({
  prompt: 'What is the weather in NYC?',
});

console.log(result.text);
```

对于 Agent，`runtimeContext` 是贯穿循环的共享运行时状态。有关 `runtimeContext`、`toolsContext`、工具 `context` 以及敏感上下文过滤的指导，请参见[运行时与工具上下文](/zh-doc-ai-sdk/docs/ai-sdk-core/runtime-and-tool-context/)。

当工具需要访问命令或代码执行环境时，请向 `generate()` 或 `stream()` 传入 `experimental_sandbox`。

要查看 `ToolLoopAgent` 的实际用法，请参阅[这些示例](#examples)。

## 导入 {#import}

```
import { ToolLoopAgent } from "ai"
```

## 构造函数 {#constructor}

### 参数 {#parameters}

- `model` (`LanguageModel`)：要使用的语言模型实例（例如来自某个供应商）。
- `instructions?` (`Instructions`)：Agent 的指令，通常用作系统提示词或上下文。
- `allowSystemInMessages?` (`boolean`)：是否允许 `prompt` 或 `messages` 字段中包含 `role: "system"` 的消息。未设置时，系统消息会被拒绝，因为它们可能造成提示词注入攻击风险。理想情况下，应改用 `instructions` 选项。设置为 `true` 以允许系统消息，或设置为 `false` 显式拒绝。
- `tools?` (`Record<string, Tool>`)：Agent 可以调用的一组工具，键为工具名称。底层模型必须支持工具调用。
- `toolChoice?` (`ToolChoice`)：工具调用选择策略。选项：'auto'、'none'、'required' 或 `{ type: 'tool', toolName: string }`。默认值：'auto'。
- `stopWhen?` (`StopCondition | StopCondition[]`)：结束 Agent 循环的条件。默认值：isStepCount(20)。使用 `isLoopFinished()` 可令 Agent 持续运行直到所有工具调用完成，但需留意可能出现的失控循环。参见 [isLoopFinished](https://ai-sdk.dev/v7/docs/reference/ai-sdk-core/loop-finished#isloopfinished)。
- `activeTools?` (`ActiveTools<TOOLS>`)：限制模型可调用的工具，不改变结果中的工具调用与结果类型。默认所有工具都处于启用状态。工具名称限定为工具集中的字符串键。
- `toolOrder?` (`ToolOrder<TOOLS>`)：控制向供应商发送工具的顺序。列表可以只包含部分工具。未列入 `toolOrder` 的工具按字母顺序排列在已列出工具之后。工具名称限定为工具集中的字符串键。
- `toolCallConcurrency?` (`number`)：SDK 在一个 Agent 步骤中并发执行的工具调用数上限。设为 `1` 可按照模型生成的顺序依次执行调用。必须为正整数。默认所有工具调用并发执行。
- `toolApproval?` (`ToolApprovalConfiguration<TOOLS, RUNTIME_CONTEXT>`)：Agent 的审批配置。传入 `GenericToolApprovalFunction`，可在一个回调中通过 `toolCall`、`tools`、`toolsContext`、`messages` 和 `runtimeContext` 处理所有工具调用；或者传入按工具配置的对象，其每个键对应的值可为状态（`'not-applicable'`、`'approved'`、`'denied'` 或 `'user-approval'`）、对象形式（例如 `{ type: 'denied', reason: 'blocked by policy' }`），或者 `SingleToolApprovalFunction`，后者接收工具输入及选项 `toolCallId`、`messages`、`toolContext` 和 `runtimeContext`（与工具执行选项的形状一致，但不包含 `abortSignal`，且 `context` 更名为 `toolContext`）。`RUNTIME_CONTEXT` 类型参数与 Agent 的 `runtimeContext` 匹配。`GenericToolApprovalFunction` 或 `SingleToolApprovalFunction` 返回 `undefined` 时效果与 `'not-applicable'` 相同。`'not-applicable'` 是默认执行路径，无需审批元数据即可执行工具。如果希望在输出中显式包含自动审批请求/响应组成部分，请使用 `'approved'`、`'denied'` 或其对象形式。对象状态可包含 `reason`：自动批准与拒绝会将 reason 转发给审批响应，人工用户审批则将 reason 转发给审批请求供审批者查看。此设置优先于工具自身的 `needsApproval` 默认值。
- `experimental_toolCallers?` (`Experimental_ToolCallers<TOOLS>`)：配置哪些调用方工具可以调用各工具。传入一个以被调用工具名称为键、以能够发起调用的工具名称列表为值的对象。包含来自 `@ai-sdk/code-mode` 的 `DIRECT_TOOL_CALL`，可使已配置的工具仍可被模型直接调用。仅供本地调用的工具对模型的直接调用不可见，每个 Agent 步骤中会绑定至其本地调用方。供应商调用方名称会转换为供应商原生的允许调用方选项。
- `output?` (`Output`)：可选的结构化输出规范，用于将响应解析为类型安全的数据。
- `prepareStep?` (`PrepareStepFunction`)：可选函数，用于修改步骤设置或为每个 Agent 步骤注入状态，包括各步骤的模型调用设置，如 temperature、maxOutputTokens、采样控制、惩罚系数、停止序列、随机种子和推理。模型调用设置的覆盖仅适用于当前步骤。
- `include?` (`{ requestBody?: boolean; requestMessages?: boolean; responseBody?: boolean; rawChunks?: boolean }`)：控制步骤结果中包含哪些数据的设置。requestBody、requestMessages 和 responseBody 适用于 generate()；requestBody、requestMessages 和 rawChunks 适用于 stream()。
- `repairToolCall?` (`ToolCallRepairFunction`)：工具调用无法解析时，尝试自动恢复的可选回调。
- `experimental_refineToolInput?` (`ToolInputRefinement<TOOLS>`)：可选的工具名称到函数的映射，用于细化已解析的工具输入。每个函数接收其工具的类型化输入，且必须返回形状相同的输入类型。细化后的输入在 `generate()` 和 `stream()` 中都用于工具执行、输出组成部分、生命周期回调与遥测。
- `onStart?` (`GenerateTextOnStartCallback`)：Agent 操作开始时、发起任何 LLM 调用之前调用的回调。可用于日志记录、分析统计或初始化状态。如果在 `generate()` 或 `stream()` 中也指定了此回调，则两处回调都会调用（构造函数中的先调用）。
  - `GenerateTextStartEvent`
    - `provider` (`string`)：供应商标识符（例如 "openai"、"anthropic"）。
    - `modelId` (`string`)：具体模型的标识符（例如 "gpt-6-astra"）。
    - `instructions` (`Instructions | undefined`)：提供给模型的指令。
    - `messages` (`Array<ModelMessage>`)：本次生成的消息。
    - `tools` (`TOOLS | undefined`)：本次生成可用的工具。
    - `toolChoice` (`ToolChoice<TOOLS> | undefined`)：本次生成的工具选择策略。
    - `activeTools` (`ActiveTools<TOOLS>`)：限制模型可调用的工具范围。
    - `toolOrder` (`ToolOrder<TOOLS>`)：控制向供应商发送工具的顺序。
    - `maxOutputTokens` (`number | undefined`)：生成的最大 token 数量。
    - `temperature` (`number | undefined`)：生成的采样温度。
    - `topP` (`number | undefined`)：Top-p（核采样）参数。
    - `topK` (`number | undefined`)：Top-k 采样参数。
    - `presencePenalty` (`number | undefined`)：生成的存在惩罚。
    - `frequencyPenalty` (`number | undefined`)：生成的频率惩罚。
    - `stopSequences` (`string[] | undefined`)：使生成停止的序列。
    - `seed` (`number | undefined`)：用于可复现生成的随机种子。
    - `maxRetries` (`number`)：失败请求的最大重试次数。
    - `timeout` (`number | { totalMs?: number; stepMs?: number; firstChunkMs?: number; chunkMs?: number } | undefined`)：生成过程的超时配置。firstChunkMs 和 chunkMs 仅由 stream() 强制执行。
    - `headers` (`Record<string, string | undefined> | undefined`)：随请求发送的额外 HTTP 请求头。
    - `providerOptions` (`ProviderOptions | undefined`)：额外的供应商专属选项。
    - `output` (`OUTPUT | undefined`)：结构化输出的输出规范（如果已配置）。
    - `abortSignal` (`AbortSignal | undefined`)：用于取消操作的中止信号。
    - `include` (`{ requestBody?: boolean; requestMessages?: boolean; responseBody?: boolean } | undefined`)：控制步骤结果包含哪些数据的设置。
    - `runtimeContext` (`CONTEXT`)：贯穿整个生成生命周期的用户自定义共享运行时上下文对象。
    - `toolsContext` (`InferToolSetContext<TOOLS>`)：通过 `toolsContext` 传递的以工具名称为键的上下文映射。
- `onStepStart?` (`GenerateTextOnStepStartCallback`)：步骤开始时、调用供应商前调用的回调。每个步骤包括一次模型生成及相关本地工具执行；供应商重试仍属于同一步骤。如果在 `generate()` 或 `stream()` 中也指定了此回调，则两处回调都会调用（构造函数中的先调用）。
  - `GenerateTextStepStartEvent`
    - `provider` (`string`)：供应商标识符（例如 "openai"、"anthropic"）。
    - `modelId` (`string`)：具体模型的标识符（例如 "gpt-6-astra"）。
    - `instructions` (`Instructions | undefined`)：本步骤提供给模型的指令。
    - `messages` (`Array<ModelMessage>`)：将为此步骤发送给模型的消息。
    - `tools` (`TOOLS | undefined`)：本次生成可用的工具。
    - `toolChoice` (`LanguageModelV4ToolChoice | undefined`)：本步骤的工具选择配置。
    - `activeTools` (`ActiveTools<TOOLS>`)：限制本步骤可用的工具范围。
    - `toolOrder` (`ToolOrder<TOOLS>`)：控制本步骤向供应商发送工具的顺序。
    - `steps` (`ReadonlyArray<StepResult<TOOLS>>`)：此前步骤的结果数组（首个步骤为空）。
    - `providerOptions` (`ProviderOptions | undefined`)：本步骤额外的供应商专属选项。
    - `timeout` (`number | { totalMs?: number; stepMs?: number; firstChunkMs?: number; chunkMs?: number } | undefined`)：生成过程的超时配置。firstChunkMs 和 chunkMs 仅由 stream() 强制执行。
    - `headers` (`Record<string, string | undefined> | undefined`)：随请求发送的额外 HTTP 请求头。
    - `stopWhen` (`StopCondition<TOOLS> | Array<StopCondition<TOOLS>> | undefined`)：用于停止生成的条件。
    - `output` (`OUTPUT | undefined`)：结构化输出的输出规范（如果已配置）。
    - `abortSignal` (`AbortSignal | undefined`)：用于取消操作的中止信号。
    - `include` (`{ requestBody?: boolean; requestMessages?: boolean; responseBody?: boolean } | undefined`)：控制步骤结果包含哪些数据的设置。
    - `runtimeContext` (`CONTEXT`)：用户定义的共享运行时上下文对象。可以在步骤之间通过 prepareStep 更新。
    - `toolsContext` (`InferToolSetContext<TOOLS>`)：按工具划分的上下文映射。可以在步骤之间通过 prepareStep 更新。
- `onToolExecutionStart?` (`OnToolExecutionStartCallback`)：在工具的 execute 函数运行之前立即调用的回调。如果在 `generate()` 或 `stream()` 中也指定了此回调，则两处回调都会调用（构造函数中的先调用）。
  - `ToolExecutionStartEvent`
    - `callId` (`string`)：本次生成调用的唯一标识符，用于关联事件。
    - `toolCall` (`TypedToolCall<TOOLS>`)：完整的工具调用对象，包含 toolName、toolCallId、input 和元数据。
    - `messages` (`Array<ModelMessage>`)：为发起包含该工具调用的响应而发送给语言模型的消息。不包括系统提示词或包含该工具调用的助手响应。
    - `toolContext` (`InferToolContext<TOOLS[toolName]>`)：即将执行的工具调用的工具专属上下文对象。类型缩窄为单个工具的上下文类型，而不是整个工具集的上下文类型。
- `onToolExecutionEnd?` (`OnToolExecutionEndCallback`)：在工具的 execute 函数完成（或发生错误）之后立即调用的回调。`toolOutput` 字段是可辨识联合类型：`toolOutput.type` 为 `'tool-result'` 时，`output` 字段包含工具结果；`toolOutput.type` 为 `'tool-error'` 时，`error` 字段包含错误。如果在 `generate()` 或 `stream()` 中也指定了此回调，则两处回调都会调用（构造函数中的先调用）。
  - `ToolExecutionEndEvent`
    - `callId` (`string`)：本次生成调用的唯一标识符，用于关联事件。
    - `toolCall` (`TypedToolCall<TOOLS>`)：完整的工具调用对象，包含 toolName、toolCallId、input 和元数据。
    - `toolExecutionMs` (`number`)：工具执行的实际经历时间，单位为毫秒。
    - `messages` (`Array<ModelMessage>`)：为发起包含该工具调用的响应而发送给语言模型的消息。不包括系统提示词或包含该工具调用的助手响应。
    - `toolContext` (`InferToolContext<TOOLS[toolName]>`)：刚执行完毕的工具调用的工具专属上下文对象。类型缩窄为单个工具的上下文类型，而不是整个工具集的上下文类型。
    - `toolOutput` (`ToolOutput<TOOLS>`)：表示工具执行结果的可辨识联合类型。当 `type` 为 `'tool-result'` 时，`output` 字段包含工具返回值；当 `type` 为 `'tool-error'` 时，`error` 字段包含错误。
- `onStepEnd?` (`GenerateTextOnStepEndCallback`)：每个 Agent 步骤（LLM/工具调用）完成后调用的回调。如果在 `generate()` 或 `stream()` 中也指定了此回调，则两处回调都会调用（构造函数中的先调用）。
- `onStepError?` (`(event: GenerateTextStepErrorEvent) => Promise<void> | void`)：已启动的 Agent 步骤在产生步骤结果之前失败时调用的回调，即供应商调用抛出错误或拒绝，或者模型流在没有输出的情况下结束。此类步骤不会调用 `onStepEnd`。供应商的 `error` 数据块不会使步骤失败：步骤仍以 `onStepEnd` 和 `finishReason: 'error'` 结束。此事件包含失败步骤的 `onStepStart` 事件的全部属性，另有 `error`。在 `generate()` 中，中止和超时也通过此处结束步骤；在 `stream()` 中，则通过 `onAbort` 结束步骤。仅在构造函数中可用。
- `onWarning?` (`(options: { warnings: Warning[]; provider?: string; model?: string }) => void`)：接收 Agent 调用警告的回调，例如不支持的设置、已弃用的提示词部分或达到默认步骤限制。设置此回调后，警告不会发送至全局警告记录器（`AI_SDK_LOG_WARNINGS`）。仅在构造函数中可用。
- `onError?` (`(event: { error: unknown }) => Promise<void> | void`)：发生错误时调用的回调。对于 `stream()`，接收流的错误；对于 `generate()`，在错误被抛出之前接收它。中止和超时不报告。未设置时，`stream()` 将错误记录到控制台。仅在构造函数中可用。
- `onAbort?` (`(event: GenerateTextAbortEvent) => Promise<void> | void`)：`stream()` 中止或超时时调用的回调。接收中止前已完成的步骤及中止原因。`generate()` 不会调用它：中止或超时的 `generate()` 调用会拒绝，其步骤以 `onStepError` 结束。仅在构造函数中可用。
- `onStepFinish?` (`GenerateTextOnStepFinishCallback`)：已弃用。请改用 `onStepEnd`。只有未提供 `onStepEnd` 时才会使用此别名作为后备回调。
- `onEnd?` (`GenerateTextOnEndCallback`)：所有 Agent 步骤均已结束且响应完成时调用的回调。接收步骤结果、总用量、共享 `runtimeContext` 和 `toolsContext`。如果在 `generate()` 或 `stream()` 中也指定了此回调，则两处回调都会调用（构造函数中的先调用）。
- `onFinish?` (`GenerateTextOnEndCallback`)：已弃用的 `onEnd` 别名。
- `runtimeContext?` (`CONTEXT`)：用户定义的共享运行时上下文对象，传给 `prepareStep` 和生命周期回调。
- `toolsContext` (`InferToolSetContext<TOOLS>`)：以工具名称为键的按工具划分的上下文映射。至少一个工具定义了 `contextSchema` 时必填，没有工具需要上下文时不接受该参数。
- `telemetry?` (`TelemetryOptions`)：可选的遥测配置。
  - `TelemetryOptions`
    - `includeRuntimeContext?` (`{ [KEY in keyof CONTEXT]?: boolean }`)：应包含在遥测中的顶层运行时上下文属性。除非显式设为 `true`，否则排除运行时上下文属性。生命周期回调和返回结果仍会接收完整的 `runtimeContext`。
    - `includeToolsContext?` (`{ [TOOL_NAME in keyof InferToolSetContext<TOOLS>]?: { [KEY in keyof InferToolSetContext<TOOLS>[TOOL_NAME]]?: boolean } }`)：应包含在遥测中的顶层工具上下文属性，按工具配置。除非显式设为 `true`，否则排除工具上下文属性。生命周期回调和返回结果仍会接收完整的 `toolsContext`。
- `experimental_download?` (`DownloadFunction | undefined`)：实验性：用于获取工具或模型所需文件/URL 的自定义下载函数。默认情况下，如果模型不支持给定媒体类型的 URL，则下载文件。使用 `ai` 中的 `createDownload({ fetch, maxBytes })` 可在自定义 fetch 传输方式或大小限制的同时保留默认行为。针对不受信任的 URL，请参见[安全 URL 获取](/zh-doc-ai-sdk/docs/advanced/secure-url-fetching/#core-file-downloads)。
- `maxOutputTokens?` (`number`)：允许模型生成的 token 最大数量。
- `temperature?` (`number`)：采样温度，控制随机性。直接传给模型。
- `topP?` (`number`)：Top-p（核采样）参数。直接传给模型。
- `topK?` (`number`)：Top-k 采样参数。直接传给模型。
- `presencePenalty?` (`number`)：存在惩罚参数。直接传给模型。
- `frequencyPenalty?` (`number`)：频率惩罚参数。直接传给模型。
- `stopSequences?` (`string[]`)：用于停止模型输出的自定义 token 序列。直接传给模型。
- `seed?` (`number`)：用于确定性生成的随机种子（如果支持）。
- `maxRetries?` (`number`)：失败时重试的次数。默认值：2。
- `providerOptions?` (`ProviderOptions`)：额外的供应商专属配置。
- `headers?` (`Record<string, string | undefined>`)：随请求发送的额外 HTTP 请求头，仅适用于基于 HTTP 的供应商。
- `callOptionsSchema?` (`FlexibleSchema<CALL_OPTIONS>`)：用于自定义调用选项的可选 schema，这些选项可在调用 generate() 或 stream() 时传入。
- `prepareCall?` (`PrepareCallFunction`)：根据调用选项准备本次调用专属设置的可选函数。
- `id?` (`string`)：自定义 Agent 标识符。

## 属性 {#properties}

- `tools` (`Record<string, Tool>`)：此 Agent 配置的工具集合。只读。
- `id` (`string | undefined`)：Agent 标识符（如果在构造函数中提供）。
- `settings` (`Readonly<ToolLoopAgentSettings>`)：创建 Agent 时的设置，例如 `model`、`instructions` 和 `stopWhen`。只读。

## 方法 {#methods}

### `generate()` {#generate}

生成响应并按需触发工具调用，通过运行 Agent 循环返回最终结果。返回一个兑现为 `GenerateTextResult` 的 Promise。

```ts
const result = await agent.generate({
  prompt: 'What is the weather like?',
});
```

- `prompt` (`string | Array<ModelMessage>`)：文本提示词或消息数组。
- `messages` (`Array<ModelMessage>`)：作为模型消息列表的完整对话历史。
- `abortSignal?` (`AbortSignal`)：可选的中止信号，可用于取消调用。
- `timeout?` (`number | { totalMs?: number; stepMs?: number; firstChunkMs?: number; chunkMs?: number }`)：超时，单位为毫秒。可以是数字，也可以是包含 totalMs、stepMs、firstChunkMs 和/或 chunkMs 属性的对象。stepMs 限制每个完整步骤的时长，包括模型生成、重试及本地工具执行。firstChunkMs 和 chunkMs 对 generate() 没有效果；它们仅适用于流式传输，并由 stream() 强制执行。可与 abortSignal 一起使用。
- `experimental_sandbox?` (`Experimental_SandboxSession`)：传递给 `prepareStep`、工具描述函数和工具执行的实验性沙箱环境。工具可通过其描述函数选项和执行选项访问它。
- `experimental_steering?` (`Experimental_Steering`)：使用 `experimental_createSteering()` 创建的实验性引导对象。通过 `steering.steer()` 发送的消息会在下一步骤的边界处（当前步骤及其工具调用完成之后）作为用户消息加入。向 `steer()` 传入 `{ interrupt: true }` 可取消尚未产生任何输出的模型调用，并在同一步骤中携带该消息重新调用模型。通过 `steering.queue()` 发送的消息等待模型完成当前任务，每个任务添加一条。除非满足停止条件，否则等待中的消息会让循环再执行一个步骤。`steer()` 和 `queue()` 兑现为 `{ type: 'delivered', id, message, stepNumber }` 或 `{ type: 'not-delivered', id, message, reason }`。参阅[引导](/zh-doc-ai-sdk/docs/agents/loop-control/#steering)。
- `options?` (`CALL_OPTIONS`)：当 Agent 配置了 callOptionsSchema 时的自定义调用选项。
- `onStart?` (`GenerateTextOnStartCallback`)：Agent 操作开始时、发起任何 LLM 调用之前调用的回调。如果构造函数中也指定了此回调，则两处回调都会调用（构造函数中的先调用）。
- `onStepStart?` (`GenerateTextOnStepStartCallback`)：步骤开始时、调用供应商前调用的回调。如果构造函数中也指定了此回调，则两处回调都会调用（构造函数中的先调用）。
- `onToolExecutionStart?` (`OnToolExecutionStartCallback`)：在工具 execute 函数运行之前立即调用的回调。如果构造函数中也指定了此回调，则两处回调都会调用（构造函数中的先调用）。
- `onToolExecutionEnd?` (`OnToolExecutionEndCallback`)：在工具 execute 函数完成（或出错）之后立即调用的回调。如果构造函数中也指定了此回调，则两处回调都会调用（构造函数中的先调用）。
- `onStepEnd?` (`GenerateTextOnStepEndCallback`)：每个 Agent 步骤（LLM/工具调用）完成后调用的回调。如果构造函数中也指定了此回调，则两处回调都会调用（先调用构造函数中的回调，再调用此回调）。
- `onStepFinish?` (`GenerateTextOnStepFinishCallback`)：已弃用。请改用 `onStepEnd`。只有未提供 `onStepEnd` 时才会使用此别名作为后备回调。
- `onEnd?` (`GenerateTextOnEndCallback`)：所有 Agent 步骤均已结束且响应完成时调用的回调。如果构造函数中也指定了此回调，则两处回调都会调用（先调用构造函数中的回调，再调用此回调）。
- `onFinish?` (`GenerateTextOnEndCallback`)：已弃用的 `onEnd` 别名。

#### 返回值 {#returns}

`generate()` 方法返回 `GenerateTextResult` 对象（详情参见 [`generateText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/#returns)）。

### `stream()` {#stream}

流式传输 Agent 的响应，在推理和工具调用发生时实时输出相应内容。返回 `StreamTextResult`。

```ts
const stream = agent.stream({
  prompt: 'Tell me a story about a robot.',
});

for await (const chunk of stream.textStream) {
  console.log(chunk);
}
```

- `prompt` (`string | Array<ModelMessage>`)：文本提示词或消息数组。
- `messages` (`Array<ModelMessage>`)：作为模型消息列表的完整对话历史。
- `abortSignal?` (`AbortSignal`)：可选的中止信号，可用于取消调用。
- `timeout?` (`number | { totalMs?: number; stepMs?: number; firstChunkMs?: number; chunkMs?: number }`)：超时，单位为毫秒。可以是数字，也可以是包含 totalMs、stepMs、firstChunkMs 和/或 chunkMs 属性的对象。stepMs 限制每个完整步骤的时长，包括模型生成、重试及本地工具执行。firstChunkMs 限制每个模型调用步骤等待首个有内容输出的时间。chunkMs 从首个有意义的模型输出开始，限制后续有意义的模型输出块之间的间隔。模型响应完成时，两个输出计时器均停止，并在每次重试或之后的模型调用时重新启动；它们不包含重试退避和本地工具执行。工具结果（包括初步结果）不会重置计时器。供应商执行的工具仍属于模型响应范围。可与 abortSignal 一起使用。
- `experimental_sandbox?` (`Experimental_SandboxSession`)：传递给 `prepareStep`、工具描述函数和工具执行的实验性沙箱环境。工具可通过其描述函数选项和执行选项访问它。
- `experimental_steering?` (`Experimental_Steering`)：使用 `experimental_createSteering()` 创建的实验性引导对象。通过 `steering.steer()` 发送的消息会在下一步骤的边界处（当前步骤及其工具调用完成之后）作为用户消息加入。向 `steer()` 传入 `{ interrupt: true }` 可取消尚未产生任何输出的模型调用，并在同一步骤中携带该消息重新调用模型。通过 `steering.queue()` 发送的消息等待模型完成当前任务，每个任务添加一条。除非满足停止条件，否则等待中的消息会让循环再执行一个步骤。`steer()` 和 `queue()` 兑现为 `{ type: 'delivered', id, message, stepNumber }` 或 `{ type: 'not-delivered', id, message, reason }`。参阅[引导](/zh-doc-ai-sdk/docs/agents/loop-control/#steering)。
- `options?` (`CALL_OPTIONS`)：当 Agent 配置了 callOptionsSchema 时的自定义调用选项。
- `experimental_transform?` (`StreamTextTransform | Array<StreamTextTransform>`)：可选的流转换操作。按照提供的顺序应用，且必须保持流结构。详情参见 `streamText` 文档。
- `onStart?` (`GenerateTextOnStartCallback`)：Agent 操作开始时、发起任何 LLM 调用之前调用的回调。如果构造函数中也指定了此回调，则两处回调都会调用（构造函数中的先调用）。
- `onStepStart?` (`GenerateTextOnStepStartCallback`)：步骤开始时、调用供应商前调用的回调。如果构造函数中也指定了此回调，则两处回调都会调用（构造函数中的先调用）。
- `onToolExecutionStart?` (`OnToolExecutionStartCallback`)：在工具 execute 函数运行之前立即调用的回调。如果构造函数中也指定了此回调，则两处回调都会调用（构造函数中的先调用）。
- `onToolExecutionEnd?` (`OnToolExecutionEndCallback`)：在工具 execute 函数完成（或出错）之后立即调用的回调。如果构造函数中也指定了此回调，则两处回调都会调用（构造函数中的先调用）。
- `onStepEnd?` (`GenerateTextOnStepEndCallback`)：每个 Agent 步骤（LLM/工具调用）完成后调用的回调。如果构造函数中也指定了此回调，则两处回调都会调用（先调用构造函数中的回调，再调用此回调）。
- `onStepFinish?` (`GenerateTextOnStepFinishCallback`)：已弃用。请改用 `onStepEnd`。只有未提供 `onStepEnd` 时才会使用此别名作为后备回调。
- `onEnd?` (`GenerateTextOnEndCallback`)：所有 Agent 步骤均已结束且响应完成时调用的回调。如果构造函数中也指定了此回调，则两处回调都会调用（先调用构造函数中的回调，再调用此回调）。
- `onFinish?` (`GenerateTextOnEndCallback`)：已弃用的 `onEnd` 别名。

#### 返回值 {#returns-1}

`stream()` 方法返回 `StreamTextResult` 对象（详情参见 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/#returns)）。

## 类型 {#types}

### `ActiveTools` {#activetools}

```ts
type ActiveTools<TOOLS extends ToolSet> =
  | ReadonlyArray<keyof TOOLS & string>
  | undefined;
```

将 Agent 步骤限制为列出的工具名称。`undefined` 表示不应用工具限制。

### `InferAgentUIMessage` {#inferagentuimessage}

推断给定 Agent 实例的 UI 消息类型。对于类型安全的 UI 和消息交换很有用。

#### 基本示例 {#basic-example}

```ts
import { ToolLoopAgent, InferAgentUIMessage } from 'ai';

const weatherAgent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: { weather: weatherTool },
});

type WeatherAgentUIMessage = InferAgentUIMessage<typeof weatherAgent>;
```

#### 带有消息元数据的示例 {#example-with-message-metadata}

可以提供第二个类型参数来定制每条消息的元数据。这对于跟踪 Agent 返回的丰富元数据（例如 createdAt、token、完成原因等）很有帮助。

```ts
import { ToolLoopAgent, InferAgentUIMessage } from 'ai';
import { z } from 'zod';

// Example schema for message metadata
const exampleMetadataSchema = z.object({
  createdAt: z.number().optional(),
  model: z.string().optional(),
  totalTokens: z.number().optional(),
  finishReason: z.string().optional(),
});
type ExampleMetadata = z.infer<typeof exampleMetadataSchema>;

// Define agent as usual
const metadataAgent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  // ...other options
});

// Type-safe UI message type with custom metadata
type MetadataAgentUIMessage = InferAgentUIMessage<
  typeof metadataAgent,
  ExampleMetadata
>;
```

## 示例 {#examples}

### 带工具的基本 Agent {#basic-agent-with-tools}

```ts
import { ToolLoopAgent, isStepCount } from 'ai';
import { weatherTool, calculatorTool } from './tools';

const assistant = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: 'You are a helpful assistant.',
  tools: {
    weather: weatherTool,
    calculator: calculatorTool,
  },
  stopWhen: isStepCount(3),
});

const result = await assistant.generate({
  prompt: 'What is the weather in NYC and what is 100 * 25?',
});

console.log(result.text);
console.log(result.steps); // Array of all steps taken by the agent
```

### 流式传输 Agent 响应 {#streaming-agent-response}

```ts
const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: 'You are a creative storyteller.',
});

const stream = agent.stream({
  prompt: 'Tell me a short story about a time traveler.',
});

for await (const chunk of stream.textStream) {
  process.stdout.write(chunk);
}
```

### 带输出解析的 Agent {#agent-with-output-parsing}

```ts
import { z } from 'zod';

const analysisAgent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  output: {
    schema: z.object({
      sentiment: z.enum(['positive', 'negative', 'neutral']),
      score: z.number(),
      summary: z.string(),
    }),
  },
});

const result = await analysisAgent.generate({
  prompt: 'Analyze this review: "The product exceeded my expectations!"',
});

console.log(result.output);
// Typed as { sentiment: 'positive' | 'negative' | 'neutral', score: number, summary: string }
```

### 示例：经批准的工具执行 {#example-approved-tool-execution}

```ts
import { ToolLoopAgent, ModelMessage, ToolApprovalResponse, tool } from 'ai';
import { z } from 'zod';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  instructions: 'You are an agent with access to a weather API.',
  tools: {
    weather: tool({
      description: 'Get the weather in a location',
      inputSchema: z.object({
        location: z.string(),
      }),
      execute: async ({ location }) => ({
        location,
        temperature: 72,
      }),
    }),
  },
  toolApproval: {
    weather: 'user-approval',
  },
});

const messages: ModelMessage[] = [
  { role: 'user', content: 'Is it raining in Paris today?' },
];

const result = await agent.generate({ messages });
const approvals: ToolApprovalResponse[] = [];

for (const part of result.content) {
  if (part.type === 'tool-approval-request') {
    approvals.push({
      type: 'tool-approval-response',
      approvalId: part.approvalId,
      approved: true,
    });
  }
}

messages.push(...result.responseMessages);
messages.push({ role: 'tool', content: approvals });

const approvedResult = await agent.generate({ messages });
console.log(approvedResult.text);
```

## 延伸阅读 {#ai-sdk-read-more}

- [createAgentUIStreamResponse](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-agent-ui-stream-response/)：createAgentUIStreamResponse 工具函数的 API 参考。
- [pipeAgentUIStreamToResponse](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/pipe-agent-ui-stream-to-response/)：pipeAgentUIStreamToResponse 的 API 参考。
- [experimental_startBatch](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/start-batch/)：experimental_startBatch 的 API 参考。
- [tool](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool/)：用于工具类型推断的辅助函数。
