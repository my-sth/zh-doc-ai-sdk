---
title: "AI SDK UI"
slug: "docs/reference/ai-sdk-ui"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-ui"
sourceHash: "7d02f3734d73ab7b1075055bfb3d6abcb86415c5dec556019347fe60f2b801d5"
---

[AI SDK UI](https://ai-sdk.dev/docs/ai-sdk-ui) 旨在协助你轻松构建交互式聊天、补全和助手应用。它是一套与框架无关的工具集，可简化在应用中集成高级 AI 功能的过程。

AI SDK UI 包含以下 Hook：

[**useChat**](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/)

使用 Hook 在聊天界面中与语言模型交互。

[**useCompletion**](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-completion/)

使用 Hook 在补全界面中与语言模型交互。

[**useObject**](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-object/)

使用 Hook 消费流式传输的 JSON 对象。

[**experimental_useRealtime**](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-realtime/)

使用 Hook 构建实时语音对话。

[**convertToModelMessages**](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/convert-to-model-messages/)

将 useChat 消息转换为供 AI 函数使用的 ModelMessage。

[**pruneMessages**](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/prune-messages/)

从模型消息列表中裁剪模型消息。

[**createUIMessageStream**](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/create-ui-message-stream/)

创建 UI 消息流，以向客户端流式传输额外数据。

[**createUIMessageStreamResponse**](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/create-ui-message-stream-response/)

创建响应对象，以向客户端流式传输 UI 消息。

[**pipeUIMessageStreamToResponse**](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/pipe-ui-message-stream-to-response/)

将 UI 消息流通过管道传输到 Node.js ServerResponse 对象。

[**readUIMessageStream**](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/read-ui-message-stream/)

将 UIMessageChunk 对象的流转换为 UIMessage 对象的 AsyncIterableStream。

[**WebSocketChatTransport**](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/websocket-chat-transport/)

通过持久 WebSocket 连接发送彼此关联的聊天请求和 UI 消息流。

[**MCPAppRenderer**](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/mcp-app-renderer/)

在 React 中渲染交互式 MCP App 工具 UI。

## UI 框架支持 {#ui-framework-support}

AI SDK UI 支持以下框架：[React](https://react.dev/)、[Svelte](https://svelte.dev/)、[Vue.js](https://vuejs.org/)、[Angular](https://angular.dev/) 和 [SolidJS](https://www.solidjs.com/)。

下面比较这些框架支持的函数：

| | [useChat](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/) | [useCompletion](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-completion/) | [useObject](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-object/) | [MCP Apps](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-apps/) |
| --- | --- | --- | --- | --- |
| React `@ai-sdk/react` | ✓ | ✓ | ✓ | ✓ |
| Vue.js `@ai-sdk/vue` | ✓ Chat | ✓ | ✓ | ✗ |
| Svelte `@ai-sdk/svelte` | ✓ Chat | ✓ Completion | ✓ StructuredObject | ✗ |
| Angular `@ai-sdk/angular` | ✓ Chat | ✓ Completion | ✓ StructuredObject | ✗ |
| [SolidJS](https://github.com/kodehort/ai-sdk-solid)（社区） | ✓ | ✓ | ✓ | ✗ |

欢迎[贡献代码](https://github.com/vercel/ai/blob/main/CONTRIBUTING.md)，为非 React 框架实现缺失的功能。

## 延伸阅读 {#ai-sdk-read-more}

- [useCompletion](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-completion/)：useCompletion Hook 的 API 参考。
- [useObject](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-object/)：useObject Hook 的 API 参考。
- [experimental_useRealtime](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-realtime/)：experimental_useRealtime Hook 的 API 参考。
- [convertToModelMessages](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/convert-to-model-messages/)：将 useChat 消息转换为供 AI 函数使用的 ModelMessage（API 参考）。
