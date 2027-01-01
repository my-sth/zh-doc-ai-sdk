---
title: "终端 UI"
slug: "docs/ai-sdk-harnesses/terminal-ui"
original: "https://ai-sdk.dev/docs/ai-sdk-harnesses/terminal-ui"
sourceHash: "fe0a043c27354515744d537ac7fa68a43fe0b923e439db9572ff35f4395d5a43"
---

`@ai-sdk/tui` 可以在终端中渲染 Harness 流、工具调用、思考内容和审批提示。由于 `HarnessAgent` 的 `generate` 和 `stream` 调用需要会话，因此可以用一个轻量的 `AgentTUIAgent` 适配器包装它，在终端 UI 的整个生命周期内注入同一个会话。

## 安装 {#installation}

```bash
pnpm add @ai-sdk/tui @ai-sdk/harness @ai-sdk/harness-codex @ai-sdk/sandbox-vercel @workflow/world-local
```

## 示例 {#example}

```ts title='tui.ts'
import { HarnessAgent, type HarnessAgentSession } from '@ai-sdk/harness/agent';
import { codex } from '@ai-sdk/harness-codex';
import {
  createVercelNetworkSandboxSession,
  resumeVercelNetworkSandboxSession,
} from '@ai-sdk/sandbox-vercel';
import { runAgentTUI, type AgentTUIAgent } from '@ai-sdk/tui';
import { createWorld } from '@workflow/world-local';

const agent = new HarnessAgent({
  id: 'codex-tui',
  harness: codex,
  world: createWorld(),
  getSandboxSession: async ({ sandboxId }) => {
    try {
      return await resumeVercelNetworkSandboxSession({ sandboxId });
    } catch {
      return createVercelNetworkSandboxSession({ sandboxId });
    }
  },
});

function createTUIAgent({
  agent,
  session,
}: {
  agent: HarnessAgent<any, any, any>;
  session: HarnessAgentSession;
}): AgentTUIAgent {
  return {
    version: 'agent-v1',
    id: agent.id,
    tools: agent.tools,
    generate(request) {
      return agent.generate({
        ...request,
        session,
      } as Parameters<typeof agent.generate>[0]);
    },
    stream(request) {
      return agent.stream({
        ...request,
        session,
      } as Parameters<typeof agent.stream>[0]);
    },
  } as AgentTUIAgent;
}

const session = await agent.createSession({
  sandboxId: 'codex-tui',
});

await runAgentTUI({
  title: 'Codex',
  agent: createTUIAgent({ agent, session }),
  tools: 'auto-collapsed',
  reasoning: 'collapsed',
});
```

终端 UI 会持续运行，直到用户按下 `Esc` 或 `Ctrl+C` 退出。

由于会话由支持持久化执行的 `world` 提供支持，你可以保存 `{ sessionId: session.sessionId, sandboxId: session.sandboxId, runId: session.runId }`，并将这些 ID 传给 `agent.createSession(...)`，以便在后续一次终端运行中恢复同一个会话。

## 相关内容 {#related}

- [终端 UI](/zh-doc-ai-sdk/docs/agents/terminal-ui/)
- [runAgentTUI API 参考](/zh-doc-ai-sdk/docs/reference/ai-sdk-tui/run-agent-tui/)
- [HarnessAgent](/zh-doc-ai-sdk/docs/ai-sdk-harnesses/harness-agent/)
