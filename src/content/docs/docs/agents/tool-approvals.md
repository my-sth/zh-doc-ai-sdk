---
title: "工具审批"
slug: "docs/agents/tool-approvals"
original: "https://ai-sdk.dev/docs/agents/tool-approvals"
sourceHash: "94eed92a542a5ab39cfb751e7d3a4acf5e5f22562f6863bb571f06fcd34413b7"
---

默认情况下，当模型调用具有 `execute` 函数的工具时，工具会自动执行。在 `ToolLoopAgent` 中使用 `toolApproval`，可以在特定工具调用执行之前进行审查、批准或拒绝。

对于能修改数据、花费资金、执行代码、发送消息、访问私有数据或进行其他敏感操作的工具，`toolApproval` 很有用。

`toolApproval` 适用于由 AI SDK 执行的工具。供应商执行的工具运行在供应商一侧，不使用 AI SDK 的工具审批机制。

## 状态 {#statuses}

每条审批规则都会返回以下状态之一，可以返回字符串，也可以返回包含 `type` 字段的对象：

- `'not-applicable'`：正常执行工具，不包含审批元数据。这是默认值。
- `'approved'`：记录自动批准，然后执行工具。
- `'denied'`：记录自动拒绝并返回拒绝的工具输出。
- `'user-approval'`：发出审批请求并等待明确回复。

如果希望在自动批准及拒绝时附带原因，请使用对象形式：

```ts
toolApproval: {
  deleteFile: {
    type: 'denied',
    reason: 'Deleting files is disabled in this workspace',
  },
}
```

审批函数也可以返回 `undefined`，其行为与 `'not-applicable'` 相同。

## 要求特定工具接受审批 {#require-approval-for-a-tool}

如果每种工具都有简单的审批策略，可以使用按工具配置的映射：

```ts {13-15}
import { ToolLoopAgent, tool } from 'ai';
import { z } from 'zod';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    runCommand: tool({
      inputSchema: z.object({ command: z.string() }),
      execute: async ({ command }) => runCommand(command),
    }),
  },
  toolApproval: {
    runCommand: 'user-approval',
  },
});
```

调用 `runCommand` 时，Agent 会返回 `tool-approval-request`，而不是执行工具。

## 根据工具输入决策 {#decide-based-on-tool-input}

如果决策取决于解析后的工具输入，可以使用按工具配置的审批函数。函数接收带类型的输入，以及 `toolCallId`、`messages`、`toolContext` 和 `runtimeContext`。

```ts {17-24}
import { ToolLoopAgent, tool } from 'ai';
import { z } from 'zod';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    processPayment: tool({
      inputSchema: z.object({
        amount: z.number(),
        recipient: z.string(),
      }),
      execute: async ({ amount, recipient }) =>
        processPayment({ amount, recipient }),
    }),
  },
  toolApproval: {
    processPayment: async ({ amount }, { runtimeContext }) => {
      if (runtimeContext.role !== 'admin') {
        return { type: 'denied', reason: 'Only admins can send payments' };
      }
      return amount > 1000 ? 'user-approval' : undefined;
    },
  },
});
```

此例中，非管理员用户被自动拒绝；大额付款要求人工审批；管理员的小额付款正常执行。

## 针对所有工具使用统一策略 {#use-one-policy-for-all-tools}

若审批取决于完整工具调用、工具之间共享的状态或整个工具集合，可直接向 `toolApproval` 传入函数。这种函数称为 `GenericToolApprovalFunction`。

```ts {13-16,18-20,22-23}
const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: {
    readFile: tool({
      inputSchema: z.object({ path: z.string() }),
      execute: async ({ path }) => readFile(path),
    }),
    deleteFile: tool({
      inputSchema: z.object({ path: z.string() }),
      execute: async ({ path }) => deleteFile(path),
    }),
  },
  toolApproval: ({ toolCall }) => {
    if (toolCall.dynamic) {
      return 'user-approval';
    }

    if (toolCall.toolName === 'deleteFile') {
      return 'user-approval';
    }

    return undefined;
  },
});
```

通用函数接收：

