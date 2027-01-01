---
title: "技能"
slug: "docs/ai-sdk-harnesses/skills"
original: "https://ai-sdk.dev/docs/ai-sdk-harnesses/skills"
sourceHash: "fea6e37891a5b77fcef71e6cc96630ce315be6c841541f33c9e944aede84cef9"
---

[技能（Skills）](https://agentskills.io/) 是可复用的指令集合，可用于项目约定、工作流指南、特定领域的操作规程，或任何其他应当能够被底层 Harness 运行时发现的指令。你可以为 `HarnessAgent` 配置技能，也可以使用 `prepareCall` 在不同轮次之间替换技能。

## 定义技能 {#define-skills}

通过 `skills` 配置将技能传给 `HarnessAgent`：

```ts
import { HarnessAgent } from '@ai-sdk/harness/agent';
import { claudeCode } from '@ai-sdk/harness-claude-code';
import {
  createVercelNetworkSandboxSession,
  resumeVercelNetworkSandboxSession,
} from '@ai-sdk/sandbox-vercel';
import { createWorld } from '@workflow/world-local';

const agent = new HarnessAgent({
  id: 'refactor-assistant',
  harness: claudeCode,
  world: createWorld(),
  getSandboxSession: async ({ sandboxId }) => {
    try {
      return await resumeVercelNetworkSandboxSession({ sandboxId });
    } catch {
      return createVercelNetworkSandboxSession({ sandboxId });
    }
  },
  skills: [
    {
      name: 'careful-refactors',
      description: 'Make small, low-risk code changes.',
      content:
        'Prefer minimal diffs. Preserve public APIs. Before editing, read references/checklist.md and follow it.',
      files: [
        {
          path: 'references/checklist.md',
          content:
            '# Refactor checklist\n\n- Identify the smallest useful change.\n- Preserve public APIs.\n- Run the narrowest relevant test.',
        },
      ],
    },
  ],
});
```

每个技能包含：

- `name`：技能的稳定标识符。
- `description`：面向模型的简短说明。
- `content`：完整的指令内容。
- `files`：随技能一同打包的可选附加文本文件。

附加文件使用相对于技能目录的 POSIX 路径，例如 `reference.md`、`references/codes.md` 或 `templates/config.json`。当 Agent 应当读取这些文件时，在 `content` 中引用相应路径。

## 何时使用技能 {#when-to-use-skills}

对于需要按需使用的可复用指令，应使用技能，而不是像普通的 `instructions` 一样始终将其加载到 Agent 的上下文中。

使用 `instructions` 描述 Agent 的整体行为以及当前会话的优先事项。

可以使用 `callOptionsSchema` 和 `prepareCall` 在不同轮次之间修改技能。详情请参见[在轮次之间更改设置](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-agent/#change-settings-between-turns)。

## 相关内容 {#related}

- [HarnessAgent](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-agent/)
- [Harness 工具](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/tools/)
- [Harness 适配器](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-adapters/)
