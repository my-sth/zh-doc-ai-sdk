---
title: "Agent（接口）"
slug: "docs/reference/ai-sdk-core/agent"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/agent"
sourceHash: "1282a0c1facc336a5a3f6e671058d2d0dc852b00e7495532890b4d28ec141dba"
---

`Agent` 接口为能够根据提示词生成或流式输出 AI 响应的 Agent 定义了契约。Agent 可以封装工具使用、多步骤工作流或提示词处理等高级逻辑，从而支持简单 Agent 和自主 AI Agent。

`Agent` 接口的实现（例如 `ToolLoopAgent`）遵循同一契约，并能与所有需要 Agent 的 SDK API 和工具函数无缝集成。这一设计允许用户提供自定义 Agent 类或第三方链的包装器，同时最大程度地兼容 AI SDK 的功能。

## 接口定义 {#interface-definition}

```ts
import {
  ModelMessage,
  Experimental_SandboxSession,
} from '@ai-sdk/provider-utils';
import { ToolSet } from '../generate-text/tool-set';
import { Output } from '../generate-text/output';
import { GenerateTextResult } from '../generate-text/generate-text-result';
import { StreamTextResult } from '../generate-text/stream-text-result';

export type AgentCallParameters<CALL_OPTIONS, TOOLS extends ToolSet = {}> = ([
  CALL_OPTIONS,
] extends [never]
  ? { options?: never }
  : { options: CALL_OPTIONS }) &
  (
    | {
        /**
         * A prompt. It can be either a text prompt or a list of messages.
         *
         * You can either use `prompt` or `messages` but not both.
         */
        prompt: string | Array<ModelMessage>;

        /**
         * A list of messages.
         *
         * You can either use `prompt` or `messages` but not both.
         */
        messages?: never;
      }
    | {
        /**
         * A list of messages.
         *
         * You can either use `prompt` or `messages` but not both.
         */
        messages: Array<ModelMessage>;

        /**
         * A prompt. It can be either a text prompt or a list of messages.
         *
         * You can either use `prompt` or `messages` but not both.
         */
        prompt?: never;
      }
  ) & {
    /**
     * Abort signal.
     */
    abortSignal?: AbortSignal;
    /**
     * Timeout in milliseconds. Can be specified as a number or as an object with a totalMs property.
     * The call will be aborted if it takes longer than the specified timeout.
     * Can be used alongside abortSignal.
     */
    timeout?: number | { totalMs?: number };
    /**
     * Experimental sandbox environment that is passed through to tool execution.
     */
    experimental_sandbox?: Experimental_SandboxSession;
    /**
     * Callback that is called when the agent operation begins, before any LLM calls.
     */
    onStart?: GenerateTextOnStartCallback<TOOLS>;
    /**
     * Callback that is called when a step (LLM call) begins, before the provider is called.
     */
    onStepStart?: GenerateTextOnStepStartCallback<TOOLS>;
    /**
     * Callback that is called before each tool execution begins.
     */
    onToolExecutionStart?: OnToolExecutionStartCallback<TOOLS>;
    /**
     * Callback that is called after each tool execution completes.
     */
    onToolExecutionEnd?: OnToolExecutionEndCallback<TOOLS>;
    /**
     * Callback that is called when each step (LLM call) ends, including intermediate steps.
     */
    onStepEnd?: GenerateTextOnStepEndCallback<TOOLS>;
    /**
     * Callback that is called when each step (LLM call) ends, including intermediate steps.
     *
     * @deprecated Use `onStepEnd` instead.
     */
    onStepFinish?: GenerateTextOnStepFinishCallback<TOOLS>;
    /**
     * Callback that is called when all steps are finished and the response is complete.
     */
    onEnd?: GenerateTextOnEndCallback<TOOLS>;
    /**
     * Callback that is called when all steps are finished and the response is complete.
     *
     * @deprecated Use `onEnd` instead.
     */
    onFinish?: GenerateTextOnEndCallback<TOOLS>;
  };

/**
 * An Agent receives a prompt (text or messages) and generates or streams an output
 * that consists of steps, tool calls, data parts, etc.
 *
 * You can implement your own Agent by implementing the `Agent` interface,
 * or use the `ToolLoopAgent` class.
 */
export interface Agent<
  CALL_OPTIONS = never,
  TOOLS extends ToolSet = {},
  OUTPUT extends Output = never,
> {
  /**
   * The specification version of the agent interface. This will enable
   * us to evolve the agent interface and retain backwards compatibility.
   */
  readonly version: 'agent-v1';

  /**
   * The id of the agent.
   */
  readonly id: string | undefined;

  /**
   * The tools that the agent can use.
   */
  readonly tools: TOOLS;

  /**
   * Generates an output from the agent (non-streaming).
   */
  generate(
    options: AgentCallParameters<CALL_OPTIONS, TOOLS>,
  ): PromiseLike<GenerateTextResult<TOOLS, OUTPUT>>;

  /**
   * Streams an output from the agent (streaming).
   */
  stream(
    options: AgentStreamParameters<CALL_OPTIONS, TOOLS>,
  ): PromiseLike<StreamTextResult<TOOLS, OUTPUT>>;
}
```

## 核心属性与方法 {#core-properties--methods}

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| `version` | `'agent-v1'` | 用于兼容性的接口版本。 |
| `id` | `string \| undefined` | 可选的 Agent 标识符。 |
| `tools` | `ToolSet` | 此 Agent 可用的工具集合。 |
| `generate()` | `PromiseLike<GenerateTextResult<TOOLS, OUTPUT>>` | 根据文本提示词或消息生成完整的非流式输出。 |
| `stream()` | `PromiseLike<StreamTextResult<TOOLS, OUTPUT>>` | 根据文本提示词或消息流式输出（数据块或步骤）。 |

