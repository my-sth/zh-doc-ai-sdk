---
title: "filterActiveTools"
slug: "docs/reference/ai-sdk-core/filter-active-tools"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/filter-active-tools"
sourceHash: "81b9a7723ba86f7b5ba291c918642b07a4aed21cd20acea1ca77621b0d7f6c92"
---

`filterActiveTools` 对工具集进行筛选，只保留 `activeTools` 中列出的字符串工具名。如果 `activeTools` 为 `undefined`，则返回原始工具集。如果 `tools` 为 `undefined`，则返回 `undefined`。

`filterActiveTools` 适合限制特定步骤中发送给模型的工具。

```ts
import { filterActiveTools, tool } from 'ai';
import { z } from 'zod';

const tools = {
  weather: tool({
    description: 'Get the weather for a city',
    inputSchema: z.object({ city: z.string() }),
  }),
  time: tool({
    description: 'Get the current time for a city',
    inputSchema: z.object({ city: z.string() }),
  }),
};

const activeTools = ['weather'] as const;

const filteredTools = filterActiveTools({
  tools,
  activeTools,
});
```

## 导入 {#import}

```
import { filterActiveTools } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `tools` (`ToolSet | undefined`)：待筛选的工具集。
- `activeTools` (`ActiveTools<TOOLS>`)：应保持激活的工具名称。省略时返回所有工具。

### 返回值 {#returns}

筛选后的工具集；若 `tools` 为 `undefined`，则返回 `undefined`。

当 `activeTools` 以字面量数组（如 `["weather"] as const`）的形式提供时，TypeScript 会将返回类型收窄为仅包含该工具子集。

## 类型 {#types}

### `ActiveTools` {#activetools}

```ts
type ActiveTools<TOOLS extends ToolSet> =
  | ReadonlyArray<keyof TOOLS & string>
  | undefined;
```

`ActiveTools` 只接受工具集的字符串键，因为在运行时工具名称为字符串。

## 延伸阅读 {#ai-sdk-read-more}

- [UIMessage](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/ui-message/)：UIMessage API 参考。
- [validateUIMessages](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/validate-ui-messages/)：validateUIMessages API 参考。
- [safeValidateUIMessages](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/safe-validate-ui-messages/)：safeValidateUIMessages API 参考。
- [Experimental_SandboxSession](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/sandbox/)：Experimental_SandboxSession 接口的 API 参考。
