---
title: "保存与恢复状态"
slug: "docs/ai-sdk-rsc/saving-and-restoring-states"
original: "https://ai-sdk.dev/docs/ai-sdk-rsc/saving-and-restoring-states"
sourceHash: "2e6df5b798d49b1629a22ee8243c043125a9510c8711f4c00b42cee52879e6ca"
---

:::warning[实验性功能]
AI SDK RSC 目前仍处于实验阶段。生产环境推荐使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移至 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。
:::

AI SDK RSC 提供了便捷的方法，用于保存和恢复 AI 状态与 UI 状态。这对于每次模型生成后保存应用的状态，以及用户再次查看生成结果时恢复状态非常有用。

## AI 状态 {#ai-state}

### 保存 AI 状态 {#saving-ai-state}

可以通过 [`onSetAIState`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-ai/#on-set-ai-state) 回调保存 AI 状态，每当 AI 状态更新时，该回调就会被调用。在下面的示例中，每当生成被标记为完成时，就会将聊天历史记录保存到数据库中。

```tsx title='app/ai.ts'
export const AI = createAI<ServerMessage[], ClientMessage[]>({
  actions: {
    continueConversation,
  },
  onSetAIState: async ({ state, done }) => {
    'use server';

    if (done) {
      saveChatToDB(state);
    }
  },
});
```

### 恢复 AI 状态 {#restoring-ai-state}

可以通过传给 [`createAI`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-ai/) 函数所创建的 Context Provider 的 [`initialAIState`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-ai/#initial-ai-state) 属性，恢复 AI 状态。在下面的示例中，组件挂载时会从数据库中恢复聊天历史记录。

```tsx title='app/layout.tsx'
import { ReactNode } from 'react';
import { AI } from './ai';

export default async function RootLayout({
  children,
}: Readonly<{ children: ReactNode }>) {
  const chat = await loadChatFromDB();

  return (
    <html lang="en">
      <body>
        <AI initialAIState={chat}>{children}</AI>
      </body>
    </html>
  );
}
```

## UI 状态 {#ui-state}

### 保存 UI 状态 {#saving-ui-state}

UI 状态无法直接保存，因为其内容目前还无法序列化。你可以改用 AI 状态作为代理，存储有关 UI 状态的详细信息，在需要时据此恢复 UI 状态。

### 恢复 UI 状态 {#restoring-ui-state}

可以借助 AI 状态恢复 UI 状态。在下面的示例中，组件挂载时会根据 AI 状态恢复聊天历史记录。通过 [`onGetUIState`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-ai/#on-get-ui-state) 回调监听 SSR 事件，并恢复 UI 状态。

```tsx title='app/ai.ts'
export const AI = createAI<ServerMessage[], ClientMessage[]>({
  actions: {
    continueConversation,
  },
  onGetUIState: async () => {
    'use server';

    const historyFromDB: ServerMessage[] = await loadChatFromDB();
    const historyFromApp: ServerMessage[] = getAIState();

    // If the history from the database is different from the
    // history in the app, they're not in sync so return the UIState
    // based on the history from the database

    if (historyFromDB.length !== historyFromApp.length) {
      return historyFromDB.map(({ role, content }) => ({
        id: generateId(),
        role,
        display:
          role === 'function' ? (
            <Component {...JSON.parse(content)} />
          ) : (
            content
          ),
      }));
    }
  },
});
```

如需了解更多，请查看这个在 Next.js 应用中持久化并恢复状态的[示例](https://ai-sdk.dev/examples/next-app/state-management/save-and-restore-states)。

***

接下来，你将了解如何使用 `@ai-sdk/rsc` 中的 `useActions`、`useUIState` 等函数构建交互式多步骤界面。

## 延伸阅读 {#ai-sdk-read-more}

- [流式传输值](/zh-doc-ai-sdk/docs/ai-sdk-rsc/streaming-values/)：流式传输 RSC 概览
- [处理加载状态](/zh-doc-ai-sdk/docs/ai-sdk-rsc/loading-state/)：使用 AI SDK RSC 处理加载状态的概览
- [错误处理](/zh-doc-ai-sdk/docs/ai-sdk-rsc/error-handling/)：了解如何使用 AI SDK 处理错误。
- [处理身份验证](/zh-doc-ai-sdk/docs/ai-sdk-rsc/authentication/)：了解如何使用 AI SDK 进行身份验证。
