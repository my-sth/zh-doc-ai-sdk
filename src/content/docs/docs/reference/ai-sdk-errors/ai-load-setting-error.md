---
title: "AI_LoadSettingError"
slug: "docs/reference/ai-sdk-errors/ai-load-setting-error"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-errors/ai-load-setting-error"
sourceHash: "9e31a7ad223b50c39760e46b11ccbaaa9710c5a1f4f4b76c4dd7b9adbfbf968f"
---

未能成功加载某项设置时会发生此错误。

## 属性 {#properties}

- `message`：错误消息。

## 检查此错误 {#checking-for-this-error}

可以使用以下方式检查某个错误是否为 `AI_LoadSettingError` 的实例：

```typescript
import { LoadSettingError } from 'ai';

if (LoadSettingError.isInstance(error)) {
  // Handle the error
}
```

## 延伸阅读 {#ai-sdk-read-more}

- [AI_NoContentGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-content-generated-error/)：了解如何修复 AI_NoContentGeneratedError。
- [AI_NoImageGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-image-generated-error/)：了解如何修复 AI_NoImageGeneratedError。
- [AI_NoObjectGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-object-generated-error/)：了解如何修复 AI_NoObjectGeneratedError。
- [AI_NoOutputGeneratedError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-no-output-generated-error/)：了解如何修复 AI_NoOutputGeneratedError。
