---
title: "UI"
slug: "docs/ai-sdk-harnesses/ui"
original: "https://ai-sdk.dev/docs/ai-sdk-harnesses/ui"
sourceHash: "0b0a7961404e3a342380d4c4b8ceece09170457ae448e8efef41d68f5137ed2f"
---

Harness 流与 AI SDK UI 消息流兼容。你可以在客户端使用 `useChat()`，并从 Next.js Route Handler 流式返回支持持久化执行的 `HarnessAgent` 输出。

由于支持持久化执行的 `HarnessAgent` 将会话日志和流持久化在 `world` 中，你的路由只需存储三个可序列化的会话标识符（`sessionId`、`sandboxId` 和 `runId`），即可应对 Serverless 超时、页面重新加载和后台重试。

## 持久化运行的 Next.js 配置 {#durable-nextjs-setup}

### Next.js 配置（队列 / Flow 路由） {#nextjs-config-queue--flow-route}

使用来自 `@ai-sdk/harness/next` 的 `withDurableHarnessAgent` 包装 `next.config.ts`。在开发环境启动和构建时，它会生成队列处理器路由 `.well-known/harness-agent/v1/flow/route.js`，该路由会发现支持持久化执行的 Agent 并在后台推进运行：

```ts title='next.config.ts'
import { withDurableHarnessAgent } from '@ai-sdk/harness/next';
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  serverExternalPackages: [
    '@workflow/world-local',
    '@workflow/world-vercel',
    '@vercel/sandbox',
  ],
};

export default withDurableHarnessAgent(nextConfig);
```

如果希望自行定义队列路由，而不是使用生成的文件，请创建 `app/.well-known/harness-agent/v1/flow/route.ts`，导入你的 Agent 模块，并导出由 `createDurableHarnessAgentQueueHandler()`（来自 `@ai-sdk/harness/agent`）生成的 `POST`。

### 定义 Agent {#agent-definition}

为支持持久化执行的 `HarnessAgent` 定义稳定的 `id`、`world` 和 `getSandboxSession`（如果使用默认不加密存储的 World 实现，请确保为它配置加密）：

```ts title='lib/agent.ts'
import { HarnessAgent } from '@ai-sdk/harness/agent';
import { claudeCode } from '@ai-sdk/harness-claude-code';
import {
  createVercelNetworkSandboxSession,
  resumeVercelNetworkSandboxSession,
} from '@ai-sdk/sandbox-vercel';
import { createWorld } from '@workflow/world-vercel';

export const world = createWorld();

export const agent = new HarnessAgent({
  id: 'chat-assistant',
  harness: claudeCode,
  world,
  instructions: 'You are a helpful coding assistant.',
  getSandboxSession: async ({ sandboxId }) => {
    try {
      return await resumeVercelNetworkSandboxSession({ sandboxId });
    } catch {
      return createVercelNetworkSandboxSession({ sandboxId });
    }
  },
});
```

进行本地开发时，将 `@workflow/world-vercel` 替换为 `@workflow/world-local`。

### 会话存储 {#session-store}

在数据库中持久化会话的三个可序列化标识符（`sessionId`、`sandboxId`、`runId`）。此处为了简洁，使用一个最小的内存 Map：

```ts title='lib/session-store.ts'
export type StoredSessionData = {
  sessionId: string;
  sandboxId: string;
  runId: string;
};

// Replace this with an actual persistent storage.
const sessions = new Map<string, StoredSessionData>();

export async function loadSessionData(
  chatId: string,
): Promise<StoredSessionData | undefined> {
  return sessions.get(chatId);
}

export async function storeSessionData(
  chatId: string,
  data: StoredSessionData,
): Promise<void> {
  sessions.set(chatId, data);
}
```

### 聊天路由 {#chat-route}

将 UI 消息转换为模型消息，调用 `agent.stream({ session, messages })`，并将 `toUIMessageStream({ stream: result.stream, ... })` 直接传入 `createUIMessageStreamResponse`：

