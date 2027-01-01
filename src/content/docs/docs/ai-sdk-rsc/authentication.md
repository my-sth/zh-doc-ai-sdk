---
title: "处理身份认证"
slug: "docs/ai-sdk-rsc/authentication"
original: "https://ai-sdk.dev/docs/ai-sdk-rsc/authentication"
sourceHash: "7ba9812b909e11aae4dabc099c9f5b9e156179132017ad9b391ecf44cdff47c1"
---

:::warning[实验性功能]
AI SDK RSC 目前仍处于实验阶段。生产环境推荐使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移至 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。
:::

RSC API 大量使用 [Server Actions](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations)，以支持从服务端流式传输值和 UI。

Server Actions 会以公开、未受保护的端点形式暴露。因此，你应当像对待公开 API 端点一样对待 Server Actions，在返回任何数据之前，确保用户有权执行该操作。

```tsx title="app/actions.tsx"
'use server';

import { cookies } from 'next/headers';
import { createStreamableUI } from '@ai-sdk/rsc';
import { validateToken } from '../utils/auth';

export const getWeather = async () => {
  const token = cookies().get('token');

  if (!token || !validateToken(token)) {
    return {
      error: 'This action requires authentication',
    };
  }
  const streamableDisplay = createStreamableUI(null);

  streamableDisplay.update(<Skeleton />);
  streamableDisplay.done(<Weather />);

  return {
    display: streamableDisplay.value,
  };
};
```

## 延伸阅读 {#ai-sdk-read-more}

- [概览](/zh-doc-ai-sdk/docs/ai-sdk-rsc/overview/)：AI SDK RSC 概览。
- [流式传输 React 组件](/zh-doc-ai-sdk/docs/ai-sdk-rsc/streaming-react-components/)：流式传输 RSC 的概览。
- [管理生成式 UI 状态](/zh-doc-ai-sdk/docs/ai-sdk-rsc/generative-ui-state/)：AI 状态与 UI 状态的概览。
- [保存与恢复状态](/zh-doc-ai-sdk/docs/ai-sdk-rsc/saving-and-restoring-states/)：使用 `onGetUIState` 和 `onSetAIState` 保存与恢复 AI 和 UI 状态。
