---
title: "Code Mode"
slug: "docs/ai-sdk-core/code-mode"
original: "https://ai-sdk.dev/docs/ai-sdk-core/code-mode"
sourceHash: "6590eca69a83555ee7cbf2844252615b4a4273301765577b09430d2c92c15833"
---

Code Mode（代码模式）让模型编写调用 AI SDK 工具的 JavaScript 或 TypeScript 代码。生成的代码在隔离的 QuickJS 沙箱中运行，并返回可 JSON 序列化的结果。

模型不必逐个调用工具，而可以通过 Code Mode：

- 并发调用相互独立的工具
- 转换并合并工具结果
- 在将大型工具响应返回模型之前进行过滤
- 使用 JavaScript 控制流完成多步骤操作

Code Mode 由 `@ai-sdk/code-mode` 包提供。

Code Mode 是实验性功能，其 API 在未来版本中可能变化。它要求 Node.js 22 或更高版本，不支持浏览器或边缘运行时。

## 安装 {#installation}

```bash
pnpm add ai @ai-sdk/code-mode zod
```

每次调用 Code Mode 都会启动一个原生 `run` 进程。宿主必须允许启动子进程，且操作系统为 x64 或 arm64 架构的 Linux、macOS 或 Windows。在 Linux 上，需将支持 `--disable-userns` 的 Bubblewrap 安装到 `/usr/bin/bwrap`，并允许用户命名空间和网络命名空间。

如果对服务器程序进行打包，请将 `run` 包保留为外部依赖，或将 `run/dist/bin` 中与目标平台匹配的可执行文件纳入产物，并保留其执行权限。

## 在 `generateText` 中使用 Code Mode {#using-code-mode-with-generatetext}

将工具定义在同一个工具集中，再通过 `experimental_toolCallers` 选择 Code Mode 可以调用哪些工具：

```ts
import {
  DIRECT_TOOL_CALL,
  experimental_codeModeTool as codeModeTool,
} from '@ai-sdk/code-mode';
import { generateText, isStepCount, tool } from 'ai';
import { z } from 'zod';

const getInventory = tool({
  description: 'Get available inventory for a product.',
  inputSchema: z.object({
    productId: z.string(),
  }),
  outputSchema: z.object({
    productId: z.string(),
    availableUnits: z.number(),
  }),
  execute: async ({ productId }) => ({
    productId,
    availableUnits: 42,
  }),
});

const getDemand = tool({
  description: 'Get requested units for a product.',
  inputSchema: z.object({
    productId: z.string(),
  }),
  outputSchema: z.object({
    productId: z.string(),
    requestedUnits: z.number(),
  }),
  execute: async ({ productId }) => ({
    productId,
    requestedUnits: 31,
  }),
});

const tools = {
  code_mode: codeModeTool({
    executionPolicy: {
      timeoutMs: 30_000,
    },
  }),
  getInventory,
  getDemand,
} as const;

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools,
  experimental_toolCallers: {
    getInventory: ['code_mode'],
    getDemand: ['code_mode'],
  },
  stopWhen: isStepCount(10),
  prompt: 'Compare inventory and demand for product sku_123.',
});
```

`experimental_toolCallers` 的键是受约束的工具，其值标识允许的调用者。本例中，`getInventory` 和 `getDemand` 可以通过 `code_mode` 使用，但不会作为可直接调用的工具暴露给模型。如果工具也应当允许直接调用，请包含 `DIRECT_TOOL_CALL`：

```ts
experimental_toolCallers: {
  getInventory: ['code_mode', DIRECT_TOOL_CALL],
};
```

未配置 `experimental_toolCallers` 条目的工具保留原有的直接工具调用行为。

Code Mode 的工具描述包含根据其允许调用的工具的输入和输出 Schema 生成的 TypeScript 签名。描述、`inputExamples` 和准确的 Schema 有助于模型编写正确的代码。

### 通过对话发现工具 {#discovering-tools-through-conversation}

