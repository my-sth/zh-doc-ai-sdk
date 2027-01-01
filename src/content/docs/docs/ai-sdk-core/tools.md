---
title: "工具"
slug: "docs/ai-sdk-core/tools"
original: "https://ai-sdk.dev/docs/ai-sdk-core/tools"
sourceHash: "9ecafa8b597236047de0cedd45fcdefa40615d230166c86316089c2c9925f223"
---

AI SDK 为 Agent 和应用提供第一方工具。每个工具都包含输入 Schema、面向模型的描述和执行逻辑，可直接与 `generateText`、`streamText` 或 `ToolLoopAgent` 配合使用。这些工具适用于任何支持函数调用的模型。

从各自独立的 `@ai-sdk/tool-*` 包安装工具。

有关定义自定义工具及配置工具执行的方式，参见[工具与工具调用](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)。

## Bash 工具 {#bash-tool}

`createBashTool` 让 Agent 执行 Bash 命令来搜索、分析和转换文件。在 Agent 或生成调用中通过 `experimental_sandbox` 传入一个 `Experimental_SandboxSession`，以选择命令的运行位置。内存环境可使用 `@ai-sdk/sandbox-just-bash`，Vercel Sandbox 可使用 `@ai-sdk/sandbox-vercel`，也可以使用自己的实现。该工具并不直接依赖这两种运行时中的任何一种。

### 安装 {#installation}

安装工具及所需的沙箱适配器。以下示例使用 just-bash：

```bash
pnpm add ai @ai-sdk/tool-bash @ai-sdk/sandbox-just-bash
```

要求 Node.js 22.13 或更高版本。

### 用法 {#usage}

```ts
import { createJustBashNetworkSandboxSession } from '@ai-sdk/sandbox-just-bash';
import { createBashTool } from '@ai-sdk/tool-bash';
import { generateText, isStepCount } from 'ai';

const bash = createBashTool();
const session = await createJustBashNetworkSandboxSession();

try {
  const sandbox = session.restricted();
  await sandbox.writeTextFile({
    path: 'notes.txt',
    content: 'Apples: 10\nPears: 20\n',
  });

  const result = await generateText({
    model, // Your configured model with function calling support.
    tools: { bash },
    experimental_sandbox: sandbox,
    stopWhen: isStepCount(5),
    prompt: 'Read notes.txt and write a summary to summary.txt.',
  });

  console.log(result.text);
  console.log(await sandbox.readTextFile({ path: 'summary.txt' }));
} finally {
  await session.destroy();
}
```

### Vercel Sandbox {#vercel-sandbox}

安装 `@ai-sdk/sandbox-vercel` 和 `@vercel/sandbox` 以使用已有的原生 Vercel Sandbox。通过适配器包装它，再经 `experimental_sandbox` 传入：

```ts
import { createVercelSandboxSessionFromNativeSandbox } from '@ai-sdk/sandbox-vercel';
import { createBashTool } from '@ai-sdk/tool-bash';
import { Sandbox } from '@vercel/sandbox';
import { generateText, isStepCount } from 'ai';

const bash = createBashTool();
const nativeSandbox = await Sandbox.create();

try {
  const sandbox = createVercelSandboxSessionFromNativeSandbox(nativeSandbox);
  await sandbox.writeTextFile({
    path: 'notes.txt',
    content: 'Hello from Vercel Sandbox',
  });

  const result = await generateText({
    model,
    tools: { bash },
    experimental_sandbox: sandbox,
    stopWhen: isStepCount(5),
    prompt: 'Read notes.txt.',
  });
  console.log(result.text);
} finally {
  await nativeSandbox.stop();
}
```

也可以通过 `@ai-sdk/sandbox-vercel` 中的 `createVercelNetworkSandboxSession()` 创建托管会话，并通过 `experimental_sandbox` 传递 `session.restricted()`。对于已有的原生 just-bash `Sandbox`，使用 `@ai-sdk/sandbox-just-bash` 中的 `createJustBashSandboxSessionFromNativeSandbox()`。原生运行时实例需要各自的适配器；自定义 `Experimental_SandboxSession` 则可直接作为 `experimental_sandbox` 传入。

### 选项 {#options}

`createBashTool()` 接收可选的配置对象：

- `workingDirectory?`（`string`）：每条命令的绝对起始目录，必要时在执行沙箱中创建。省略时使用沙箱的默认目录。
- `maxOutputLength?`（`number`）：正整数，限制每个输出流在截断提示之前保留的字符数。默认为 `30000`。
- `timeout?`（`number`）：每次命令执行的超时时间，以毫秒为单位（`1` 至 `2147483647` 的整数）。默认不设工具级超时。

