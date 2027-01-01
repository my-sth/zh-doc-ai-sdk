---
title: "useChat 中的 body 值过期"
slug: "docs/troubleshooting/use-chat-stale-body-data"
original: "https://ai-sdk.dev/docs/troubleshooting/use-chat-stale-body-data"
sourceHash: "1c0b9e5378b0d4a7eb0bf4f3e556f2b20e42ea23912cf8377adb331f67acc79c"
---

## 问题 {#issue}

使用 `useChat` 并通过 Hook 级别的 `body` 参数传递动态信息时，数据会一直保持旧值，仅反映组件初次渲染时的值。这是因为 body 配置在 Hook 初始化时只捕获一次，不会随组件后续重新渲染而更新。

```tsx
// Problematic code - body data will be stale
export default function Chat() {
  const [temperature, setTemperature] = useState(0.7);
  const [userId, setUserId] = useState('user123');

  // This body configuration is captured once and won't update
  const { messages, sendMessage } = useChat({
    transport: new DefaultChatTransport({
      api: '/api/chat',
      body: {
        temperature, // Always the initial value (0.7)
        userId, // Always the initial value ('user123')
      },
    }),
  });

  // Even if temperature or userId change, the body in requests will still use initial values
  return (
    <div>
      <input
        type="range"
        value={temperature}
        onChange={e => setTemperature(parseFloat(e.target.value))}
      />
      {/* Chat UI */}
    </div>
  );
}
```

## 背景 {#background}

Hook 级别的 body 配置仅在初次渲染时求值一次，不会在组件状态变化时重新求值。

## 解决方案 {#solution}

通过 `sendMessage` 函数的第二个参数传递动态变量，而不是将其放在 Hook 级别。请求级选项在每次调用时都会求值，并且优先于 Hook 级选项。

```tsx
export default function Chat() {
  const [temperature, setTemperature] = useState(0.7);
  const [userId, setUserId] = useState('user123');
  const [input, setInput] = useState('');

  const { messages, sendMessage } = useChat({
    // Static configuration only
    transport: new DefaultChatTransport({
      api: '/api/chat',
    }),
  });

  return (
    <div>
      <input
        type="range"
        value={temperature}
        onChange={e => setTemperature(parseFloat(e.target.value))}
      />

      <form
        onSubmit={event => {
          event.preventDefault();
          if (input.trim()) {
            // Pass dynamic values as request-level options
            sendMessage(
              { text: input },
              {
                body: {
                  temperature, // Current value at request time
                  userId, // Current value at request time
                },
              },
            );
            setInput('');
          }
        }}
      >
        <input value={input} onChange={e => setInput(e.target.value)} />
      </form>
    </div>
  );
}
```

### 其他方案：动态 Hook 级配置 {#alternative-dynamic-hook-level-configuration}

如果需要能够响应变化的 Hook 级配置，可以使用返回配置值的函数。不过，对于组件状态，你需要通过 `useRef` 来访问当前值：

```tsx
export default function Chat() {
  const temperatureRef = useRef(0.7);

  const { messages, sendMessage } = useChat({
    transport: new DefaultChatTransport({
      api: '/api/chat',
      body: () => ({
        temperature: temperatureRef.current, // Access via ref.current
        sessionId: getCurrentSessionId(), // Function calls work directly
      }),
    }),
  });

  // ...
}
```

**建议：** 对于组件状态，请求级配置更简单、更可靠。每当需要传递组件生命周期中会变化的动态值时，都请使用这种方式。

### 服务端处理 {#server-side-handling}

在服务端，通过解构请求体获取自定义字段：

```tsx
// app/api/chat/route.ts
export async function POST(req: Request) {
  const { messages, temperature, userId } = await req.json();

  const result = streamText({
    model: 'openai/gpt-4.1-mini', // Supports dynamic temperature settings
    messages: await convertToModelMessages(messages),
    temperature, // Use the dynamic temperature from the request
    // ... other configuration
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

更多信息请参阅[聊天机器人请求配置文档](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot/#request-configuration)。

## 延伸阅读 {#ai-sdk-read-more}

- [不受支持的模型版本错误](/zh-doc-ai-sdk/docs/troubleshooting/unsupported-model-version/)：排查迁移至 AI SDK 5 时的 AI_UnsupportedModelVersionError。
- [使用 OpenAI 生成对象失败](/zh-doc-ai-sdk/docs/troubleshooting/no-object-generated-content-filter/)：排查使用 OpenAI 结构化输出时不兼容的 Zod schema 类型导致 finish reason 为 content-filter 的 NoObjectGeneratedError。
- [缺少工具结果错误](/zh-doc-ai-sdk/docs/troubleshooting/missing-tool-results-error/)：如何修复使用 AI SDK 时的 "Tool results are missing for tool calls" 错误。
- [存储消息时提示词缓存未命中](/zh-doc-ai-sdk/docs/troubleshooting/prompt-cache-misses-with-stored-messages/)：如何修复从不保留 JSON 对象键顺序的数据库加载对话历史时的提示词缓存未命中。
