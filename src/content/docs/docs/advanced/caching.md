---
title: "缓存"
slug: "docs/advanced/caching"
original: "https://ai-sdk.dev/docs/advanced/caching"
sourceHash: "1e8b10fad04c53746b84fe87590227ae55f939469d016ec23b3480681ae7f96e"
---

根据所构建应用的类型，你可能希望缓存从 AI 供应商收到的响应，至少暂时保留这些响应。

## 使用语言模型中间件（推荐） {#using-language-model-middleware-recommended}

推荐使用[语言模型中间件](/zh-doc-ai-sdk/docs/ai-sdk-core/middleware/)与 [`simulateReadableStream`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/simulate-readable-stream/) 函数缓存响应。

语言模型中间件通过拦截和修改对语言模型的调用来增强模型行为。下面来看看如何使用语言模型中间件缓存响应。将供应商与模型 ID 连同调用参数一并纳入缓存键，以区分不同模型和供应商的缓存响应。

```ts title="ai/middleware.ts"
import { Redis } from '@upstash/redis';
import {
  type LanguageModelV4,
  type LanguageModelV4Middleware,
  type LanguageModelV4StreamPart,
  simulateReadableStream,
} from 'ai';

const redis = new Redis({
  url: process.env.KV_URL,
  token: process.env.KV_TOKEN,
});

export const cacheMiddleware: LanguageModelV4Middleware = {
  specificationVersion: 'v4',
  wrapGenerate: async ({ doGenerate, params, model }) => {
    const cacheKey = JSON.stringify({
      provider: model.provider,
      modelId: model.modelId,
      params,
    });

    const cached = (await redis.get(cacheKey)) as Awaited<
      ReturnType<LanguageModelV4['doGenerate']>
    > | null;

    if (cached !== null) {
      return {
        ...cached,
        response: {
          ...cached.response,
          timestamp: cached?.response?.timestamp
            ? new Date(cached?.response?.timestamp)
            : undefined,
        },
      };
    }

    const result = await doGenerate();

    redis.set(cacheKey, result);

    return result;
  },
  wrapStream: async ({ doStream, params, model }) => {
    const cacheKey = JSON.stringify({
      provider: model.provider,
      modelId: model.modelId,
      params,
    });

    // Check if the result is in the cache
    const cached = await redis.get(cacheKey);

    // If cached, return a simulated ReadableStream that yields the cached result
    if (cached !== null) {
      // Format the timestamps in the cached response
      const formattedChunks = (cached as LanguageModelV4StreamPart[]).map(p => {
        if (p.type === 'response-metadata' && p.timestamp) {
          return { ...p, timestamp: new Date(p.timestamp) };
        } else return p;
      });
      return {
        stream: simulateReadableStream({
          initialDelayInMs: 0,
          chunkDelayInMs: 10,
          chunks: formattedChunks,
        }),
      };
    }

    // If not cached, proceed with streaming
    const { stream, ...rest } = await doStream();

    const fullResponse: LanguageModelV4StreamPart[] = [];

    const transformStream = new TransformStream<
      LanguageModelV4StreamPart,
      LanguageModelV4StreamPart
    >({
      transform(chunk, controller) {
        fullResponse.push(chunk);
        controller.enqueue(chunk);
      },
      flush() {
        // Store the full response in the cache after streaming is complete
        redis.set(cacheKey, fullResponse);
      },
    });

    return {
      stream: stream.pipeThrough(transformStream),
      ...rest,
    };
  },
};
```

这个示例使用 `@upstash/redis` 存储和检索助手的响应，不过你可以使用任何自己喜欢的键值存储供应商。

这一中间件会在 AI SDK 验证结构化输出之前缓存模型的原始响应。使用结构化输出时，只应缓存通过 Schema 校验的响应；否则，后续请求可能从缓存中再次获取无效响应。

`LanguageModelV4Middleware` 提供 `wrapGenerate` 和 `wrapStream` 两个包装方法，以及可选的 `transformParams` 方法。使用 [`generateText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/) 时调用 `wrapGenerate`，使用 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 时调用 `wrapStream`。

对于 `wrapGenerate`，可以直接缓存响应。对于 `wrapStream`，则需要缓存流的各个片段组成的数组，之后可将其与 [`simulateReadableStream`](/zh-doc-ai-sdk/docs/ai-sdk-core/testing/#simulate-ui-message-stream-responses) 函数配合使用，创建一个模拟的 `ReadableStream` 来返回缓存响应。通过这种方式，缓存响应会逐块返回，就好像模型正在生成内容一样。可以调整 `simulateReadableStream` 的 `initialDelayInMs` 和 `chunkDelayInMs` 参数，控制初始延迟以及各数据块之间的延迟。

在[缓存中间件实战示例](https://ai-sdk.dev/cookbook/next/caching-middleware)中，你可以查看在 Next.js 应用中使用 Redis 进行缓存的完整示例。

## 使用生命周期回调 {#using-lifecycle-callbacks}

另一种方式是利用 AI SDK Core 各函数提供的专用生命周期回调。你可能最关心的是 `onEnd`，它在生成完成时调用。你可以在这里缓存完整响应。

下面的示例演示了如何使用 [Upstash Redis](https://upstash.com/redis) 与 Next.js，将 OpenAI 的响应缓存一小时：

```tsx title="app/api/chat/route.ts"
import {
  convertToModelMessages,
  createTextStreamResponse,
  streamText,
  toTextStream,
  UIMessage,
} from 'ai';
import { Redis } from '@upstash/redis';

// Allow streaming responses up to 30 seconds
export const maxDuration = 30;

const redis = new Redis({
  url: process.env.KV_URL,
  token: process.env.KV_TOKEN,
});

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  // come up with a key based on the request:
  const key = JSON.stringify(messages);

  // Check if we have a cached response
  const cached = (await redis.get(key)) as string | null;
  if (cached != null) {
    return new Response(cached, {
      status: 200,
      headers: { 'Content-Type': 'text/plain' },
    });
  }

  // Call the language model:
  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: await convertToModelMessages(messages),
    async onEnd({ text }) {
      // Cache the response text:
      await redis.set(key, text);
      await redis.expire(key, 60 * 60);
    },
  });

  // Respond with a text stream, matching the cached plain text response
  return createTextStreamResponse({
    stream: toTextStream({ stream: result.stream }),
  });
}
```

缓存响应和新生成的响应均使用[文本流协议](/zh-doc-ai-sdk/docs/ai-sdk-ui/stream-protocol/#text-stream-protocol)，因此使用 `useChat` 调用此路由时，应使用 `TextStreamChatTransport`。

## 延伸阅读 {#ai-sdk-read-more}

- [限流](/zh-doc-ai-sdk/docs/advanced/rate-limiting/)：了解如何对应用进行限流。
- [使用语言模型渲染 UI](/zh-doc-ai-sdk/docs/advanced/rendering-ui-with-language-models/)：使用语言模型渲染 UI。
- [将语言模型用作路由器](/zh-doc-ai-sdk/docs/advanced/model-as-router/)：生成式用户界面与作为路由器的语言模型。
- [多步界面](/zh-doc-ai-sdk/docs/advanced/multistep-interfaces/)：构建多步界面背后的概念。
