---
title: "UIMessage"
slug: "docs/reference/ai-sdk-core/ui-message"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/ui-message"
sourceHash: "bd233920453674b0956007ede6315ecbcf24382ccb02495116d12a8cd2a86b02"
---

`UIMessage` 是应用状态的单一事实来源，表示包含元数据、数据组成部分及全部上下文信息的完整消息历史。`ModelMessage` 表示传递给模型的状态或上下文，而 `UIMessage` 与其不同，包含 UI 渲染和客户端功能所需的完整应用状态。

## 类型安全 {#type-safety}

`UIMessage` 旨在提供类型安全，并接收三个泛型参数，以确保应用各处的类型正确：

1. **`METADATA`**：附加消息信息的自定义元数据类型。
2. **`DATA_PARTS`**：结构化数据组件的自定义数据组成部分类型。
3. **`TOOLS`**：用于实现类型安全的工具交互的工具定义。

## 创建自己的 UIMessage 类型 {#creating-your-own-uimessage-type}

以下示例展示如何为应用创建带有自定义类型的 UIMessage：

```typescript
import { InferUITools, ToolSet, UIMessage, tool } from 'ai';
import z from 'zod';

const metadataSchema = z.object({
  someMetadata: z.string().datetime(),
});

type MyMetadata = z.infer<typeof metadataSchema>;

const dataPartSchema = z.object({
  someDataPart: z.object({}),
  anotherDataPart: z.object({}),
});

type MyDataPart = z.infer<typeof dataPartSchema>;

const tools = {
  someTool: tool({}),
} satisfies ToolSet;

type MyTools = InferUITools<typeof tools>;

export type MyUIMessage = UIMessage<MyMetadata, MyDataPart, MyTools>;
```

## `UIMessage` 接口 {#uimessage-interface}

```typescript
interface UIMessage<
  METADATA = unknown,
  DATA_PARTS extends UIDataTypes = UIDataTypes,
  TOOLS extends UITools = UITools,
> {
  /**
   * A unique identifier for the message.
   */
  id: string;

  /**
   * The role of the message.
   */
  role: 'system' | 'user' | 'assistant';

  /**
   * The metadata of the message.
   */
  metadata?: METADATA;

  /**
   * The parts of the message. Use this for rendering the message in the UI.
   */
  parts: Array<UIMessagePart<DATA_PARTS, TOOLS>>;
}
```

## `UIMessagePart` 类型 {#uimessagepart-types}

### `TextUIPart` {#textuipart}

消息中的文本组成部分。

```typescript
type TextUIPart = {
  type: 'text';
  /**
   * The text content.
   */
  text: string;
  /**
   * The state of the text part.
   */
  state?: 'streaming' | 'done';
};
```

### `ReasoningUIPart` {#reasoninguipart}

消息中的推理组成部分。

```typescript
type ReasoningUIPart = {
  type: 'reasoning';
  /**
   * The reasoning part ID.
   */
  id?: string;
  /**
   * The reasoning text.
   */
  text: string;
  /**
   * The state of the reasoning part.
   */
  state?: 'streaming' | 'done';
  /**
   * The provider metadata.
   */
  providerMetadata?: Record<string, any>;
};
```

### `ToolUIPart` {#tooluipart}

消息中表示工具调用及其结果的工具组成部分。

类型由工具名称决定（例如，名为 `someTool` 的工具对应 `tool-someTool`）。

```typescript
type ToolUIPart<TOOLS extends UITools = UITools> = ValueOf<{
  [NAME in keyof TOOLS & string]: {
    type: `tool-${NAME}`;
    toolCallId: string;
  } & (
    | {
        state: 'input-streaming';
        input: DeepPartial<TOOLS[NAME]['input']> | undefined;
        providerExecuted?: boolean;
        output?: never;
        errorText?: never;
      }
    | {
        state: 'input-available';
        input: TOOLS[NAME]['input'];
        providerExecuted?: boolean;
        output?: never;
        errorText?: never;
      }
    | {
        state: 'approval-requested';
        input: TOOLS[NAME]['input'];
        output?: never;
        errorText?: never;
        approval: {
          id: string;
          approved?: never;
          descriptor?: unknown;
          requestReason?: string;
          reason?: never;
          isAutomatic?: boolean;
          signature?: string;
        };
      }
    | {
        state: 'approval-responded';
        input: TOOLS[NAME]['input'];
        output?: never;
        errorText?: never;
        approval: {
          id: string;
          approved: boolean;
          descriptor?: unknown;
          requestReason?: string;
          reason?: string;
          isAutomatic?: boolean;
          signature?: string;
        };
      }
    | {
        state: 'output-available';
        input: TOOLS[NAME]['input'];
        output: TOOLS[NAME]['output'];
        errorText?: never;
        providerExecuted?: boolean;
      }
    | {
        state: 'output-error';
        input: TOOLS[NAME]['input'];
        output?: never;
        errorText: string;
        providerExecuted?: boolean;
      }
  );
}>;
```

