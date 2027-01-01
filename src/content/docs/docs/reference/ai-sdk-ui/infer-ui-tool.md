---
title: "InferUITool"
slug: "docs/reference/ai-sdk-ui/infer-ui-tool"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-ui/infer-ui-tool"
sourceHash: "d5e5cfc80f3466677158ed287105db7e0998e5d1324b6a8c9ee0ae985d13a2cd"
---

推断单个工具的输入和输出类型。

这一类型辅助工具适用于使用单个工具时，确保 `UIMessage` 中的工具输入和输出具备类型安全性。

## 导入 {#import}

```tsx
import { InferUITool } from 'ai';
```

## API 签名 {#api-signature}

### 类型参数 {#type-parameters}

- `TOOL` (`Tool`): 用于推断类型的工具。

### 返回值 {#returns}

包含该工具推断出的输入和输出类型的类型。

产生的类型具有以下结构：

```typescript
{
  input: InferToolInput<TOOL>;
  output: InferToolOutput<TOOL>;
}
```

## 示例 {#examples}

### 基本用法 {#basic-usage}

```tsx
import { InferUITool } from 'ai';
import { z } from 'zod';

const weatherTool = {
  description: 'Get the current weather',
  inputSchema: z.object({
    location: z.string().describe('The city and state'),
  }),
  execute: async ({ location }) => {
    return `The weather in ${location} is sunny.`;
  },
};

// Infer the types from the tool
type WeatherUITool = InferUITool<typeof weatherTool>;
// This creates a type with:
// {
//   input: { location: string };
//   output: string;
// }
```

## 相关内容 {#related}

- [`InferUITools`](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/infer-ui-tools/)：推断工具集合的类型。
- [`ToolUIPart`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/ui-message/#tooluipart)：UI 消息的工具片段类型。
