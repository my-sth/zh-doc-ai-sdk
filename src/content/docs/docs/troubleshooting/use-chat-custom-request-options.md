---
title: "useChat 的自定义请求头、请求体和凭据不生效"
slug: "docs/troubleshooting/use-chat-custom-request-options"
original: "https://ai-sdk.dev/docs/troubleshooting/use-chat-custom-request-options"
sourceHash: "bf433436bb28571821ab11f12980849fa9e6a8608662414a127278d1ff1ae6c1"
---

## 问题 {#issue}

使用 `useChat` Hook 时，直接在 Hook 上配置的自定义请求选项，例如请求头、请求体字段和凭据，没有随请求一起发送：

```tsx
// These options are not sent with the request
const { messages, sendMessage } = useChat({
  headers: {
    Authorization: 'Bearer token123',
  },
  body: {
    user_id: '123',
  },
  credentials: 'include',
});
```

## 背景 {#background}

`useChat` Hook 配置请求选项的 API 已经发生变化。现在不再支持直接在 Hook 本身设置 `headers`、`body` 和 `credentials` 之类的选项。取而代之的是使用 `DefaultChatTransport` 配置 `transport`，或在请求级别传递选项。

## 解决方案 {#solution}

使用 `useChat` 正确配置请求选项有三种方式：

### 方式一：请求级配置（推荐用于动态值） {#option-1-request-level-configuration-recommended-for-dynamic-values}

对于随时间变化的动态值，推荐在调用 `sendMessage` 时传递选项：

```tsx
const { messages, sendMessage } = useChat();

// Send options with each message
sendMessage(
  { text: input },
  {
    headers: {
      Authorization: `Bearer ${getAuthToken()}`, // Dynamic auth token
      'X-Request-ID': generateRequestId(),
    },
    body: {
      temperature: 0.7,
      max_tokens: 100,
      user_id: getCurrentUserId(), // Dynamic user ID
      sessionId: getCurrentSessionId(), // Dynamic session
    },
  },
);
```

这样可以确保每次请求始终发送最新的值。

### 方式二：使用静态值进行 Hook 级配置 {#option-2-hook-level-configuration-with-static-values}

对于组件生命周期中不会变化的静态值，请使用 `DefaultChatTransport`：

```tsx
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';

const { messages, sendMessage } = useChat({
  transport: new DefaultChatTransport({
    api: '/api/chat',
    headers: {
      'X-API-Version': 'v1', // Static API version
      'X-App-ID': 'my-app', // Static app identifier
    },
    body: {
      model: 'gpt-6-astra', // Default model
      stream: true, // Static configuration
    },
    credentials: 'include', // Static credentials policy
  }),
});
```

### 方式三：使用可解析函数进行 Hook 级配置 {#option-3-hook-level-configuration-with-resolvable-functions}

如果需要在 Hook 级别使用动态值，可以使用返回配置值的函数。不过通常更推荐请求级配置，因为它更加可靠：

```tsx
import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';

const { messages, sendMessage } = useChat({
  transport: new DefaultChatTransport({
    api: '/api/chat',
    headers: () => ({
      Authorization: `Bearer ${getAuthToken()}`,
      'X-User-ID': getCurrentUserId(),
    }),
    body: () => ({
      sessionId: getCurrentSessionId(),
      preferences: getUserPreferences(),
    }),
    credentials: () => (isAuthenticated() ? 'include' : 'same-origin'),
  }),
});
```

对于随时间变化的组件状态，推荐使用请求级配置（方式一）。如果使用 Hook 级函数，可以考虑使用 `useRef` 存储当前值，并在配置函数中引用 `ref.current`。

### 组合 Hook 级和请求级选项 {#combining-hook-and-request-level-options}

请求级选项优先于 Hook 级选项：

```tsx
// Hook-level default configuration
const { messages, sendMessage } = useChat({
  transport: new DefaultChatTransport({
    api: '/api/chat',
    headers: {
      'X-API-Version': 'v1',
    },
    body: {
      model: 'gpt-6-astra',
    },
  }),
});

// Override or add options per request
sendMessage(
  { text: input },
  {
    headers: {
      'X-API-Version': 'v2', // This overrides the hook-level header
      'X-Request-ID': '123', // This is added
    },
    body: {
      model: 'gpt-4.1-mini', // Supports the temperature setting below
      temperature: 0.5, // This is added
    },
  },
);
```

有关请求配置的更多详情，请参阅[请求配置](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot/#request-configuration)文档。

## 延伸阅读 {#ai-sdk-read-more}

- [useChat 提示 An error occurred](/zh-doc-ai-sdk/docs/troubleshooting/use-chat-an-error-occurred/)：排查 useChat 中 "An error occurred" 错误。
- [useChat 中重复的 assistant 消息](/zh-doc-ai-sdk/docs/troubleshooting/repeated-assistant-messages/)：排查 useChat 与 streamText 配合使用时重复的 assistant 消息。
- [流中止时未调用 onEnd](/zh-doc-ai-sdk/docs/troubleshooting/stream-abort-handling/)：排查使用 toUIMessageStream 的流中止时 onEnd 回调未执行的问题。
- [工具调用与结构化输出](/zh-doc-ai-sdk/docs/troubleshooting/tool-calling-with-structured-outputs/)：排查工具调用和结构化输出生成结合使用时的问题。
