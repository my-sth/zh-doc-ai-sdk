---
title: "聊天平台"
slug: "docs/agents/chat-platforms"
original: "https://ai-sdk.dev/docs/agents/chat-platforms"
sourceHash: "762407a656763513386cc64d3d5b438b5d6b55d2f6e7944f50f0538644cec362"
---

[Chat SDK](https://chat-sdk.dev) 是一个 TypeScript SDK，用于构建运行在 Slack、Microsoft Teams、Google Chat、Discord、Telegram、GitHub、Linear、WhatsApp 等平台上的机器人。只需编写一次机器人业务逻辑，各平台适配器便负责对应平台的 Webhook 验证、消息解析与原生格式化。

Chat SDK 开箱即可与 AI SDK 协作：

- `thread.post()` 接收 Agent 的 `fullStream`，将回复流式发送至对话中。
- `chat/ai` 的 `toAiMessages` 将线程消息转换为 AI SDK 的 `ModelMessage[]`。
- `chat/ai` 的 `createChatTools` 为 Agent 提供在对话中读取信息及执行操作的工具。

本文展示如何将 [`ToolLoopAgent`](/zh-doc-ai-sdk/docs/agents/building-agents/) 接入 Slack。同样的代码适用于 Chat SDK 支持的所有平台。

## 安装 {#installation}

安装 Chat SDK、平台适配器及状态适配器。状态适配器负责存储线程订阅和锁。此示例使用 Slack 与 Redis：

```bash
pnpm add ai chat @chat-adapter/slack @chat-adapter/state-redis
```

Slack 适配器从环境中读取 `SLACK_BOT_TOKEN` 与 `SLACK_SIGNING_SECRET`，Redis 状态适配器则读取 `REDIS_URL`。Slack 应用 manifest 见 [Slack 适配器文档](https://chat-sdk.dev/adapters/official/slack)。本文示例设置 `agentView: true`，以匹配使用 Slack Agent 消息交互体验（`agent_view`）的 manifest。

## 创建机器人 {#create-a-bot}

创建 `Chat` 实例及 Agent。当有人提及机器人时，订阅该线程，并将 Agent 回复流式发送到线程中：

```ts title="lib/bot.ts"
import { Chat } from 'chat';
import { createSlackAdapter } from '@chat-adapter/slack';
import { createRedisState } from '@chat-adapter/state-redis';
import { ToolLoopAgent } from 'ai';

export const bot = new Chat({
  userName: 'mybot',
  adapters: {
    slack: createSlackAdapter({ agentView: true }),
  },
  state: createRedisState(),
});

const agent = new ToolLoopAgent({
  model: 'anthropic/claude-sonnet-5.5',
  instructions:
    'You are a helpful assistant in a team chat. Keep replies short.',
});

bot.onNewMention(async (thread, message) => {
  await thread.subscribe();

  const result = await agent.stream({
    prompt: message.text,
    abortSignal: thread.signal,
  });

  await thread.post(result.fullStream);
});
```

当平台取消这一轮交互（例如用户点击 Slack 的停止按钮）时，`thread.signal` 会被中止，因此将其作为 `abortSignal` 传入也能停止生成。

随后，将平台的 Webhook 路由至机器人：

```ts title="app/api/webhooks/slack/route.ts"
import { after } from 'next/server';
import { bot } from '@/lib/bot';

export async function POST(request: Request): Promise<Response> {
  return bot.webhooks.slack(request, {
    waitUntil: task => after(() => task),
  });
}
```

`waitUntil` 使函数在 Webhook 返回响应后仍继续运行，让 Agent 能够完成回复的流式传输。

### 为什么使用 fullStream？ {#why-fullstream}

请传入 `fullStream` 而不是 `textStream`。Agent 在不同文本步骤之间调用工具时，`textStream` 会将各步骤的文本直接拼接，不添加分隔符。`fullStream` 包含 `finish-step` 事件，Chat SDK 利用它在各步骤之间插入段落分隔。

## 使用线程历史 {#use-thread-history}

执行 `thread.subscribe()` 后，线程中的后续消息会进入 `onSubscribedMessage`。加载线程历史，并通过 `toAiMessages` 转换，使 Agent 获得完整对话：

```ts title="lib/bot.ts"
import { toAiMessages } from 'chat/ai';

bot.onSubscribedMessage(async thread => {
  const { messages } = await bot.history.thread.list(thread.id, {
    limit: 20,
  });

  const result = await agent.stream({
    messages: await toAiMessages(messages),
    abortSignal: thread.signal,
  });

  await thread.post(result.fullStream);
});
```

`toAiMessages` 将机器人自身的消息映射为 `assistant`，其他消息映射为 `user`，按从旧到新排序，并纳入图片和文本文件等受支持的附件。在多人线程中传入 `{ includeNames: true }`，可在每条用户消息前附加发送者名称。

## 为 Agent 提供聊天工具 {#give-the-agent-chat-tools}

`createChatTools` 返回 AI SDK 工具，让 Agent 在聊天中读取信息、执行操作：获取消息、查找频道、发布消息、表情回应等。使用预设，将工具限制在 Agent 实际需要的范围：

```ts title="lib/bot.ts"
import { ToolLoopAgent } from 'ai';
import { createChatTools } from 'chat/ai';

const agent = new ToolLoopAgent({
  model: 'anthropic/claude-sonnet-5.5',
  instructions:
    'You are a helpful assistant in a team chat. You can read messages in the current channel.',
  tools: createChatTools({ chat: bot, preset: 'reader' }),
  toolApproval: {
    getUser: {
      type: 'denied',
      reason: 'Profile lookups are disabled for this bot',
    },
  },
});
```

预设包括 `reader`（只读）、`messenger`（读取、发消息、私信和表情回应），以及 `moderator`（全部工具，包括编辑和删除）。

工具在 Chat SDK 处理函数中运行时，其范围限定在正在处理的对话。这能防止模型读取机器人有访问权限的其他频道，或在其中发布消息。关于 `scope` 与 `strictScope` 选项，见[限制 Agent 的可访问范围](https://chat-sdk.dev/docs/ai/ai-sdk-tools#limiting-what-the-agent-can-reach)。

Chat SDK 默认将写入工具和 `getUser` 标记为需要审批。Agent 上的 `toolApproval` 规则优先于这些默认值，因此如果机器人没有审批 UI，可以自动批准或拒绝调用。上面的示例会拒绝 `getUser` 的用户资料查询。全部审批选项见[工具审批](/zh-doc-ai-sdk/docs/agents/tool-approvals/)。

## 添加更多平台 {#add-more-platforms}

注册更多适配器，即可在其他平台上运行同样的处理函数：

```ts title="lib/bot.ts"
import { Chat } from 'chat';
import { createSlackAdapter } from '@chat-adapter/slack';
import { createTeamsAdapter } from '@chat-adapter/teams';
import { createDiscordAdapter } from '@chat-adapter/discord';
import { createRedisState } from '@chat-adapter/state-redis';

export const bot = new Chat({
  userName: 'mybot',
  adapters: {
    slack: createSlackAdapter({ agentView: true }),
    teams: createTeamsAdapter(),
    discord: createDiscordAdapter(),
  },
  state: createRedisState(),
});
```

每个适配器有自己的 Webhook 路由，例如 `bot.webhooks.teams`。Chat SDK 将不同平台的消息和线程规范化，因此处理函数和 Agent 保持不变。

若希望同一个机器人同时支持浏览器聊天，请将 Chat SDK 的 Web 适配器与 `useChat` 一起使用。见 [Chat SDK Web 适配器](/zh-doc-ai-sdk/docs/ai-sdk-ui/transport/#chat-sdk-web-adapter)。

## 后续步骤 {#next-steps}

- **[Slackbot Agent 指南](https://ai-sdk.dev/cookbook/guides/slackbot)**：逐步构建并部署具有工具的 Slack Agent。
- **[工具审批](/zh-doc-ai-sdk/docs/agents/tool-approvals/)**：自动批准、拒绝工具调用，或引入人工审批。
- **[Chat SDK 文档](https://chat-sdk.dev/docs)**：适配器、卡片、模态弹窗、斜杠命令及更多功能。
