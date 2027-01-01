---
title: "技能上传"
slug: "docs/ai-sdk-core/skill-uploads"
original: "https://ai-sdk.dev/docs/ai-sdk-core/skill-uploads"
sourceHash: "b11af0ccb05dadf069797e59674a137329c5a38da9b81ecc19ff39d59cef1d4c"
---

AI SDK 提供了 [`uploadSkill`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/upload-skill/) 函数，用于向供应商上传自定义技能，并返回可传入后续推理调用的 `ProviderReference`。

**技能（skill）** 是一组文件的集合（例如使用 `SKILL.md` 描述技能的行为），供应商可以在沙箱容器等环境中加载它。

在 AI SDK 中，上传的技能由 `ProviderReference` 标识，它是一个将供应商名称映射到供应商专属标识符的 `Record<string, string>`。其他供应商专属资源（例如上传的媒体文件）也使用同样的概念。

```ts
import { uploadSkill, generateText } from 'ai';
import {
  anthropic,
  type AnthropicLanguageModelOptions,
} from '@ai-sdk/anthropic';
import { readFileSync } from 'fs';

const { providerReference } = await uploadSkill({
  api: anthropic.skills(),
  files: [
    {
      path: 'my-skill/SKILL.md',
      data: readFileSync('./SKILL.md'),
    },
  ],
  displayTitle: 'My Skill',
});

const { text } = await generateText({
  model: anthropic('claude-sonnet-4-6'),
  tools: {
    code_execution: anthropic.tools.codeExecution_20260120(),
  },
  prompt: 'Use the skill to complete the task.',
  providerOptions: {
    anthropic: {
      container: {
        skills: [{ type: 'custom', providerReference }],
      },
    } satisfies AnthropicLanguageModelOptions,
  },
});
```

作为简写，你可以直接将供应商实例传给 `api`，而不必显式调用 `.skills()`。SDK 会自动为你调用 `.skills()`：

```ts {2}
const { providerReference } = await uploadSkill({
  api: anthropic, // shorthand for anthropic.skills()
  files: [{ path: 'my-skill/SKILL.md', data: readFileSync('./SKILL.md') }],
  displayTitle: 'My Skill',
});
```

## 技能文件 {#skill-files}

技能由一个或多个文件组成，每个文件都包含相对路径 `path` 和数据 `data`。

文件内容可以通过 `Uint8Array`（例如来自 `fs.readFileSync`）或 Base64 编码的字符串提供。也可以将 `data` 指定为带类型标记的对象，使用 `type: 'text'` 或 `type: 'data'` 明确指定内容格式：

```ts
const { providerReference } = await uploadSkill({
  api: openai.skills(),
  files: [
    {
      path: 'my-skill/SKILL.md',
      data: readFileSync('./SKILL.md'), // Uint8Array
    },
    {
      path: 'my-skill/helper.py',
      data: readFileSync('./helper.py'),
    },
    {
      path: 'my-skill/data.json',
      data: {
        type: 'data',
        data: Buffer.from(JSON.stringify({ foo: 'bar' })).toString('base64'),
      },
    },
    {
      path: 'my-skill/README.txt',
      data: {
        type: 'text',
        text: 'This is a skill for demonstrating skill uploads.',
      },
    },
  ],
});
```

## 上传结果 {#upload-result}

`uploadSkill` 返回一个包含以下字段的 `UploadSkillResult`：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `providerReference` | `ProviderReference` | 将供应商名称映射到供应商专属技能 ID |
| `displayTitle` | `string?` | 便于人阅读的标题（支持且已提供时） |
| `name` | `string?` | 供应商根据技能文件推断出的名称 |
| `description` | `string?` | 供应商根据技能文件推断出的描述 |
| `latestVersion` | `string?` | 供应商分配的最新版本标识符 |
| `providerMetadata` | `object?` | 其他供应商专属元数据（例如时间戳） |
| `warnings` | `Warning[]` | 不受支持的选项所产生的警告（例如 OpenAI 的 `displayTitle`） |

## 供应商引用 {#provider-references}

`ProviderReference` 是一个 `Record<string, string>`，用于将供应商名称映射到供应商专属技能标识符：

```ts
// Example ProviderReference
{
  anthropic: 'skill_abc123',
}
```

在推理期间引用技能时，传入 `providerReference`。每个供应商从引用中查找自己的技能 ID。如果没有当前供应商对应的条目，就会抛出错误。

## 多供应商用法 {#multi-provider-usage}

如果想在多个供应商之间使用同一个技能，请分别上传该技能并合并引用：

```ts
const [openaiUpload, anthropicUpload] = await Promise.all([
  uploadSkill({
    api: openai.skills(),
    files: [{ path: 'my-skill/SKILL.md', data: skillSource }],
  }),
  uploadSkill({
    api: anthropic.skills(),
    files: [{ path: 'my-skill/SKILL.md', data: skillSource }],
    displayTitle: 'My Skill',
  }),
]);

const mergedReference = {
  ...openaiUpload.providerReference,
  ...anthropicUpload.providerReference,
};

// mergedReference: { openai: 'sk_...', anthropic: 'sk_...' }
```

无论推理请求由哪个供应商处理，都可以使用合并后的引用。每个供应商都会找到自己的技能 ID。

## 在推理调用中使用技能 {#using-skills-in-inference-calls}

如何附加技能取决于供应商。`generateText`、`streamText` 或 `ToolLoopAgent` 可以使用相同的 `tools` 和 `providerOptions`。

### Anthropic {#anthropic}

在 `providerOptions` 中的 `container.skills` 内传入 `providerReference`。要在多次智能体调用中复用已上传的技能，可以直接在智能体上配置一次：

```ts
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model: anthropic('claude-sonnet-4-6'),
  tools: {
    code_execution: anthropic.tools.codeExecution_20260120(),
  },
  providerOptions: {
    anthropic: {
      container: {
        skills: [{ type: 'custom', providerReference }],
      },
    } satisfies AnthropicLanguageModelOptions,
  },
});

const { text } = await agent.generate({
  prompt: 'Use the skill to review my draft.',
});
```

如果需要流式输出响应，则改用 `await agent.stream({ prompt })`，再遍历结果中的 `textStream`。

### OpenAI {#openai}

在 `shell` 工具的 `environment.skills` 数组中传入 `providerReference`：

```ts
await generateText({
  model: openai.responses('gpt-6-astra'),
  tools: {
    shell: openai.tools.shell({
      environment: {
        type: 'containerAuto',
        skills: [{ type: 'skillReference', providerReference }],
      },
    }),
  },
  prompt: '...',
});
```

## 支持的供应商 {#supported-providers}

以下供应商支持 `skills()` 和技能上传：

| 供应商 | 工厂方法 |
| --- | --- |
| Anthropic | `anthropic.skills()` |
| OpenAI | `openai.skills()` |

## 延伸阅读 {#ai-sdk-read-more}

- [供应商与模型管理](/zh-doc-ai-sdk/docs/ai-sdk-core/provider-management/)：学习如何使用多个供应商与模型。
- [错误处理](/zh-doc-ai-sdk/docs/ai-sdk-core/error-handling/)：学习如何在 AI SDK Core 中处理错误。
- [测试](/zh-doc-ai-sdk/docs/ai-sdk-core/testing/)：学习如何使用 AI SDK Core 的模拟供应商进行测试。
- [遥测](/zh-doc-ai-sdk/docs/ai-sdk-core/telemetry/)：在 AI SDK Core 中使用 OpenTelemetry。
