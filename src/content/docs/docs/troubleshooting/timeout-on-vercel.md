---
title: "部署到 Vercel 时出现超时"
slug: "docs/troubleshooting/timeout-on-vercel"
original: "https://ai-sdk.dev/docs/troubleshooting/timeout-on-vercel"
sourceHash: "b71dbb46d470f95025b003d7983a5c6d080c308edabdecec6a65050129c23aa9"
---

## 问题 {#issue}

在本地开发环境中使用 AI SDK 进行流式传输时一切正常。
但部署到 Vercel 时，较长的响应在 UI 中被截断，并且 Vercel 日志中出现超时，或者出现错误 `Uncaught (in promise) Error: Connection closed`。

## 解决方案 {#solution}

使用 Vercel 的 [Fluid Compute](https://vercel.com/docs/fluid-compute) 时，目前所有套餐的默认函数执行时长都是 **5 分钟（300 秒）**，这应该足以满足大多数流式传输应用。

如果需要延长运行时间较长的进程的超时限制，可以增加 `maxDuration` 设置：

### Next.js（App Router） {#nextjs-app-router}

将以下内容添加到路由文件中，或者调用 Server Action 的页面中：

```tsx
export const maxDuration = 600;
```

将 `maxDuration` 设置为超过 300 秒需要 Pro 或 Enterprise 套餐。

### 其他框架 {#other-frameworks}

对于其他框架，可以在 `vercel.json` 文件中设置超时：

```json
{
  "functions": {
    "api/chat/route.ts": {
      "maxDuration": 600
    }
  }
}
```

将 `maxDuration` 设置为超过 300 秒需要 Pro 或 Enterprise 套餐。

### 最大执行时长限制 {#maximum-duration-limits}

可以设置的最大时长取决于 Vercel 套餐：

- **Hobby**：最长 300 秒（5 分钟）
- **Pro**：最长 800 秒（约 13 分钟）
- **Enterprise**：最长 800 秒（约 13 分钟）

## 了解更多 {#learn-more}

- [Fluid Compute 默认设置](https://vercel.com/docs/fluid-compute#default-settings-by-plan)
- [配置 Vercel Functions 的最大执行时长](https://vercel.com/docs/functions/configuring-functions/duration)
