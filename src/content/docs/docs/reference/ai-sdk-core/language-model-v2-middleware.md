---
title: "LanguageModelV4Middleware"
slug: "docs/reference/ai-sdk-core/language-model-v2-middleware"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/language-model-v2-middleware"
sourceHash: "492ef43b4ce3731b7c871da746ac7abff8e7dfe0e90334c8349eb5282513bd81"
---

语言模型中间件是一项实验性功能。

语言模型中间件通过拦截和修改对语言模型的调用来增强模型的行为。它可以用与语言模型无关的方式添加安全护栏、RAG、缓存、日志记录等功能。

更多信息请参阅[语言模型中间件](/zh-doc-ai-sdk/docs/ai-sdk-core/middleware/)。

## 导入 {#import}

```
import { LanguageModelV4Middleware } from "ai"
```

## API 签名 {#api-signature}

- `specificationVersion` (`'v4'`)：中间件的规范版本，必须为 "v4"。
- `transformParams?` (`({ type: "generate" | "stream", params: LanguageModelV4CallOptions, model: LanguageModelV4 }) => PromiseLike<LanguageModelV4CallOptions>`)：在参数传入语言模型之前转换参数。
- `wrapGenerate?` (`({ doGenerate: () => PromiseLike<LanguageModelV4GenerateResult>, doStream: () => PromiseLike<LanguageModelV4StreamResult>, params: LanguageModelV4CallOptions, model: LanguageModelV4 }) => PromiseLike<LanguageModelV4GenerateResult>`)：包装语言模型的生成操作，同时接收 doGenerate 和 doStream 函数。
- `wrapStream?` (`({ doGenerate: () => PromiseLike<LanguageModelV4GenerateResult>, doStream: () => PromiseLike<LanguageModelV4StreamResult>, params: LanguageModelV4CallOptions, model: LanguageModelV4 }) => PromiseLike<LanguageModelV4StreamResult>`)：包装语言模型的流式操作，同时接收 doGenerate 和 doStream 函数。
- `overrideProvider?` (`(options: { model: LanguageModelV4 }) => string`)：覆盖模型的供应商 ID。
- `overrideModelId?` (`(options: { model: LanguageModelV4 }) => string`)：覆盖模型的 ID。
- `overrideSupportedUrls?` (`(options: { model: LanguageModelV4 }) => PromiseLike<Record<string, RegExp[]>> | Record<string, RegExp[]>`)：覆盖模型支持的 URL。
