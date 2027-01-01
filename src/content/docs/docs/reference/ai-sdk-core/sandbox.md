---
title: "Experimental_SandboxSession"
slug: "docs/reference/ai-sdk-core/sandbox"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/sandbox"
sourceHash: "5beb41b9b57e4b402bf5db50896e0a4542aa7af6d0227d91d3ffe76de478098a"
---

`Experimental_SandboxSession` 接口描述了工具可以用来执行命令和访问文件的执行环境。通过 `generateText`、`streamText`、`ToolLoopAgent.generate`、`ToolLoopAgent.stream` 或 Agent UI 流辅助函数的 `experimental_sandbox` 选项传入实验性沙箱，使其可用于工具描述函数和工具执行。

此 API 为实验性 API，可能在补丁版本中发生变化。传入实验性沙箱并不会将工具本身置于沙箱中。除非工具明确将工作委托给该实验性沙箱，否则工具代码仍在你的应用进程中运行。

## 导入 {#import}

```
import type { Experimental_SandboxSession } from "ai"
```

## 类型定义 {#type-definition}

```ts
type Experimental_SandboxSession = {
  readonly description: string;

  readonly run: (options: {
    command: string;
    workingDirectory?: string;
    env?: Record<string, string>;
    abortSignal?: AbortSignal;
  }) => PromiseLike<{ exitCode: number; stdout: string; stderr: string }>;
  readonly spawn: (options: {
    command: string;
    workingDirectory?: string;
    env?: Record<string, string>;
    abortSignal?: AbortSignal;
    stdin?: boolean;
  }) => PromiseLike<Experimental_SandboxProcess>;

  readonly readFile: (options: {
    path: string;
    abortSignal?: AbortSignal;
  }) => PromiseLike<ReadableStream<Uint8Array> | null>;
  readonly readBinaryFile: (options: {
    path: string;
    abortSignal?: AbortSignal;
  }) => PromiseLike<Uint8Array | null>;
  readonly readTextFile: (options: {
    path: string;
    encoding?: string;
    startLine?: number;
    endLine?: number;
    abortSignal?: AbortSignal;
  }) => PromiseLike<string | null>;

  readonly writeFile: (options: {
    path: string;
    content: ReadableStream<Uint8Array>;
    abortSignal?: AbortSignal;
  }) => PromiseLike<void>;
  readonly writeBinaryFile: (options: {
    path: string;
    content: Uint8Array;
    abortSignal?: AbortSignal;
  }) => PromiseLike<void>;
  readonly writeTextFile: (options: {
    path: string;
    content: string;
    encoding?: string;
    abortSignal?: AbortSignal;
  }) => PromiseLike<void>;

  readonly stat: (options: {
    path: string;
    abortSignal?: AbortSignal;
  }) => PromiseLike<Experimental_SandboxFileStat | null>;
  readonly listDirectory: (options: {
    path: string;
    abortSignal?: AbortSignal;
  }) => PromiseLike<Array<Experimental_SandboxDirectoryEntry> | null>;
  readonly deleteFile: (options: {
    path: string;
    abortSignal?: AbortSignal;
  }) => PromiseLike<boolean>;
};

type Experimental_SandboxFileStat = {
  type: 'file' | 'directory' | 'other';
  size: number;
};

type Experimental_SandboxDirectoryEntry = {
  name: string;
  type: 'file' | 'directory' | 'symlink' | 'other';
};
```

## 路径 {#paths}

所有方法中的相对路径，包括 `run` 和 `spawn` 的 `workingDirectory` 选项，都相对于同一个基准目录解析：即未提供 `workingDirectory` 时，`run` 和 `spawn` 启动所在的目录。基准目录在整个会话生命周期内保持不变。在命令内部改变目录（例如使用 `cd`）只影响该命令。绝对路径则直接使用原值。

这样，工具就可以组合使用不同方法。例如，可以将通过 `run` 执行的 `grep` 命令打印出的路径传给 `readTextFile`。

## 属性 {#properties}