- `toolCall`：完整工具调用，包含 `toolName`、`toolCallId`、`input`，以及工具是否为动态工具的信息。
- `tools`：模型可用的全部工具。
- `toolsContext`：所有工具的上下文。
- `messages`：产生本次工具调用的步骤发送给模型的消息。
- `runtimeContext`：本次调用的共享运行时上下文。

## 按请求配置审批 {#configure-approval-per-request}

由于 `toolApproval` 是 Agent 的配置项，也可以从 `prepareCall` 中返回它。当审批策略取决于调用选项、租户策略或用户权限时，这很有用。

```ts {7-17}
import { ToolLoopAgent, tool } from 'ai';
import { z } from 'zod';

const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  callOptionsSchema: z.object({
    canRunCommands: z.boolean(),
  }),
  prepareCall: ({ options, ...settings }) => ({
    ...settings,
    toolApproval: {
      runCommand: options.canRunCommands
        ? 'user-approval'
        : { type: 'denied', reason: 'Command access is disabled' },
    },
  }),
  tools: {
    runCommand: tool({
      inputSchema: z.object({ command: z.string() }),
      execute: async ({ command }) => runCommand(command),
    }),
  },
});
```

## 处理人工审批 {#handle-manual-approvals}

人工审批需要两次调用：

1. 传入 `toolApproval`，调用 `agent.generate()` 或 `agent.stream()`。
2. 从结果或 UI 流读取 `tool-approval-request`。
3. 向用户或审批系统请求决策。
4. 将 `tool-approval-response` 添加到消息中。
5. 使用更新后的消息再次调用 Agent。

```ts {5-6,10-18,21-24,26}
import { type ModelMessage, type ToolApprovalResponse } from 'ai';

const messages: ModelMessage[] = [{ role: 'user', content: 'Delete temp.txt' }];

const result = await agent.generate({ messages });
messages.push(...result.responseMessages);

const approvalResponses: ToolApprovalResponse[] = [];

for (const part of result.content) {
  if (part.type === 'tool-approval-request' && !part.isAutomatic) {
    approvalResponses.push({
      type: 'tool-approval-response',
      approvalId: part.approvalId,
      approved: true,
      reason: 'User confirmed the file can be deleted',
    });
  }
}

messages.push({
  role: 'tool',
  content: approvalResponses,
});

const finalResult = await agent.generate({ messages });
```

如果获得批准，工具会在第二次调用时执行；如果被拒绝，模型收到拒绝信息，可以在没有工具结果的情况下继续回复。

工具执行被拒绝时，可以考虑添加类似“工具执行未获批准时，不要重试”的指令，避免同一操作反复请求审批。

## 与 useChat 一起使用 {#use-with-usechat}

将 Agent 输出流式传输到聊天 UI 时，审批请求表现为 `state: 'approval-requested'` 的工具消息部分。使用 `addToolApprovalResponse` 回复：

```tsx {7-9,17-40}
'use client';

import { useChat } from '@ai-sdk/react';
import { lastAssistantMessageIsCompleteWithApprovalResponses } from 'ai';

export default function Chat() {
  const { messages, addToolApprovalResponse } = useChat({
    sendAutomaticallyWhen: lastAssistantMessageIsCompleteWithApprovalResponses,
  });

  return messages.map(message =>
    message.parts.map(part => {
      if (part.type !== 'tool-runCommand') {
        return null;
      }

      if (part.state === 'approval-requested' && !part.approval.isAutomatic) {
        return (
          <div key={part.toolCallId}>
            {part.approval.requestReason && (
              <p>{part.approval.requestReason}</p>
            )}
            <button
              onClick={() =>
                addToolApprovalResponse({
                  id: part.approval.id,
                  approved: true,
                })
              }
            >
              Approve
            </button>
            <button
              onClick={() =>
                addToolApprovalResponse({
                  id: part.approval.id,
                  approved: false,
                })
              }
            >
              Deny
            </button>
          </div>
        );
      }
    }),
  );
}
```

仅针对人工审批调用 `addToolApprovalResponse`。自动批准和拒绝已经在流中包含审批状态。

如果人工审批状态包含原因，可通过 `part.approval.requestReason` 访问。通过 `addToolApprovalResponse` 提供的原因会另外存放在 `part.approval.reason` 中。

### Schema 转换与持久化审批 {#schema-transforms-and-persisted-approvals}

