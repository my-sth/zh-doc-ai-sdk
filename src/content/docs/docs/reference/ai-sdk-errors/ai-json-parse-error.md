---
title: "AI_JSONParseError"
slug: "docs/reference/ai-sdk-errors/ai-json-parse-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-json-parse-error"
sourceHash: "d1eaa82a86ed2368fd4b8fbe78a256276bb40279daad0ebab1a87e71c666aef3"
---

JSON 解析失败时会发生此错误。

## 属性 {#properties}

- `text`：无法解析的文本值。
- `cause`：底层解析错误（构造函数中必填）。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_JSONParseError` 的实例：

```typescript
import { JSONParseError } from 'ai';

if (JSONParseError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_LoadSettingError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-load-setting-error/)：了解如何修复 AI_LoadSettingError。
- [AI_MessageConversionError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-message-conversion-error/)：了解如何修复 AI_MessageConversionError。
- [AI_NoContentGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-content-generated-error/)：了解如何修复 AI_NoContentGeneratedError。
- [AI_NoImageGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-image-generated-error/)：了解如何修复 AI_NoImageGeneratedError。
