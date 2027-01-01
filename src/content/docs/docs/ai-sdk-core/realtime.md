---
title: "实时交互"
slug: "docs/ai-sdk-core/realtime"
original: "https://ai-sdk.dev/docs/ai-sdk-core/realtime"
sourceHash: "1b8949a1ace31f10a6075eaad2fdda5b0ce940beaa2efb6e75b7628f13a8a4b9"
---

实时交互是一项实验性功能。

本指南介绍传统的基于 token、按轮次进行的 WebSocket 实时对话。这些会话运行于浏览器，借助你在服务端创建的短期有效 token 直接连接供应商。也可以通过 [AI Gateway](https://ai-sdk.dev/providers/ai-sdk-providers/ai-gateway#realtime) 路由连接。

关于 OpenAI Live 的持续式 JSON/PCM16 WSS 中继运行时和由应用处理的客户端委托，参见 [`experimental_useRealtime`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-realtime/#continuous-conversations)。

对于 Mistral 托管的从麦克风到扬声器的对话，请结合 `api.provider` 使用 [`mistral.experimental_realtime()`](https://ai-sdk.dev/providers/ai-sdk-providers/mistral#realtime-voice-agents)。由供应商管理的 LiveKit 传输层处理音频，你的服务端负责创建和关闭会话。

典型流程如下：

1. 浏览器调用你的初始化端点。
2. 服务端使用 `experimental_realtime.getToken()` 创建一个短期有效的实时 token。
3. 浏览器与供应商或 AI Gateway 建立 WebSocket 连接。
4. 模型将音频、文本和工具调用以流式方式返回给浏览器。
5. 应用使用 `onToolCall` 处理工具调用。

对于持续式 **OpenAI Live** 对话，请使用由应用管理的 WebSocket 中继，或者通过 `api.session` 使用可选的 WebRTC。借助 [AI Gateway](https://ai-sdk.dev/providers/ai-sdk-providers/ai-gateway#live-models)，浏览器也可以通过 `api.token` 返回的 token 直接连接 Gateway。Live 使用客户端委托：应用负责处理委托任务并提交上下文，而不是使用下文按轮次进行的工具循环。关于 SDP 配置、服务端管理的权限、采集控制权及优雅关闭，请参阅 [`experimental_useRealtime` 参考文档](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-realtime/)。

## 由服务端管理的连接 {#server-owned-connections}

可信服务端可以直接管理 WebSocket，而无需为浏览器签发 token。检查 `model.capabilities?.connections` 是否包含 `server-websocket`，通过 `await model.getServerWebSocketConfig?.({ intent: 'conversation' })` 获取仅限服务端使用的设置。OpenAI Realtime、Google、xAI、Meta、AI Gateway 以及已有的 OpenAI Live 适配器都支持此连接。返回的标头可能包含长期有效的凭据，请将该连接描述符保留在服务端。应用负责管理套接字生命周期、授权、缓冲和重连策略。

```ts
import { openai } from '@ai-sdk/openai';
import { WebSocket } from 'ws';

const model = openai.experimental_realtime('gpt-realtime-2.1', {
  api: 'realtime',
});
const options = { intent: 'conversation' } as const;
const { url, headers, protocols } =
  await model.getServerWebSocketConfig(options);
const socket = new WebSocket(url, protocols, { headers });
```

如果模型提供 `model.createServerEventParser()`，请新建一个解析器，并将传入的 JSON 交给它处理。每个连接使用一个解析器，断开连接时将其丢弃。无状态模型可直接使用 `model.parseServerEvent(raw)`。通过 `await model.serializeClientEvent(event, options)` 序列化发出的标准化事件。使用 `model.buildSessionConfig(config, options)` 构建会话配置时，应传入相同的 `intent`。

若想省去连接接线工作，可使用 [`experimental_connectRealtime`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/connect-realtime/)。它会打开套接字、发送启动事件，并提供 `send()` 和一个标准化事件的异步可迭代对象：

```ts
import { openai } from '@ai-sdk/openai';
import { experimental_connectRealtime as connectRealtime } from 'ai';
import { WebSocket } from 'ws';

const session = await connectRealtime({
  model: openai.experimental_realtime('gpt-realtime-2.1', { api: 'realtime' }),
  sessionConfig: { instructions: 'Be concise.', outputModalities: ['text'] },
  webSocket: WebSocket,
});

await session.send({
  type: 'conversation-item-create',
  item: { type: 'text-message', role: 'user', text: 'Hello!' },
});

await session.send({
  type: 'response-create',
  options: { modalities: ['text'] },
});

for await (const event of session.events) {
  if (event.type === 'text-delta') process.stdout.write(event.delta);
  if (event.type === 'response-done') await session.close();
}
```

完整 Node.js 示例见 [`server.ts`](https://github.com/vercel/ai/blob/main/examples/ai-functions/src/realtime/openai/server.ts)。

省略 `sessionConfig` 会使用供应商默认配置启动。如果你自行发送 `session-update` 或 `session-start` 来启动会话，请设置 `sessionConfig: false` 跳过自动启动。

默认 intent 为 `conversation`。OpenAI Realtime 还支持 `transcription`，它会选择专用端点和会话结构。当工厂方法使用的是对话模型时，请显式设置 `inputAudioTranscription.model`；否则会将工厂模型 ID 用于语音转录。转录会话中不允许使用指令、语音、工具及输出设置。Google、xAI、Meta、AI Gateway 及 OpenAI Live 会拒绝非 conversation 的 intent。Google Live 翻译仍作为会话的供应商选项，而非连接 intent。

### 用量快照 {#usage-snapshots}

标准化完成事件可携带可选的 `usage`，包含总输入 `inputTokens`、总输出 `outputTokens`、可用的文本/音频分类用量、缓存输入部分，以及按时长计费的转录 `seconds`。缓存计数是总输入计数的子集。模态分类计数是总量的子集，不要再将其加到总量中。未知计数保持缺失，总量也可能包含其他模态。公开类型包括由 `ai` 导出的 `Experimental_RealtimeServerConnection`、`Experimental_RealtimeSessionIntent` 及 `Experimental_RealtimeUsage`。

OpenAI Realtime 和 xAI 在 `response-done` 及输入转录完成事件中公开报告的用量。仅当 AI Gateway 路由的事件中包含用量时，才会透传标准化用量。OpenAI Live 在 `session-usage` 和 `session-closed` 中保留已有的时长快照。

只有在同一个传输帧包含 `turnComplete` 和 `usageMetadata` 时，Google 才会将用量附加到 `response-done`。否则会发出已有的 `custom` 事件，其中包含 `rawType: 'usageMetadata'` 和类型化的 `usage`。Google 的总输入 token 包含报告的工具使用提示词计数，总输出 token 包含报告的思考计数。这些是供应商快照：它们不会再次表示完成，不代表关联某个响应，也不是可求和的增量。后续快照可以修正之前的快照。原始供应商负载仍可通过 `raw` 获取。

## 初始化端点 {#setup-endpoint}

创建一个初始化端点，为实时供应商返回短期有效的 token。此端点还可以向会话附加工具定义。

```ts title='app/api/realtime/setup/route.ts'
import { openai } from '@ai-sdk/openai';
import { experimental_getRealtimeToolDefinitions, tool } from 'ai';
import { z } from 'zod';

const tools = {
  getWeather: tool({
    description: 'Get the current weather for a city',
    inputSchema: z.object({
      city: z.string().describe('The city to get weather for'),
    }),
  }),
};

export async function POST(request: Request) {
  const body = await request.json().catch(() => ({}));
  const toolDefinitions = await experimental_getRealtimeToolDefinitions({
    tools,
  });

  const token = await openai.experimental_realtime.getToken({
    model: 'gpt-realtime',
    sessionConfig: {
      ...body.sessionConfig,
      tools: toolDefinitions,
    },
  });

  return Response.json({
    ...token,
    tools: toolDefinitions,
  });
}
```

在生产环境中，应为初始化端点配置身份验证和限流。它使用服务端 API 密钥创建实时会话。

## AI Gateway {#ai-gateway}

如果希望相同的实时客户端代码能够跨受支持的上游供应商工作，可使用 [AI Gateway](https://ai-sdk.dev/providers/ai-sdk-providers/ai-gateway)。Gateway 会在服务端规范化实时事件，浏览器仍然只收到短期有效的客户端密钥。

在服务端初始化端点创建短期有效的 Gateway 实时 token：

```ts title='app/api/realtime/setup/route.ts'
import { gateway } from 'ai';

export async function POST() {
  const token = await gateway.experimental_realtime.getToken({
    model: 'openai/gpt-realtime-2',
  });

  return Response.json(token);
}
```

然后在浏览器中使用对应的 Gateway 实时模型：

```tsx title='app/realtime/page.tsx'
'use client';

import { experimental_useRealtime } from '@ai-sdk/react';
import { gateway } from 'ai';

const model = gateway.experimental_realtime('openai/gpt-realtime-2');
const sessionConfig = {
  instructions: 'You are a helpful assistant. Be concise.',
  inputAudioTranscription: {},
  voice: 'alloy',
  turnDetection: { type: 'server-vad' as const },
};

export default function RealtimePage() {
  const realtime = experimental_useRealtime({
    model,
    api: {
      token: '/api/realtime/setup',
    },
    sessionConfig,
  });

  // ...
}
```

`gateway.experimental_realtime.getToken()` 必须在服务端运行，因为它使用 Gateway 凭据签发 `vcst_` 客户端密钥。通过 `gateway.experimental_realtime()` 创建实时模型可以安全地在浏览器中执行。

AI Gateway 的工具定义使用方式相同：在初始化端点使用 `experimental_getRealtimeToolDefinitions()` 转换 AI SDK 工具，并将定义与 token 一同返回。WebSocket 打开后，Hook 会将工具定义包含在会话更新中。

## 客户端会话 {#client-session}

使用 `experimental_useRealtime` Hook 连接实时模型、采集麦克风音频、播放模型音频、发送文本消息和渲染消息。

```tsx title='app/realtime/page.tsx'
'use client';

import { openai } from '@ai-sdk/openai';
import { experimental_useRealtime } from '@ai-sdk/react';

const model = openai.experimental_realtime('gpt-realtime');
const sessionConfig = {
  instructions: 'You are a helpful assistant. Be concise.',
  inputAudioTranscription: {},
  voice: 'alloy',
  turnDetection: { type: 'server-vad' as const },
};

export default function RealtimePage() {
  const realtime = experimental_useRealtime({
    model,
    api: {
      token: '/api/realtime/setup',
    },
    sessionConfig,
  });

  return (
    <div>
      <button onClick={realtime.connect}>Connect</button>
      <button onClick={realtime.disconnect}>Disconnect</button>

      {realtime.messages.map(message => (
        <div key={message.id}>
          <strong>{message.role}</strong>
          {message.parts.map((part, index) =>
            part.type === 'text' ? <span key={index}>{part.text}</span> : null,
          )}
        </div>
      ))}
    </div>
  );
}
```

应保持模型和会话配置对象在多次渲染间稳定。可以像上面一样使用模块作用域，或在配置依赖 props 时使用 `useMemo`。替换其中任一对象都会替换 Hook 的会话。

## 视频输入 {#video-input}

接受实时视频的模型会在接收音频的同时接收摄像头或屏幕共享的静态帧。使用 `input-video-append` 客户端事件，将每一帧以 Base64 编码的图像发送：

```ts
await realtime.sendEvent({
  type: 'input-video-append',
  frame: jpegBase64, // one still frame, without a data: URL prefix
  mediaType: 'image/jpeg',
});
```

供应商决定接受的帧率和图像格式（Google Live 模型大约每秒接收一张 JPEG 帧）。不支持视频输入的供应商要么丢弃帧（OpenAI 和 xAI），要么抛出 `UnsupportedFunctionalityError` 拒绝它们。

## 工具调用 {#tool-calling}

实时工具执行由客户端驱动。供应商通过 WebSocket 发送工具调用，应用使用 `onToolCall` 处理。如果结果立即可用，直接从 `onToolCall` 返回，SDK 会将其作为工具输出发送回供应商。

对于由服务端支持的工具，请从 `onToolCall` 调用应用专用 API 端点。避免使用通用的“按名称执行工具”路由。应用专用端点更容易保护，因为可以遵循正常的身份验证、授权、校验和限流规则。

### 服务端工具端点 {#server-backed-tool-endpoint}

```ts title='app/api/weather/route.ts'
import { z } from 'zod';

const inputSchema = z.object({
  city: z.string(),
});

export async function POST(request: Request) {
  const input = inputSchema.safeParse(await request.json());

  if (!input.success) {
    return Response.json({ error: 'Invalid input' }, { status: 400 });
  }

  return Response.json({
    city: input.data.city,
    temperature: 72,
    condition: 'sunny',
  });
}
```

### 客户端工具处理函数 {#client-tool-handler}

```tsx title='app/realtime/page.tsx' {12-26}
import { openai } from '@ai-sdk/openai';
import { experimental_useRealtime } from '@ai-sdk/react';

const model = openai.experimental_realtime('gpt-realtime');

export default function RealtimePage() {
  const realtime = experimental_useRealtime({
    model,
    api: {
      token: '/api/realtime/setup',
    },
    onToolCall: async ({ toolCall }) => {
      if (toolCall.toolName === 'getWeather') {
        const response = await fetch('/api/weather', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(toolCall.args),
        });

        if (!response.ok) {
          throw new Error('Weather lookup failed');
        }

        return response.json();
      }
    },
  });

  // ...
}
```

如果工具需要用户交互或其他异步流程，也可以使用 `addToolOutput` 手动提交工具输出：

```tsx
realtime.addToolOutput(toolCallId, {
  approved: true,
});
```

## 支持的供应商 {#supported-providers}

以下供应商支持上述基于 token 的 WebSocket 流程：

```ts
import { openai } from '@ai-sdk/openai';
import { google } from '@ai-sdk/google';
import { xai } from '@ai-sdk/xai';

const openaiModel = openai.experimental_realtime('gpt-realtime');
const googleModel = google.experimental_realtime(
  'gemini-3.1-flash-live-preview',
);
const xaiModel = xai.experimental_realtime('grok-voice-latest');
```
你也可以通过 [AI Gateway](https://ai-sdk.dev/providers/ai-sdk-providers/ai-gateway#realtime) 路由实时交互，Gateway 会规范化会话，使同一套客户端代码可以跨上游供应商工作：

```ts
import { gateway } from '@ai-sdk/gateway';

const gatewayModel = gateway.experimental_realtime('openai/gpt-realtime-2');
```

`gateway.experimental_realtime.getToken()` 在服务端签发短期有效的 Gateway 客户端密钥。浏览器使用该 token 打开 Gateway WebSocket；SDK 会为你处理 Gateway 特有的 WebSocket 子协议。参见 [AI Gateway 实时交互文档](https://ai-sdk.dev/providers/ai-sdk-providers/ai-gateway#realtime)，了解 Gateway 特有的 token 及供应商选项详情。

[Mistral 语音 Agent](https://ai-sdk.dev/providers/ai-sdk-providers/mistral#realtime-voice-agents) 使用 `mistral.experimental_realtime('mistral-small-latest')` 和托管会话端点（`api.provider`）。LiveKit 由 Mistral 供应商内部处理。

## 延伸阅读 {#ai-sdk-read-more}

- [语音翻译](/zh-doc-ai-sdk/docs/ai-sdk-core/translation/)：了解如何使用 AI SDK 翻译语音。
- [语音生成](/zh-doc-ai-sdk/docs/ai-sdk-core/speech/)：了解如何将文本生成语音。
- [视频生成](/zh-doc-ai-sdk/docs/ai-sdk-core/video-generation/)：了解如何使用 AI SDK 生成视频。
- [文件上传](/zh-doc-ai-sdk/docs/ai-sdk-core/file-uploads/)：了解如何上传文件并使用供应商引用。
