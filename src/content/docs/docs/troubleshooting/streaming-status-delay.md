---
title: "显示流式传输状态但没有文本"
slug: "docs/troubleshooting/streaming-status-delay"
original: "https://ai-sdk.dev/docs/troubleshooting/streaming-status-delay"
sourceHash: "594403a7a095d2733e736434b3af89508a135e496871cda885373dc5eeeb6ead"
---

## 问题 {#issue}

使用 `useChat` 时，状态立即变为 "streaming"，但好几秒钟都没有文本出现。

## 背景 {#background}

一旦与服务器建立连接并开始流式传输，状态就会变为 "streaming"。这包括元数据的流式传输，而不仅仅是大语言模型生成的 token。

## 解决方案 {#solution}

创建自定义加载状态，检查最后一条 assistant 消息是否真的包含内容：

```tsx
'use client';

import { useChat } from '@ai-sdk/react';

export default function Page() {
  const { messages, status } = useChat();

  const lastMessage = messages.at(-1);

  const showLoader =
    status === 'streaming' &&
    lastMessage?.role === 'assistant' &&
    lastMessage?.parts?.length === 0;

  return (
    <>
      {messages.map(message => (
        <div key={message.id}>
          {message.role === 'user' ? 'User: ' : 'AI: '}
          {message.parts.map((part, index) =>
            part.type === 'text' ? <span key={index}>{part.text}</span> : null,
          )}
        </div>
      ))}

      {showLoader && <div>Loading...</div>}
    </>
  );
}
```

如果你正在等待特定的内容，也可以检查特定类型的 part：

```tsx
const showLoader =
  status === 'streaming' &&
  lastMessage?.role === 'assistant' &&
  !lastMessage?.parts?.some(part => part.type === 'text');
```

## 相关问题 {#related-issues}

- [GitHub Issue #7586](https://github.com/vercel/ai/issues/7586)
