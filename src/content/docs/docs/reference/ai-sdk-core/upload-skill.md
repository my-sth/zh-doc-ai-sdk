---
title: "uploadSkill"
slug: "docs/reference/ai-sdk-core/upload-skill"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/upload-skill"
sourceHash: "2d7862599cd3b968b1044863c117e84b37ff6d51dc23f2382a8d8a6e2de3f95d"
---

向供应商上传一个技能（skill，即一组文件），并返回一个结果，其中的 `providerReference`（`ProviderReference` 类型）可用于后续推理调用。

```ts
import { uploadSkill } from 'ai';
import { anthropic } from '@ai-sdk/anthropic';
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
```

## 导入 {#import}

```
import { uploadSkill } from "ai"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `api` (`SkillsV4 | ProviderV4`)：用于上传的技能 API 接口。可以是 `SkillsV4` 实例（例如 `anthropic.skills()`），也可以直接是供应商实例（例如 `anthropic`），此时会自动调用 `.skills()`。
- `files` (`UploadSkillFile[]`)：组成技能的文件。每个文件必须包含相对 `path` 和 `data`。`data` 可以是字符串、`Uint8Array`，也可以是包含 `type: 'text'` 和字符串 `text` 值的对象，或是包含 `type: 'data'` 和字符串 `data` 值的对象。
- `displayTitle?` (`string`)：便于人类阅读的技能标题。
- `providerOptions?` (`ProviderOptions`)：其他供应商专属选项。

### 返回值 {#returns}

- `providerReference` (`ProviderReference`)：一个 `Record<string, string>`，将供应商名称映射到供应商专属的技能标识符。推理调用引用该技能时，传入此值。
- `displayTitle?` (`string`)：供应商返回的便于人类阅读的标题（如果支持）。
- `name?` (`string`)：供应商从上传文件推断出的技能名称。
- `description?` (`string`)：供应商从上传文件推断出的技能描述。
- `latestVersion?` (`string`)：供应商分配的最新版本标识符。
- `providerMetadata?` (`ProviderMetadata`)：上传时返回的额外供应商专属元数据。
- `warnings` (`Warning[]`)：供应商发出的警告（例如不支持的设置）。

## 延伸阅读 {#ai-sdk-read-more}

- [ToolLoopAgent](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool-loop-agent/)：ToolLoopAgent 类的 API 参考。
- [createAgentUIStream](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-agent-ui-stream/)：createAgentUIStream 工具函数的 API 参考。
- [createAgentUIStreamResponse](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/create-agent-ui-stream-response/)：createAgentUIStreamResponse 工具函数的 API 参考。
- [pipeAgentUIStreamToResponse](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/pipe-agent-ui-stream-to-response/)：pipeAgentUIStreamToResponse 工具函数的 API 参考。
