---
title: "AI SDK Workflow"
slug: "docs/reference/ai-sdk-workflow"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-workflow"
sourceHash: "bceb69e75db834318b56d806903a83717ac1d3d9c86fc4393f2806719b12ab60"
---

[`@ai-sdk/workflow`](/zh-doc-ai-sdk/docs/agents/workflow-agent/) 提供 `WorkflowAgent` 类，用于构建在工作流中运行的持久、可恢复的 AI Agent。它负责工具 schema 序列化、工作流步骤边界和内置工具审批流程。

- [WorkflowAgent](/zh-doc-ai-sdk/docs/reference/ai-sdk-workflow/workflow-agent/)：创建支持工具调用、流式传输及工作流集成的持久 AI Agent。
- [WorkflowChatTransport](/zh-doc-ai-sdk/docs/reference/ai-sdk-workflow/workflow-chat-transport/)：用于基于工作流的应用、支持自动流重连的聊天传输方式。
- [generateVideo](/zh-doc-ai-sdk/docs/reference/ai-sdk-workflow/generate-video/)：使用供应商 webhook 持久生成视频，不进行隐式下载。

## 延伸阅读 {#ai-sdk-read-more}

- [WorkflowChatTransport](/zh-doc-ai-sdk/docs/reference/ai-sdk-workflow/workflow-chat-transport/)：WorkflowChatTransport 类的 API 参考。
- [generateVideo](/zh-doc-ai-sdk/docs/reference/ai-sdk-workflow/generate-video/)：在工作流中持久生成视频的 API 参考。
- [AI SDK Errors](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/)：AI SDK 错误类和类型化错误处理的参考。
- [AI_APICallError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-api-call-error/)：了解如何修复 AI_APICallError。
