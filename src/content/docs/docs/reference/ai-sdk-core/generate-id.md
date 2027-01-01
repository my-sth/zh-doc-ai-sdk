---
title: "generateId"
slug: "docs/reference/ai-sdk-core/generate-id"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/generate-id"
sourceHash: "9e546f7b8f573b5b210b6719087c219f0a3691bd4fdf83cecf559a62f72fb66d"
---

生成唯一标识符。

这与 AI SDK 自身使用的 ID 生成器相同。

```ts
import { generateId } from 'ai';

const id = generateId();
```

## 导入 {#import}

```
import { generateId } from "ai"
```

## API 签名 {#api-signature}

### 返回值 {#returns}

表示生成的 ID 的字符串。

## 另请参阅 {#see-also}

- [`createIdGenerator()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-id-generator/)
