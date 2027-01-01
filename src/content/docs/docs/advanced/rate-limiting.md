---
title: "限流"
slug: "docs/advanced/rate-limiting"
original: "https://ai-sdk.dev/docs/advanced/rate-limiting"
sourceHash: "0de74ac9f6f9bdf4a94bb5dd650fa633a196a93359e1c83f680276188e8f94b6"
---

限流有助于保护 API 免遭滥用。它通过设定阈值，限制客户端在指定时间范围内可以发起的最大请求数量。这种简单的技术就像一道关卡，可以防止过度使用导致服务性能下降、产生不必要的成本。

## 使用 Upstash Redis 与 Upstash Ratelimit 实现限流 {#rate-limiting-with-upstash-redis-and-upstash-ratelimit}

本示例将使用 [Upstash Redis](https://upstash.com/redis) 和 [Upstash Ratelimit](https://github.com/upstash/ratelimit) 保护 API 端点。

```tsx title='app/api/generate/route.ts'
import {
  createUIMessageStreamResponse,
  streamText,
  toUIMessageStream,
} from 'ai';
import { Ratelimit } from '@upstash/ratelimit';
import { Redis } from '@upstash/redis';
import { NextRequest } from 'next/server';

// Allow streaming responses up to 30 seconds
export const maxDuration = 30;

// Create Rate limit
const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.fixedWindow(5, '30s'),
});

export async function POST(req: NextRequest) {
  // call ratelimit with request ip
  const ip = req.ip ?? 'ip';
  const { success, remaining } = await ratelimit.limit(ip);

  // block the request if unsuccessful
  if (!success) {
    return new Response('Ratelimited!', { status: 429 });
  }

  const { messages } = await req.json();

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages,
  });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({ stream: result.stream }),
  });
}
```

## 简化 API 防护 {#simplify-api-protection}

借助 Upstash Redis 和 Upstash Ratelimit，你可以轻松保护 API 免受这类攻击。想了解 Ratelimit 的工作原理以及如何按需求配置它，请参阅 [Ratelimit 文档](https://upstash.com/docs/oss/sdks/ts/ratelimit/overview)。