模型以 `{ command: string }` 调用工具，并收到 `{ stdout, stderr, exitCode }`。非零退出码也会返回给模型，便于检查错误并恢复。AI SDK 的取消信号会转发给会话。工具保留 stdout 和 stderr 的前 `maxOutputLength` 个字符，并报告被省略的字符数。命令仍会执行至结束。

Vercel Sandbox 在收到额外输出时会直接丢弃。just-bash 在自身限制范围内缓冲输出，而自定义沙箱可能在工具截断前返回完整输出。这个设置不限制命令的执行时长或沙箱内部的内存用量。

### 命令超时 {#command-timeout}

设置 `timeout` 可取消运行时间超过指定时长的命令：

```ts
const bash = createBashTool({ timeout: 10_000 });
```

每条命令从开始执行时获得独立的超时时限，包括工作目录的准备过程。等待模型输出或审批的时间不计入其中。超时信号与调用方的中止信号合并，任意一个都可以取消命令。沙箱必须遵守取消要求。沙箱的结果或错误将原样传回；例如，just-bash 在运行中的命令被取消时返回退出码 `124`。省略该选项时，SDK 和沙箱本身的超时设置仍然有效。

### 文件与生命周期 {#files-and-lifecycle}

除非提供 `workingDirectory`，命令会使用沙箱的默认工作目录。创建工具不需要沙箱，也不会执行任何命令。若指定了工作目录，必要时会在本次调用所提供的沙箱中，在每次执行前创建它。

在运行工具之前，使用 `sandbox.writeTextFile({ path, content })` 准备初始文件。如果指定了工作目录，请使用绝对路径将文件写入该目录。

沙箱决定命令可以访问哪些文件。可用程序、网络访问、Shell 状态和持久性取决于提供的沙箱。其描述根据当前的 `experimental_sandbox` 解析，并加入工具指令。

使用同一会话的工具共享文件。创建工具不会重置已有文件，也不会创建新沙箱。独立工作流应使用不同会话。同一个工具可以在不同的调用中配合不同沙箱使用。调用方负责创建、重新连接及销毁沙箱。如果缺少 `experimental_sandbox`，执行时会返回明确的错误。

`createBashTool()` 同步返回工具，可直接作为 `tools: { bash }` 使用。通过提供的沙箱的 `readTextFile({ path })` 读取生成的文本文件；文件不存在时返回 `null`。相对路径如何解析取决于沙箱适配器；just-bash 基于默认目录解析路径。如果指定工作目录，应使用绝对路径读取其中的文件。同一会话还提供其他文件操作。

## 网页获取工具 {#web-fetch-tool}

`createWebFetchTool` 让 Agent 通过 URL 读取网页和文档。

### 安装 {#installation-1}

```bash
pnpm add ai @ai-sdk/tool-web-fetch
```

要求 Node.js 22.13 或更高版本。

### 用法 {#usage-1}

```ts
import { createWebFetchTool } from '@ai-sdk/tool-web-fetch';
import { generateText, isStepCount } from 'ai';

const result = await generateText({
  model, // Your configured model with function calling support.
  tools: { webFetch: createWebFetchTool() },
  stopWhen: isStepCount(5),
  prompt: 'Summarize https://ai-sdk.dev/docs/introduction.',
});
```

### 选项 {#options-1}

`createWebFetchTool()` 接收可选的配置对象：

