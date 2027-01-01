---
title: "选择供应商"
slug: "docs/getting-started/choosing-a-provider"
original: "https://ai-sdk.dev/docs/getting-started/choosing-a-provider"
sourceHash: "4e71dc70ef5f1c620263b82c495874ecf444eb6c80c9782532d8ba546bc8f2cf"
---

AI SDK 通过[第一方](https://ai-sdk.dev/providers/ai-sdk-providers)、[OpenAI 兼容](https://ai-sdk.dev/providers/openai-compatible-providers)和[社区](https://ai-sdk.dev/providers/community-providers)软件包支持数十家模型供应商。

```ts
import { generateText } from 'ai';

const { text } = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  prompt: 'What is love?',
});
```

## AI Gateway {#ai-gateway}

[Vercel AI Gateway](https://ai-sdk.dev/providers/ai-sdk-providers/ai-gateway) 是入门 AI SDK 的最快方式。它让你可以访问 OpenAI、Anthropic、Google 等供应商的模型，并通过 [OIDC](https://ai-sdk.dev/providers/ai-sdk-providers/ai-gateway#oidc-authentication-vercel-deployments) 或 AI Gateway API Key 进行身份验证。Vercel Pro 团队还可以订阅 [Vercel Token Pass](https://ai-sdk.dev/providers/ai-sdk-providers/ai-gateway#vercel-token-pass)，使用同一套 AI Gateway 凭据，获得精选开放权重模型的每月额度。

[获取 API Key](https://vercel.com/d?to=%2F%5Bteam%5D%2F%7E%2Fai%2Fapi-keys%3Futm_source%3Dgateway-models-page%26showCreateKeyModal%3Dtrue&title=Get+Started+with+Vercel+AI+Gateway)

将 API Key 添加到环境变量：

```dotenv title=".env.local"
AI_GATEWAY_API_KEY=your_api_key_here
```

AI Gateway 是默认的[全局供应商](/zh-doc-ai-sdk/docs/ai-sdk-core/provider-management/#global-provider-configuration)，所以可以通过简单的字符串访问模型：

```ts
import { generateText } from 'ai';

const { text } = await generateText({
  model: 'anthropic/claude-sonnet-5.5',
  prompt: 'What is love?',
});
```

还可以显式导入并使用 Gateway 供应商：

```ts
// Option 1: Import from 'ai' package (included by default)
import { gateway } from 'ai';
model: gateway('anthropic/claude-sonnet-5.5');

// Option 2: Install and import from '@ai-sdk/gateway' package
import { gateway } from '@ai-sdk/gateway';
model: gateway('anthropic/claude-sonnet-5.5');
```

## 使用专用供应商 {#using-dedicated-providers}

也可以直接使用[第一方](https://ai-sdk.dev/providers/ai-sdk-providers)、[OpenAI 兼容](https://ai-sdk.dev/providers/openai-compatible-providers)和[社区](https://ai-sdk.dev/providers/community-providers)供应商软件包。安装软件包并创建一个供应商实例。例如，使用 Anthropic：

```bash
pnpm add @ai-sdk/anthropic
```

```ts
import { anthropic } from '@ai-sdk/anthropic';

model: anthropic('claude-sonnet-5-5');
```

可以更改默认全局供应商，让应用内所有采用字符串形式的模型引用都使用你偏好的供应商。进一步了解[供应商管理](/zh-doc-ai-sdk/docs/ai-sdk-core/provider-management/#global-provider-configuration)。

参阅[可用供应商列表](https://ai-sdk.dev/providers/ai-sdk-providers)，获取各家供应商的配置说明。

## 自定义供应商 {#custom-providers}

可以构建自己的供应商，将任意服务集成至 AI SDK。AI SDK 提供[语言模型规范](https://github.com/vercel/ai/tree/main/packages/provider/src/language-model/v4)，保证各供应商之间的兼容性。

```ts
import { generateText } from 'ai';
import { yourProvider } from 'your-custom-provider';

const { text } = await generateText({
  model: yourProvider('your-model-id'),
  prompt: 'What is love?',
});
```

如需完整指南，请参阅[编写自定义供应商](https://ai-sdk.dev/providers/community-providers/custom-providers)。
