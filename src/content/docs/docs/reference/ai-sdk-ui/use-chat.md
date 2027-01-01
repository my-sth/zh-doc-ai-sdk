---
title: "useChat"
slug: "docs/reference/ai-sdk-ui/use-chat"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-ui/use-chat"
sourceHash: "f770172400bcffb5b1d4507011902f4e86ffd62d06a31e6fffd80e0361ca33f0"
---

帮助你轻松为聊天机器人应用创建对话式用户界面。它支持从 AI 供应商流式接收聊天消息、管理聊天状态，并在收到新消息时自动更新 UI。

AI SDK 5.0 大幅更新了 `useChat` API。它现在采用基于传输的架构，不再在内部管理输入状态。详情参见[迁移指南](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-5-0/#usechat-changes)。

## 导入 {#import}

**React**

```
import { useChat } from '@ai-sdk/react'
```

**Svelte**

```
import { Chat } from '@ai-sdk/svelte'
```

**Vue**

```
import { useChat } from '@ai-sdk/vue'
```

**Angular**

```
import { Chat } from '@ai-sdk/angular'
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `chat?` (`Chat<UIMessage>`): 要使用的现有 Chat 实例。提供时，其他参数均被忽略。
- `transport?` (`ChatTransport`): 用于发送消息的传输方式。默认为使用 `/api/chat` 端点的 DefaultChatTransport。
  - `DefaultChatTransport`
    - `api?` (`string = '/api/chat'`): 聊天请求的 API 端点。
    - `resumeStreamIsReplay?` (`boolean`): 默认为 true。在恢复流后收到的第一个 start chunk 时重置被中断的响应，并根据重放的流重建该响应。对于仅发送同一响应剩余 chunk 的端点，请设置为 false。
    - `credentials?` (`RequestCredentials`): fetch 请求的凭据模式。
    - `headers?` (`Record<string, string> | Headers`): 随请求发送的 HTTP 请求头。
    - `body?` (`object`): 随请求发送的额外请求体对象。
    - `fetch?` (`FetchFunction`): 自定义 fetch 实现。可以将其作为中间件拦截请求，也可以提供自定义 fetch 实现，例如用于测试。
    - `prepareSendMessagesRequest?` (`PrepareSendMessagesRequest`): 用于在调用聊天 API 之前自定义请求的函数。
      - `PrepareSendMessagesRequest`
        - `options` (`PrepareSendMessageRequestOptions`): 准备请求的选项。
          - `PrepareSendMessageRequestOptions`
            - `id` (`string`): 聊天 ID。
            - `messages` (`UIMessage[]`): 聊天中当前的消息。
            - `requestMetadata` (`unknown`): 请求元数据。
            - `body` (`Record<string, any> | undefined`): 请求体。
            - `credentials` (`RequestCredentials | undefined`): 请求凭据。
            - `headers` (`HeadersInit | undefined`): 请求头。
            - `api` (`string`): 请求使用的 API 端点。若未指定，默认为传输的 API 端点：/api/chat。
            - `trigger` (`'submit-message' | 'regenerate-message'`): 请求的触发原因。
            - `messageId` (`string | undefined`): 消息 ID（如适用）。
    - `prepareReconnectToStreamRequest?` (`PrepareReconnectToStreamRequest`): 用于在重新连接 API 调用之前自定义请求的函数。
      - `PrepareReconnectToStreamRequest`
        - `options` (`PrepareReconnectToStreamRequestOptions`): 准备重新连接请求的选项。
          - `PrepareReconnectToStreamRequestOptions`
            - `id` (`string`): 聊天 ID。
            - `requestMetadata` (`unknown`): 请求元数据。
            - `body` (`Record<string, any> | undefined`): 请求体。
            - `credentials` (`RequestCredentials | undefined`): 请求凭据。
            - `headers` (`HeadersInit | undefined`): 请求头。
            - `api` (`string`): 请求使用的 API 端点。若未指定，默认使用传输的 API 端点与聊天 ID 组合而成的地址：/api/chat/{chatId}/stream。
- `id?` (`string`): 聊天的唯一标识符。如果未提供，则会在首次访问时生成随机 ID，包括发送消息或恢复流时。
- `messages?` (`UIMessage[]`): 用于填充会话的初始聊天消息。
- `messageMetadataSchema?` (`FlexibleSchema`): 用于校验消息元数据的 Schema。
- `dataPartSchemas?` (`UIDataTypesToSchemas`): 用于校验消息中数据片段的 Schema。
- `generateId?` (`IdGenerator`): 用于为消息和聊天生成唯一 ID 的函数。如果未提供，则使用 AI SDK 默认的 generateId。
- <span id="on-tool-call"></span>`onToolCall?` (`({toolCall: ToolCall}) => void | Promise<void>`): 收到工具调用时执行的可选回调函数。必须通过调用 addToolOutput 提供工具结果。
- <span id="send-automatically-when"></span>`sendAutomaticallyWhen?` (`(options: { messages: UIMessage[] }) => boolean | PromiseLike<boolean>`): 提供时，此函数会在流结束或添加工具调用时执行，以确定是否应重新提交当前消息。对于常见场景，可以使用 lastAssistantMessageIsCompleteWithToolCalls 辅助函数。
- `experimental_queue?` (`boolean`): 实验性功能。为 true 时，在响应进行过程中，或助手等待工具结果或审批时发送的消息会进入队列，并在每次响应结束后逐条发送。停止、错误或响应中断会暂停队列，直到发送下一条消息。编辑消息或重新生成会清空队列。默认为 false。
- `onFinish?` (`(options: OnFinishOptions) => void`): 助手响应结束流式传输时调用。
  - `OnFinishOptions`
    - `message` (`UIMessage`): 响应消息。
    - `messages` (`UIMessage[]`): 所有消息，包括响应消息。
    - `isAbort` (`boolean`): 请求已被客户端中止时为 true。
    - `isDisconnect` (`boolean`): 与服务器断开连接时为 true，例如由于网络错误。
    - `isError` (`boolean`): 流式传输期间的错误导致响应提前停止时为 true。
    - `finishReason?` (`'stop' | 'length' | 'content-filter' | 'tool-calls' | 'error' | 'interrupted' | 'other'`): 模型结束生成响应的原因。如果模型未提供结束原因，则为 undefined。
- <span id="on-error"></span>`onError?` (`(error: Error) => void`): 遇到错误时调用的回调函数。
- `onData?` (`(dataPart: DataUIPart) => void`): 收到数据片段时调用的可选回调函数。
- `throttle?` (`number`): 仅支持 React 和 Vue。用于响应式聊天消息更新的自定义节流等待时间（毫秒）。正值会降低 UI 更新频率，而不延迟流处理或回调，并且最新消息会在 ready 或 error 状态之前发布。默认值为 undefined，表示禁用节流。
- `resume?` (`boolean`): 是否在挂载时，以及网络断开后页面重新可见时，自动恢复正在进行的聊天生成流。默认为 false。

### 返回值 {#returns}

- `id` (`string`): 聊天的 ID。
- `messages` (`UIMessage[]`): 当前聊天消息的数组。
  - `UIMessage`
    - `id` (`string`): 消息的唯一标识符。
    - `role` (`'system' | 'user' | 'assistant'`): 消息的角色。
    - `parts` (`UIMessagePart[]`): 消息的片段。使用此属性在 UI 中渲染消息。
    - `metadata?` (`unknown`): 消息的元数据。
- `status` (`'submitted' | 'streaming' | 'ready' | 'error'`): 聊天的当前状态："ready"（空闲）、"submitted"（已发送请求）、"streaming"（正在接收响应）或 "error"（请求失败）。
- <span id="error"></span>`error` (`Error | undefined`): 发生错误时的错误对象。
- `sendMessage` (`(message?: { text: string; files?: FileList | FileUIPart[]; metadata?; messageId?: string } | CreateUIMessage, options?: ChatRequestOptions) => Promise<void>`): 向聊天发送新消息的函数。它会触发 API 调用以生成助手响应。如果提供 messageId，将替换相应消息（适用于编辑消息）。使用 CreateUIMessage 替换时，可提供其 id 为替换消息分配新的 ID。如果没有提供消息，将重新提交当前消息（适用于添加工具输出之后）。
  - `ChatRequestOptions`
    - `headers?` (`Record<string, string> | Headers`): 应传递给 API 端点的附加请求头。
    - `body?` (`object`): 应发送给 API 端点的附加 JSON 请求体属性。
    - `metadata?` (`unknown`): 发送给 API 端点的附加数据。
- `regenerate` (`(options?: { messageId?: string } & ChatRequestOptions) => Promise<void>`): 重新生成最后一条助手消息或特定消息的函数。如果未提供 messageId，则重新生成最后一条助手消息。接受 ChatRequestOptions 以传递请求头、请求体和元数据。
- `stop` (`() => void`): 中止助手当前的流式响应的函数。
- `clearError` (`() => void`): 清除错误状态。
- `experimental_queuedMessages` (`UIMessage[]`): 实验性功能。启用 `experimental_queue` 后等待发送的消息，按将要发送的顺序排列。
- `experimental_removeQueuedMessage` (`(id: string) => void`): 实验性功能。移除一条排队消息，使其不被发送。
- `experimental_sendQueuedMessageNow` (`(id: string) => Promise<void>`): 实验性功能。停止正在进行的响应，接下来发送具有指定 id 的排队消息。队列中的其余消息将在此之后发送。
- `resumeStream` (`() => void`): 恢复被中断的流式响应的函数。适用于流式传输期间发生网络错误的情况。
- `addToolOutput` (`(options: { tool: string; toolCallId: string; output: unknown } | { tool: string; toolCallId: string; state: "output-error", errorText: string }) => void`): 向聊天添加工具结果的函数。它会使用工具结果更新聊天消息。如果配置了 sendAutomaticallyWhen，可能触发自动提交。
- `addToolApprovalResponse` (`(options: { id: string; approved: boolean; reason?: string }) => void | PromiseLike<void>`): 响应工具审批请求的函数。id 应与工具调用中的审批 ID 一致。如果配置了 sendAutomaticallyWhen，可能触发自动提交。
- `addToolResult` (`(options: { tool: string; toolCallId: string; output: unknown } | { tool: string; toolCallId: string; state: "output-error", errorText: string }) => void`): 已弃用。请改用 addToolOutput。
- `setMessages` (`(messages: UIMessage[] | ((messages: UIMessage[]) => UIMessage[])) => void`): 在本地更新消息状态而不触发 API 调用的函数。适用于乐观更新。

## React 渲染与共享 Chat 实例 {#react-rendering-and-shared-chat-instances}

在 React 中，`messages`、`status` 和 `error` 描述当前渲染的快照。底层 `Chat` 会随着流中的 chunk 被处理而更新。React 可能会批量处理更新，`throttle` 可以延迟消息的渲染，但不会延迟流处理或回调。状态和错误更新会包含最新的消息，因此已完成或失败的响应会以其最终消息快照进行渲染。

每次调用 `useChat({ chat })` 都会独立订阅。共享同一个 `Chat` 的消费者如果使用不同的节流间隔，可能显示不同的消息快照。函数式的 `setMessages` 更新器接收 Chat 的最新消息，这些消息可能比当前渲染中的消息更新。

## 了解更多 {#learn-more}

- [聊天机器人](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot/)
- [使用工具的聊天机器人](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-tool-usage/)
- [UIMessage](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/ui-message/)
