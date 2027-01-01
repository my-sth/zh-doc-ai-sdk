---
title: "缺少工具结果错误"
slug: "docs/troubleshooting/missing-tool-results-error"
original: "https://ai-sdk.dev/docs/troubleshooting/missing-tool-results-error"
sourceHash: "4cc31c5e42676ed821f42bb925f14484c427811d9244cf3441626a839ded36d5"
---

## 问题 {#issue}

遇到 `AI_MissingToolResultsError` 错误，其消息类似：

> Tool results are missing for tool calls: ...

## 原因 {#cause}

尝试向大语言模型（LLM）发送新消息，但上一轮对话中仍有尚未处理完毕的待定工具调用时，会发生此错误。

AI SDK 的核心逻辑会在继续执行前校验对话历史中的所有 `tool-call` 片段是否已处理完毕。所谓“已处理完毕”通常意味着：

1. 工具已执行，并且 `tool-result` 已添加到历史记录中。
2. 或者工具调用已触发 `tool-approval-response`（使用工具审批时）。

如果发现某个工具调用没有对应的结果或审批响应，就会抛出该错误，以防向模型发送无效的对话历史。

## 解决方案 {#solution}

确保对话历史中的每个工具调用都得到了正确处理。

### 1. 提供工具结果 {#provide-tool-results}

对于标准工具调用，请确保提供工具执行的输出。

```typescript
const messages = [
  { role: 'user', content: 'What is the weather in NY?' },
  {
    role: 'assistant',
    content: [
      {
        type: 'tool-call',
        toolCallId: 'call_123',
        toolName: 'getWeather',
        input: { location: 'New York' },
      },
    ],
  },
  // You MUST include this tool message with the result:
  {
    role: 'tool',
    content: [
      {
        type: 'tool-result',
        toolCallId: 'call_123',
        toolName: 'getWeather',
        output: { type: 'text', value: 'Sunny, 25°C' },
      },
    ],
  },
  // Now you can add a new user message
  { role: 'user', content: 'And in London?' },
];
```

### 2. 处理工具审批 {#handle-tool-approvals}

如果使用工具审批工作流，请确保包含 `tool-approval-response`。

```typescript
const messages = [
  // ... assistant requests tool execution (needs approval)
  {
    role: 'tool',
    content: [
      {
        type: 'tool-approval-response',
        approvalId: 'approval_123',
        approved: true, // or false
      },
    ],
  },
];
```

## 延伸阅读 {#ai-sdk-read-more}

- [Model 无法分配给类型 “LanguageModelV1”](/zh-doc-ai-sdk/docs/troubleshooting/model-is-not-assignable-to-type/)：排查模型不兼容相关的错误。
- [TypeScript 错误 “Cannot find namespace 'JSX'”](/zh-doc-ai-sdk/docs/troubleshooting/typescript-cannot-find-namespace-jsx/)：排查 TypeScript 与 JSX 相关的错误。
- [React 错误 “Maximum update depth exceeded”](/zh-doc-ai-sdk/docs/troubleshooting/react-maximum-update-depth-exceeded/)：排查超过最大更新深度相关的错误。
- [Jest：找不到模块 '@ai-sdk/rsc'](/zh-doc-ai-sdk/docs/troubleshooting/jest-cannot-find-module-ai-rsc/)：排查 Jest 中找不到 '@ai-sdk/rsc' 模块的 AI SDK 错误。
