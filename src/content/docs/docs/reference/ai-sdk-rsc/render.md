---
title: "render (Removed)"
slug: "docs/reference/ai-sdk-rsc/render"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-rsc/render"
sourceHash: "14e829b2c91bdedf2753b7c9d4cf91e24549aa148f2f778eee16e5c9196947de"
---

AI SDK 4.0 已移除 render。

AI SDK RSC 目前处于实验阶段。我们建议在生产环境中使用 [AI SDK UI](/zh-doc-ai-sdk/docs/ai-sdk-ui/overview/)。有关从 RSC 迁移到 UI 的指导，请参阅[迁移指南](/zh-doc-ai-sdk/docs/ai-sdk-rsc/migrating-to-ui/)。

用于根据 LLM 供应商创建可流式传输 UI 的辅助函数。此函数与 AI SDK Core API 类似，支持相同的模型接口。

> **说明：** render 已弃用，改用 [streamUI](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/)。迁移期间，请确保 messages 参数符合更新后的[规范](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/#messages)。

## 导入（已不可用） {#import-no-longer-available}

由于 render 已移除，以下导入不再有效：

```
import { render } from "@ai-sdk/rsc"
```

请改用 [streamUI](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/)。

## API 签名 {#api-signature}

### 参数 {#parameters}

- `model` (`string`): 模型标识符，必须与 OpenAI SDK 兼容。
- `provider` (`provider client`): 当前唯一可用的供应商是 OpenAI。此值需要与模型名称匹配。
- `initial?` (`ReactNode`): 要渲染的初始 UI。
- `messages` (`Array<SystemMessage | UserMessage | AssistantMessage | ToolMessage>`): 表示一段对话的消息列表。
  - `SystemMessage`
    - `role` (`'system'`): 系统消息的角色。
    - `content` (`string`): 消息的内容。
  - `UserMessage`
    - `role` (`'user'`): 用户消息的角色。
    - `content` (`string`): 消息的内容。
  - `AssistantMessage`
    - `role` (`'assistant'`): 助手消息的角色。
    - `content` (`string`): 消息的内容。
    - `tool_calls` (`ToolCall[]`): 模型发起的工具调用列表。
      - `ToolCall`
        - `id` (`string`): 工具调用的 ID。
        - `type` (`'function'`): 工具调用类型。
        - `function` (`Function`): 要调用的函数。
          - `Function`
            - `name` (`string`): 函数名称。
            - `arguments` (`string`): 函数参数。
  - `ToolMessage`
    - `role` (`'tool'`): 工具消息的角色。
    - `content` (`string`): 消息的内容。
    - `toolCallId` (`string`): 工具调用的 ID。
- `functions?` (`ToolSet`): 模型可以访问并调用的工具。
  - `Tool`
    - `description?` (`string`): 工具用途信息，包括模型何时使用以及如何使用该工具的详细说明。
    - `parameters` (`zod schema`): 描述工具参数的类型化 schema，也可用于验证和错误处理。
    - `render?` (`async (parameters) => any`): 异步函数，使用工具调用的参数执行并产生结果。
- `tools?` (`ToolSet`): 模型可以访问并调用的工具。
  - `Tool`
    - `description?` (`string`): 工具用途信息，包括模型何时使用以及如何使用该工具的详细说明。
    - `parameters` (`zod schema`): 描述工具参数的类型化 schema，也可用于验证和错误处理。
    - `render?` (`async (parameters) => any`): 异步函数，使用工具调用的参数执行并产生结果。
- `text?` (`(Text) => ReactNode`): 处理模型生成 token 的回调。
  - `Text`
    - `content` (`string`): 补全的完整内容。
    - `delta` (`string`): 增量内容。
    - `done` (`boolean`): 是否已完成。
- `temperature?` (`number`): 模型使用的 temperature。

### 返回值 {#returns}

可以返回任何有效的 ReactNode。

## 延伸阅读 {#ai-sdk-read-more}

- [AI SDK RSC](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/)：AI SDK RSC 的参考文档。
- [streamUI](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/stream-ui/)：AI SDK RSC 中 streamUI 函数的参考。
- [createAI](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-ai/)：AI SDK RSC 中 createAI 函数的参考。
- [createStreamableUI](/zh-doc-ai-sdk/docs/reference/ai-sdk-rsc/create-streamable-ui/)：AI SDK RSC 中 createStreamableUI 函数的参考。