当原始 Schema 输入与提交给审批者的输入不同，审批请求会在 `inputSchemaInput` 中保留原始输入。持久化 `responseMessages` 或 UI 消息时请保留此字段；UI 消息转换函数会自动保留它。

恢复执行时，SDK 重建转换后的输入并检查它是否与已批准的输入一致。SDK 绝不会用不同的值替换已批准输入。如果旧版历史记录或经过投影的历史记录省略原始输入，且重新验证失败或会改变已批准的值，就会以无效工具输入拒绝。

原始输入会被纳入持久化消息和 UI 审批流，包括被 Schema 转换移除的字段。通过转换移除字段并不意味着它从审批元数据中被隐去。

## 安全注意事项 {#security-considerations}

### 信任模型 {#trust-model}

在标准 `useChat` 模式中，服务端根据每一轮客户端发送的消息重建对话。服务端不会在请求之间持久化对话状态。这意味着消息历史是由客户端控制的输入。

执行之前会重新验证从历史中重建的工具审批：根据工具 Schema 检查输入，并重新评估审批策略。然而，如果没有额外保护，客户端能够伪造外观有效、且输入符合 Schema 的审批，从而绕过人工审批环节。

重新验证期间，`toolCall.toolMetadata` 和 `toolCall.dynamic` 从当前服务端工具定义取得。已弃用的 `toolCall.title` 字段也从该定义恢复。即便客户端提供了具有有效签名的已批准回复，只要服务端策略拒绝，就不会执行。

若工具执行敏感操作（修改数据、花费资金、调用外部 API、访问私有资源），请使用 `experimental_toolApprovalSecret`，以密码学方式将审批与签发审批的服务端绑定。

### 使用 experimental_toolApprovalSecret 签署审批 {#signing-approvals-with-experimental_toolapprovalsecret}

提供密钥后，服务端会在签发审批请求时对其进行 HMAC 签名（自动拒绝的情况除外），并在重放审批时验证签名。伪造或篡改的审批会在工具执行之前被拒绝。在 `ToolLoopAgent` 上配置密钥（或者直接传给 `generateText` 或 `streamText`）。

```ts {6}
const agent = new ToolLoopAgent({
  model: "anthropic/claude-sonnet-5.5",
  tools: { deleteFile, runQuery },
  toolApproval: { deleteFile: 'user-approval', runQuery: 'user-approval' },
  experimental_toolApprovalSecret: process.env.TOOL_APPROVAL_SECRET,
});

const result = await agent.generate({
  messages,
});
```

签名将审批绑定到精确的工具名称、工具调用 ID 和输入参数。签名之后修改其中任一项，都将使审批失效。

**配置密钥：**

1. 生成高熵随机字符串（至少 32 字节）：

   ```bash
   openssl rand -base64 32
   ```

2. 将其存为所有服务端实例均可访问的环境变量：

   ```
   TOOL_APPROVAL_SECRET=your-generated-secret-here
   ```

3. 通过 `experimental_toolApprovalSecret` 传给 `ToolLoopAgent`、`generateText` 或 `streamText`。

每个可能处理请求的 Serverless 实例都需要相同的密钥，因为一个实例签署审批后，下一轮可能由另一个实例验证。

**配置后的行为：**

- 没有有效签名的审批请求会被拒绝（默认拒绝）。
- 不为审批策略自动拒绝的工具调用签署审批请求，因此客户端无法将被拒绝的工具调用作为已批准调用发送回来。
- 未配置密钥时：审批沿用之前的行为（向后兼容）。
- 密钥绝不会发送给客户端，也不会包含在流中。

`WorkflowAgent` 同样支持 `experimental_toolApprovalSecret`。它在写入持久审批请求之前，在工作流步骤中签名。请传入环境变量引用，例如 `{ environmentVariable: 'TOOL_APPROVAL_SECRET' }`，使原始密钥只在签名与验证步骤内部被读取。只有签名会持久化并发给客户端。

## 恢复执行时的持久化及崩溃恢复 {#persistence-and-crash-recovery-in-continuations}

用户批准工具调用后恢复 Agent 会话时，SDK 会在首个模型步骤开始前立即执行获批准的工具。

