---
title: "持久执行"
slug: "docs/agents/durability"
original: "https://ai-sdk.dev/docs/agents/durability"
sourceHash: "b0b4946e91b612dbb3eeb6530c82e382c5da0f9e20779d10281007174d2241db"
---

Agent 循环在模型调用和工具执行之间交替进行。默认情况下，[ `ToolLoopAgent`](/zh-doc-ai-sdk/docs/agents/building-agents/)，或使用 [`generateText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/) 或 [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/) 构建的循环，会在启动它的进程中运行。如果该进程退出，应用必须恢复中断的工作。

**持久执行（durable execution）**在该进程之外记录进度。持久运行时将模型结果及工具结果保存为检查点，然后在故障后使用这些记录恢复执行。它为 Agent 循环增加恢复能力，但不会让模型决策变成确定性的。

## 持久执行增加了什么能力？ {#what-durability-adds}

### 从已完成的步骤恢复 {#resume-from-completed-steps}

考虑一个搜索目录、预订商品并撰写摘要的 Agent。如果 Worker 在摘要完成之前崩溃，持久运行时可以复用检查点中记录的搜索和预订结果，而不是重复整个循环。

复用已经提交的模型结果可避免为同一已完成的模型步骤再次付费。复用已提交的工具结果可避免重复已经记录的副作用。**结果提交之前**中断的工作仍可能再次运行；持久执行并不保证恰好执行一次。

### 跨越进程与请求边界 {#survive-process-and-request-boundaries}

执行历史可在 Worker 崩溃、兼容的重新部署和 HTTP 连接丢失后保留。替代 Worker 能从已保存的进度继续运行。HTTP 请求超时不一定意味着 Agent 被取消。

这不会移除模型、工具或运行级别的超时。运行时对未完成工作应用已配置的重试与失败策略。变更正在运行的 Agent 代码可能需要版本管理或迁移。

### 等待人工审批 {#wait-for-human-approval}

工具审批关口可以暂停运行数小时或数天。运行时持久化待执行的工具调用，并等待外部决策；无须一直保持 HTTP 请求打开，也无须在整个等待期间阻塞 Worker 线程。

通过持久执行集成，`toolApproval` 或工具的 `needsApproval` 规则成为持久化的审批关口。获得有权限的审批者批准或拒绝后，Agent 从该边界继续运行。请配置审批超时和保留期限，使其符合应用的审批时间窗口。

### 重新连接聊天界面 {#reconnect-a-chat-interface}

[`useChat`](/zh-doc-ai-sdk/docs/ai-sdk-ui/chatbot/) 管理浏览器中的对话，并不是持久执行引擎。持久传输机制将其连接到独立于页面存在的运行任务。

刷新页面或连接中断后，浏览器可以重新连接到同一运行任务，从保存的游标开始消费保留的流事件。应一起持久化聊天 ID、消息列表和传输游标。部分生成的 assistant 消息必须保持其身份不变，使恢复后的数据块扩展原消息而不是创建重复消息。

持久执行的历史与 UI 流保留属于不同职责。如果流事件已过期，请从权威的对话状态恢复，而不是假定流仍然可以重放。

## 持久执行方案 {#durability-approaches}

AI SDK 生态提供了与不同执行运行时的集成：

| 方案 | Agent 集成 | 运行时与托管 |
| --- | --- | --- |
| `@ai-sdk/workflow` 的 [WorkflowAgent](/zh-doc-ai-sdk/docs/agents/workflow-agent/) | 工作流感知的 Agent，支持持久模型调用、工具步骤、审批和流式输出。使用 `WorkflowChatTransport` 实现 `useChat` 重连。 | Workflow DevKit（`workflow`），包括工作流函数和持久步骤函数。选择受支持的部署后端。 |
| [Azure Durable Task](https://ai-sdk.dev/providers/adapters/azure-durable-task)，`ai-sdk-azure-durable-task` | 使用 `attachDurability` 包装 `ToolLoopAgent`，或定义 `DurableTaskAgent`。在 Worker 上执行 AI SDK 的 `generateText` 和 `streamText`；通过 `DurableChatTransport` 连接 `useChat`。 | Azure Durable Task Scheduler 或其本地模拟器，另加一个独立的常驻 Node.js Worker。Node.js Web 路由仅作为客户端。 |
| [eve](/zh-doc-ai-sdk/docs/agents/eve/) | 基于 AI SDK 的 Agent 框架，支持持久运行、检查点、审批和聊天渠道。 | 面向生产环境中持久、长时间任务的 Agent 框架。参阅其部署文档。 |

使用 Workflow DevKit 时，使用 `'use step'` 标记工具执行函数，使其获得持久步骤语义。普通的内存工具函数不会仅因为 Agent 在工作流中运行就获得这些保证。

使用 Azure Durable Task 扩展时，原生工具默认作为持久活动执行。扩展单独提供检查点、重试策略、持久化决策存储以及流适配器。包装 Agent 会返回一个新的持久 Agent，不会让原实例的调用具有持久性。

Azure 扩展在 npm 上以 `ai-sdk-azure-durable-task` 发布，目前处于公开预览阶段。包装现有 Agent 时，如果存在公开的 `ToolLoopAgent.settings` getter，`attachDurability` 会从其中继承受支持的配置。较早版本的 AI SDK 需要显式传入原始配置。[Azure Durable Task 指南](https://ai-sdk.dev/cookbook/guides/durable-agent-dts#wrap-an-existing-toolloopagent-instead)展示了两种情况。

这些集成并不是所有原生 Agent 选项或结果结构的即插即用替代方案。选择前请比较支持的配置、部署要求、状态存储和流式行为。

以下定义展示两种集成方式。Azure 示例要求 AI SDK 版本具有公开的 `ToolLoopAgent.settings` getter；否则需要按上述方式显式传入原始配置。

<table><thead><tr><th>Azure Durable Task</th><th>WorkflowAgent</th></tr></thead><tbody><tr><td><pre><code class="language-ts">import { ToolLoopAgent } from 'ai';&#10;import { attachDurability } from 'ai-sdk-azure-durable-task';&#10;&#10;const nativeAgent = new ToolLoopAgent({&#10;  model: 'openai/gpt-4.1-mini',&#10;});&#10;const agent = attachDurability(nativeAgent, {&#10;  name: 'assistant',&#10;});</code></pre></td><td><pre><code class="language-ts">import { WorkflowAgent } from '@ai-sdk/workflow';&#10;&#10;export async function chat(prompt: string) {&#10;  'use workflow';&#10;  const agent = new WorkflowAgent({&#10;    model: 'openai/gpt-4.1-mini',&#10;  });&#10;  return agent.generate({ prompt });&#10;}</code></pre></td></tr></tbody></table>

在 Worker 上注册返回的 Azure Agent，并通过持久客户端调用它。通过 Workflow 运行时启动 WorkflowAgent 函数。[Azure Durable Task 参考](https://ai-sdk.dev/providers/adapters/azure-durable-task)和 [WorkflowAgent 参考](/zh-doc-ai-sdk/docs/agents/workflow-agent/)介绍了连接方式；[Next.js 实战指南](https://ai-sdk.dev/cookbook/guides/durable-agent-dts)构建了一个具有共享 PostgreSQL 历史、Redis 流和审批功能的完整聊天应用。

## 面向恢复进行设计 {#design-for-recovery}

- **使外部数据修改具有幂等性。** 中断的活动可能在重试或 Worker 恢复后再次执行。使用下游服务的幂等机制。Durable Task 扩展为持久工具提供 `options.durable.idempotencyKey`。
- **保持重放代码的确定性。** 将模型调用及外部 I/O 放入运行时的持久步骤或活动中，而不是未设置检查点的编排代码。
- **持久化应用状态。** 对话历史、待处理决策及 UI 事件需要符合部署与保留期限要求的存储。
- **在每个边界执行授权。** 运行 ID 或审批令牌不能替代用户身份认证、所有权检查或审批者权限。
- **测试中断场景。** 在生产中依赖恢复能力之前，测试重启 Worker、断开流连接以及重启后批准暂停的工具调用。

## 后续步骤 {#next-steps}

- [探索 Azure Durable Task API](https://ai-sdk.dev/providers/adapters/azure-durable-task)
- [使用 Azure Durable Task Scheduler 构建持久 Agent](https://ai-sdk.dev/cookbook/guides/durable-agent-dts)
- [使用 WorkflowAgent 构建 Agent](/zh-doc-ai-sdk/docs/agents/workflow-agent/)
- [了解 Agent 循环控制](/zh-doc-ai-sdk/docs/agents/loop-control/)
