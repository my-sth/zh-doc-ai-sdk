---
title: "概述"
slug: "docs/ai-sdk-ui/overview"
original: "https://ai-sdk.dev/docs/ai-sdk-ui/overview"
sourceHash: "e33e87831327096563d3e2238e54ce2e7a0a41e3302580fc9a6f5008aafa9192"
---

AI SDK UI 旨在帮助你轻松构建交互式聊天、文本补全和助手应用。它是一套**与框架无关的工具集**，可以简化在应用中集成高级 AI 功能的过程。

AI SDK UI 提供可靠的抽象，简化前端管理聊天流和 UI 更新等复杂任务，使你能够更高效地开发动态的 AI 驱动界面。借助三个主要 Hook：**`useChat`**、**`useCompletion`** 和 **`useObject`**，可以在应用中加入实时聊天、文本补全、流式 JSON 和交互式助手功能。

- **[`useChat`](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot/)** 支持聊天消息的实时流式传输，并管理消息、加载和错误状态。在组件中自行管理输入状态，即可无缝适配任意 UI 设计。
- **[`useCompletion`](/zh-doc-ai-sdk/docs/ai-sdk-ui/completion/)** 让你能够在应用中处理文本补全，管理提示词输入，并在新的补全结果流式到达时自动更新 UI。
- **[`useObject`](/zh-doc-ai-sdk/docs/ai-sdk-ui/object-generation/)** 是一个用于消费流式 JSON 对象的 Hook，为应用提供简洁的结构化数据处理和显示方式。

这些 Hook 旨在减少实现 AI 交互所需的复杂度和时间，使你能够专注于打造出色的用户体验。

## 导入客户端 UI 工具（`ai/ui`） {#importing-client-ui-utilities-aiui}

编写浏览器或客户端组件代码时，可以从 `ai/ui` 导入客户端 UI 传输层、消息类型守卫、流读取工具和类型，而不是从 `ai` 根入口导入：

```tsx
'use client';

import { useChat } from '@ai-sdk/react';
import {
  DefaultChatTransport,
  getToolName,
  isToolUIPart,
  type UIMessage,
} from 'ai/ui';
```

这样可以减小浏览器 bundle，并帮助打包器避免将仅在服务端使用的生成代码、`@ai-sdk/gateway` 或 `@vercel/oidc` 纳入客户端分块。`streamText`、`generateText`、`convertToModelMessages` 和 `DirectChatTransport` 等仅限服务端的 API 仍位于 `ai` 中。`ai` 和 `ai/ui` 之间的所有共享类型保持完全一致。

## UI 框架支持 {#ui-framework-support}

AI SDK UI 支持以下框架：[React](https://react.dev/)、[Svelte](https://svelte.dev/)、[Vue.js](https://vuejs.org/)、[Angular](https://angular.dev/) 和 [SolidJS](https://www.solidjs.com/)。

下表对比了这些框架所支持的功能：

| 框架 | [useChat](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/) | [useCompletion](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-completion/) | [useObject](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-object/) | [MCP Apps](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-apps/) |
| --- | --- | --- | --- | --- |
| React `@ai-sdk/react` | ✓ | ✓ | ✓ | ✓ |
| Vue.js `@ai-sdk/vue` | ✓ | ✓ | ✓ | ✗ |
| Svelte `@ai-sdk/svelte` | ✓ Chat | ✓ Completion | ✓ StructuredObject | ✗ |
| Angular `@ai-sdk/angular` | ✓ Chat | ✓ Completion | ✓ StructuredObject | ✗ |
| [SolidJS](https://github.com/kodehort/ai-sdk-solid)（社区实现） | ✓ | ✓ | ✓ | ✗ |

## 框架示例 {#framework-examples}

探索面向不同框架的示例实现：

- [**Next.js**](https://github.com/vercel/ai/tree/main/examples/ai-e2e-next)
- [**Nuxt**](https://github.com/vercel/ai/tree/main/examples/nuxt-openai)
- [**SvelteKit**](https://github.com/vercel/ai/tree/main/examples/sveltekit-openai)
- [**Angular**](https://github.com/vercel/ai/tree/main/examples/angular)

## API 参考 {#api-reference}

关于各个函数的更多详细信息，请查阅 [AI SDK UI API 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/)。

---

## 延伸阅读 {#ai-sdk-read-more}

- [聊天消息持久化](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-message-persistence/)：了解如何在聊天机器人中存储和加载聊天消息。
- [恢复聊天流](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-resume-streams/)：了解如何在客户端断开后恢复聊天机器人的流。
- [聊天机器人工具用法](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-tool-usage/)：了解如何将工具与 `useChat` Hook 搭配使用。
- [生成式用户界面](/zh-doc-ai-sdk/docs/ai-sdk-ui/generative-user-interfaces/)：了解如何使用 AI SDK UI 构建生成式 UI。