```ts title='app/api/chat/route.ts'
import { getHarnessErrorMessage } from '@ai-sdk/harness/agent';
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  toUIMessageStream,
  type UIMessage,
} from 'ai';
import { agent } from '@/lib/agent';
import { loadSessionData, storeSessionData } from '@/lib/session-store';

export const maxDuration = 800;

export async function POST(request: Request) {
  const body: {
    id?: string;
    messages: UIMessage[];
  } = await request.json();

  if (!body.id) {
    return new Response('Missing chat ID', { status: 400 });
  }

  const existing = await loadSessionData(body.id);
  const session =
    existing != null
      ? await agent.createSession(existing)
      : await agent.createSession({
          sessionId: body.id,
          sandboxId: `harness-${body.id}`,
        });

  if (existing == null) {
    await storeSessionData(body.id, {
      sessionId: session.sessionId,
      sandboxId: session.sandboxId,
      runId: session.runId,
    });
  }

  const messages = await convertToModelMessages(body.messages);
  const result = await agent.stream({ session, messages });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({
      stream: result.stream,
      onError: getHarnessErrorMessage,
      originalMessages: body.messages,
    }),
  });
}
```

### 客户端 {#client}

在客户端使用 `useChat()`，并搭配 `DefaultChatTransport`：

```tsx title='app/page.tsx'
'use client';

import { useChat } from '@ai-sdk/react';
import { DefaultChatTransport } from 'ai';
import { useState } from 'react';

export default function Page() {
  const [input, setInput] = useState('');
  const { error, messages, sendMessage, status } = useChat({
    id: 'example-chat',
    transport: new DefaultChatTransport({
      api: '/api/chat',
    }),
  });

  return (
    <>
      {messages.map(message => (
        <div key={message.id}>
          <strong>{message.role === 'user' ? 'You: ' : 'AI: '}</strong>
          {message.parts.map((part, index) => {
            if (part.type === 'text') {
              return <span key={index}>{part.text}</span>;
            }

            if (part.type.startsWith('tool-') || part.type === 'dynamic-tool') {
              return <pre key={index}>{JSON.stringify(part, null, 2)}</pre>;
            }

            return null;
          })}
        </div>
      ))}

      {error && <div>{error.message}</div>}

      <form
        onSubmit={event => {
          event.preventDefault();
          if (input.trim()) {
            sendMessage({ text: input });
            setInput('');
          }
        }}
      >
        <input
          value={input}
          onChange={event => setInput(event.target.value)}
          disabled={status !== 'ready'}
        />
        <button type="submit" disabled={status !== 'ready'}>
          Send
        </button>
      </form>
    </>
  );
}
```

## 将后续提示词加入队列，并在轮次中引导 Agent {#queueing-follow-up-prompts-and-steering-mid-turn}

使用支持持久化执行的 `world` 时，用户不必等到当前运行轮次结束，就能与会话交互。在 `/api/chat` 旁添加两个轻量级路由：

- **`POST /api/chat/prompt`**：将一条后续提示词加入队列，在当前轮次结束后自动运行。
- **`POST /api/chat/steer`**：向当前正在运行（或已暂停）的轮次注入引导消息，使 Harness 在下一个步骤调整执行方向。

```ts title='app/api/chat/prompt/route.ts'
import { agent } from '@/lib/agent';
import { loadSessionData } from '@/lib/session-store';

export async function POST(request: Request) {
  const { id, prompt }: { id?: string; prompt?: string } = await request.json();
  if (!id || !prompt) {
    return new Response('Missing chat ID or prompt', { status: 400 });
  }

  const stored = await loadSessionData(id);
  if (stored == null) {
    return new Response('Session not found', { status: 404 });
  }

  const session = await agent.createSession(stored);
  const { submissionId } = await agent.prompt({ session, prompt });
  return Response.json({ submissionId });
}
```

```ts title='app/api/chat/steer/route.ts'
import { agent } from '@/lib/agent';
import { loadSessionData } from '@/lib/session-store';

export async function POST(request: Request) {
  const { id, prompt }: { id?: string; prompt?: string } = await request.json();
  if (!id || !prompt) {
    return new Response('Missing chat ID or prompt', { status: 400 });
  }

  const stored = await loadSessionData(id);
  if (stored == null) {
    return new Response('Session not found', { status: 404 });
  }

  const session = await agent.createSession(stored);
  const { submissionId } = await agent.steer({ session, prompt });
  return Response.json({ submissionId });
}
```

在客户端，当 `useChat()` 正在流式接收（`status === 'streaming'` 或 `status === 'submitted'`）时，直接使用 `fetch` 调用这些路由：

```tsx
async function sendWhileStreaming(kind: 'prompt' | 'steer', text: string) {
  await fetch(`/api/chat/${kind}`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ id: 'example-chat', prompt: text }),
  });
}

// While `status === 'streaming'`:
// - `sendWhileStreaming('steer', 'Focus only on unit tests.')` redirects the
//   current turn at the next step.
// - `sendWhileStreaming('prompt', 'Now update the README.')` queues a follow-up
//   turn that runs automatically after the current turn finishes.
```