- `description` (`string`)：实验性沙箱环境的描述。当模型需要知道根目录、暴露的端口、公开主机名或其他环境约束等详情时，请在提示词或指令中包含这段描述。AI SDK 不会自动将其加入提示词。
- `run` (`(options: { command: string; workingDirectory?: string; env?: Record<string, string>; abortSignal?: AbortSignal }) => PromiseLike<{ exitCode: number; stdout: string; stderr: string }>`)：在实验性沙箱中执行命令，返回的 Promise-like 对象解析为命令退出码、标准输出和标准错误。
  - `options`
    - `command` (`string`)：在实验性沙箱中执行的命令。
    - `workingDirectory` (`string | undefined`)：执行命令的可选工作目录。如果省略，则实验性沙箱实现使用其默认工作目录。
    - `env` (`Record<string, string> | undefined`)：可选的命令环境变量。与实验性沙箱的默认环境变量合并，且这些值优先。通过此处传入密钥，而非直接写入命令，可以避免密钥泄漏到日志中。不支持设置环境变量的实现会拒绝该选项。
    - `abortSignal` (`AbortSignal | undefined`)：可选的中止信号，实验性沙箱实现可用它取消命令。
- `spawn` (`(options: { command: string; workingDirectory?: string; env?: Record<string, string>; abortSignal?: AbortSignal; stdin?: boolean }) => PromiseLike<Experimental_SandboxProcess>`)：启动长期运行的进程，并立即返回句柄，可流式读取标准输出和标准错误、等待进程结束及终止进程。使用 `stdin: true` 时，标准输入保持打开状态，句柄上还会提供可写的 `stdin` 流；不支持此功能的实现会在启动命令前拒绝该选项。
- `readFile / readBinaryFile / readTextFile` (`(options: { path: string; abortSignal?: AbortSignal }) => PromiseLike<ReadableStream<Uint8Array> | Uint8Array | string | null>`)：以字节流、原始字节或解码文本的形式读取单个文件。文件不存在时解析为 `null`。`readTextFile` 接受 `encoding`（默认为 `utf-8`），以及从 1 开始且包含端点的 `startLine` 和 `endLine`。
- `writeFile / writeBinaryFile / writeTextFile` (`(options: { path: string; content: ReadableStream<Uint8Array> | Uint8Array | string; abortSignal?: AbortSignal }) => PromiseLike<void>`)：将字节流、原始字节或字符串写入单个文件。此操作会创建父目录并覆盖已有文件。路径为目录时拒绝。
- `stat` (`(options: { path: string; abortSignal?: AbortSignal }) => PromiseLike<Experimental_SandboxFileStat | null>`)：返回路径的类型（`file`、`directory` 或 `other`）及字节大小。目录的大小由实现决定。会跟随符号链接。路径不存在时解析为 `null`。
- `listDirectory` (`(options: { path: string; abortSignal?: AbortSignal }) => PromiseLike<Array<Experimental_SandboxDirectoryEntry> | null>`)：列出单个目录中的条目，不递归进入子目录。每个条目都有 `name` 和 `type`（`file`、`directory`、`symlink` 或 `other`）；不会跟随符号链接。顺序未规定。目录不存在时解析为 `null`，路径不是目录时拒绝。
- `deleteFile` (`(options: { path: string; abortSignal?: AbortSignal }) => PromiseLike<boolean>`)：删除单个文件。如果是符号链接，则删除链接本身，而不是它指向的目标。文件删除后解析为 `true`，文件不存在时为 `false`。路径为目录时拒绝。

## 示例 {#example}

```ts
const result = await generateText({
  model: "anthropic/claude-sonnet-5.5",
  tools: { shell },
  experimental_sandbox,
  prompt: 'Run the test suite.',
});
```

在工具内部，可通过 `execute` 的第二个参数读取实验性沙箱：

```ts
const shell = tool({
  inputSchema: z.object({
    command: z.string(),
    workingDirectory: z.string().optional(),
  }),
  execute: async (
    { command, workingDirectory },
    { abortSignal, experimental_sandbox },
  ) => {
    if (!experimental_sandbox) {
      throw new Error('Experimental sandbox is not available');
    }

    return experimental_sandbox.run({
      command,
      workingDirectory,
      abortSignal,
    });
  },
});
```

## 另请参阅 {#see-also}

- [工具调用：实验性沙箱](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/#experimental-sandbox)
- [`generateText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/generate-text/)
- [`streamText`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/stream-text/)
- [`ToolLoopAgent`](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/tool-loop-agent/)
