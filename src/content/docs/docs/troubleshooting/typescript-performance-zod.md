---
title: "Zod 与 AI SDK 5 的 TypeScript 性能问题"
slug: "docs/troubleshooting/typescript-performance-zod"
original: "https://ai-sdk.dev/docs/troubleshooting/typescript-performance-zod"
sourceHash: "eec2d3fe14cc0b78361f4d2f504e1b33a262fbcb72c0e930b02ffbf861548506"
---

## 问题 {#issue}

将 AI SDK 5 与 Zod 配合使用时，可能会遇到：

- TypeScript 服务器崩溃或卡住
- 导入 AI SDK 函数的文件类型检查极其缓慢
- 出现 "Type instantiation is excessively deep and possibly infinite"（类型实例化过深，可能是无限的）之类的错误消息
- 处理 AI SDK 代码时 IDE 无响应

## 背景 {#background}

AI SDK 5 对 Zod 版本有特定的兼容性要求。通过标准导入路径（`import { z } from 'zod'`）导入 Zod 时，TypeScript 的类型推断可能变得过于复杂，导致性能下降或崩溃。

## 解决方案 {#solution}

### 升级 Zod 至 4.1.8 或更高版本 {#upgrade-zod-to-418-or-later}

首选方案是将 Zod 升级到 4.1.8 或更高版本，其中修复了这一模块解析问题：

```bash
pnpm add zod@^4.1.8
```

该版本解决了底层问题：不同的模块解析设置会导致 TypeScript 将相同的 Zod 声明加载两次，从而引发代价高昂的结构类型比较。

### 其他方案：更新 TypeScript 配置 {#alternative-update-typescript-configuration}

如果无法升级 Zod，可以更新 `tsconfig.json`，使用 `moduleResolution: "nodenext"`：

```json
{
  "compilerOptions": {
    "moduleResolution": "nodenext"
    // ... other options
  }
}
```

这样既能解决 TypeScript 性能问题，又可以继续使用标准的 Zod 导入方式。

## 延伸阅读 {#ai-sdk-read-more}

- [useChat 中重复的 assistant 消息](/zh-doc-ai-sdk/docs/troubleshooting/repeated-assistant-messages/)：排查 useChat 与 streamText 配合使用时重复的 assistant 消息。
- [流中止时未调用 onEnd](/zh-doc-ai-sdk/docs/troubleshooting/stream-abort-handling/)：排查使用 toUIMessageStream 的流中止时 onEnd 回调未执行的问题。
- [工具调用与结构化输出](/zh-doc-ai-sdk/docs/troubleshooting/tool-calling-with-structured-outputs/)：排查工具调用和结构化输出生成结合使用时的问题。
- [中止和可恢复流](/zh-doc-ai-sdk/docs/troubleshooting/abort-breaks-resumable-streams/)：排查可恢复流的中止与停止行为。
