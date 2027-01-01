---
title: "readStreamableValue"
slug: "docs/reference/ai-sdk-rsc/read-streamable-value"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-rsc/read-streamable-value"
sourceHash: "fa0af272bfc9dbd694c33e00c5fead170e93223b7bb3c02ac46a1a65c6e7ffa6"
---

AI SDK RSC 目前处于实验阶段。我们建议在生产环境中使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移到 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。

此函数帮助你在客户端读取最初由服务器使用 [`createStreamableValue`](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-value/) 创建的可流式传输的值。

## 导入 {#import}

```
import { readStreamableValue } from "@ai-sdk/rsc"
```

## 示例 {#example}

```ts title="app/actions.ts"
async function generate() {
  'use server';
  const streamable = createStreamableValue('');

  streamable.append('Hello');
  streamable.append(' ');
  streamable.append('World');
  streamable.done();

  return streamable.value;
}
```

```tsx title="app/page.tsx" {12}
import { readStreamableValue } from '@ai-sdk/rsc';

export default function Page() {
  const [generation, setGeneration] = useState('');

  return (
    <div>
      <button
        onClick={async () => {
          const stream = await generate();

          for await (const value of readStreamableValue(stream)) {
            setGeneration(value);
          }
        }}
      >
        Generate
      </button>
    </div>
  );
}
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `stream` (`StreamableValue`): 要读取的可流式传输的值。

### 返回值 {#returns}

返回一个异步迭代器，其中包含可流式传输的值所发出的各个值。

## 延伸阅读 {#ai-sdk-read-more}

- [getMutableAIState](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/get-mutable-ai-state/)：AI SDK RSC 中 getMutableAIState 函数的参考。
- [useAIState](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-ai-state/)：AI SDK RSC 中 useAIState 函数的参考。
- [useActions](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-actions/)：AI SDK RSC 中 useActions 函数的参考。
- [useUIState](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/use-ui-state/)：AI SDK RSC 中 useUIState 函数的参考。
