---
title: "InferUITools"
slug: "docs/reference/ai-sdk-ui/infer-ui-tools"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-ui/infer-ui-tools"
sourceHash: "81af0ae40d171ef4b5b97640d6b0d1429cdb5c429e5b36bca8f50a8f26d52d3a"
---

推断 `ToolSet` 的输入和输出类型。

这一类型辅助工具适用于在 TypeScript 中使用工具时，确保 `UIMessage` 中的工具输入和输出具备类型安全性。

## 导入 {#import}

```tsx
import { InferUITools } from 'ai';
```

## API 签名 {#api-signature}

### 类型参数 {#type-parameters}

- `TOOLS` (`ToolSet`): 用于推断类型的工具集合。

### 返回值 {#returns}

一种将工具集合中的每个工具映射为其推断出的输入和输出类型的类型。

产生的类型具有以下结构：

```typescript
{
  [NAME in keyof TOOLS & string]: {
    input: InferToolInput<TOOLS[NAME]>;
    output: InferToolOutput<TOOLS[NAME]>;
  };
}
```

## 示例 {#examples}

### 基本用法 {#basic-usage}

```tsx
import { InferUITools } from 'ai';
import { z } from 'zod';

const tools = {
  weather: {
    description: 'Get the current weather',
    inputSchema: z.object({
      location: z.string().describe('The city and state'),
    }),
    execute: async ({ location }) => {
      return `The weather in ${location} is sunny.`;
    },
  },
  calculator: {
    description: 'Perform basic arithmetic',
    inputSchema: z.object({
      operation: z.enum(['add', 'subtract', 'multiply', 'divide']),
      a: z.number(),
      b: z.number(),
    }),
    execute: async ({ operation, a, b }) => {
      switch (operation) {
        case 'add':
          return a + b;
        case 'subtract':
          return a - b;
        case 'multiply':
          return a * b;
        case 'divide':
          return a / b;
      }
    },
  },
};

// Infer the types from the tool set
type MyUITools = InferUITools<typeof tools>;
// This creates a type with:
// {
//   weather: { input: { location: string }; output: string };
//   calculator: { input: { operation: 'add' | 'subtract' | 'multiply' | 'divide'; a: number; b: number }; output: number };
// }
```

## 相关内容 {#related}

- [`InferUITool`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/infer-ui-tool/)：推断单个工具的类型。
- [`useChat`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/use-chat/)：支持类型化工具的聊天 Hook。
