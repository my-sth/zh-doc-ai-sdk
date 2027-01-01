---
title: "ModelMessage"
slug: "docs/reference/ai-sdk-core/model-message"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/model-message"
sourceHash: "587472d05f1c539a32841bd14a2de9b8f5a7368fc1cae5c1069748ee7e78d0c0"
---

`ModelMessage` 表示 AI SDK Core 函数使用的基本消息结构，涵盖可用于任意 AI SDK Core 函数的 `messages` 字段的各种消息类型。

可以通过 `modelMessageSchema` 导出项访问 `ModelMessage` 的 Zod Schema。

## `ModelMessage` 类型 {#modelmessage-types}

### `SystemModelMessage` {#systemmodelmessage}

系统消息，可以包含系统信息。

```typescript
type SystemModelMessage = {
  role: 'system';
  content: string;
};
```

可以通过 `systemModelMessageSchema` 导出项访问 `SystemModelMessage` 的 Zod Schema。

对于系统指令，应使用顶层 `instructions` 属性，而不是系统消息。默认情况下，AI SDK 函数会拒绝 `prompt` 或 `messages` 中的系统消息，除非将 `allowSystemInMessages` 设置为 `true`。如果用户能够注入系统消息，选择启用此功能就可能带来提示词注入风险。

### `UserModelMessage` {#usermodelmessage}

用户消息，可以包含文本，也可以包含文本、图像和文件的组合。

```typescript
type UserModelMessage = {
  role: 'user';
  content: UserContent;
};

type UserContent = string | Array<TextPart | ImagePart | FilePart>;
```

可以通过 `userModelMessageSchema` 导出项访问 `UserModelMessage` 的 Zod Schema。

### `AssistantModelMessage` {#assistantmodelmessage}

助手消息，可以包含文本、工具调用或两者的组合。

```typescript
type AssistantModelMessage = {
  role: 'assistant';
  content: AssistantContent;
};

type AssistantContent = string | Array<TextPart | CustomPart | ToolCallPart>;
```

可以通过 `assistantModelMessageSchema` 导出项访问 `AssistantModelMessage` 的 Zod Schema。

### `ToolModelMessage` {#toolmodelmessage}

工具消息，包含一次或多次工具调用的结果。

```typescript
type ToolModelMessage = {
  role: 'tool';
  content: ToolContent;
};

type ToolContent = Array<ToolResultPart>;
```

可以通过 `toolModelMessageSchema` 导出项访问 `ToolModelMessage` 的 Zod Schema。

## `ModelMessage` 的组成部分 {#modelmessage-parts}

### `TextPart` {#textpart}

表示提示词中的文本内容部分。它包含一个文本字符串。

```typescript
export interface TextPart {
  type: 'text';
  /**
   * The text content.
   */
  text: string;
}
```

### `ImagePart`（已弃用） {#imagepart-deprecated}