默认情况下，改变经 Code Mode 路由的工具，也会改变模型供应商可见的 `code_mode` 工具描述。将 `toolDiscovery` 设置为 `'conversation'`，即可保持该工具定义稳定，改为通过用户消息提供当前宿主工具目录：

```ts
const codeMode = codeModeTool({
  toolDiscovery: 'conversation',
});

const tools = {
  code_mode: codeMode,
  getInventory,
  getDemand,
} as const;

const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools,
  experimental_toolCallers: {
    getInventory: ['code_mode'],
    getDemand: ['code_mode'],
  },
  prompt: 'Compare inventory and demand for product sku_123.',
});
```

AI SDK 在调用模型前将 Code Mode 能力目录加入对话。当后续步骤或生成调用中的有效工具或其定义发生变化时，SDK 加入新的目录，以替换此前的目录。

在两种发现模式下，SDK 都将每个目录限制在 98,304 个 UTF-16 代码单元以内，以 JavaScript 的 `string.length` 为准。它优先保留工具名称和签名，其次才是描述和调用示例。大型 Schema 可以使用 TypeScript 类型别名表示共享定义。如果某个类型仍无法容纳，则目录显示 `unknown`。如果工具名称和最精简的签名也超出限制，目录会标明有工具被省略。对于大型工具集，可考虑在需要之前[延迟加载工具](#searching-deferred-tools)。

这种模式可以提高提示词缓存的复用率，因为模型供应商可见的工具定义保持不变。实际缓存行为取决于模型供应商。

对于上述示例，模型可以生成如下程序：

```ts
const [inventory, demand] = await Promise.all([
  tools.getInventory({ productId: 'sku_123' }),
  tools.getDemand({ productId: 'sku_123' }),
]);

return {
  sufficient: inventory.availableUnits >= demand.requestedUnits,
  remaining: inventory.availableUnits - demand.requestedUnits,
};
```

每个提供的工具都可以通过全局 `tools` 对象访问。不是有效 JavaScript 标识符的工具名称使用方括号表示法：

```ts
const user = await tools['lookup-user']({ userId: 'user_123' });
return { id: user.id, plan: user.plan };
```

### 搜索延迟加载的工具 {#searching-deferred-tools}

使用 `toolSearch()` 并设置 `deferLoading: true`，仅在模型需要工具时才暴露工具。设置 `toolDiscovery: 'conversation'` 后，发现的工具定义会通过用户消息传入，保持供应商可见的 Code Mode 工具不变，从而保留工具定义的缓存。实际提示词缓存的复用取决于供应商。

有关直接调用和 Code Mode 的示例，参见[工具搜索](/zh-doc-ai-sdk/docs/ai-sdk-core/tool-search/)。

## 编写 Code Mode 程序 {#writing-code-mode-programs}

生成的程序支持：

- JavaScript 和剥离类型语法后的 TypeScript
- 顶层 `await` 和 `return`
- 标准 JavaScript 控制流和数据转换
- 用于并发工具调用的 `Promise.all`
- `JSON.parse` 和 `JSON.stringify`
- `console.log`、`console.info`、`console.debug` 和 `console.error`

每次工具调用都是异步的，必须等待其完成或以其他方式观察其结果。若返回时仍有脱离控制的工具调用，当前调用将失败，尚未完成的工作将被中止。

程序及工具的输入输出以 JSON 形式跨越沙箱边界。请只返回可 JSON 序列化的值。TypeScript 支持仅限于移除类型语法；Code Mode 不进行类型检查，也不提供完整的 TypeScript 编译器。

## 直接执行 {#direct-execution}

如果希望直接执行程序，而不是将 Code Mode 暴露给模型，请使用 `experimental_runCodeMode`：

```ts
import { experimental_runCodeMode as runCodeMode } from '@ai-sdk/code-mode';

const result = await runCodeMode({
  js: `
    const inventory = await tools.getInventory({
      productId: 'sku_123',
    });

    return {
      productId: inventory.productId,
      available: inventory.availableUnits > 0,
    };
  `,
  tools: { getInventory },
});
```

`runCodeMode` 返回程序的返回值。它采用与 AI SDK 工具相同的沙箱和执行限制。

## 工具审批 {#tool-approval}

Code Mode 目前未与 AI SDK 的工具审批流程集成。生成代码发出的工具调用嵌套在 Code Mode 调用内部，因此无法暂停生成过程并向应用呈现工具审批请求。

不要将依赖用户审批的工具暴露给 Code Mode，而应保留其由模型直接调用的能力。如果嵌套工具需要审批，该调用会被拒绝，而不会执行。

## 执行限制 {#execution-limits}

每次调用都有限制，涵盖运行时间、内存、源码大小、结果、工具载荷、控制台输出和工具调用次数。通过 `executionPolicy` 可以覆盖这些限制：

```ts
const codeMode = codeModeTool({
  executionPolicy: {
    timeoutMs: 30_000,
    cpuTimeoutMs: 10_000,
    memoryLimitBytes: 64 * 1024 * 1024,
    maxResultBytes: 1024 * 1024,
    maxBridgeRequests: 100,
    maxInFlightBridgeRequests: 10,
  },
});
```

可用限制如下：

- `timeoutMs`：总执行时间，包括进程启动和等待工具的时间
- `cpuTimeoutMs`：执行沙箱代码所消耗的 CPU 时间，不包括等待工具的时间
- `memoryLimitBytes`：QuickJS 内存
- `maxStackSizeBytes`：QuickJS 栈大小
- `maxSourceBytes`：生成的源码大小
- `maxResultBytes`：返回结果大小
- `maxConsoleOutputBytes`：控制台输出总大小
- `maxToolInputBytes`：每次工具调用的输入大小
- `maxToolOutputBytes`：每次工具调用的输出大小
- `maxBridgeRequests`：工具调用总次数
- `maxInFlightBridgeRequests`：并发工具调用次数

通过 `experimental_setMaxWorkers` 设置整个进程中 Code Mode Worker 的并发上限：

```ts
import { experimental_setMaxWorkers as setMaxWorkers } from '@ai-sdk/code-mode';

setMaxWorkers(4);
```

未显式设置上限时，Code Mode 根据可用内存自动选择上限，最多为 32 个 Worker。

## 隔离和工具访问 {#isolation-and-tool-access}

每次调用都获得一个全新的 QuickJS 上下文。沙箱中的代码无法访问：

- Node.js 全局对象，例如 `process`、`require` 或 `module`
- 宿主文件系统或模块加载器
- `fetch`、WebCrypto 或性能 API
- `eval` 或动态构造 `Function`

网络或系统访问必须在工具中实现，并明确提供给 Code Mode。

应将沙箱视为纵深防御的一环。生成的代码和工具参数均不可信。工具在宿主应用中执行，位于 QuickJS 沙箱之外；提供的工具所暴露的每一种能力，都可以被生成程序使用。应在每个工具内部实施授权检查和输入校验。

工具输入 Schema 会在其 `execute` 函数运行前进行校验。中止信号及 AI SDK 工具执行上下文会转发给嵌套的工具调用。

## 延伸阅读 {#ai-sdk-read-more}

- [工具搜索](/zh-doc-ai-sdk/docs/ai-sdk-core/tool-search/)：让模型按需发现工具，通过直接调用或保留缓存的 Code Mode 使用工具。
- [提示词工程](/zh-doc-ai-sdk/docs/ai-sdk-core/prompt-engineering/)：了解如何使用 AI SDK Core 开发提示词。
- [上下文压缩](/zh-doc-ai-sdk/docs/ai-sdk-core/compaction/)：在 AI SDK Core、ToolLoopAgent 或自定义 Agent 循环中压缩长期模型对话的可组合消息辅助函数。
- [设置](/zh-doc-ai-sdk/docs/ai-sdk-core/settings/)：了解如何配置 AI SDK。
