---
title: "DevTools"
slug: "docs/ai-sdk-core/devtools"
original: "https://ai-sdk.dev/docs/ai-sdk-core/devtools"
sourceHash: "4ed798c80c676d5bfcb339f9fc63721104183f608bd872b5ad8d5f029886baec"
---

:::warning[注意]
AI SDK DevTools 仅用于本地开发，不要在生产环境使用。
:::

AI SDK DevTools 可让你全面了解通过 [`generateText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/)、[`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 和 [`ToolLoopAgent`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool-loop-agent/) 发起的 AI SDK 调用。它能够通过 Web UI 帮助你调试和检查 LLM 请求、响应、工具调用和多步骤交互。

DevTools 由两部分组成：

1. **遥测集成**：通过[遥测](/zh-doc-ai-sdk/docs/ai-sdk-core/telemetry/)系统从 AI SDK 调用中捕获运行及步骤。
2. **查看器**：检查捕获数据的 Web UI。

## 安装 {#installation}

安装 DevTools 包：

```bash
pnpm add @ai-sdk/devtools
```

## 环境要求 {#requirements}

- AI SDK v7（`ai@latest`）
- 兼容 Node.js 的运行时

## 使用 DevTools {#using-devtools}

### 注册集成 {#register-the-integration}

全局注册 `DevToolsTelemetry`，让它捕获所有 AI SDK 调用：

```ts
import { registerTelemetry } from 'ai';
import { DevToolsTelemetry } from '@ai-sdk/devtools';

registerTelemetry(DevToolsTelemetry());
```

注册集成后会自动启用遥测，无须对每次调用进行单独配置：

```ts
import { generateText } from 'ai';

const result = await generateText({
  model: openai('gpt-6-astra'),
  prompt: 'What cities are in the United States?',
});
```

也可以将集成传给单次调用，而不进行全局注册：

```ts {7-9}
import { streamText } from 'ai';
import { DevToolsTelemetry } from '@ai-sdk/devtools';

const result = streamText({
  model: openai('gpt-6-astra'),
  prompt: 'Hello!',
  telemetry: {
    integrations: [DevToolsTelemetry()],
  },
});
```

### 启动查看器 {#launch-the-viewer}

启动 DevTools 查看器：

```bash
npx @ai-sdk/devtools@latest
```

打开 `http://localhost:4983`，查看 AI SDK 交互。

### 选择查看器主题 {#choose-a-viewer-theme}

查看器默认采用深色主题。使用查看器页头的主题按钮，在深色主题和浅色主题之间切换。你的选择会保存在浏览器中，下次从相同 origin 打开查看器时还原。

### 在 Monorepo 中使用 {#monorepo-usage}

如果你采用 Monorepo 结构（例如 Turborepo、Nx），请在运行 AI SDK 代码的同一个工作区中启动 DevTools。

例如，若 API 位于 `apps/api`，则运行：

```bash
cd apps/api
npx @ai-sdk/devtools@latest
```

显式指定 `@latest` 标签能确保 `npx` 安装可执行的副本，而不是选择一个其二进制入口并未链接到工作区的传递依赖。

## 捕获的数据 {#captured-data}

DevTools 会从 AI SDK 调用中捕获以下信息：

- **输入参数与提示词**：查看发送给 LLM 的完整输入。
- **输出内容与工具调用**：检查生成的文本、工具调用及工具结果。
- **媒体预览**：查看提示词、工具输入与工具输出中的图像、音频和视频。
- **Token 用量与耗时**：监控资源消耗以及性能。
- **原始供应商数据**：启用请求/响应体保留时，访问供应商请求和响应 payload。

### 媒体预览 {#media-previews}

DevTools 识别当前的 `file` 内容片段，也识别已弃用的工具结果别名 `image-*`、`file-*` 和 `media`。内联图像、音频和视频数据会直接预览，同时保留所捕获的 JSON 结构和元数据，供进一步检查。查看器每个值最多显示 8 个预览，最多遍历 12 层嵌套，最多嵌入 5 MiB 的内联预览。查看器会截断更长的 JSON 字符串，避免重复保留大型 base64 payload。识别为携带媒体的字段中的二进制值以 base64 格式持久化，使其仍可预览；不相关的二进制值则保留正常的 JSON 表示形式。

例如，工具可以通过 `toModelOutput` 返回媒体：

```ts
import { tool } from 'ai';
import { z } from 'zod';

const captureScreenshot = tool({
  inputSchema: z.object({}),
  execute: async () => ({
    base64: await captureScreenshotAsBase64(),
  }),
  toModelOutput: ({ output }) => ({
    type: 'content',
    value: [
      {
        type: 'file',
        filename: 'screenshot.png',
        mediaType: 'image/png',
        data: { type: 'data', data: output.base64 },
      },
    ],
  }),
});
```

远程 `http` 和 `https` 媒体不会自动加载。选择查看器中的 **Load preview（加载预览）**，即可使用匿名 CORS 且不发送 Referer 的方式获取媒体。跨源浏览器凭据会被省略，但浏览器可能仍会发送同源凭据。包含嵌入式用户名或密码的 URL 会被拒绝。对于不受支持的媒体、供应商引用、格式错误的值、不安全的 URL scheme 和超过预览上限的内联值，仍保留 JSON 与元数据作为回退，不嵌入预览。

遥测自动启用，但 AI SDK 7 默认不在步骤结果中包含原始请求和响应体。要让 DevTools 可以访问 `generateText` 的这些数据，在调用时启用请求/响应体保留：

```ts {4-7}
const result = await generateText({
  model: openai('gpt-6-astra'),
  prompt: 'Hello!',
  include: {
    requestBody: true,
    responseBody: true,
  },
});
```

`ToolLoopAgent` 的构造函数接受相同的 `include` 设置。对于 `streamText` 和 `ToolLoopAgent.stream()`，仅能保留请求体；使用 `include: { requestBody: true }`。

### 运行与步骤 {#runs-and-steps}

DevTools 将捕获的数据组织为运行和步骤：

- **运行（Run）**：按初始提示词分组的一次完整多步骤 AI 交互。
- **步骤（Step）**：一次运行中的单次 LLM 调用（例如一次 `generateText` 或 `streamText` 调用）。

工具调用或智能体循环等产生的多步骤交互会被归为包含多个步骤的一次运行。嵌套的子智能体调用会关联到父级运行，因此很容易追踪完整执行树。

## 工作原理 {#how-it-works}

`DevToolsTelemetry` 集成接入 AI SDK [遥测](/zh-doc-ai-sdk/docs/ai-sdk-core/telemetry/)生命周期，捕获所有 `generateText`、`streamText`、`generateObject` 和 `streamObject` 调用。捕获的数据存储在本地 JSON 文件（`.devtools/generations.json`）中，并通过基于 Hono 和 React 构建的 Web UI 提供。

集成会自动将 `.devtools` 加入 `.gitignore` 文件。请确认 `.devtools` 已列入 `.gitignore`，以保证不会将敏感 AI 交互数据提交至代码仓库。

## 安全注意事项 {#security-considerations}

DevTools 将所有 AI 交互保存在本地纯文本文件中，包括：

- 用户提示词与消息。
- LLM 响应。
- 工具调用参数和结果。
- 启用请求/响应体保留时的 API 请求与响应数据。

**仅在本地开发环境使用 DevTools。** 不要在生产环境或处理敏感数据时启用 DevTools。

## 延伸阅读 {#ai-sdk-read-more}

- [概述](/zh-doc-ai-sdk/docs/ai-sdk-core/overview/)：AI SDK Core 概述。
- [生成文本](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-text/)：学习如何使用 AI SDK 生成文本。
- [生成结构化数据](/zh-doc-ai-sdk/docs/ai-sdk-core/generating-structured-data/)：学习如何使用 AI SDK 生成结构化数据。
- [工具调用](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)：学习如何使用 AI SDK Core 进行工具调用与多步骤调用（使用 stopWhen）。
