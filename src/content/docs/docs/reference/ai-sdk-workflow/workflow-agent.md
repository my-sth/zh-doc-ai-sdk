---
title: "WorkflowAgent"
slug: "docs/reference/ai-sdk-workflow/workflow-agent"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-workflow/workflow-agent"
sourceHash: "54e0115372efecb369a03bece1ad0e5f54a6a06c193831701fd86386ed2da41a"
---

创建用于工作流内部的持久、可恢复 AI Agent。`WorkflowAgent` 负责 Agent 循环、跨工作流步骤边界的工具 schema 序列化及内置工具审批流程。

与 `ai` 包中的 [`ToolLoopAgent`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool-loop-agent/) 不同，`WorkflowAgent` 旨在经受进程重启，暂停以等待人工审批，并与 Workflow DevKit 的步骤机制集成。

`WorkflowAgent` 不实现 `Agent` 接口，其选项、回调和结果均不同于 `ToolLoopAgent`。完整列表参见[与 ToolLoopAgent 的区别](/zh-doc-ai-sdk/docs/agents/workflow-agent/#differences-from-toolloopagent)。

`WorkflowAgent` 支持用于共享 Agent 状态的 `runtimeContext` 和用于逐工具上下文的 `toolsContext`。由于这些值可跨工作流及步骤边界，应保持为可序列化的持久数据。与 `ToolLoopAgent` 不同，不要在上下文中放入函数、类实例、symbol、数据库客户端或 SDK 客户端；请传递标识符或配置，并在步骤函数内部重新创建不可序列化资源。

```ts
import { WorkflowAgent } from '@ai-sdk/workflow';
import { tool } from 'ai';
import { z } from 'zod';

const agent = new WorkflowAgent({
  model: 'anthropic/claude-sonnet-5.5',
  instructions: 'You are a helpful assistant.',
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
});

const result = await agent.stream({
  messages: [
    {
      role: 'user',
      content: [{ type: 'text', text: 'What is the weather in NYC?' }],
    },
  ],
});

console.log(result.messages);
```

要了解 `WorkflowAgent` 的实际使用，请查看[这些示例](#examples)。

## 导入 {#import}

```
import { WorkflowAgent } from "@ai-sdk/workflow"
```

## 构造函数 {#constructor}

### 参数 {#parameters}

- `id?` (`string`): Agent 的 ID。
- `model` (`WorkflowAgentModel`): 要使用的语言模型。可以是与 Vercel AI Gateway 兼容的字符串（例如 'anthropic/claude-sonnet-5.5'）、供应商实例（例如 `openai('gpt-6-astra')`），或带有 `'use step'` 标记、返回模型的步骤函数。模型会传递给持久模型步骤，因此模型实例必须可由工作流运行时序列化。`wrapLanguageModel()` 返回的模型不可序列化；应改为在步骤函数中创建它们，该函数会在每个模型步骤中运行。参见[模型解析](/zh-doc-ai-sdk/docs/agents/workflow-agent/#model-resolution)。
- `instructions?` (`Instructions`): Agent 指令，用作系统提示词。使用 SystemModelMessage 形式时支持供应商专属选项（如缓存）。
- `tools?` (`Record<string, Tool>`): Agent 可以调用的工具集合。键是工具名称。工具跨工作流步骤边界序列化为 JSON Schema，并在运行时使用 Ajv 验证。
- `toolChoice?` (`ToolChoice`): 工具调用选择策略。选项：'auto'、'none'、'required' 或 `{ type: 'tool', toolName: string }`。默认值：'auto'。
- `stopWhen?` (`StopCondition | StopCondition[]`): Agent 循环的默认停止条件。省略时，generate 默认最多 20 步，而 stream 没有最大步数限制。使用 `isStepCount()` 限制执行。每次调用的值覆盖此默认值。
- `toolCallConcurrency?` (`number`): 一个步骤内同时执行的本地工具调用的最大数量，包括已批准的调用。必须是正整数。设为 1 可按模型顺序串行执行。新调用默认并发无限制，从历史中恢复的审批默认并发为 16。可由 prepareCall 更改；显式的 generate/stream 调用选项优先。供应商执行的工具不受影响。最终工具消息包含超过 1,000 个审批响应的续接会在工具或模型执行前被拒绝，不受此设置影响。
- `includeMessagesInToolExecution?` (`boolean`): 工具执行选项中是否以 `messages` 接收对话。默认为 true。更改浅冻结数组之前请先复制。当工具的 execute 函数是工作流步骤时，其参数作为步骤输入存储，因此每次工具调用都会重复存储对话。如果工具不读取 `messages`，可设为 false；此时工具收到空数组。每次调用的值覆盖此默认值。
- `activeTools?` (`ActiveTools<TTools>`): 默认活动工具集合。限制模型可调用哪些工具，同时不改变工具调用和结果类型。每次 stream 的值覆盖此默认值。
- `toolOrder?` (`ToolOrder<TTools>`): 控制向供应商发送工具的顺序。列表可以只包含部分工具。未列入 `toolOrder` 的工具按字母顺序排列在已列出工具之后。工具名称限定为工具集中的字符串键。
- `output?` (`OutputSpecification`): 默认结构化输出规范。每次 stream 的值覆盖此默认值。
- `repairToolCall?` (`ToolCallRepairFunction`): 修复解析失败的工具调用的默认函数。在工作流中使用时，为该函数标记 'use step'。每次 stream 的值覆盖此默认值。
- `experimental_refineToolInput?` (`ToolInputRefinement<TTools>`): 可选的工具名称到细化已解析工具输入的函数的映射。每个函数接收对应工具的类型化输入，并必须返回相同输入类型结构。细化后的输入用于 `generate()` 和 `stream()` 的工具执行、输出部分、生命周期回调及遥测。每次 stream 的值覆盖此默认值。
- `experimental_download?` (`DownloadFunction`): URL 的默认自定义下载函数。在工作流中使用时，为该函数标记 'use step'，并在步骤内创建 fetch 传输方式，而不是将其跨工作流边界传递。每次 stream 的值覆盖此默认值。对于不可信 URL，参见[安全 URL 获取](/zh-doc-ai-sdk/docs/advanced/secure-url-fetching/#core-file-downloads)。
- `experimental_sandbox?` (`Experimental_SandboxSession`): 默认沙箱会话，以 `experimental_sandbox` 形式传递给工具描述和执行，并暴露给 `prepareStep`。每次 stream 的值覆盖此默认值。
- `toolApproval?` (`ToolApprovalConfiguration<TTools, TRuntimeContext>`): 工具调用的默认审批配置。传入 `GenericToolApprovalFunction` 可在一个回调中通过 `toolCall`、`tools`、`toolsContext`、`messages` 和 `runtimeContext` 处理所有工具调用；也可传入逐工具配置对象，其中每个键可对应状态（`'not-applicable'`、`'approved'`、`'denied'` 或 `'user-approval'`）、对象形式如 `{ type: 'denied', reason: 'blocked by policy' }`，或接收工具输入及 `toolCallId`、`messages`、`toolContext` 和 `runtimeContext` 选项的 `SingleToolApprovalFunction`。此配置优先于工具的 `needsApproval` 默认值。配置中的函数在工作流上下文、持久模型步骤之外运行，绝不会跨步骤边界传递。每次 stream 的值覆盖此默认值。
- `experimental_toolApprovalSecret?` (`WorkflowToolApprovalSecret`): 可安全用于工作流的环境变量引用，其中保存用于对工具审批请求进行 HMAC 签名，并在执行工具前验证已批准消息历史的密钥。仅环境变量名称跨工作流边界传递；密钥在签名和验证步骤内部读取。每次 stream 的值覆盖此默认值。
- `prepareStep?` (`PrepareStepCallback`): Agent 循环每个步骤前调用的回调。用于修改设置、管理上下文、动态注入消息，或覆盖当前步骤的 `experimental_sandbox`。接收步骤编号、先前步骤、消息、上下文和沙箱。
- `prepareCall?` (`PrepareCallCallback`): Agent 循环开始前调用一次的回调。用于根据运行时上下文转换模型、指令、工具配置或其他设置。无法覆盖 `tools`（为保证类型安全，在构造时绑定）。
- `runtimeContext?` (`Context`): 每次 stream 调用的默认共享运行时上下文。贯穿 `prepareStep`、生命周期回调和步骤结果。每次 stream 的值覆盖此默认值。在工作流中使用时必须可序列化。
- `toolsContext?` (`InferToolSetContext<TTools>`): 每次 stream 调用的默认逐工具上下文映射。每个工具仅以 `context` 接收自身通过验证的条目。每次 stream 的值覆盖此默认值。在工作流中使用时必须可序列化。
- `telemetry?` (`TelemetryOptions`): 遥测配置，支持启用/禁用遥测、设置函数 ID 及记录输入/输出。
- `onStart?` (`WorkflowAgentOnStartCallback`): Agent 开始流式传输时、任何 LLM 调用之前调用的回调。接收模型、消息、运行时上下文和工具上下文。如果 `stream()` 也指定此回调，则两个回调都触发（先构造函数中的回调）。构造函数中同时提供二者时，优先于 `experimental_onStart`。
  - `GenerateTextStartEvent`
    - `model` (`WorkflowAgentModel`): 用于生成的模型。
    - `messages` (`Array<ModelMessage>`): 发送给模型的消息。
    - `runtimeContext` (`Context`): Agent 循环的共享运行时上下文。
    - `toolsContext` (`InferToolSetContext<Tools>`): Agent 循环的逐工具上下文映射。
- `experimental_onStart?` (`WorkflowAgentOnStartCallback`): `onStart` 的已弃用别名。仅在构造函数未提供 `onStart` 时使用。
- `onStepStart?` (`WorkflowAgentOnStepStartCallback`): 每个步骤（LLM 调用）开始前调用的回调。接收步骤编号、模型、消息、先前步骤、运行时上下文和工具上下文。如果 `stream()` 也指定此回调，则两个回调都触发（先构造函数中的回调）。构造函数中同时提供二者时，优先于 `experimental_onStepStart`。
  - `GenerateTextStepStartEvent`
    - `model` (`WorkflowAgentModel`): 当前步骤使用的模型。
    - `messages` (`Array<ModelMessage>`): 将为此步骤发送给模型的消息。
    - `steps` (`ReadonlyArray<StepResult>`): 此前所有已完成步骤的结果。
    - `runtimeContext` (`Context`): 当前步骤的共享运行时上下文。
    - `toolsContext` (`InferToolSetContext<Tools>`): 当前步骤的逐工具上下文映射。
- `experimental_onStepStart?` (`WorkflowAgentOnStepStartCallback`): `onStepStart` 的已弃用别名。仅在构造函数未提供 `onStepStart` 时使用。
- `onToolExecutionStart?` (`WorkflowAgentOnToolExecutionStartCallback`): 工具的 execute 函数运行之前立即调用的回调。如果 `stream()` 也指定此回调，则两个回调都触发（先构造函数中的回调）。实验性功能（补丁版本中可能不兼容）。
  - `WorkflowAgentToolExecutionStartEvent`
    - `toolCall` (`{ type: "tool-call"; toolCallId: string; toolName: string; input: unknown }`): 正在执行的工具调用。对于具体的工具集合，工具名称和输入彼此关联。
    - `stepNumber` (`number`): 当前步骤编号，从零开始。
    - `messages` (`Array<ModelMessage>`): 发送给语言模型以发起包含该工具调用的响应的消息。
    - `toolContext` (`InferToolContext<TOOLS[NAME]> | undefined`): 经过验证的工具调用上下文。对于具体的工具集合，事件联合类型的每个成员都将其与相应工具名称配对。
- `onToolExecutionEnd?` (`WorkflowAgentOnToolExecutionEndCallback`): 工具的 execute 函数完成或出错后立即调用的回调。检查 `success` 判断 `output` 或 `error` 是否可用。如果 `stream()` 也指定此回调，则两个回调都触发（先构造函数中的回调）。实验性功能（补丁版本中可能不兼容）。
  - `WorkflowAgentToolExecutionEndEvent`
    - `toolCall` (`{ type: "tool-call"; toolCallId: string; toolName: string; input: unknown }`): 已执行的工具调用。对于具体的工具集合，工具名称和输入彼此关联。
    - `stepNumber` (`number`): 当前步骤编号，从零开始。
    - `durationMs` (`number`): 工具执行时间，以毫秒为单位。Workflow Agent 使用 `durationMs`；AI SDK Core 生成回调使用 `toolExecutionMs`。
    - `messages` (`Array<ModelMessage>`): 发送给语言模型以发起包含该工具调用的响应的消息。
    - `toolContext` (`InferToolContext<TOOLS[NAME]> | undefined`): 经过验证的工具调用上下文。对于具体的工具集合，事件联合类型的每个成员都将其与相应工具名称配对。
    - `success` (`boolean`): 工具执行是否成功。用于区分输出事件和错误事件的类型变体。
    - `output?` (`InferToolOutput<TOOLS[NAME]>`): 工具输出。当 `success` 为 `true` 时可用，并与配置的工具关联。
    - `error?` (`unknown`): 工具执行错误。当 `success` 为 `false` 时可用。
- `onStepEnd?` (`WorkflowAgentOnStepEndCallback`): 每个 Agent 步骤完成后调用的回调。如果 `stream()` 也指定此回调，则两个回调都触发（先构造函数中的回调）。
- `onStepFinish?` (`WorkflowAgentOnStepFinishCallback`): 已弃用。请改用 `onStepEnd`。只有未提供 `onStepEnd` 时才会使用此别名作为后备回调。
- `onEnd?` (`WorkflowAgentOnEndCallback`): 所有 Agent 步骤结束且响应完成时调用的回调。接收步骤、消息、文本、结束原因、总用量和上下文。如果 `stream()` 也指定此回调，则两个回调都触发（先构造函数中的回调）。
- `onError?` (`WorkflowAgentOnErrorCallback`): 发生错误时调用的回调。中止不会报告。如果 `generate()` 或 `stream()` 也指定此回调，则两个回调都触发（先构造函数中的回调）。忽略回调抛出的错误。
- `onAbort?` (`WorkflowAgentOnAbortCallback`): 操作中止时调用的回调。接收此前所有已完成的步骤。如果 `generate()` 或 `stream()` 也指定此回调，则两个回调都触发（先构造函数中的回调）。忽略回调抛出的错误。
- `maxOutputTokens?` (`number`): 允许模型生成的 token 最大数量。
- `temperature?` (`number`): 采样温度，控制随机性。
- `topP?` (`number`): Top-p（核采样）参数。
- `topK?` (`number`): Top-k 采样参数。
- `presencePenalty?` (`number`): 存在惩罚参数。
- `frequencyPenalty?` (`number`): 频率惩罚参数。
- `stopSequences?` (`string[]`): 用于停止模型输出的自定义 token 序列。
- `seed?` (`number`): 用于确定性生成的随机种子（如果支持）。
- `maxRetries?` (`number`): 可重试的模型调用失败的重试次数。设为 0 可禁用重试。遵守 Retry-After 响应标头，并且不会与持久工作流步骤重试叠加。默认值：2。
- `headers?` (`Record<string, string | undefined>`): 随请求发送的额外 HTTP 请求头，仅适用于基于 HTTP 的供应商。
- `providerOptions?` (`ProviderOptions`): 额外的供应商专属配置。
- `reasoning?` (`LanguageModelV4CallOptions['reasoning']`): 模型的推理强度。控制模型在生成响应前进行推理的程度。
- `abortSignal?` (`AbortSignal`): 此 Agent 每次调用的默认中止信号。传给 `generate()` 或 `stream()` 的 `abortSignal` 会覆盖它。
- `allowSystemInMessages?` (`boolean`): 是否允许在 `prompt` 或 `messages` 字段中包含系统消息。为 `false` 时，会拒绝 `prompt` 或 `messages` 中的系统消息，且必须通过 `instructions` 提供它们。默认值：false。

## 属性 {#properties}

- `id` (`string | undefined`): Agent 的 ID，用于遥测标识。只读。
- `tools` (`Record<string, Tool>`): 此 Agent 配置的工具集合。只读。

## 方法 {#methods}

### `generate()` {#generate}

使用模型的非流式 `doGenerate()` 方法运行持久 Agent 循环。模型调用和工具执行使用与 `stream()` 相同的编排方式。

```ts
const result = await agent.generate({ prompt: 'Summarize the findings.' });
console.log(result.text);
console.log(result.usage);
```

接受 `WorkflowAgentGenerateOptions`，与 `stream()` 共享 prompt/messages、指令、生成设置、工具和运行时上下文、准备、停止、输出及生命周期选项。它不接受 `writable`、`includeRawChunks`、`sendFinish` 或 `preventClose`。未配置停止条件时，生成最多执行 20 个步骤后停止。`stream()` 保留原有的默认无限制行为。

`include` 选项接受 `requestBody`、`responseBody` 和 `requestMessages` 布尔值，默认均为 `false`。仅在需要额外请求/响应数据时启用它们。模型提供响应 ID、时间戳、模型 ID、标头及供应商元数据时会保留这些信息。

#### 返回值 {#returns}

返回 `Promise<WorkflowAgentGenerateResult>`，遵循 Core 的 [`GenerateTextResult`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/#returns) 语义：

- `text`、`finishReason`、`rawFinishReason` 和 `finalStep` 描述最后一个步骤。
- `content`、`files`、`sources`、`warnings`、工具调用和工具结果覆盖所有步骤。
- `usage` 和 `totalUsage` 汇总所有步骤，同时保留 token 详细信息和未知计数。
- `responseMessages` 包含生成的消息，即使 `prepareStep` 替换了输入历史记录也是如此。
- `output` 默认是文本，或遵循构造函数/每次调用的输出规范。当输出不可用时（例如最终响应为 `tool-calls`），读取它会抛出 `NoOutputGeneratedError`。

在工作流中，`timeout` 限制模型调用，包括重试及挂起后的派发。它不会取消工具正在等待的 Hook。使用 Workflow 运行时的 `run.cancel()` 停止已挂起的运行。参见[截止期限、取消和重放](/zh-doc-ai-sdk/docs/agents/workflow-agent/#deadlines-cancellation-and-replay)。

生成失败时 Promise 会 reject。结束回调在完整输出解析之前运行，因此解析失败可能在 `onEnd` 已经运行之后导致 reject。既有的 Workflow 回调结构和准备选项优先级仍然适用；并非全部与 Core 的回调 API 相同。

在工作流代码内使用结果 API，并通过 `run.returnValue` 返回选定的可序列化字段（例如 `text` 和 `usage`）。不支持返回整个结果类。目前性能数据衡量模型响应，尚不报告完整工具和步骤的耗时。

即使无需 writable，审批请求也会出现在 `content` 和 `responseMessages` 中。若要继续，请将 `responseMessages` 追加到原历史记录，并添加一个包含用户 `tool-approval-response` 的工具消息。保留请求签名和工具调用输入；续接时使用同一 `experimental_toolApprovalSecret` 环境变量引用。本地审批在执行前验证，供应商执行的审批响应则转发给供应商。参见[无需流传输的审批往返流程](/zh-doc-ai-sdk/docs/agents/workflow-agent/#approval-round-trips-without-streaming)。

### `stream()` {#stream}

运行 Agent 循环，流式传输响应并按需执行工具调用。返回解析为 `WorkflowAgentStreamResult` 的 Promise。

```ts
const result = await agent.stream({
  messages: [{ role: 'user', content: [{ type: 'text', text: 'Hello' }] }],
});
```

除了表中的选项之外，`stream()` 还接受构造函数的生成设置（`maxOutputTokens`、`temperature`、`topP`、`topK`、`presencePenalty`、`frequencyPenalty`、`stopSequences`、`seed`、`reasoning`、`maxRetries`、`headers`、`providerOptions`）以及 `abortSignal`。传入 `stream()` 的值会覆盖构造函数的值。

- `prompt` (`string | Array<ModelMessage>`): 提示词字符串或消息列表。可以使用 `prompt` 或 `messages`，但不能同时使用两者。
- `messages` (`Array<ModelMessage>`): 要处理的对话消息。可以使用 `prompt` 或 `messages`，但不能同时使用两者。
- `writable?` (`WritableStream<ModelCallStreamPart>`): 实时接收原始模型流部分的可写流。使用 `createModelCallToUIChunkTransform()` 在响应边界将其转换为 UI 消息块。
- `instructions?` (`Instructions`): 覆盖此次调用的 Agent 指令。
- `system?` (`string`): 已弃用。请改用 `instructions`。
- `stopWhen?` (`StopCondition | StopCondition[]`): 结束 Agent 循环的条件。省略且未配置构造函数级条件时，WorkflowAgent 不限制最大步数，直到自然结束。使用 `isStepCount()` 限制执行。
- `toolChoice?` (`ToolChoice`): 覆盖此次调用的工具选择策略。默认值：'auto'。
- `toolCallConcurrency?` (`number`): 覆盖此次调用的本地工具调用并发限制。必须是正整数。设为 1 可按模型顺序串行执行，包括已批准的调用。优先于构造函数和 prepareCall。未配置限制时，从历史中恢复的审批同时最多执行 16 个。超过 1,000 个审批响应的续接会被拒绝，不受此设置影响。
- `includeMessagesInToolExecution?` (`boolean`): 此次调用中工具的执行选项是否以 `messages` 接收对话。更改浅冻结数组之前请先复制。设为 false 则传递空数组。覆盖构造函数中的值。
- `activeTools?` (`ActiveTools<TTools>`): 限制此次调用中可用的工具子集，不改变工具调用和结果类型。
- `toolOrder?` (`ToolOrder<TTools>`): 控制向供应商发送工具的顺序。列表可以只包含部分工具。未列入 `toolOrder` 的工具按字母顺序排列在已列出工具之后。工具名称限定为工具集中的字符串键。
- `output?` (`OutputSpecification`): 结构化输出规范。类型化对象使用 `Output.object({ schema })`，文本使用 `Output.text()`。
- `timeout?` (`WorkflowAgentTimeoutConfiguration`): 模型调用的超时。数值或对象形式的 `totalMs` 表示整个运行的单一截止期限，以毫秒为单位。在工作流内部，派发和重试时检查绝对截止时间，并在挂起后仍有效。`stepMs` 限制每次模型调用。`firstChunkMs` 限制每次模型调用等待首个输出的时间，`chunkMs` 限制两次输出之间的等待时间。超时不会取消正在等待 Workflow Hook 的工具；使用 run.cancel() 停止挂起的运行。
- `sendFinish?` (`boolean`): 流式传输完成时，是否向可写流发送 'finish' 数据块。默认值：true。
- `preventClose?` (`boolean`): 流式传输完成后，是否阻止可写流关闭。默认值：false。
- `includeRawChunks?` (`boolean`): 在流中包含来自供应商的原始未处理数据块。默认值：false。
- `repairToolCall?` (`ToolCallRepairFunction`): 无法解析工具调用时尝试自动恢复的回调。在工作流中使用时，为该函数标记 'use step'。
- `experimental_refineToolInput?` (`ToolInputRefinement<TTools>`): 可选的工具名称到细化已解析工具输入的函数的映射。每个函数接收对应工具的类型化输入，并必须返回相同输入类型结构。细化后的输入用于 `generate()` 和 `stream()` 的工具执行、输出部分、生命周期回调和遥测。覆盖构造函数的默认值。
- `experimental_download?` (`DownloadFunction`): 用于获取文件/URL 的自定义下载函数。在工作流中使用时，为该函数标记 'use step'。对于不可信 URL，参见[安全 URL 获取](/zh-doc-ai-sdk/docs/advanced/secure-url-fetching/#core-file-downloads)。
- `experimental_sandbox?` (`Experimental_SandboxSession`): 以 `experimental_sandbox` 形式传递给工具描述和执行、并暴露给 `prepareStep` 的沙箱会话。覆盖构造函数的默认值。
- `toolApproval?` (`ToolApprovalConfiguration<TTools, TRuntimeContext>`): 工具调用的审批配置。传入 `GenericToolApprovalFunction` 可在一个回调中通过 `toolCall`、`tools`、`toolsContext`、`messages` 和 `runtimeContext` 处理所有工具调用；也可传入逐工具配置对象，每个键可对应状态（`'not-applicable'`、`'approved'`、`'denied'` 或 `'user-approval'`）、对象形式如 `{ type: 'denied', reason: 'blocked by policy' }`，或接收工具输入及 `toolCallId`、`messages`、`toolContext` 和 `runtimeContext` 选项的 `SingleToolApprovalFunction`。此配置优先于工具的 `needsApproval` 默认值。配置中的函数运行在工作流上下文中、持久模型步骤之外，绝不会跨步骤边界传递。覆盖构造函数的默认值。
- `experimental_toolApprovalSecret?` (`WorkflowToolApprovalSecret`): 可安全用于工作流的环境变量引用，其中保存用于对工具审批请求进行 HMAC 签名，并在工具执行前验证已批准消息历史的密钥。仅环境变量名称跨工作流边界；密钥在签名和验证步骤内读取。覆盖构造函数的默认值。
- `telemetry?` (`TelemetryOptions`): 此次调用的遥测配置。
- `runtimeContext?` (`Context`): 此次 stream 调用的共享运行时上下文。覆盖构造函数默认值，并贯穿 `prepareStep`、生命周期回调和步骤结果。在工作流中使用时必须可序列化。
- `toolsContext?` (`InferToolSetContext<TTools>`): 此次 stream 调用的逐工具上下文映射。覆盖构造函数默认值。每个工具仅以 `context` 接收自身通过验证的条目。在工作流中使用时必须可序列化。
- `prepareStep?` (`PrepareStepCallback`): 此次调用的 prepareStep 覆盖值。接收初始指令和消息，以及当前步骤状态。
- `onStart?` (`WorkflowAgentOnStartCallback`): 此次调用的 onStart 回调。如果构造函数也指定此回调，则两个回调都触发（先构造函数中的回调）。此次调用同时提供两个选项时，优先于 `experimental_onStart`。
- `experimental_onStart?` (`WorkflowAgentOnStartCallback`): 此次调用的 `onStart` 回调的已弃用别名。仅在此次调用未提供 `onStart` 时使用。
- `onStepStart?` (`WorkflowAgentOnStepStartCallback`): 此次调用的 onStepStart 回调。如果构造函数也指定此回调，则两个回调都触发（先构造函数中的回调）。此次调用同时提供两个选项时，优先于 `experimental_onStepStart`。
- `experimental_onStepStart?` (`WorkflowAgentOnStepStartCallback`): 此次调用的 `onStepStart` 回调的已弃用别名。仅在此次调用未提供 `onStepStart` 时使用。
- `onToolExecutionStart?` (`WorkflowAgentOnToolExecutionStartCallback`): 此次调用的 onToolExecutionStart 回调。如果构造函数也指定此回调，则两个回调都触发（先构造函数中的回调）。
- `onToolExecutionEnd?` (`WorkflowAgentOnToolExecutionEndCallback`): 此次调用的 onToolExecutionEnd 回调。如果构造函数也指定此回调，则两个回调都触发（先构造函数中的回调）。
- `onStepEnd?` (`WorkflowAgentOnStepEndCallback`): 此次调用的 onStepEnd 回调。如果构造函数也指定此回调，则两个回调都触发（先构造函数中的回调）。
- `onStepFinish?` (`WorkflowAgentOnStepFinishCallback`): 已弃用。请改用 `onStepEnd`。只有未提供 `onStepEnd` 时才会使用此别名作为后备回调。
- `onEnd?` (`WorkflowAgentOnEndCallback`): 此次调用的 onEnd 回调。如果构造函数也指定此回调，则两个回调都触发（先构造函数中的回调）。
- `onError?` (`WorkflowAgentOnErrorCallback`): 发生错误时调用的回调。中止不会报告。如果构造函数也指定此回调，则两个回调都触发（先构造函数中的回调）。忽略回调抛出的错误。
- `onAbort?` (`WorkflowAgentOnAbortCallback`): 操作中止时调用的回调。接收此前所有已完成的步骤。如果构造函数也指定此回调，则两个回调都触发（先构造函数中的回调）。忽略回调抛出的错误。

#### 返回值 {#returns-1}

返回包含以下属性的 `Promise<WorkflowAgentStreamResult>`：

- `messages` (`Array<ModelMessage>`): 最终消息，包括所有工具调用和结果。
- `steps` (`Array<StepResult>`): Agent 执行的所有步骤的详细信息。
- `toolCalls` (`Array<ToolCall>`): 最后一个步骤的工具调用，包括尚未执行的调用（例如需要审批的工具）。
- `toolResults` (`Array<ToolResult>`): 最后一个步骤的工具结果。仅包含已执行工具的结果。
- `finishReason` (`FinishReason`): 最后一个步骤的结束原因。
- `totalUsage` (`LanguageModelUsage`): 所有步骤合计的 token 用量。
- `error` (`unknown | undefined`): 模型流错误部分的原始值。只要发出了错误部分，此属性就存在，即使其值为 undefined；可使用 `'error' in result` 区分此情况。
- `output` (`OUTPUT`): 如果提供了 `output` 规范，则为结构化输出。

### 工作流中的 `repairToolCall` {#repairtoolcall-in-a-workflow}

`repairToolCall` 在模型步骤内部运行。若在工作流中使用它，请将回调定义为带有 `'use step'` 指令的函数。可以在构造函数中设置，也可以传给 `stream()`。

Workflow 保存已注册函数的引用，并在模型步骤内部加载它的实现。保持该函数捕获的所有值可序列化。普通的内联回调跨越该步骤边界时会引发序列化错误。

回调可以是异步的。返回修复后的工具调用；若无法完成修复，则返回 `null`。修复策略参见[工具调用修复](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/#tool-call-repair)。

## 工具函数 {#utilities}

### `createModelCallToUIChunkTransform(options?)` {#createmodelcalltouichunktransformoptions}

创建一个 `TransformStream`，将由 Agent 写入 `writable` 流的原始 `ModelCallStreamPart` 数据块转换为适合客户端消费的 `UIMessageChunk` 对象。

使用 `getWritable()` 写入同一流的自定义 `data-*` 数据块会原样转发。

```ts
import { createModelCallToUIChunkTransform } from '@ai-sdk/workflow';

return createUIMessageStreamResponse({
  stream: run.readable.pipeThrough(createModelCallToUIChunkTransform()),
});
```

通过 `WorkflowChatTransport` 游标恢复时，从索引 `0` 重放原始工作流流，并将非负的 UI 数据块索引传递给转换器：

```ts
const readable = run
  .getReadable({ startIndex: 0 })
  .pipeThrough(createModelCallToUIChunkTransform({ uiStartIndex: startIndex }));
```

`uiStartIndex` 必须为非负安全整数。原始模型流部分与 UI 消息块并非一一对应，因此不要向 `getReadable` 传入 UI 数据块索引。负数尾部索引要求持久流中已存储 `UIMessageChunk` 对象。

还接受 AI SDK Core 中 `toUIMessageChunk` 的逐部分选项：`sendReasoning`（默认 `true`）、`sendSources`（默认 `false`）、`onError` 及 `redactToolErrors`。

### `toUIMessageChunk(part, options?)` {#touimessagechunkpart-options}

使用 AI SDK Core 的 `toUIMessageChunk` 将单个 `ModelCallStreamPart` 转换为一个 `UIMessageChunk`。对于无法映射为 UI 数据块的部分返回 `undefined`。

```ts
import { toUIMessageChunk } from '@ai-sdk/workflow';

const uiChunk = toUIMessageChunk(modelCallPart, { sendSources: true });
```

接受可选的 `sendReasoning`、`sendSources`、`onError` 和 `redactToolErrors` 选项（与 AI SDK Core 默认值一致）。

## 类型 {#types}

### `ActiveTools` {#activetools}

```ts
type ActiveTools<TTools extends ToolSet> =
  | ReadonlyArray<keyof TTools & string>
  | undefined;
```

将 Workflow Agent 调用限制为列出的工具名称。`undefined` 表示不应用工具限制。

### `WorkflowAgentTimeoutConfiguration` {#workflowagenttimeoutconfiguration}

```ts
type WorkflowAgentTimeoutConfiguration =
  | number
  | {
      totalMs?: number;
      stepMs?: number;
      firstChunkMs?: number;
      chunkMs?: number;
    };
```

`generate()` 和 `stream()` 的 `timeout` 选项。数值表示总截止期限，单位为毫秒。`generate()` 使用 `totalMs` 和 `stepMs`。`stream()` 使用全部四个值。参见[截止期限、取消和重放](/zh-doc-ai-sdk/docs/agents/workflow-agent/#deadlines-cancellation-and-replay)。

### `InferWorkflowAgentUIMessage` {#inferworkflowagentuimessage}

推断 `WorkflowAgent` 实例的 UI 消息类型。可选地接受第二个类型参数，用于自定义消息元数据。

```ts
import { WorkflowAgent, InferWorkflowAgentUIMessage } from '@ai-sdk/workflow';

const agent = new WorkflowAgent({
  model: 'anthropic/claude-sonnet-5.5',
  tools: { weather: weatherTool },
});

type MyAgentUIMessage = InferWorkflowAgentUIMessage<typeof agent>;
```

### `InferWorkflowAgentTools` {#inferworkflowagenttools}

推断 `WorkflowAgent` 实例的工具集合类型。

```ts
import { WorkflowAgent, InferWorkflowAgentTools } from '@ai-sdk/workflow';

type MyTools = InferWorkflowAgentTools<typeof myAgent>;
```

## 示例 {#examples}

### 带工具的基础 Agent {#basic-agent-with-tools}

```ts
import { WorkflowAgent } from '@ai-sdk/workflow';
import { tool } from 'ai';
import { z } from 'zod';

const agent = new WorkflowAgent({
  model: 'anthropic/claude-sonnet-5.5',
  instructions: 'You are a helpful assistant.',
  tools: {
    weather: tool({
      description: 'Get weather for a location',
      inputSchema: z.object({
        location: z.string(),
      }),
      execute: async ({ location }) => ({
        location,
        temperature: 72,
        condition: 'sunny',
      }),
    }),
  },
});

const result = await agent.stream({
  messages: [
    {
      role: 'user',
      content: [{ type: 'text', text: 'What is the weather in NYC?' }],
    },
  ],
});

console.log(result.messages);
console.log(result.steps);
```

### 工作流中带持久工具的 Agent {#agent-in-a-workflow-with-durable-tools}

```ts title="workflow/agent-chat.ts"
import { WorkflowAgent, type ModelCallStreamPart } from '@ai-sdk/workflow';
import { convertToModelMessages, tool, type UIMessage } from 'ai';
import { getWritable } from 'workflow';
import { z } from 'zod';

// Tool execute functions marked with 'use step' become durable workflow steps
// with automatic retries and persistence
async function searchFlightsStep(input: {
  origin: string;
  destination: string;
}) {
  'use step';
  const response = await fetch(`https://api.flights.example/search?...`);
  return response.json();
}

export async function chat(messages: UIMessage[]) {
  'use workflow';

  const modelMessages = await convertToModelMessages(messages);

  const agent = new WorkflowAgent({
    model: 'anthropic/claude-sonnet-5.5',
    instructions: 'You are a flight booking assistant.',
    tools: {
      searchFlights: tool({
        description: 'Search for available flights',
        inputSchema: z.object({
          origin: z.string(),
          destination: z.string(),
        }),
        execute: searchFlightsStep,
      }),
    },
  });

  const result = await agent.stream({
    messages: modelMessages,
    writable: getWritable<ModelCallStreamPart>(),
  });

  return { messages: result.messages };
}
```

```ts title="app/api/chat/route.ts"
import { createModelCallToUIChunkTransform } from '@ai-sdk/workflow';
import { createUIMessageStreamResponse, type UIMessage } from 'ai';
import { start } from 'workflow/api';
import { chat } from '@/workflow/agent-chat';

export async function POST(request: Request) {
  const { messages }: { messages: UIMessage[] } = await request.json();

  const run = await start(chat, [messages]);

  return createUIMessageStreamResponse({
    stream: run.readable.pipeThrough(createModelCallToUIChunkTransform()),
  });
}
```

### 带结构化输出的 Agent {#agent-with-structured-output}

```ts
import { WorkflowAgent, Output } from '@ai-sdk/workflow';
import { z } from 'zod';

const analysisAgent = new WorkflowAgent({
  model: 'anthropic/claude-sonnet-5.5',
});

const result = await analysisAgent.stream({
  messages: [
    {
      role: 'user',
      content: [
        {
          type: 'text',
          text: 'Analyze: "The product exceeded my expectations!"',
        },
      ],
    },
  ],
  output: Output.object({
    schema: z.object({
      sentiment: z.enum(['positive', 'negative', 'neutral']),
      score: z.number(),
      summary: z.string(),
    }),
  }),
});

console.log(result.output);
// { sentiment: 'positive', score: 9, summary: '...' }
```

### 带工具审批的 Agent {#agent-with-tool-approval}

可以在工具定义中使用 `needsApproval` 或在 Agent 上使用 `toolApproval` 来配置工具审批。`toolApproval` 配置优先于 `needsApproval`。

```ts
import { WorkflowAgent } from '@ai-sdk/workflow';
import { tool } from 'ai';
import { z } from 'zod';

const agent = new WorkflowAgent({
  model: 'anthropic/claude-sonnet-5.5',
  experimental_toolApprovalSecret: {
    environmentVariable: 'TOOL_APPROVAL_SECRET',
  },
  tools: {
    bookFlight: tool({
      description: 'Book a flight',
      inputSchema: z.object({
        flightId: z.string(),
        passengerName: z.string(),
      }),
      needsApproval: true, // Pauses the agent until user approves
      execute: bookFlightStep,
    }),
  },
});
```

当配置 `experimental_toolApprovalSecret` 时，每个审批请求都会对其审批 ID、工具调用 ID、工具名称和已验证的输入进行签名。缺失签名或签名无效的重放审批不会执行工具。签名保存在持久流和 UI 消息历史中，而只有环境变量名称跨工作流边界。签名及验证步骤从各自的本地环境读取原始密钥，并且不对其进行序列化。stream 级引用覆盖构造函数中的值。

### 带生命周期回调的 Agent {#agent-with-lifecycle-callbacks}

```ts
import { WorkflowAgent } from '@ai-sdk/workflow';

const agent = new WorkflowAgent({
  model: 'anthropic/claude-sonnet-5.5',
  tools: { weather: weatherTool },

  // Agent-wide callbacks
  onStepEnd({ usage }) {
    console.log('Tokens used:', usage.totalTokens);
  },
});

const result = await agent.stream({
  messages,

  // Per-call callbacks (both fire)
  async onStepEnd({ usage }) {
    await trackUsage(usage);
  },

  onEnd({ steps, totalUsage }) {
    console.log(
      `Done in ${steps.length} steps, ${totalUsage.totalTokens} tokens`,
    );
  },
});
```

## 延伸阅读 {#ai-sdk-read-more}

- [generateVideo](/zh-doc-ai-sdk/docs/reference/ai-sdk-workflow/generate-video/)：在工作流中持久生成视频的 API 参考。
- [AI SDK Errors](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/)：AI SDK 错误类和类型化错误处理的参考。
- [AI_APICallError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-api-call-error/)：了解如何修复 AI_APICallError。
- [AI_DecisionRefusalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-decision-refusal-error/)：识别模型拒绝回答的决策问题。