`ImagePart` 已弃用。请改用设置了 `mediaType: 'image'`（或更具体的 `image/*` 子类型）的 [`FilePart`](#filepart)。

表示用户消息中的图像部分。

```typescript
/**
 * @deprecated Use `FilePart` with `mediaType: 'image'` instead.
 */
export interface ImagePart {
  type: 'image';

  /**
   * Image data. Can either be:
   * - data: a base64-encoded string, a Uint8Array, an ArrayBuffer, or a Buffer
   * - URL: a URL that points to the image
   * - ProviderReference: a provider reference from `uploadFile`
   */
  image: DataContent | URL | ProviderReference;

  /**
   * Optional IANA media type of the image.
   * We recommend leaving this out as it will be detected automatically.
   */
  mediaType?: string;
}
```

### `FilePart` {#filepart}

表示用户消息中的文件部分。

```typescript
export interface FilePart {
  type: 'file';

  /**
   * File data. Use the tagged `FileData` shape.
   * Bare `DataContent`, `URL`, and `ProviderReference` shorthands are also supported.
   */
  data: FileData | DataContent | URL | ProviderReference;

  /**
   * Optional filename of the file.
   */
  filename?: string;

  /**
   * Either a full IANA media type (`type/subtype`, e.g. `image/png`) or just
   * the top-level IANA segment (e.g. `image`, `audio`, `video`, `text`).
   */
  mediaType: string;
}

export type FileData =
  // Raw bytes as a base64 string, Uint8Array, ArrayBuffer, or Buffer.
  | { type: 'data'; data: DataContent }
  // A URL that points to the file.
  | { type: 'url'; url: URL }
  // A provider reference from `uploadFile`.
  | { type: 'reference'; reference: ProviderReference }
  // Inline text content.
  | { type: 'text'; text: string };
```

### `CustomPart` {#custompart}

表示供应商特定的自定义内容部分。`kind` 字段通过 `{provider}.{provider-type}` 格式标识内容类型。

```typescript
export interface CustomPart {
  type: 'custom';

  /**
   * The kind of custom content, in the format `{provider}.{provider-type}`.
   */
  kind: `${string}.${string}`;

  /**
   * Additional provider-specific metadata.
   */
  providerOptions?: ProviderOptions;
}
```

### `ToolCallPart` {#toolcallpart}

表示提示词中的工具调用内容部分，通常由 AI 模型生成。

```typescript
export interface ToolCallPart {
  type: 'tool-call';

  /**
   * ID of the tool call. This ID is used to match the tool call with the tool result.
   */
  toolCallId: string;

  /**
   * Name of the tool that is being called.
   */
  toolName: string;

  /**
   * Arguments of the tool call. This is a JSON-serializable object that matches the tool's input schema.
   */
  args: unknown;
}
```

### `ToolResultPart` {#toolresultpart}

表示工具消息中的工具调用结果。

```typescript
export interface ToolResultPart {
  type: 'tool-result';

  /**
   * ID of the tool call that this result is associated with.
   */
  toolCallId: string;

  /**
   * Name of the tool that generated this result.
   */
  toolName: string;

  /**
   * Result of the tool call. This is a JSON-serializable object.
   */
  output: ToolResultOutput;

  /**
  Additional provider-specific metadata. They are passed through
  to the provider from the AI SDK and enable provider-specific
  functionality that can be fully encapsulated in the provider.
  */
  providerOptions?: ProviderOptions;
}
```

### `ToolResultOutput` {#toolresultoutput}

```ts
/**
 * Output of a tool result.
 */
export type ToolResultOutput =
  | {
      /**
       * Text tool output that should be directly sent to the API.
       */
      type: 'text';
      value: string;

      /**
       * Provider-specific options.
       */
      providerOptions?: ProviderOptions;
    }
  | {
      type: 'json';
      value: JSONValue;

      /**
       * Provider-specific options.
       */
      providerOptions?: ProviderOptions;
    }
  | {
      /**
       * Type when the user has denied the execution of the tool call.
       */
      type: 'execution-denied';

      /**
       * Optional reason for the execution denial.
       */
      reason?: string;

      /**
       * Provider-specific options.
       */
      providerOptions?: ProviderOptions;
    }
  | {
      type: 'error-text';
      value: string;

      /**
       * Provider-specific options.
       */
      providerOptions?: ProviderOptions;
    }
  | {
      type: 'error-json';
      value: JSONValue;

      /**
       * Provider-specific options.
       */
      providerOptions?: ProviderOptions;
    }
  | {
      type: 'content';
      value: Array<
        | {
            type: 'text';

            /**
Text content.
*/
            text: string;

            /**
             * Provider-specific options.
             */
            providerOptions?: ProviderOptions;
          }
        | {
            /**
             * @deprecated Use image-data or file-data instead.
             */
            type: 'media';
            data: string;
            mediaType: string;
          }
        | {
            type: 'file-data';

            /**
Base-64 encoded media data.
*/
            data: string;

            /**
IANA media type.
@see https://www.iana.org/assignments/media-types/media-types.xhtml
*/
            mediaType: string;

            /**
             * Optional filename of the file.
             */
            filename?: string;

            /**
             * Provider-specific options.
             */
            providerOptions?: ProviderOptions;
          }
        | {
            type: 'file-url';

            /**
             * URL of the file.
             */
            url: string;

            /**
             * IANA media type of the file.
             * Used by providers to determine how to handle the file (e.g. image vs document).
             * Optional; if omitted, the SDK will attempt to infer it from the URL file extension.
             */
            mediaType?: string;

            /**
             * Provider-specific options.
             */
            providerOptions?: ProviderOptions;
          }
        | {
            /**
             * @deprecated Use file-reference instead.
             */
            type: 'file-id';

            /**
             * ID of the file.
             *
             * If you use multiple providers, you need to
             * specify the provider specific ids using
             * the Record option. The key is the provider
             * name, e.g. 'openai' or 'anthropic'.
             */
            fileId: string | Record<string, string>;

            /**
             * Provider-specific options.
             */
            providerOptions?: ProviderOptions;
          }
        | {
            type: 'file-reference';

            /**
             * Provider-specific references for the file.
             * The key is the provider name, e.g. 'openai' or 'anthropic'.
             */
            providerReference: ProviderReference;

            /**
             * Provider-specific options.
             */
            providerOptions?: ProviderOptions;
          }
        | {
            /**
             * @deprecated Use file-data instead.
             * Images that are referenced using base64 encoded data.
             */
            type: 'image-data';

            /**
Base-64 encoded image data.
*/
            data: string;

            /**
IANA media type.
@see https://www.iana.org/assignments/media-types/media-types.xhtml
*/
            mediaType: string;

            /**
             * Provider-specific options.
             */
            providerOptions?: ProviderOptions;
          }
        | {
            /**
             * @deprecated Use file-url instead.
             * Images that are referenced using a URL.
             */
            type: 'image-url';

            /**
             * URL of the image.
             */
            url: string;

            /**
             * Provider-specific options.
             */
            providerOptions?: ProviderOptions;
          }
        | {
            /**
             * @deprecated Use file-reference instead.
             * Images that are referenced using a provider file id.
             */
            type: 'image-file-id';

            /**
             * Image that is referenced using a provider file id.
             *
             * If you use multiple providers, you need to
             * specify the provider specific ids using
             * the Record option. The key is the provider
             * name, e.g. 'openai' or 'anthropic'.
             */
            fileId: string | Record<string, string>;

            /**
             * Provider-specific options.
             */
            providerOptions?: ProviderOptions;
          }
        | {
            /**
             * @deprecated Use file-reference instead.
             * Images that are referenced using a provider reference.
             */
            type: 'image-file-reference';

            /**
             * Provider-specific references for the image file.
             * The key is the provider name, e.g. 'openai' or 'anthropic'.
             */
            providerReference: ProviderReference;

            /**
             * Provider-specific options.
             */
            providerOptions?: ProviderOptions;
          }
        | {
            /**
             * Custom content part. This can be used to implement
             * provider-specific content parts.
             */
            type: 'custom';

            /**
             * Provider-specific options.
             */
            providerOptions?: ProviderOptions;
          }
      >;
    };
```

## 延伸阅读 {#ai-sdk-read-more}

- [validateUIMessages](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/validate-ui-messages/)：validateUIMessages 的 API 参考。
- [safeValidateUIMessages](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/safe-validate-ui-messages/)：safeValidateUIMessages 的 API 参考。
- [Experimental_SandboxSession](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/sandbox/)：Experimental_SandboxSession 接口的 API 参考。
- [createProviderRegistry](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/provider-registry/)：用于管理多个供应商及模型的注册表（API 参考）。