- `allowedDomains?`（`string[]`）：仅从这些域名及其子域名获取内容，例如 `['example.com']`。列出 `docs.example.com` 等子域名，可以仅允许该子域名。该限制也适用于重定向。不能与 `blockedDomains` 同时使用。
- `blockedDomains?`（`string[]`）：禁止从这些域名及其子域名获取内容。也适用于重定向。
- `requireUrlInUserMessage?`（`boolean`）：仅允许模型请求出现在用户消息中的 URL。指令、系统消息、助手消息和工具结果中的 URL 不计入其中。仍会跟随允许 URL 的 HTTP 重定向，但受域名过滤及地址校验约束。默认为 `false`。
- `maxLength?`（`number`）：单次调用允许返回的最大 UTF-16 代码单元数。若限制为 1 且第一个字符由两个代码单元组成，仍会返回完整字符。默认为 `50000`。
- `maxBytes?`（`number`）：最大响应大小，以字节为单位。默认为 10 MiB。
- `timeout?`（`number`）：获取每个 URL 的超时时间，以毫秒为单位，包括重定向。默认为 `30000`。
- `fetch?`（`FetchFunction`）：自定义 fetch 实现，例如通过代理发送请求。它必须自行验证解析后的地址。
- `defuddleOptions?`（`DefuddleOptions`）：[defuddle](https://github.com/kepano/defuddle) HTML 内容提取器的选项，例如 `contentSelector`。

模型通过 `{ url: string, offset?: number }` 调用工具，并接收下列结果之一：

- `{ type: 'document', url, finalUrl, contentType, title?, content, offset, totalLength, nextOffset? }`，适用于 HTML 和文本。
- `{ type: 'error', url, errorCode, message, statusCode? }`，适用于获取失败的情况。

错误会作为结果返回，从而让模型恢复执行，例如尝试另一个 URL。

模型收到的文档以文本形式呈现，首先是 URL、标题和内容类型，然后是文档内容。AI SDK 的取消操作会中止请求。

`createWebFetchTool()` 直接返回工具，可作为 `tools: { webFetch }` 使用。

### 内容处理 {#content-handling}

请求使用 `Accept: text/markdown` 请求头优先获取 Markdown，许多文档站点都支持该格式。否则，通过 [defuddle](https://github.com/kepano/defuddle) 将 HTML 页面转换为 Markdown，移除导航、页脚及其他模板化内容。纯文本、JSON、XML 和 CSV 等文本格式原样返回。不支持 PDF、图片、音频、视频及其他二进制格式。

工具不会执行 JavaScript。在浏览器中渲染内容的页面可能返回很少或没有内容，此时模型会收到提示，说明页面可能需要 JavaScript。

提取器有时会选错页面区域。如果获取的是结构已知的页面，可设置 `defuddleOptions.contentSelector` 选择主要内容元素：

```ts
const webFetch = createWebFetchTool({
  defuddleOptions: { contentSelector: 'article' },
});
```

超过 `maxLength` 的内容会被截断。模型会收到提示，让它再次调用工具并传入 `offset` 以继续读取。偏移量按 UTF-16 代码单元计算。如果偏移量落在代理对（surrogate pair）内部，工具会从该字符的起始位置开始，并在结果中报告调整后的 `offset`。

转换后的文档在每个工具实例中缓存数分钟，因此使用偏移量读取时无需重新获取页面。

### 安全性 {#security}

工具发出不带 Cookie 或凭据的 GET 请求，并拒绝包含凭据的 URL。每次请求及重定向都会校验私有和保留地址，例如以 IP 字面量或被阻止的本地主机名出现的 `localhost` 与云元数据端点。默认传输实现不会校验 DNS 解析结果。在 Node.js 中，注入 `guarded-fetch` 可以阻止解析到私有地址的主机名以及 DNS 重绑定，除非你的应用控制目标地址，或已经通过 fetch 实现或网络出口策略提供等效的 SSRF 防护。由模型选择的 URL 始终是不可信的：

```ts
import { createGuardedFetch } from 'guarded-fetch';
import { createWebFetchTool } from '@ai-sdk/tool-web-fetch';

const fetch = createGuardedFetch();
const webFetch = createWebFetchTool({ fetch });
// Reuse the transport and call await fetch.close() at application shutdown.
```

请在平台层限制网络出口，尤其是在其他运行时中。参见[安全获取 URL](/zh-doc-ai-sdk/docs/advanced/secure-url-fetching/)。

获取的内容是不可信的，且可能包含提示词注入。当 Agent 可以访问私有数据时，模型也可能被指示将这些数据发送至其他站点，例如放入 URL 查询字符串。通过 `allowedDomains` 限制获取范围，启用 `requireUrlInUserMessage` 使模型只能请求用户消息中的 URL，或要求[工具审批](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/#tool-execution-approval)。

`requireUrlInUserMessage` 检查模型最初请求的 URL，并忽略工具结果中的 URL，因此在该模式下，模型无法跟随搜索结果或已获取页面中的链接。从用户提供的 URL 发出的 HTTP 重定向仍会被跟随，但受 `allowedDomains`、`blockedDomains` 和地址校验限制。如果还希望限制重定向目标，请将 `requireUrlInUserMessage` 与 `allowedDomains`（以及 Node.js 上的 `guarded-fetch`）结合使用。

## 延伸阅读 {#ai-sdk-read-more}

- [提示词工程](/zh-doc-ai-sdk/docs/ai-sdk-core/prompt-engineering/)：了解如何使用 AI SDK Core 开发提示词。
- [上下文压缩](/zh-doc-ai-sdk/docs/ai-sdk-core/compaction/)：在 AI SDK Core、ToolLoopAgent 或自定义 Agent 循环中压缩长期模型对话的可组合消息辅助函数。
- [设置](/zh-doc-ai-sdk/docs/ai-sdk-core/settings/)：了解如何配置 AI SDK。
- [推理](/zh-doc-ai-sdk/docs/ai-sdk-core/reasoning/)：了解如何通过顶层 reasoning 参数控制不同供应商的推理行为。
