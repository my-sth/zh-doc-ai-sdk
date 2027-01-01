---
title: "generateVideo"
slug: "docs/reference/ai-sdk-workflow/generate-video"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-workflow/generate-video"
sourceHash: "c3e144d2b3ebcca36fe429faaa5389e90352ecf40a89b7bb889224d9fc2e61a3"
---

在工作流内持久生成视频。辅助函数使用 Workflow webhook URL 启动异步视频生成任务，挂起工作流直至供应商发出终态通知，然后通过一次状态请求获取已完成的结果。

与 `ai` 中的 [`experimental_generateVideo`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-video/) 不同，此辅助函数不会下载供应商托管的视频。URL 结果保持为 URL，让工作流决定是否在另一个步骤中持久化、复制或处理它们，而无需将视频字节数据跨工作流步骤边界序列化。

```ts
import { experimental_generateVideo as generateVideo } from '@ai-sdk/workflow/video';

export async function videoWorkflow(prompt: string) {
  'use workflow';

  // The workflow suspends while the video renders, consuming no compute.
  const result = await generateVideo({
    model: 'klingai/kling-v3.0-t2v',
    prompt,
  });

  return result.videos;
}
```

所选模型必须支持异步启动、状态查询及供应商 webhook。该辅助函数必须在 Workflow SDK 工作流中调用。

## 导入 {#import}

```
import { experimental_generateVideo as generateVideo } from "@ai-sdk/workflow/video"
```

## 参数 {#parameters}

此辅助函数接受与 `ai` 中的 `experimental_startVideo` 相同的参数，但不包括 `webhookUrl` 和 `abortSignal`。它会创建并管理 webhook URL。

- `model` (`VideoModel`): 要使用的异步视频模型。与 Vercel AI Gateway 兼容的字符串或可序列化的供应商模型。
- `prompt` (`string | GenerateVideoPrompt`): 用于生成视频的提示词或图片提示。
- `n?` (`number`): 生成的视频数量。默认值：1。
- `aspectRatio?` (`` `${number}:${number}` | "adaptive" ``): 生成视频的宽高比。
- `resolution?` (`` `${number}x${number}` ``): 生成视频的分辨率。
- `duration?` (`number`): 每个生成视频的时长，以秒为单位。
- `maxVideosPerCall?` (`number`): 一次调用可以启动的视频最大数量。
- `fps?` (`number`): 生成视频每秒的帧数。
- `seed?` (`number`): 在支持时，用于确定性生成的种子。
- `frameImages?` (`Array<{ image: DataContent; frameType: VideoModelV4FrameType }>`): 标注角色的首帧和尾帧图片。
- `inputReferences?` (`Array<DataContent | { data: DataContent; mediaType?: string }>`): 用于生成的参考图片或视频。
- `generateAudio?` (`boolean`): 是否随视频一起生成音频。
- `providerOptions?` (`ProviderOptions`): 额外的供应商专属选项。
- `headers?` (`Record<string, string>`): 启动和状态请求所用的额外 HTTP 标头。
- `maxRetries?` (`number`): 每次启动和状态请求的 AI SDK 最大重试次数。默认值：2。

## 返回值 {#returns}

返回供应商的已完成状态结果。`videos` 包含以 `type` 区分的原始供应商视频数据：

- `url`：供应商托管的 URL 和媒体类型。
- `base64`：Base64 编码的视频数据和媒体类型。
- `binary`：`Uint8Array` 和媒体类型。

托管 URL 可能过期。在单独的工作流步骤中处理任何需要保留的视频。

## 延伸阅读 {#ai-sdk-read-more}

- [AI SDK Workflow](/zh-doc-ai-sdk/docs/reference/ai-sdk-workflow/)：@ai-sdk/workflow 的参考文档。
- [WorkflowAgent](/zh-doc-ai-sdk/docs/reference/ai-sdk-workflow/workflow-agent/)：WorkflowAgent 类的 API 参考。
- [AI_APICallError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-api-call-error/)：了解如何修复 AI_APICallError。
- [AI_DecisionRefusalError](/zh-doc-ai-sdk/docs/reference/ai-sdk-errors/ai-decision-refusal-error/)：识别模型拒绝回答的决策问题。
