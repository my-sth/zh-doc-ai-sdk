---
title: "中止与可恢复流"
slug: "docs/troubleshooting/abort-breaks-resumable-streams"
original: "https://ai-sdk.dev/docs/troubleshooting/abort-breaks-resumable-streams"
sourceHash: "8aa07fb76435011cfef4b0386c07e17f8af37467eb898f2ac5b51f023c810a45"
---

## 问题 {#issue}

使用 `useChat` 并设置 `resume: true` 以恢复流时，客户端中止会被视为连接断开。关闭标签页、刷新页面、导航离开或调用 `stop()` 都会关闭当前 HTTP 连接，但不应取消底层生成操作。

如果应用将请求的中止信号传递到模型调用，那么连接断开可能导致取消流恢复机制预期继续运行的工作。如果停止按钮仅调用 `stop()`，服务端生成可能仍继续，客户端也可能重新连接到同一个活动流。

```tsx
const { messages, stop } = useChat({
  id: chatId,
  resume: true, // Stream resumption enabled
});

// stop() only aborts the current client request.
// It is not a server-side cancellation request.
```

## 背景 {#background}

流恢复允许客户端在原连接关闭后重新连接到活动流。为了支持此功能，即使目前没有客户端连接，服务端也需要保持流生产者运行。

这意味着路由清理、页面卸载和网络断开都应当作为可恢复的断开连接处理。用户显式取消则需要独立的服务端信号，以取消活动生产者并清除已存储的活动流引用。

## 解决方案 {#solution}

使用 `resume: true` 在连接断开后重新连接，并为用户显式取消添加专门的停止端点。

停止端点应当：

1. 加载聊天记录，并读取其活动流 ID。
2. 如果客户端发送了最新的部分助手消息，就将其持久化。
3. 取消正在生成该流的工作。
4. 仅在活动流引用仍指向同一个流时清除它。

在客户端，停止本地聊天流前先调用停止端点：

```tsx
const chat = useChat({
  id: chatId,
  resume: true,
});

async function stopStream() {
  await fetch(`/api/chat/${chatId}/stop`, { method: 'POST' });
  chat.stop();
}
```

将导航行为与停止行为分开。不要在路由清理代码、页面卸载处理函数或组件卸载清理中调用停止端点。这些事件属于连接断开，应该保持可恢复。

如果不需要流恢复，而只希望客户端取消，则禁用 `resume` 并直接使用 `stop()`：

```tsx
const { messages, sendMessage, stop } = useChat({
  id: chatId,
  resume: false, // Disable stream resumption (default behavior)
});
```

## 相关内容 {#related}

- [聊天机器人恢复流](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot-resume-streams/)
- [停止流](/zh-doc-ai-sdk/docs/advanced/stopping-streams/)
