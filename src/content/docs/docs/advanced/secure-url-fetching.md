---
title: "安全地获取 URL"
slug: "docs/advanced/secure-url-fetching"
original: "https://ai-sdk.dev/docs/advanced/secure-url-fetching"
sourceHash: "0c2a58c43b96ca8a318d907a4dd611ae9c794aecf81074f9d5f233ef8def68ae"
---

许多供应商会在**响应体中返回 URL**，例如需要下载的生成图片、音频或视频，或者用于查询任务状态的轮询 URL。AI SDK 会在服务端获取这些资源，并将结果返回给你的代码。由于 URL 来自外部服务，恶意或已遭入侵的供应商（或者任何能够篡改响应的人）可能让 URL 指向内部地址，例如云元数据端点（`http://169.254.169.254/…`）、私有主机（`http://10.0.0.5/…`）或 `localhost`。

SDK 在获取响应提供的 URL 之前会进行校验。这些自动检查会检查 URL 和字面 IP 地址，但不会解析 DNS。

**DNS 防护需要主动启用。** SDK 使用你配置的 `fetch` 或运行时的全局 `fetch`，包括在 Node.js 中也是如此。看似公开的主机名仍可能解析到私有地址，而默认传输层无法阻止 DNS 重绑定。对于需要获取不可信 URL 的应用，请在 Node.js 上使用 [`guarded-fetch`](#opt-in-dns-protection-on-nodejs)，和/或在网络层限制出站流量。SDK 核心不依赖 Undici。

对于需要身份验证的任务状态轮询，供应商可以根据已配置的 API 端点构造第一个 URL。SDK 信任该配置的源以发起初始请求，但会手动跟随并校验离开该源的每一次重定向。MiniMax、Kling AI 和 ByteDance 的视频轮询使用这种受保护的路径。

## 何时使用受保护的传输层 {#when-to-use-a-guarded-transport}

只要服务端需要获取由用户、模型、工具或外部服务提供的 URL，就应在 Node.js 上使用 `guarded-fetch`，除非目标地址由应用控制，或者你的 fetch 实现或网络出站策略已经提供了等效的 SSRF（服务端请求伪造）防护。这包括提示词中的图片和文件 URL、远程聊天附件、工具结果文件、生成的媒体下载，以及用户配置的远程 MCP 服务器。

仅有身份验证，并不能让用户提供的 URL 变得可信。模型选择的 URL 或从文档中提取的 URL 仍是不可信输入。只有当应用能够控制请求的目标地址时，才应信任该目标。仅检查 URL 语法，或在调用 fetch 前单独进行 DNS 查询，都不能提供连接建立时的 DNS 防护。

应在请求实际发生下载的位置配置传输层：供应商的 `fetch` 设置适用于供应商发起的请求，而[核心文件下载](#core-file-downloads)使用独立的钩子。通过 `transport.fetch` 配置内置 [MCP 传输层](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-tools/#securing-remote-server-urls)；自定义工具和传输层需要自己的 fetch 配置。直接传给模型供应商的 URL 由该服务获取，不经过你的服务端传输层。

## SDK 提供哪些防护 {#what-the-sdk-protects-against}

当 SDK 获取从供应商响应中取得的 URL 时，它会：

- **拒绝私有、环回和链路本地 IP 字面量**：包括 IPv4（`10/8`、`172.16/12`、`192.168/16`、`127/8`、`169.254/16`、CGNAT、组播等）和对应的 IPv6 地址范围，以及 `localhost`、以 `.local`、`.localhost` 和 `.internal` 结尾的主机名。非 HTTP(S) 协议也会被拒绝。
- **重新校验每一跳重定向**：通过校验的 URL 如果随后重定向到内部地址，也会被拦截；绝不会盲目跟随重定向。
- **拒绝服务端下载时的 HTTPS 降级**：从 HTTPS 到 HTTP 的重定向会在请求不安全目标之前被拦截，即使目标匹配 `trustedOrigin`。仍支持初始 HTTP URL 和从 HTTP 升级到 HTTPS。
- **移除有风险的请求头**：请求发出之前会移除代理转发、云元数据以及 Cookie 相关请求头。
- **跨源时移除凭据**：调用方提供的请求头（包括 `Authorization`、`Cookie` 和供应商专用 API 密钥请求头）不会被发送到与供应商不同源的主机；发生跨源重定向时，除 User-Agent 外，所有这些请求头都会被移除。

被拦截的 URL 会以 `DownloadError` 的形式报错。

## 直接获取不可信 URL {#fetching-untrusted-urls-directly}

在使用 `@ai-sdk/provider-utils` 的自定义集成中，如果 URL 来自响应或其他不可信输入，请使用 `fetchUntrustedUrl`。它会校验 URL 和重定向，并在首次请求时阻止发送凭据和未知的自定义请求头，除非 URL 匹配已配置的源：

```ts
import { fetchUntrustedUrl } from '@ai-sdk/provider-utils';

const response = await fetchUntrustedUrl({
  url: result.downloadUrl,
  headers: {
    authorization: `Bearer ${apiKey}`,
    accept: 'image/*',
  },
  credentialedOrigin: providerBaseURL,
});
```

这里，只有当初始 URL 与 `providerBaseURL` 同源时，才会发送 `Authorization`。否则，只发送允许列表中的元数据，如 `Accept`、`Range` 和 `User-Agent`。跨源重定向会丢弃除 `User-Agent` 外所有调用方提供的请求头，而且不会在之后的重定向中重新附加凭据。

`credentialedOrigin` 必须来自你的配置，而绝不能来自响应中的 URL。它不会禁用 URL 校验。对于已配置的私有端点，还需传入 `trustedOrigin`；如果省略 `credentialedOrigin`，`fetchUntrustedUrl` 会使用 `trustedOrigin` 作为允许接收凭据的源。可以通过 `untrustedFirstHopHeaders: ['x-protocol-version']` 允许额外的协议元数据。只应列出可以安全地泄露给任何目标的请求头；凭据应使用已配置的源。

现有的 `fetchWithValidatedRedirects` 辅助函数保留其首次请求行为：清理有风险的请求头，但仍会转发身份验证和自定义请求头。切换到 `fetchUntrustedUrl`，即可主动启用首次请求凭据隔离。现有的 `getFromApi` 调用也保留原有行为；如果需要携带凭据获取响应提供的 URL，请传入 `credentialedOrigin`。

## 自托管和本地端点 {#self-hosted-and-local-endpoints}

与**你配置的**供应商端点同源的 URL（例如自定义 `baseURL` 指向自托管或 `localhost` 部署）不受 SDK 的 URL 检查限制，因为它们指向的正是你指定 SDK 与之通信的主机。使用 `createGuardedFetch` 时，还需将该源加入其 `trustedOrigins` 选项，才能允许私有地址。这同样适用于任务状态轮询。任何离开该源的重定向仍会在发出重定向请求前经过校验。

## 在 Node.js 上主动启用 DNS 防护 {#opt-in-dns-protection-on-nodejs}

安装可选的传输层：

```sh
npm install guarded-fetch@^0.3.0
```

将它传递给需要获取不可信 URL 的供应商：

```ts
import { createFal } from '@ai-sdk/fal';
import { createGuardedFetch } from 'guarded-fetch';
import { generateImage } from 'ai';

const fetch = createGuardedFetch();
const fal = createFal({ fetch });

try {
  const result = await generateImage({
    model: fal.image('fal-ai/flux/schnell'),
    prompt: 'A blue cat in Kyoto',
  });
  console.log(result.images);
} finally {
  await fetch.close();
}
```

该传输层在连接器内部检查 DNS 返回的每一个 IPv4 和 IPv6 地址。如果任意一个结果落在 SDK URL 校验器拒绝的地址范围内，请求就会被拒绝。连接器使用这些已经检查过的结果来打开套接字，从而避免在检查与建立连接之间发生第二次 DNS 解析。对于不会触发 DNS 查询的 IP 字面量 URL，它也会进行校验。

受保护的连接器直接通过 DNS 解析 A 和 AAAA 记录，不使用 `/etc/hosts` 或 DNS 搜索域。显式信任的源则使用运行时的普通解析器。

`createGuardedFetch()` 返回一个具有 `close(): Promise<void>` 方法的 fetch 函数。请在多个请求之间复用同一个实例，并在应用关闭时、消费完或取消所有响应体之后关闭它。示例仅执行一次操作便将其关闭。它使用自身的 Undici fetch 和 Agent；全局 fetch 包装器、框架的 fetch 缓存及全局 dispatcher 配置均不适用。

自动重定向已禁用：`redirect: 'follow'`（包括 fetch 的默认行为）会按 `'error'` 处理。SDK 的下载辅助函数使用 `'manual'`，并逐跳校验重定向。直接调用该传输层时，使用 <code v-pre>fetchUntrustedUrl({ url, fetch })</code>，即可利用 SDK 处理重定向和清理请求头的能力。仅使用传输层并不能隔离凭据或限制响应大小。

此包要求 Node.js 20.19 或更高版本。它不适用于浏览器、Bun、Deno、Cloudflare Workers 或框架的 Edge 运行时。请使用运行时支持的传输层，或在相应环境中实施网络出站限制。

### 可信私有端点 {#trusted-private-endpoints}

连接已配置的私有供应商时，显式允许其源：

```ts
const baseURL = 'http://127.0.0.1:8000';
const fetch = createGuardedFetch({ trustedOrigins: [baseURL] });
```

只有完全匹配的源（协议、主机名和端口）才有效；配置项中的路径会被忽略。可信源中的每一条路径都将绕过 URL 目标和 DNS 校验。此选项不会允许其他子域名、端口或重定向目标。绝不能从供应商响应、模型输出或用户输入中派生该配置。仅设置供应商的 `baseURL` 并不会配置传输层的可信源。

### 核心文件下载 {#core-file-downloads}

供应商的 `fetch` 选项适用于由该供应商发起的请求。核心文件下载有独立的钩子，它们都接受 <code v-pre>createDownload({ fetch })</code> 返回的函数：包括 `transcribe` 和 `experimental_generateVideo` 的 `download` 选项，以及 `generateText`、`streamText`、`experimental_decide` 和 `experimental_extract` 的 `experimental_download` 选项。

如果没有提供 `experimental_download`，`experimental_decide` 和 `experimental_extract` 会拒绝 `state` 中的远程文件 URL，并抛出 `DownloadError`。内联字节、Base64 内容和 Data URL 不需要下载钩子。对于不可信 URL，请使用 <code v-pre>createDownload({ fetch })</code> 并传入能够校验 DNS、将连接固定到已校验地址的传输层，例如 Node.js 上的 `createGuardedFetch()`。模型所使用的受保护 `fetch` 无法保护核心状态中的文件下载。如果调用 `createDownload()` 时没有提供自定义 `fetch`，则意味着显式选择使用运行时的全局 fetch，不提供 DNS 防护。

批量下载请求中包含本次调用的 `abortSignal`。`createDownload` 会将其转发给传输层；自定义下载函数也应这样做，让取消和超时能够停止正在进行的下载。

```ts
import { createOpenAI } from '@ai-sdk/openai';
import { createGuardedFetch } from 'guarded-fetch';
import { createDownload, generateText } from 'ai';

const fetch = createGuardedFetch();
const openai = createOpenAI({ fetch });
const download = createDownload({ fetch, maxBytes: 20 * 1024 * 1024 });

try {
  const result = await generateText({
    model: openai('gpt-4.1'),
    messages: [
      {
        role: 'user',
        content: [
          {
            type: 'file',
            data: new URL('https://example.com/report.pdf'),
            mediaType: 'application/pdf',
          },
        ],
      },
    ],
    experimental_download: download,
  });
  console.log(result.text);
} finally {
  await fetch.close();
}
```

`experimental_download` 还会处理模型返回的生成文件 URL（例如图片生成响应中的图片 URL），因此同一个钩子可以同时覆盖提示词下载和生成文件下载。如果不提供该钩子，这些下载将使用运行时的全局 fetch。

不要用受保护的传输层替换 `globalThis.fetch`：它会拒绝进程中每个库的自动重定向和私有地址访问，包括框架内部请求。

传给模型的 URL 由该服务获取，不在本地传输层的控制范围内。自定义工具和应用中的其他 fetch 也需要自己的传输层配置。

### MCP OAuth 发现 {#mcp-oauth-discovery}

MCP OAuth 发现比其他 SDK 请求更加严格。在服务端运行时（包括 Node.js）中，它会阻止不可信的授权服务器主机、重定向、令牌端点和注册端点，除非你显式提供具备连接建立时 DNS 校验能力的自定义 fetch，例如通过 [`transport.fetch`](/zh-doc-ai-sdk/docs/ai-sdk-core/mcp-tools/#securing-remote-server-urls) 传入 `createGuardedFetch()`。即使显式传入运行时的全局 fetch，也不符合这一要求。已配置的 MCP 服务器源和浏览器窗口中的发现流程仍受支持。在严格策略下，不具有 DOM 的浏览器 Web Worker 和 Service Worker 同样需要显式提供自定义 fetch：仅凭 Worker 全局对象不足以区分它们与服务端 Worker。直接调用 `fetchWithValidatedEndpoint` 时，可以通过 `requireDnsValidation: true` 主动启用该策略；其他下载辅助函数仍保留原有的运行时行为。

## 在网络层限制出站流量 {#restrict-outbound-egress-at-the-network-layer}

网络出站控制提供了最广泛的防护：它覆盖所有库和运行时发出的请求。应在工作负载的网络边界实施这类控制，例如出站代理、防火墙或容器/网络策略。阻止通过 IPv4 和 IPv6 访问私有、环回、链路本地和云元数据目标，但明确需要访问的内部服务除外。入站 Web 应用防火墙无法控制出站请求。

SDK 的 URL 检查和可选的受保护传输层提供了额外的应用层控制，但无法强制约束部署环境的路由、代理行为或组织对私有网络的特定定义。

## 延伸阅读 {#ai-sdk-read-more}

- [进阶](/zh-doc-ai-sdk/docs/advanced/)：了解如何使用 AI SDK 和 RSC API 的高级功能。
- [提示词工程](/zh-doc-ai-sdk/docs/advanced/prompt-engineering/)：了解如何使用 AI SDK 为大语言模型设计提示词。
- [停止流](/zh-doc-ai-sdk/docs/advanced/stopping-streams/)：了解如何使用 AI SDK 取消流。
- [背压](/zh-doc-ai-sdk/docs/advanced/backpressure/)：了解使用 AI SDK 时如何处理背压和取消。
