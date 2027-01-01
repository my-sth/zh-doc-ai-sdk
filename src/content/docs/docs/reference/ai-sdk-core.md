---
title: "AI SDK Core"
slug: "docs/reference/ai-sdk-core"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core"
sourceHash: "64670f7db62957dcbfc7476f5baf407a7dcb8c56b7f7a89f50c385d7a656acdc"
---

[AI SDK Core](https://ai-sdk.dev/docs/ai-sdk-core) 是一组用于与语言模型及其他 AI 模型交互的函数。这些函数易于使用且灵活，可让你通过语言模型及其他 AI 模型生成文本、结构化数据和嵌入向量。

AI SDK Core 包含以下主要函数：

#### [generateText()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/)

通过语言模型生成文本并调用工具。

#### [streamText()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/)

通过语言模型流式生成文本并调用工具。

#### [Output](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/output/)

generateText 和 streamText 的结构化输出类型。

#### [embed()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/embed/)

使用嵌入模型为单个值生成嵌入向量。

#### [embedMany()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/embed-many/)

使用嵌入模型为多个值生成嵌入向量（批量嵌入）。

#### [generateImage()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-image/)

使用图像模型根据给定提示词生成图像。

#### [experimental_generateVideo()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-video/)

使用视频模型根据给定提示词生成视频。

#### [experimental_startBatch()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/start-batch/)

启动异步文本生成批次。

#### [experimental_getBatchStatus()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/get-batch-status/)

获取异步批次的状态。

#### [experimental_getBatchResults()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/get-batch-results/)

获取异步批次的终态结果。

#### [experimental_cancelBatch()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/cancel-batch/)

请求取消异步批次。

#### [experimental_listBatches()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/list-batches/)

列出异步批次及其最新状态。

#### [transcribe()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/transcribe/)

根据音频文件生成转写文本。

#### [streamTranscription()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-transcription/)

根据实时原始音频流式生成转写文本。

#### [streamSpeechTranslation()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-speech-translation/)

根据实时原始音频流式进行语音到语音的翻译。

#### [generateSpeech()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-speech/)

根据文本生成语音音频。

#### [experimental_streamSpeech()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-speech/)

根据文本或文本流流式生成语音音频。

#### [uploadFile()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/upload-file/)

将文件上传到供应商并获取供应商引用。

#### [uploadSkill()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/upload-skill/)

将 Skill 上传到供应商并获取供应商引用。

它还包含以下辅助函数：

#### [toolSearch()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool-search/)

搜索延迟加载的工具，并按需加载其定义。

#### [tool()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool/)

用于工具的类型推断辅助函数。

#### [experimental_getRealtimeToolDefinitions()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/get-realtime-tool-definitions/)

将 AI SDK 工具转换为实时工具定义。

#### [Experimental_SandboxSession](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/sandbox/)

传递给工具执行的实验性执行环境接口。

#### [filterActiveTools()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/filter-active-tools/)

筛选工具集合，只保留当前启用的工具。

#### [createMCPClient()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-mcp-client/)

创建用于连接 MCP 服务器的客户端。

#### [MCP Events](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-events/)

实验性的事件方法、Webhook 投递与订阅类型。

#### [MCP Apps](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/mcp-apps/)

用于渲染交互式 MCP 工具界面和筛选应用可见工具的辅助函数。

#### [jsonSchema()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/json-schema/)

创建与 AI SDK 兼容的 JSON Schema 对象。

#### [zodSchema()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/zod-schema/)

创建与 AI SDK 兼容的 Zod Schema 对象。

#### [createProviderRegistry()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/provider-registry/)

创建用于使用多个供应商模型的注册表。

#### [cosineSimilarity()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/cosine-similarity/)

计算两个向量（如嵌入向量）之间的余弦相似度。

#### [simulateReadableStream()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/simulate-readable-stream/)

创建按可配置延迟发出值的 ReadableStream。

#### [wrapLanguageModel()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/wrap-language-model/)

使用中间件包装语言模型。

#### [wrapImageModel()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/wrap-image-model/)

使用中间件包装图像模型。

#### [extractReasoningMiddleware()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/extract-reasoning-middleware/)

从生成文本中提取推理内容，并将其作为结果的 `reasoning` 属性公开。

#### [extractJsonMiddleware()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/extract-json-middleware/)

通过去除 Markdown 代码围栏，从文本内容中提取 JSON。

#### [isStepCount()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/is-step-count/)

创建在指定步数后触发的停止条件。

#### [hasToolCall()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/has-tool-call/)

创建在调用任意指定工具时触发的停止条件。

#### [isLoopFinished()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/loop-finished/)

创建让 Agent 循环自然结束的停止条件。

#### [simulateStreamingMiddleware()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/simulate-streaming-middleware/)

利用非流式语言模型的响应模拟流式行为。

#### [defaultSettingsMiddleware()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/default-settings-middleware/)

为语言模型应用默认设置。

#### [defaultInstructionsMiddleware()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/default-instructions-middleware/)

为语言模型应用默认指令。

#### [smoothStream()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/smooth-stream/)

平滑文本和推理内容的流式输出。

#### [generateId()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-id/)

生成唯一 ID 的辅助函数。

#### [createIdGenerator()](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-id-generator/)

创建 ID 生成器。

## 延伸阅读 {#ai-sdk-read-more}

- [streamText](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/)：streamText 的 API 参考。
- [experimental_streamTextLowMemory](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text-low-memory/)：使用 streamText 执行引擎进行流式处理，不保留重放缓冲区或未使用的最终结果。
- [embed](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/embed/)：embed 的 API 参考。
- [embedMany](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/embed-many/)：embedMany 的 API 参考。
