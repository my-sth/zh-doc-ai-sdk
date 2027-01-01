---
title: "Jest：找不到模块 '@ai-sdk/rsc'"
slug: "docs/troubleshooting/jest-cannot-find-module-ai-rsc"
original: "https://ai-sdk.dev/docs/troubleshooting/jest-cannot-find-module-ai-rsc"
sourceHash: "49ebb3ccf3a5ed91371e1717c50c67bb92fdf4c7359f341c183e5e2b84a93beb"
---

## 问题 {#issue}

正在使用 AI SDK RSC，并通过 Jest 为 RSC 组件编写测试。

遇到以下错误：`Cannot find module '@ai-sdk/rsc'`。

## 解决方案 {#solution}

通过更新 Jest 配置中的 `moduleNameMapper`，配置模块解析：

```json title="jest.config.js"
"moduleNameMapper": {
  "^@ai-sdk/rsc$": "<rootDir>/node_modules/@ai-sdk/rsc/dist"
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [故障排查](/zh-doc-ai-sdk/docs/troubleshooting/)：AI SDK 常见问题的故障排查信息。
- [Azure OpenAI 流式传输缓慢](/zh-doc-ai-sdk/docs/troubleshooting/azure-stream-slow/)：了解如何排查 Azure OpenAI 流式传输缓慢的问题。
- [客户端组件中的 Server Actions](/zh-doc-ai-sdk/docs/troubleshooting/server-actions-in-client-components/)：排查客户端组件中 Server Actions 相关的错误。
- [useChat/useCompletion 流输出为 0:... 而非文本](/zh-doc-ai-sdk/docs/troubleshooting/strange-stream-output/)：如何修复 UI 中异常的流输出。