`approval.descriptor` 包含审批请求流数据块上以 `approvalDescriptor` 形式提供的可选不透明元数据。当工具组成部分从 `approval-requested` 过渡到 `approval-responded` 时，该元数据会被保留，并在后续包含审批信息的输出状态中继续保留。

### `ToolOutputErrorUIPart` {#tooloutputerroruipart}

执行失败的静态或动态工具组成部分。在渲染消息时使用 `isToolOutputErrorUIPart` 类型守卫，代码就无需直接检查工具状态的可辨识字段。

```tsx
import { isToolOutputErrorUIPart, type UIMessage } from 'ai';

function ToolError({ part }: { part: UIMessage['parts'][number] }) {
  if (!isToolOutputErrorUIPart(part)) {
    return null;
  }

  return <div role="alert">{part.errorText}</div>;
}
```

泛型 `ToolOutputErrorUIPart<TOOLS>` 类型保留了静态工具的输入类型，也包含动态工具的错误：

```typescript
type ToolOutputErrorUIPart<TOOLS extends UITools = UITools> = Extract<
  ToolUIPart<TOOLS> | DynamicToolUIPart,
  { state: 'output-error' }
>;
```

### `CustomContentUIPart` {#customcontentuipart}

消息中供应商专属的自定义内容组成部分。

```typescript
type CustomContentUIPart = {
  type: 'custom';
  /**
   * The kind of custom content, in the format `{provider}.{provider-type}`.
   */
  kind: `${string}.${string}`;
  /**
   * The provider metadata.
   */
  providerMetadata?: Record<string, any>;
};
```

### `SourceUrlUIPart` {#sourceurluipart}

消息中的 URL 来源组成部分。

```typescript
type SourceUrlUIPart = {
  type: 'source-url';
  sourceId: string;
  url: string;
  title?: string;
  providerMetadata?: Record<string, any>;
};
```

### `SourceDocumentUIPart` {#sourcedocumentuipart}

消息中的文档来源组成部分。

```typescript
type SourceDocumentUIPart = {
  type: 'source-document';
  sourceId: string;
  mediaType: string;
  title: string;
  filename?: string;
  providerMetadata?: Record<string, any>;
};
```

### `FileUIPart` {#fileuipart}

消息中的文件组成部分。

```typescript
type FileUIPart = {
  type: 'file';
  /**
   * IANA media type of the file.
   */
  mediaType: string;
  /**
   * Optional filename of the file.
   */
  filename?: string;
  /**
   * The URL of the file.
   * It can either be a URL to a hosted file or a Data URL.
   */
  url: string;
};
```

### `DataUIPart` {#datauipart}

消息中用于自定义数据类型的数据组成部分。

类型由数据组成部分的名称决定（例如，名为 `someDataPart` 的数据组成部分对应 `data-someDataPart`）。

```typescript
type DataUIPart<DATA_TYPES extends UIDataTypes> = ValueOf<{
  [NAME in keyof DATA_TYPES & string]: {
    type: `data-${NAME}`;
    id?: string;
    data: DATA_TYPES[NAME];
  };
}>;
```

### `SteeringMessageUIPart` {#steeringmessageuipart}

此组成部分是实验性的，并以 `Experimental_SteeringMessageUIPart` 名称导出。

在生成助手消息期间，通过[引导（steering）](/zh-doc-ai-sdk/docs/agents/loop-control/#steering)添加到本次运行中的用户消息。它位于接收该消息的步骤的 `step-start` 组成部分之前。

```typescript
type SteeringMessageUIPart = {
  type: 'steering-message';
  /**
   * The id of the steering message.
   */
  id: string;
  /**
   * The content of the user message.
   */
  parts: Array<TextUIPart | FileUIPart>;
};
```

### `StepStartUIPart` {#stepstartuipart}

消息中的步骤边界组成部分。

```typescript
type StepStartUIPart = {
  type: 'step-start';
};
```

## 延伸阅读 {#ai-sdk-read-more}

- [safeValidateUIMessages](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/safe-validate-ui-messages/)：safeValidateUIMessages 的 API 参考。
- [Experimental_SandboxSession](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/sandbox/)：Experimental_SandboxSession 接口的 API 参考。
- [createProviderRegistry](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/provider-registry/)：用于管理多个供应商与模型的注册表（API 参考）。
- [customProvider](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/custom-provider/)：使用其他供应商模型的自定义供应商（API 参考）。
