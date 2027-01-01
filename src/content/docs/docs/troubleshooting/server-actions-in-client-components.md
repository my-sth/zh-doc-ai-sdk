---
title: "客户端组件中的 Server Actions"
slug: "docs/troubleshooting/server-actions-in-client-components"
original: "https://ai-sdk.dev/docs/troubleshooting/server-actions-in-client-components"
sourceHash: "ce96edff0ab8db04b2bb458cef9957346ad97d8278d458e1bc7aaa30d2a0c033"
---

可以在客户端组件中使用 Server Actions，但有时会遇到以下问题。

## 问题 {#issue}

不允许在客户端组件中定义内联的、带有 `"use server"` 注解的 Server Actions。

## 解决方案 {#solution}

要在客户端组件中使用 Server Actions，可以采用以下方式之一：

- 从顶部带有 `"use server"` 的独立文件中导出。
- 通过 props 从服务端组件传递下来。
- 组合实现 [`createAI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-ai/) 和 [`useActions`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-actions/) Hook，以访问它们。

进一步了解 [Server Actions 和 Mutations](https://nextjs.org/docs/app/api-reference/functions/server-actions#with-client-components)。

```ts title='actions.ts'
'use server';

import { generateText } from 'ai';

export async function getAnswer(question: string) {
  'use server';

  const { text } = await generateText({
    model: "anthropic/claude-sonnet-5.5",
    prompt: question,
  });

  return { answer: text };
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [Streamable UI 错误](/zh-doc-ai-sdk/docs/troubleshooting/streamable-ui-errors/)：排查可流式传输 UI 相关的错误。
- [工具调用缺少结果错误](/zh-doc-ai-sdk/docs/troubleshooting/tool-invocation-missing-result/)：使用未提供 execute 函数的工具时，如何修复 “ToolInvocation must have a result” 错误。
- [部署后流式传输不工作](/zh-doc-ai-sdk/docs/troubleshooting/streaming-not-working-when-deployed/)：排查已部署应用的流式传输问题。
- [代理后流式传输不工作](/zh-doc-ai-sdk/docs/troubleshooting/streaming-not-working-when-proxied/)：排查使用代理的应用中的流式传输问题。