## 泛型参数 {#generic-parameters}

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `CALL_OPTIONS` | `never` | 可传递给 Agent 的额外调用选项的可选类型。 |
| `TOOLS` | `{}` | 此 Agent 可用的工具集合类型。 |
| `OUTPUT` | `never` | Agent 可生成的额外输出数据类型。 |

## 方法参数 {#method-parameters}

`generate()` 接收 `AgentCallParameters<CALL_OPTIONS, TOOLS>` 对象，`stream()` 接收 `AgentStreamParameters<CALL_OPTIONS, TOOLS>` 对象，后者扩展了 `AgentCallParameters`，增加可选的 `experimental_transform`。二者均接收：

- `prompt`（可选）：字符串提示词或 `ModelMessage` 对象数组。
- `messages`（可选）：`ModelMessage` 对象数组（与 `prompt` 互斥）。
- `options`（可选）：当 `CALL_OPTIONS` 不为 `never` 时，提供额外调用选项。
- `abortSignal`（可选）：用于取消操作的 `AbortSignal`。
- `timeout`（可选）：超时时间（毫秒）。可以指定为数字或包含 `totalMs` 属性的对象。调用耗时超过指定时限时就会被中止。可以与 `abortSignal` 同时使用。
- `experimental_sandbox`（可选）：传递给工具执行的实验性沙箱环境。
- `onStart`（可选）：Agent 操作开始时、任何 LLM 调用之前执行的回调。
- `onStepStart`（可选）：每个步骤（LLM 调用）开始时、调用供应商之前执行的回调。
- `onToolExecutionStart`（可选）：工具的 execute 函数即将执行时调用的回调。
- `onToolExecutionEnd`（可选）：工具的 execute 函数执行完成或报错后立即调用的回调。
- `onStepEnd`（可选）：每个 Agent 步骤（LLM/工具调用）完成后执行的回调。适合跟踪 Token 使用量、每一步的性能或记录日志。
- `onStepFinish`（可选）：`onStepEnd` 已弃用的别名。
- `onEnd`（可选）：所有步骤结束且响应完成时执行的回调。
- `onFinish`（可选）：`onEnd` 已弃用的别名。

## 示例：自定义 Agent 实现 {#example-custom-agent-implementation}

下面演示如何实现你自己的 Agent：

```ts
import { Agent, GenerateTextResult, StreamTextResult } from 'ai';
import type { ModelMessage } from '@ai-sdk/provider-utils';

class MyEchoAgent implements Agent {
  version = 'agent-v1' as const;
  id = 'echo';
  tools = {};

  async generate({ prompt, messages, abortSignal }) {
    const text = prompt ?? JSON.stringify(messages);
    return { text, steps: [] };
  }

  async stream({ prompt, messages, abortSignal }) {
    const text = prompt ?? JSON.stringify(messages);
    return {
      textStream: (async function* () {
        yield text;
      })(),
    };
  }
}
```

## 用法：与 Agent 交互 {#usage-interacting-with-agents}

所有接受 Agent 的 SDK 工具函数（包括 [`createAgentUIStream`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-agent-ui-stream/)、[`createAgentUIStreamResponse`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-agent-ui-stream-response/) 和 [`pipeAgentUIStreamToResponse`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/pipe-agent-ui-stream-to-response/)）都要求传入遵循 `Agent` 接口的对象。

你可以使用官方的 [`ToolLoopAgent`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool-loop-agent/)（推荐用于涉及工具使用的多步骤 AI 工作流），也可以提供自己的实现：

```ts
import { ToolLoopAgent, createAgentUIStream } from "ai";

const agent = new ToolLoopAgent({ ... });

const stream = await createAgentUIStream({
  agent,
  messages: [{ role: "user", content: "What is the weather in NYC?" }]
});

for await (const chunk of stream) {
  console.log(chunk);
}
```

## 另请参阅 {#see-also}

- [`ToolLoopAgent`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool-loop-agent/)：官方多步骤 Agent 实现。
- [`createAgentUIStream`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-agent-ui-stream/)
- [`GenerateTextResult`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/)
- [`StreamTextResult`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/)

## 注意事项 {#notes}

- 为兼容 SDK 工具函数，Agent 应定义 `tools` 属性，即使是空集合（`{}`）。
- 接口支持普通提示词和消息数组作为输入，但每次只能使用其中一种。
- `CALL_OPTIONS` 泛型参数允许 Agent 在需要时接收额外的调用专用选项。
- `abortSignal` 参数支持取消 Agent 操作。
- 这种设计具有可扩展性，既适用于复杂的自主 Agent，也适用于简单的 LLM 包装器。

## 延伸阅读 {#ai-sdk-read-more}

- [createAgentUIStream](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-agent-ui-stream/)：createAgentUIStream 工具函数的 API 参考。
- [createAgentUIStreamResponse](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-agent-ui-stream-response/)：createAgentUIStreamResponse 工具函数的 API 参考。
- [pipeAgentUIStreamToResponse](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/pipe-agent-ui-stream-to-response/)：pipeAgentUIStreamToResponse 工具函数的 API 参考。
- [experimental_startBatch](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/start-batch/)：experimental_startBatch 的 API 参考。