由于两个路由都直接向 `world` 中的持久化会话日志追加内容，已经打开的 `/api/chat` 流会自动接收引导或排队后的输出，而无需打开第二条流。因此，这些接口与 `useChat()` 的原生传输层解耦。

## 在非持久化模式下运行 {#running-in-non-durable-mode}

如果省略 `world`，`HarnessAgent` 会使用 `InMemoryWorld`，将会话状态存储在内存中，而不需要 World 后端或 `.well-known/harness-agent/v1/flow` 队列路由。为了让会话跨 HTTP 请求继续存在，在流结束后使用 `agent.exportCheckpoint({ session, evict: true })` 导出会话检查点，并在下次请求时使用 `createSession({ resumeFrom })` 恢复会话。

持久化导出的检查点时，强烈建议将 `WORKFLOW_ENCRYPTION_SECRET` 设置为一个 Base64 编码的 32 字节密钥（例如使用 `openssl rand -base64 32` 生成），使 `InMemoryWorld` 能对静态存储的会话负载与轮换凭据加密。所有导出和恢复检查点的进程都应共享同一个密钥。

```ts title='lib/agent.ts'
import { HarnessAgent } from '@ai-sdk/harness/agent';
import { claudeCode } from '@ai-sdk/harness-claude-code';
import {
  createVercelNetworkSandboxSession,
  resumeVercelNetworkSandboxSession,
} from '@ai-sdk/sandbox-vercel';

export const agent = new HarnessAgent({
  harness: claudeCode,
  // No world provided, therefore not durable.
  instructions: 'You are a helpful coding assistant.',
  getSandboxSession: async ({ sandboxId }) => {
    try {
      return await resumeVercelNetworkSandboxSession({ sandboxId });
    } catch {
      return createVercelNetworkSandboxSession({ sandboxId });
    }
  },
});
```

```ts title='lib/session-store.ts'
import type { HarnessAgentNonDurableCheckpoint } from '@ai-sdk/harness/agent';

const checkpoints = new Map<string, HarnessAgentNonDurableCheckpoint>();

export async function loadSessionData(
  chatId: string,
): Promise<HarnessAgentNonDurableCheckpoint | undefined> {
  return checkpoints.get(chatId);
}

export async function storeSessionData(
  chatId: string,
  checkpoint: HarnessAgentNonDurableCheckpoint,
): Promise<void> {
  checkpoints.set(chatId, checkpoint);
}
```

```ts title='app/api/chat/route.ts'
import { getHarnessErrorMessage } from '@ai-sdk/harness/agent';
import {
  convertToModelMessages,
  createUIMessageStreamResponse,
  toUIMessageStream,
  type UIMessage,
} from 'ai';
import { agent } from '@/lib/agent';
import { loadSessionData, storeSessionData } from '@/lib/session-store';

export async function POST(request: Request) {
  const body: { id?: string; messages: UIMessage[] } = await request.json();
  if (!body.id) {
    return new Response('Missing chat ID', { status: 400 });
  }

  const chatId = body.id;
  const checkpoint = await loadSessionData(chatId);
  const session = await agent.createSession({
    sessionId: chatId,
    sandboxId: `harness-${chatId}`,
    resumeFrom: checkpoint, // Undefined if it's a new session.
  });

  const messages = await convertToModelMessages(body.messages);
  const result = await agent.stream({ session, messages });

  return createUIMessageStreamResponse({
    stream: toUIMessageStream({
      stream: result.stream,
      onError: getHarnessErrorMessage,
      originalMessages: body.messages,
      onEnd: async () => {
        const nextCheckpoint = await agent.exportCheckpoint({
          session,
          evict: true,
        });
        await storeSessionData(chatId, nextCheckpoint);
      },
    }),
  });
}
```

在 V1 中，无状态的聊天路由通过 `session.detach()` 持久化会话状态，并将 `sandboxSession` 直接传给 `agent.createSession()`。参见[从 V1 迁移至 V2](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/migrating-from-v1-to-v2/)。

---

## 延伸阅读 {#ai-sdk-read-more}

- [从 V1 迁移至 V2](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/migrating-from-v1-to-v2/)：将 HarnessAgent 应用从 V1 API 升级至支持持久化运行的 V2 API。
- [概述](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/overview/)：了解 AI SDK Harness 是什么，以及它们在 AI SDK 中的定位。
- [HarnessAgent](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-agent/)：创建并运行 AI SDK HarnessAgent 会话。
- [工具](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/tools/)：在 AI SDK Harness 中使用工具、MCP 服务器和审批策略。
