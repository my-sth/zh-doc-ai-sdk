---
title: "createIdGenerator"
slug: "docs/reference/ai-sdk-core/create-id-generator"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/create-id-generator"
sourceHash: "ca86fa3653f7e25abf00b7d39ad8ccb6054a2a7e51249f7d525def004d2b835d"
---

创建一个可自定义的 ID 生成函数。你可以配置生成 ID 所用的字符集、前缀、分隔符和默认长度。

```ts
import { createIdGenerator } from 'ai';

const generateCustomId = createIdGenerator({
  prefix: 'user',
  separator: '_',
});

const id = generateCustomId(); // Example: "user_1a2b3c4d5e6f7g8h"
```

## 导入 {#import}

```
import { createIdGenerator } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `options`（`object`）：可选的配置对象，具有以下属性：
- `options.alphabet`（`string`）：生成 ID 随机部分所使用的字符。默认为字母数字字符（0-9、A-Z、a-z）。
- `options.prefix`（`string`）：添加在所有生成 ID 开头的字符串。默认无前缀。
- `options.separator`（`string`）：用于分隔前缀与随机部分的字符。默认为 "-"。
- `options.size`（`number`）：ID 随机部分的默认长度。默认为 16。

### 返回值 {#returns}

返回一个根据配置选项生成 ID 的函数。

### 注意事项 {#notes}

- 该生成器采用非安全随机数生成方式，不应用于安全敏感的场景。
- 为了确保能够可靠地检查前缀，分隔符字符不能包含在字符集中。

## 示例 {#example}

```ts
// Create a custom ID generator for user IDs
const generateUserId = createIdGenerator({
  prefix: 'user',
  separator: '_',
  size: 8,
});

// Generate IDs
const id1 = generateUserId(); // e.g., "user_1a2b3c4d"
```

## 另请参阅 {#see-also}

- [`generateId()`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-id/)