在 AI SDK 7.0 中，`step.response.messages` 仅包含该模型步骤生成的响应消息。步骤开始之前执行的工具结果属于恢复步骤的输入，可通过以下位置访问：

- `result.responseMessages`（以及 `onEnd({ responseMessages })`）。
- `onStepStart({ messages })`。
- `onToolExecutionEnd` 事件。

### 推荐的检查点边界 {#recommended-checkpoint-boundary}

获批准的工具可能刚好在运行被取消时完成。此时 SDK 可能在 `prepareStep` 或 `onStepStart` 执行前停止。应在 `onToolExecutionEnd` 中记录每个已完成的结果，以会话及 `toolCallId` 为键。如果取消或崩溃导致审批没有对应结果，请先与外部服务核对执行情况，再考虑重试。

模型步骤开始时，也应在 `onStepStart` 中保存完整的消息历史。

```typescript
const result = await generateText({
  model,
  messages,
  tools,
  onStepStart: async ({ messages }) => {
    // Checkpointing here captures pre-step approved tool results immediately
    // before the model generates follow-up steps or subsequent tools run.
    await db.saveConversation(conversationId, messages);
  },
  onStepEnd: async step => {
    // Step response messages contain only messages produced during this step.
    await db.appendMessages(conversationId, step.response.messages);
  },
});
```

仅在 `onStepEnd` 中将 `step.response.messages` 记录为检查点存在风险：如果第 0 步中的后续工具在执行到 `onStepEnd` 前导致进程崩溃，步骤开始前已批准工具的结果可能丢失。

`onStepStart` 和 `onStepEnd` 抛出的错误会被静默捕获，因此保存失败不会停止运行。如果必须在记录检查点后才能继续运行，请改为在 `prepareStep` 中保存 `messages`。SDK 会在各步骤的模型调用前等待它完成，其 `messages` 包含已批准的工具结果，且在此处抛出错误会在模型调用前停止运行。保存操作应为幂等操作，因为同一步骤可能多次运行 `prepareStep`；调用完成后还应追加 `result.finalStep.response.messages`，因为最后一步之后不会再运行 `prepareStep`。届时已批准工具早已执行，如果保存失败，应将其结果视为未知，具体见下文。

### 分布式安全与幂等性 {#distributed-safety-and-idempotency}

进程内生命周期回调，以及诸如 [`WorkflowAgent`](/zh-doc-ai-sdk/docs/agents/workflow-agent/) 这样自动记录步骤检查点的持久执行引擎，都无法防止以下情况发生重复外部写入：进程在外部服务处理请求**之后**、工具完成情况被持久记录**之前**终止（例如 `SIGKILL` 或硬件故障）。

对于存在外部副作用的操作，请向外部支付、数据库或邮件服务传递幂等键。使用 `toolCallId`（传入 `execute`）可对崩溃后同一工具调用的重放进行去重，而基于业务操作派生的键（例如 `refund:<ticketId>`）既能覆盖崩溃重放，也能覆盖模型在超时后重试时发起的新工具调用。

如果持久化历史以 `approved` 回复结束，却没有相同 `toolCallId` 对应的 `tool-result`（例如进程在工具运行时停止），应视为结果未知，而非尚未执行的调用：外部写入可能已经发生。再次执行前请检查外部系统，或利用幂等键。

## 相关 API {#related-apis}

- 可以将 `toolApproval` 与 `ToolLoopAgent`、`generateText`、`streamText` 一起使用。
- 使用[基于策略的工具审批](/zh-doc-ai-sdk/docs/agents/policy-tool-approvals/)（`@ai-sdk/policy-opa`）以代码形式编写审批规则。
- [`WorkflowAgent`](/zh-doc-ai-sdk/docs/agents/workflow-agent/) 支持 `toolApproval` 和 `needsApproval`。审批会暂停并恢复持久工作流执行。
- 子 Agent 的工具不能使用 `toolApproval`，见[子 Agent](/zh-doc-ai-sdk/docs/agents/subagents/#no-tool-approvals-in-subagents)。
- Chat SDK 的 `createChatTools` 将其写入工具和 `getUser` 标为需要审批。`toolApproval` 规则可覆盖这些默认值；见[聊天平台](/zh-doc-ai-sdk/docs/agents/chat-platforms/#give-the-agent-chat-tools)。
