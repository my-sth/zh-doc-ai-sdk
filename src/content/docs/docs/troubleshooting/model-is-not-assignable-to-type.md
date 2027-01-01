---
title: "Model 无法分配给类型 “LanguageModelV1”"
slug: "docs/troubleshooting/model-is-not-assignable-to-type"
original: "https://ai-sdk.dev/docs/troubleshooting/model-is-not-assignable-to-type"
sourceHash: "0c89f66b7f923802490c8799a4a3981b599a68bfa45a5a1ead0a34a3645f48a3"
---

## 问题 {#issue}

更新 AI SDK 后，出现以下错误：`Type 'SomeModel' is not assignable to type 'LanguageModelV1'.`

`EmbeddingModelV4` 也可能出现类似的错误。

## 背景 {#background}

模型规范有时会增加新功能，这可能与较旧版本的供应商包产生不兼容。

## 解决方案 {#solution}

将供应商包和 AI SDK 更新至最新版本。

## 延伸阅读 {#ai-sdk-read-more}

- [React 错误 “Maximum update depth exceeded”](/zh-doc-ai-sdk/docs/troubleshooting/react-maximum-update-depth-exceeded/)：排查超过最大更新深度相关的错误。
- [Jest：找不到模块 '@ai-sdk/rsc'](/zh-doc-ai-sdk/docs/troubleshooting/jest-cannot-find-module-ai-rsc/)：排查 Jest 中找不到 '@ai-sdk/rsc' 模块的 AI SDK 错误。
- [处理大量图像时内存占用过高](/zh-doc-ai-sdk/docs/troubleshooting/high-memory-usage-with-images/)：排查使用 generateText 或 streamText 处理大量图像时内存占用过高的问题。
- [故障排查](/zh-doc-ai-sdk/docs/troubleshooting/)：AI SDK 常见问题的故障排查信息。
