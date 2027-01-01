---
title: "Vercel 部署指南"
slug: "docs/advanced/vercel-deployment-guide"
original: "https://ai-sdk.dev/docs/advanced/vercel-deployment-guide"
sourceHash: "4ffa744d28cb0b93a99491a7201b7021d1db606acd2e7d99211ba1c786803df0"
---

本指南将介绍如何使用 [Next.js](https://nextjs.org)（App Router）将 AI 应用部署到 [Vercel](https://vercel.com)。

Vercel 是一个面向开发者的平台，提供构建和部署 Web 应用所需的工具、工作流和基础设施，让你无需额外配置即可加速开发与发布。

在 GitHub、GitLab 和 Bitbucket 项目中，每次向分支推送代码或合并到生产分支时，Vercel 都可以自动部署。对于部署 AI 应用来说，它是一个很好的选择。

如果要部署的不是带 UI 的应用，而是一个具备持久执行能力的后端 Agent，请了解 [eve](https://eve.dev)。它是基于 AI SDK 构建的开源 Agent 框架，支持持久、长时间运行的工作，包括渠道、调度和审批。详见 [eve 指南](/zh-doc-ai-sdk/docs/agents/eve/)。

## 开始之前 {#before-you-begin}

要跟随本指南操作，你需要：

- 一个 Vercel 账号
- 一个 Git 托管服务账号（本教程使用 [GitHub](https://github.com)）
- 一个 OpenAI API 密钥

本指南会教你将 Next.js（App Router）快速入门教程中构建的应用部署到 Vercel。如果你还没有完成快速入门，可以从[这个仓库](https://github.com/vercel-labs/ai-sdk-deployment-guide)开始。

## 提交变更 {#commit-changes}

Vercel 提供了强大的、以 Git 为中心的工作流：每次向仓库的主分支推送代码时，都会自动将应用部署到生产环境。

提交本地变更前，请确保项目中有 `.gitignore` 文件，并在其中排除环境变量文件（`.env`）和 Node.js 依赖目录（`node_modules`）。

如果有本地变更，可以执行以下命令提交：

```bash
git add .
git commit -m "init"
```

## 创建 Git 仓库 {#create-git-repo}

你可以在终端中创建 GitHub 仓库，也可以在 [github.com](https://github.com/) 上创建。本教程使用 GitHub CLI（[了解更多](https://cli.github.com/)）。

创建 GitHub 仓库的步骤：

1. 访问 [github.com](https://github.com/)。
2. 点击右上角的加号图标，选择“New repository”（新建仓库）。
3. 为仓库选择一个名称（可以是任意名称）。
4. 点击“Create repository”（创建仓库）。

创建完成后，GitHub 会将你重定向到新仓库。

1. 向下滚动页面，复制“...or push an existing repository from the command line”（或通过命令行推送现有仓库）标题下的命令。
2. 返回终端，粘贴并执行这些命令。

注意：如果遇到“error: remote origin already exists.”（远程仓库 origin 已存在）错误，说明本地仓库仍与之前克隆的仓库关联。可以执行以下命令解除关联：

```bash
rm -rf .git
git init
git add .
git commit -m "init"
```

然后再次执行上一步的命令。

## 在 Vercel 中导入项目 {#import-project-in-vercel}

在 [New Project](https://vercel.com/new) 页面中的 **Import Git Repository**（导入 Git 仓库）区域，选择要从中导入项目的 Git 托管服务，按照提示登录 GitHub 账号。

登录后，你应该能在“Import Git Repository”区域看到上一步创建的仓库。点击该项目旁的“Import”（导入）按钮。

### 添加环境变量 {#add-environment-variables}

你的应用在本地开发时使用 `.env.local` 文件中的环境密钥来保存 OpenAI API 密钥。要将该 API 密钥添加到生产部署中，展开“Environment Variables”（环境变量）区域，并粘贴 `.env.local` 文件的内容。Vercel 会自动解析这些变量，并以适当的 `key:value` 格式填入。

### 部署 {#deploy}

点击 **Deploy**（部署）按钮。Vercel 将创建项目，并根据所选配置进行部署。

### 尽情庆祝吧！ {#enjoy-the-confetti}

要查看部署结果，在控制台选择项目，然后选择 **Domain**（域名）。现在，任何持有该 URL 的人都可以访问这个页面。

## 注意事项 {#considerations}

部署 AI 应用时，需要留意一些与基础设施相关的问题。

### 函数执行时长 {#function-duration}

大多数情况下，你会在服务端调用大语言模型（LLM）。默认情况下，Vercel 的 Hobby 套餐中无服务器函数的最长执行时长为 10 秒。根据提示词的不同，LLM 完成一次响应可能需要超过这一时限。如果未能在规定时间内完成响应，服务端会抛出错误。

可以使用[路由段配置](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config)指定 Vercel 函数的最长执行时长。要更新这一限制，在 Route Handler 或调用 Server Action 的页面顶部添加如下路由段配置：

```ts
export const maxDuration = 30;
```

Hobby 套餐可以将最长执行时长提升至 60 秒。其他套餐的限制请参阅[文档](https://vercel.com/docs/functions/runtimes#max-duration)。

### 请求取消 {#request-cancellation}

调用 `stop()` 时，AI SDK UI 中的 `useChat` 和 `useCompletion` 等辅助工具会中止客户端请求。要将取消操作传播到 Vercel Function 及其模型请求，你必须：

1. 使用 Node.js 运行时，它是 Next.js Route Handler 的默认运行时。
2. 在 `vercel.json` 中为该路由启用 [`supportsCancellation`](https://vercel.com/docs/functions/functions-api-reference#cancel-requests)。
3. 将路由中的 `req.signal` 作为 `abortSignal` 传递给 `streamText` 或 `generateText`。

例如，为聊天路由启用取消功能：

```json title="vercel.json"
{
  "functions": {
    "app/api/chat/route.ts": {
      "supportsCancellation": true
    }
  }
}
```

然后将请求的信号传递给 AI SDK：

```ts title="app/api/chat/route.ts" {10}
import { convertToModelMessages, streamText, type UIMessage } from 'ai';

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: convertToModelMessages(messages),
    abortSignal: req.signal,
  });

  return result.toUIMessageStreamResponse();
}
```

如果没有启用 `supportsCancellation`，调用 `stop()` 仅会关闭客户端流，并不会取消 Vercel Function 或模型请求。完整的客户端和服务端配置请参阅[停止流](/zh-doc-ai-sdk/docs/advanced/stopping-streams/)。

## 安全注意事项 {#security-considerations}

考虑到调用 LLM 的成本较高，采取能够防止应用被滥用的措施非常重要。

### 限流 {#rate-limit}

限流是一种调节网络流量的方法：限制客户端在给定的时间范围内可以向服务端发送的最大请求数量。

按照[此指南](https://vercel.com/guides/securing-ai-app-rate-limiting)为应用添加限流能力。

### 防火墙 {#firewall}

防火墙有助于保护应用和网站免受 DDoS 攻击及未经授权的访问。

[Vercel Firewall](https://vercel.com/docs/security/vercel-firewall) 是一套专为安全设计的工具与基础设施。它能够自动缓解 DDoS 攻击；Enterprise 团队还可以对站点进行进一步定制，包括专属支持和自定义 IP 封禁规则。

## 故障排查 {#troubleshooting}

- [通过代理时流式传输无法正常工作](/zh-doc-ai-sdk/docs/troubleshooting/streaming-not-working-when-proxied/)
- [Vercel 上发生超时](/zh-doc-ai-sdk/docs/troubleshooting/timeout-on-vercel/)

## 延伸阅读 {#ai-sdk-read-more}

- [进阶](/zh-doc-ai-sdk/docs/advanced/)：了解如何使用 AI SDK 和 RSC API 的高级功能。
- [提示词工程](/zh-doc-ai-sdk/docs/advanced/prompt-engineering/)：了解如何使用 AI SDK 为大语言模型设计提示词。
- [停止流](/zh-doc-ai-sdk/docs/advanced/stopping-streams/)：了解如何使用 AI SDK 取消流。
- [背压](/zh-doc-ai-sdk/docs/advanced/backpressure/)：了解使用 AI SDK 时如何处理背压和取消。
