---
title: "基于策略的工具审批"
slug: "docs/agents/policy-tool-approvals"
original: "https://ai-sdk.dev/docs/agents/policy-tool-approvals"
sourceHash: "c79ea9b86645fa9b2061aa8804cea385cf5a1260d7f0ab402078c8b2c9c72763"
---

[工具审批](/zh-doc-ai-sdk/docs/agents/tool-approvals/)允许你通过 Agent 配置中的函数批准或拒绝工具调用。`@ai-sdk/policy-opa` 将这些规则从代码中抽离，迁移到以 `.rego` 编写的 [Open Policy Agent](https://www.openpolicyagent.org/)（OPA）策略。

当你希望授权规则具有以下特性时，可以使用它：

- 编写为独立、可审查的产物，而不是藏在 Agent 配置中的函数。
- 可以脱离 SDK，在 CI 中通过 `opa test` 测试。
- 无需部署代码就能编辑（策略由正在运行的 OPA 实例提供时）。

整个包完全构建在公开的 `toolApproval` 回调之上。通信协议没有变化：仍然沿用内置审批的 `tool-approval-request` / `tool-approval-response` 流程。

## 可以执行哪些策略 {#what-you-can-enforce}

OPA 是一个通用策略引擎。只要能以代码表达针对结构化输入的规则，就能在工具边界执行这项规则。常见类别：

- 安全与访问：作用域、角色、权限、租户隔离，以及工具、主机、路径的允许列表。
- 业务规则：谁可以在什么条件下对哪些资源执行什么操作（例如超过阈值的付款需要审批）。
- 成本与用量：对超出预算、token 上限或用户配额的调用拒绝或要求审批。
- 合规与变更控制：要求破坏性或受监管操作符合审批人、环境或时间窗口的要求。

决策不局限于当前调用的参数。策略的 `input` 还携带 `messages`，即产生此次调用的步骤所发送给模型的对话，包括先前步骤的工具调用及结果。规则可以考虑已经发生的事情：之前调用过哪些工具、到目前为止的动作顺序，或整个对话中的累计值。例如：

- 一次运行已经执行 N 次写入后，要求审批。
- 拒绝同一对话中的第二次不可逆操作（如推送或删除）。
- 跟踪跨步骤累计支出或 token 用量，达到上限时停止。

在 `generateText`、`streamText` 和 `ToolLoopAgent` 中，模型在同一响应中返回多个工具调用时，这些规则也适用。见[同一响应中的多个工具调用](#several-tool-calls-in-one-response)。

针对 `messages` 的规则只能看到实际发送给模型的内容。当 `prepareStep` 替换某个步骤的消息时，例如为了缩短长对话，已经不在消息中的工具调用不会被计入。此时，应在自己的存储中维护必须对整个对话生效的限制，并将状态传给策略，例如通过 `runtimeContext`。

### 最适合确定性检查 {#best-fit-deterministic-checks}

当决策可通过结构化字段确定并验证时，策略执行效果最好，无论字段来自当前调用还是 `messages` 中的历史记录。策略提取一个值并比较，因此每次都会得到相同答案。

- 很适合：作用域、权限、数值阈值、允许列表、时间窗口，以及考虑历史的计数、顺序、累计值等检查。
- 不太适合：基于内容或语义的过滤，例如“不使用不当语言”或“屏蔽有害内容”。这些只能尽力而为，难以验证且容易被绕过。应使用专门的审核或分类步骤，策略则负责外围的确定性检查。

经验法则：如果可以在 `input` 对象中指明一个字段，并为它编写精确的检查规则，这就是合适的工具。如果规则依赖于对自由形式语义的判断，就不要仅依赖策略。

## 安装 {#install}

```sh
pnpm add @ai-sdk/policy-opa
# pick one (or both) OPA backends:
pnpm add @open-policy-agent/opa-wasm   # in-process WASM evaluation
pnpm add @open-policy-agent/opa        # HTTP client to a running OPA server
```

- 后端是可选的对等依赖。
- 只会加载你导入的后端。

## 工作原理 {#how-it-works}

每次分派工具前都会查询策略，并将决策映射到标准审批状态之一：

- `allow`：执行工具。
- `deny`：返回拒绝结果，模型可以据此推理（无需人工处理）。
- `requires-approval`：暂停运行并等待人工 `tool-approval-response`。
- 没有匹配规则时，规范化为 `not-applicable`，SDK 将其视为允许。如果希望默认拒绝，在策略中添加 `default decision := { "decision": "deny" }`。

### 同一响应中的多个工具调用 {#several-tool-calls-in-one-response}

模型可能在同一响应中返回多个工具调用。`generateText`、`streamText` 和 `ToolLoopAgent` 会在执行其中任何一个之前，对全部调用作出决策，而且每个调用的 `messages` 都相同，其中不包含这一响应本身。若规则统计先前工具调用的数量，就看不到同一响应中的其他调用。

因此，`opaPolicy` 对同一响应中第一个之后的每个工具调用评估两次，除非第一次评估已经拒绝：

1. 使用当初发送给模型的 `messages`。
2. 将同一响应中较早的工具调用作为一条 assistant 消息附加到历史中。被拒绝的调用之后会附带包含 `execution-denied` 结果的 tool 消息。其他调用暂时没有结果。

采用更严格的决策，优先级从高到低为 `deny`、`requires-approval`、没有匹配规则、`allow`。

- 预算、配额、或“每次对话只允许删除一次”之类的限制，会将同一响应中较早的工具调用计入。
- 只有在另一项工具调用之后才能允许某项调用的规则，例如“测试运行后才允许部署”，不会因为前一项调用出现在同一响应中而满足，因为它还没有执行。
- 应通过历史中较早工具的**结果**检查前置条件，而不是仅检查工具调用是否存在。工具调用不能证明工具已经执行或成功。这在已批准的工具调用执行前重新评估时同样重要：此时历史包含有工具调用的响应，但还不包含结果。
- 必须在一个响应内成立的限制应以工具调用为依据，而不是工具结果。策略评估时，同一响应中较早的工具调用尚无结果。
- OPA 会接收到该工具调用的两次查询，因此 OPA 决策日志中出现两次。自定义 `toInput` 也会被调用两次。如果两次返回相同输入（例如不使用 `messages`），策略只评估一次。使用硬允许列表模式的 `wrapMcpTools`（`default: 'denied'`）时，第一次评估为 `not-applicable` 的调用被默认回退拒绝，也只评估一次。
- `opaPolicy` 通过评估时使用的 `messages` 数组识别同一响应的工具调用。`generateText`、`streamText` 和 `ToolLoopAgent` 为同一响应的所有调用传入同一个数组，为每次响应传入新数组。如果调用方为每次工具调用传入独立数组，`opaPolicy` 只会按传入的 `messages` 评估一次。调用方不得跨多个响应复用同一个数组，否则先前响应中的工具调用会被计入后续响应的较早调用。

### 用户已批准的工具调用 {#tool-calls-that-a-user-approved}

当策略返回 `requires-approval` 且用户批准后，工具执行前会再次评估此次调用。此时 `messages` 包含工具调用所在的响应及审批。若结果为 `deny`，则阻止工具调用；其他决策均允许运行，`requires-approval` 也不会再次询问用户。

## 快速开始 {#quick-start}

```ts
import { generateText } from 'ai';
import { anthropic } from '@ai-sdk/anthropic';
import { opaPolicy, wasmPolicyClient } from '@ai-sdk/policy-opa';
import { readFile } from 'node:fs/promises';

// 1. Load the compiled policy bundle.
const wasm = await readFile('./policy.wasm');
const client = await wasmPolicyClient({ wasm });

// 2. Build the toolApproval configuration.
const toolApproval = opaPolicy({
  client,
  path: 'agent/call/decision',
});

// 3. Pass it to generateText (or streamText / ToolLoopAgent). Everything else is normal.
const result = await generateText({
  model: anthropic('claude-sonnet-5-5'),
  tools: { git, bash, queryLogs },
  toolApproval,
  prompt: 'find the failing test and push the fix',
});
```

## 编写 Rego 策略 {#writing-the-rego-policy}

策略输出一个决策对象。`reason` 是可选字段，会返回给模型（`deny`）或人工审批者（`requires-approval`）。手动审批请求在 Core 结果中以 `reason` 暴露它，在 UI 消息中则是 `approval.requestReason`。

```txt
package agent.call

# Default to "not-applicable" so unmatched calls fall through.
# Use { decision: "deny" } to default-deny instead.
default decision := { "decision": "not-applicable" }

# Hard deny: pushes are never allowed automatically.
decision := { "decision": "deny", "reason": "pushes require human review" } {
  input.tool.name == "git"
  input.args.args[0] == "push"
}

# Auto-allow: read-only git operations.
decision := { "decision": "allow" } {
  input.tool.name == "git"
  input.args.args[0] in {"status", "log", "diff", "show"}
}

# Human-in-the-loop: kubectl by oncall.
decision := { "decision": "requires-approval", "reason": "kubectl by oncall" } {
  input.tool.name == "kubectl"
  input.runtimeContext.role == "sre-oncall"
}
```

注意：

- 也接受旧版布尔值结构（`{ "allow": true | false, "reason": "..." }`），现有规则无需重写就可迁移。
- 默认 OPA `input` 结构是 `{ tool: { name }, args, messages, runtimeContext }`。`messages` 不包含有工具调用的响应，除非是用户已经批准的工具调用再次接受评估。见[同一响应中的多个工具调用](#several-tool-calls-in-one-response)及[用户已批准的工具调用](#tool-calls-that-a-user-approved)。
- 使用 `toInput` 覆盖输入结构：

```ts
opaPolicy({
  client,
  path: 'agent/call/decision',
  toInput: ({ toolCall, runtimeContext }) => ({
    action: toolCall.toolName,
    principal: runtimeContext.role,
    resource: toolCall.input,
  }),
});
```

### 在 CI 中测试策略 {#test-the-policy-in-ci}

OPA 自带测试框架。测试无需 SDK 即可运行，这是策略即代码优于将策略嵌入应用代码的主要原因。

```txt
# policy_test.rego
package agent.call

test_push_denied {
  decision.decision == "deny" with input as {
    "tool": { "name": "git" },
    "args": { "args": ["push", "origin", "main"] }
  }
}
```

使用 `opa test policy.rego policy_test.rego` 运行。

### 出错时默认拒绝（fail closed） {#errors-fail-closed}

- 若后端出错（服务不可达、WASM 故障、bundle 构建错误），`opaPolicy` 返回 `denied`，原因是错误消息。
- 如果后端返回存在但无法识别的决策，例如未知的 `decision` 值或非布尔类型的旧版 `allow` 值，则返回 `denied`。
- 错误不会使回调以拒绝状态结束，也不会中断运行。
- 后端中断会阻止受影响的调用，而不是悄悄放行。
- 这不同于规则没有匹配结果的情况：`null` 或 `undefined` 规范化为 `not-applicable`（允许）。如果希望不匹配的调用也被拒绝，请使用 `default ... deny` 规则。

## 加载策略 {#loading-the-policy}

### 方案 A：WASM（进程内） {#option-a-wasm-in-process}

提前将 `.rego` 编译为 WASM：

```sh
opa build -t wasm -e 'agent/call/decision' -o bundle.tar.gz policy.rego
tar -xzf bundle.tar.gz /policy.wasm
```

```ts
import { wasmPolicyClient, opaPolicy } from '@ai-sdk/policy-opa';
import { readFile } from 'node:fs/promises';

const wasm = await readFile('./policy.wasm');
const client = await wasmPolicyClient({ wasm });
const toolApproval = opaPolicy({ client, path: 'agent/call/decision' });
```

- 每次决策不需要发起网络请求。
- 适合随应用一起分发策略，或在应用启动时从对象存储获取策略。
- 热重载意味着重新构建 WASM 并重新实例化客户端。

### 方案 B：HTTP（运行中的 OPA 服务） {#option-b-http-running-opa-server}

```ts
import { httpPolicyClient, opaPolicy } from '@ai-sdk/policy-opa';

const client = httpPolicyClient({ url: 'http://localhost:8181' });
const toolApproval = opaPolicy({ client, path: 'agent/call/decision' });
```

- 每次决策需要一次 HTTP 往返。
- 适合策略频繁变更、希望不重新部署就热重载的场景，也适合多个服务共享同一个 OPA。
- 使用 `headers` 提供 Styra DAS / EOPA 认证信息。

## 引入外部数据和集成 {#bring-in-external-data-and-integrations}

策略不限于工具调用的输入。OPA 可以依据外部数据作出决策，例如角色与权限的映射、身份供应商（IDP）的组成员关系、授权清单或允许列表。这些数据可以在无需重新部署应用的情况下更新。

OPA 如何获取数据由 OPA 本身负责，而不是本包。常见方式：

- 加载时提供静态数据：将 `data` 传给 `wasmPolicyClient({ wasm, data })`。它会交给 bundle 的 `setData`，策略可通过 `data.*` 读取。
- Bundles：将正在运行的 OPA 服务（HTTP 后端）指向 bundle 服务，使其定期拉取新策略和数据。角色映射和 IDP 分组无需部署代码即可更新。
- 评估过程中的查询：策略可在评估决策时调用外部服务（例如 IDP 或授权 API）。

具体做法请参考 OPA 文档，而非本文：

- [策略参考](https://www.openpolicyagent.org/docs/policy-reference)
- [外部数据](https://www.openpolicyagent.org/docs/external-data)（包括连接 IDP）

本包仅将最终决策映射为 SDK 的审批状态。传入的 `input` 会由策略与 OPA 已持有的数据结合使用。

## 使用影子模式安全上线 {#roll-out-safely-with-shadow-mode}

不要将新策略直接上线强制执行。首个版本几乎总会拒绝某些你本不想拒绝的操作。`shadow(approval, opts)` 评估策略并通过 `onDecision` 报告结果，但在设置 `enforce: true` 之前，会告知 SDK 所有调用均获批准。

```ts
import { opaPolicy, shadow, wasmPolicyClient } from '@ai-sdk/policy-opa';

const client = await wasmPolicyClient({ wasm });

const toolApproval = shadow(
  opaPolicy({ client, path: 'agent/call/decision' }),
  {
    enforce: process.env.ENFORCE_POLICY === 'true',
    onDecision: event => {
      logger.info('policy.decision', {
        tool: event.toolCall.toolName,
        decision: event.decision.type,
        reason: event.decision.reason,
        enforced: event.enforced,
        wouldBlock: event.decision.type === 'denied',
      });
    },
  },
);
```

推荐上线流程：

1. 编写策略，并用 `opa test` 测试。
2. 使用 `shadow(...)` 包装策略，设置 `enforce: false`（默认），将 `onDecision` 接入日志或指标。
3. 在真实环境中运行。检查 `decision.type` 为 `denied` 或 `user-approval` 的事件：这些是策略本会改变的调用。
4. 修正策略并迭代。
5. 当仅剩你确实希望发生的 `denied` / `user-approval` 事件时，设置 `enforce: true`。

遥测语义：

- `onDecision` 采用触发后不等待（fire-and-forget）的方式执行。缓慢或抛出异常的日志函数不会阻塞或破坏策略执行；抛出的错误会被吞掉。
- 约定是策略执行优先，可观测性其次。
- 如果希望反过来（策略执行等待审计日志），应在底层 `toolApproval` 内部记录日志，而不是通过 `shadow`。

## 将决策发送到可观测平台 {#send-decisions-to-your-observability-platform}

`onDecision` 不只用于上线阶段。保留 `shadow` 并设置 `enforce: true`，每项决策都会流向日志、指标或链路追踪系统，同时策略仍然承担实际执行责任。

```ts
const toolApproval = shadow(
  opaPolicy({ client, path: 'agent/call/decision' }),
  {
    enforce: true, // enforcing AND observing
    onDecision: event => {
      metrics.increment('agent.policy.decision', {
        tool: event.toolCall.toolName,
        decision: event.decision.type, // approved | denied | user-approval | not-applicable
        enforced: String(event.enforced),
      });
    },
  },
);
```

- 每个 `PolicyDecisionEvent` 携带工具调用、策略 `decision`（类型及原因）、`enforced` 和 `effective`（SDK 实际采取的行为）。比较 `decision` 与 `effective` 可以发现偏差。
- `onDecision` 采用触发后不等待的方式；见影子模式下的遥测语义。

使用 HTTP 后端时，OPA 还能原生发出[决策日志](https://www.openpolicyagent.org/docs/management-decision-logs)，将每次评估发送给远程服务，不编写应用代码即可形成完整的审计记录。

## 在模型边界限制能力范围 {#capability-scoping-at-the-model-boundary}

`opaCapabilityMiddleware` 比 `toolApproval` 更早执行策略：在模型获知某个工具存在之前。这属于纵深防御，还能节省 token 并提高对越狱尝试的抵抗能力。

```ts
import { wrapLanguageModel } from 'ai';
import { wasmPolicyClient, opaCapabilityMiddleware } from '@ai-sdk/policy-opa';

const client = await wasmPolicyClient({ wasm });

const wrappedModel = wrapLanguageModel({
  model: anthropic('claude-sonnet-5-5'),
  middleware: opaCapabilityMiddleware({ client, path: 'agent/tools/allowed' }),
});
```

- `path` 对应的规则返回允许的工具名称 `string[]`，或 `{ tools: string[] }`。
- 不在允许列表中的工具会在模型看到之前被移除。
- 出错时默认拒绝：响应格式错误或评估器出错时，`params.tools` 设置为 `undefined`，告知模型没有工具。如果希望出错时放行，需要在 Rego 中编写回退规则。

## 对动态发现的工具集合限定范围 {#scoping-a-discovered-tool-surface}

当工具通过 MCP 发现或插件注册表提供时，无法预先编写每个工具的专属规则，任何遗漏的工具都会被悄悄放行。`wrapMcpTools` 将不匹配的工具交给可配置的默认决策，让审批覆盖整个已发现的工具集合。

```ts
import { opaPolicy, wasmPolicyClient, wrapMcpTools } from '@ai-sdk/policy-opa';

const discovered = await mcpClient.tools();
const client = await wasmPolicyClient({ wasm });

const { tools, toolApproval } = wrapMcpTools(
  discovered,
  opaPolicy({ client, path: 'agent/call/decision' }),
  { default: 'user-approval' }, // anything OPA does not match needs a human
);

await generateText({ model, tools, toolApproval, prompt });
```

未覆盖工具的默认行为：

- `'user-approval'`（默认）：要求人工审批。适合信任来源但希望增加兜底保护的场景。
- `'denied'`：硬允许列表模式。策略列举允许的内容，其余全部拒绝。
- `'approved'`：放行。只应在发现来源完全可信时使用。

当使用的是 `opaPolicy` 审批时，每次工具调用的策略评估都先应用回退规则，再比较评估结果。直接传入 `opaPolicy(...)` 或 `shadow(opaPolicy(...))` 时如此。若使用自定义包装函数，策略将无法感知回退规则，此时只会对合并后的决策应用回退规则。

尽管名字中包含 MCP，它适用于任意 `Record<string, Tool>`。

## 未配置策略时全部放行 {#allow-all-when-no-policy-is-configured}

当 `client` 为 `undefined` 时，`optionalOpaPolicy` 返回 `undefined`，等同于不传 `toolApproval`（SDK 批准所有调用）。适用于没有策略文件的本地开发或 CI 环境。

```ts
import { optionalOpaPolicy, wasmPolicyClient } from '@ai-sdk/policy-opa';
import { readFile } from 'node:fs/promises';

const wasm = process.env.POLICY_WASM_PATH
  ? await readFile(process.env.POLICY_WASM_PATH)
  : undefined;

const client = wasm ? await wasmPolicyClient({ wasm }) : undefined;

const toolApproval = optionalOpaPolicy({ client, path: 'agent/call/decision' });
```

- 未设置 `POLICY_WASM_PATH`：`toolApproval` 为 `undefined`，全部调用获准，OPA 模块不会被加载。
- 已设置 `POLICY_WASM_PATH`：加载策略，启用强制执行。
- 如需更严格的行为（没有策略就拒绝启动），请直接使用 `opaPolicy`，让缺少字节数据的错误在启动时抛出。

## 传递式策略执行：组合工具 {#transitive-enforcement-composite-tools}

只有模型直接调用工具时才会触发 `toolApproval`。粗粒度的分派工具（能运行 `git push` 的 Bash 工具、HTTP 工具、MCP 代理）可使模型经由分派工具绕过针对具体操作的规则。

解决方案在分派工具的 `toolApproval` 条目中：将分派工具输入解析为逻辑上的 `(name, args)` 对，再依据直接工具使用的同一规则评估。

```ts
const bashApproval = opaPolicy({
  client,
  path: 'agent/action/decision',
  toInput: ({ toolCall }) => {
    const { command } = toolCall.input as { command: string };
    const [bin, ...rest] = command.split(/\s+/);
    return { kind: bin, args: rest };
  },
});
```

建议：

- 将匹配逻辑保存在一处：共享 Rego 辅助规则（两个审批调用 `opaPolicy` 时使用相同 `path`），或共享 TypeScript 谓词。
- 拒绝所有无法归约为明确调用的输入。Shell 输入可能具有对抗性，难以解析，因此“无法证明安全”就意味着拒绝。
- 明确其限制：这个机制在模型的调用边界控制分派。无法阻止一个已获批准的工具产生其输入所描述范围之外的额外副作用。针对这类情况，应在独立沙箱（Vercel Sandbox、Firecracker、容器）中运行不可信执行，将沙箱作为信任边界。

[包的 README](https://github.com/vercel/ai/tree/main/packages/policy-opa) 中提供 SQL、HTTP、MCP、浏览器及 Shell 分派工具的完整示例。

## 示例应用 {#example-application}

[ai-sdk-slackbot](https://github.com/vercel-labs/ai-sdk-slackbot) 示例将该包端到端集成到真实 Agent 中，展示：

- 每次工具调用都受 `policies/decision.rego` 中的 Rego 策略控制，无需修改 TypeScript 即可编辑。
- 受策略约束的真实工具：限定域名的网页搜索、使用城市允许列表的天气工具，以及限定在只读命令允许列表内的 `bash` 工具（传递式策略执行）。
- 用一个环境变量（`POLICY_MODE`）切换后端：默认使用进程内 WASM，开发时可使用支持策略热重载的 OPA HTTP 服务。
- 在 `policies/decision_test.rego` 中用 OPA 原生测试独立测试策略代码。

参见 [`policies/`](https://github.com/vercel-labs/ai-sdk-slackbot/tree/main/policies) 和 [`lib/policy/load.ts`](https://github.com/vercel-labs/ai-sdk-slackbot/blob/main/lib/policy/load.ts)，了解策略的加载和应用方式。

## API 参考 {#api-reference}

所有内容均从包根路径 `@ai-sdk/policy-opa` 导出。

与引擎无关的核心：

- `shadow(approval, opts?)`：包装任意审批，对其评估并报告结果，但在 `opts.enforce: true` 前不强制执行。推荐作为任何新策略的起点。
- `wrapMcpTools(tools, approval, opts?)`：让审批覆盖整个发现的工具集合。`opts.default` 控制未覆盖工具的行为。
- `PolicyClient`：所有后端实现的 `evaluate(path, input)` 接口，是对接非 OPA 引擎的扩展契约。
- 辅助类型：`PolicyDecision`、`WrappedMcpTools`、`PolicyDecisionEvent`。

OPA 后端与适配器：

- `wasmPolicyClient({ wasm, data? })`：异步，在进程内加载编译后的 OPA WASM bundle。
- `httpPolicyClient({ url, headers? })`：同步，创建访问运行中 OPA 服务的客户端。
- `opaPolicy({ client, path, toInput? })`：返回 `toolApproval` 配置。出错时默认拒绝。
- `optionalOpaPolicy({ client, path, toInput? })`：与 `opaPolicy` 类似，但当 `client` 为 `undefined` 时返回 `undefined`。
- `opaCapabilityMiddleware({ client, path, toInput? })`：一种 `LanguageModelV4Middleware`，根据允许列表缩减 `params.tools`。出错时默认拒绝。
- `normalizeOpaDecision(result)`：独立的结果规范化函数，适用于自行调用 OPA 的用户。

## 相关内容 {#related}

- [工具审批](/zh-doc-ai-sdk/docs/agents/tool-approvals/)：本包接入的底层 `toolApproval` 回调。
- [构建 Agent](/zh-doc-ai-sdk/docs/agents/building-agents/)
- [ai-sdk-slackbot 示例](https://github.com/vercel-labs/ai-sdk-slackbot)：工具受策略控制的完整 Agent。
- [Open Policy Agent 文档](https://www.openpolicyagent.org/docs/)
