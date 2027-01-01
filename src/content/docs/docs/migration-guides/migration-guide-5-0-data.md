---
title: "将数据迁移到 AI SDK 5.0"
slug: "docs/migration-guides/migration-guide-5-0-data"
original: "https://ai-sdk.dev/docs/migration-guides/migration-guide-5-0-data"
sourceHash: "dc0d2f6094f8df26cb832d683896e529cbb862160a7e4a1e3cb1cb2e5c630f17"
---

AI SDK 5.0 对消息结构和持久化模式进行了调整。代码迁移通常可以借助 Codemod 自动完成，而数据迁移则不同，它取决于具体的持久化方式、数据库 Schema 和应用需求。

**本指南通过运行时转换层，帮助你先让应用在 AI SDK 5.0 上正常运行。** 这样就能立即更新应用，不会因数据库迁移而受阻，随后可以按自己的节奏迁移数据 Schema。

## 推荐的迁移流程 {#recommended-migration-process}

按照以下两个阶段安全地迁移：

### 阶段 1：让应用正常运行（运行时转换） {#phase-1-get-your-app-working-runtime-conversion}

**目标：** 在不改动数据库的情况下，将应用更新至 AI SDK 5.0。

1. 更新依赖（在 v5 旁同时安装 v4 类型）。
2. 添加用于在 v4 和 v5 消息格式之间转换的函数。
3. 更新数据获取逻辑，在从数据库读取消息时进行转换。
4. 将应用的其余代码更新至 AI SDK 5.0（参见[主迁移指南](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-5-0/)）。

第一阶段中，数据库 Schema 保持不变。你只是添加了一个在运行时转换消息的转换层。

**时间安排：** 可在数小时或数天内完成。

### 阶段 2：迁移到 V5 Schema（推荐） {#phase-2-migrate-to-v5-schema-recommended}

**目标：** 将数据迁移至兼容 v5 的 Schema，消除运行时转换开销。

虽然第一阶段可以让应用立即运行，但应在第一阶段完成后尽快迁移 Schema。此阶段采用并行迁移方式，使用等效的 v5 Schema：

1. 在现有的 `messages` 表旁创建 `messages_v5` 表。
2. 开始（经过转换后）向两个表双写。
3. 在后台运行迁移，转换现有消息。
4. 将读取切换到 v5 Schema。
5. 从路由处理函数中移除转换逻辑。
6. 移除双写（只写入 v5）。
7. 删除旧表。

**时间安排：** 在阶段 1 完成后尽快执行。

**这样做的重要性：**

- 消除运行时转换开销。
- 尽早消除技术债务。
- 利用 v5 消息格式的类型安全。
- 更易于维护和扩展。

## 了解变更 {#understanding-the-changes}

开始之前，先了解 AI SDK 5.0 中与持久化有关的主要变化：

**AI SDK 4.0：**

- `content` 字段用于文本。
- `reasoning` 是顶层属性。
- `toolInvocations` 是顶层属性。
- `parts`（可选）有序数组。

**AI SDK 5.0：**

- `parts` 数组是唯一事实来源（single source of truth）。
- `content` 已移除（弃用），通过 `text` 片段访问。
- `reasoning` 已移除，由 `reasoning` 片段取代。
- `toolInvocations` 已移除，由带有 `input`/`output`（从 `args`/`result` 重命名）的 `tool-${toolName}` 片段取代。
- 移除 `data` 角色（改用数据片段）。

## 阶段 1：运行时转换模式 {#phase-1-runtime-conversion-pattern}

在不修改数据库 Schema 的情况下建立转换层。

### 步骤 1：更新依赖 {#step-1-update-dependencies}

为了获得 v4 消息的正确 TypeScript 类型，请使用 npm 别名在 v5 旁安装 v4 包：

```json title="package.json"
{
  "dependencies": {
    "ai": "^5.0.0",
    "ai-legacy": "npm:ai@^4.3.2"
  }
}
```

运行：

```bash
pnpm install
```

导入 v4 类型，以保证正确的类型安全：

```tsx
import type { Message as V4Message } from 'ai-legacy';
import type { UIMessage } from 'ai';
```

### 步骤 2：添加转换函数 {#step-2-add-conversion-functions}

创建类型守卫来检测当前处理的消息格式，并构建一个能够处理所有 v4 消息类型的转换函数：

```tsx
import type {
  ToolInvocation,
  Message as V4Message,
  UIMessage as LegacyUIMessage,
} from 'ai-legacy';
import type { ToolUIPart, UIMessage, UITools } from 'ai';

export type MyUIMessage = UIMessage<unknown, { custom: any }, UITools>;

type V4Part = NonNullable<V4Message['parts']>[number];
type V5Part = MyUIMessage['parts'][number];

// Type definitions for V4 parts
type V4ToolInvocationPart = Extract<V4Part, { type: 'tool-invocation' }>;

type V4ReasoningPart = Extract<V4Part, { type: 'reasoning' }>;

type V4SourcePart = Extract<V4Part, { type: 'source' }>;

type V4FilePart = Extract<V4Part, { type: 'file' }>;

// Type guards
function isV4Message(msg: V4Message | MyUIMessage): msg is V4Message {
  return (
    msg?.parts == null ||
    'toolInvocations' in msg ||
    (msg?.parts?.some(p => p.type === 'tool-invocation') ?? false) ||
    msg?.role === 'data' ||
    ('reasoning' in msg && typeof msg.reasoning === 'string') ||
    (msg?.parts?.some(p => 'args' in p || 'result' in p) ?? false) ||
    (msg?.parts?.some(p => 'reasoning' in p && 'details' in p) ?? false) ||
    (msg?.parts?.some(
      p => p.type === 'file' && 'mimeType' in p && 'data' in p,
    ) ??
      false)
  );
}

function isV4ToolInvocationPart(part: unknown): part is V4ToolInvocationPart {
  return (
    typeof part === 'object' &&
    part !== null &&
    'type' in part &&
    part.type === 'tool-invocation' &&
    'toolInvocation' in part
  );
}

function isV4ReasoningPart(part: unknown): part is V4ReasoningPart {
  return (
    typeof part === 'object' &&
    part !== null &&
    'type' in part &&
    part.type === 'reasoning' &&
    'reasoning' in part
  );
}

function isV4SourcePart(part: unknown): part is V4SourcePart {
  return (
    typeof part === 'object' &&
    part !== null &&
    'type' in part &&
    part.type === 'source' &&
    'source' in part
  );
}

function isV4FilePart(part: unknown): part is V4FilePart {
  return (
    typeof part === 'object' &&
    part !== null &&
    'type' in part &&
    part.type === 'file' &&
    'mimeType' in part &&
    'data' in part
  );
}

// State mapping
const V4_TO_V5_STATE_MAP = {
  'partial-call': 'input-streaming',
  call: 'input-available',
  result: 'output-available',
} as const;

function convertToolInvocationState(
  v4State: ToolInvocation['state'],
): 'input-streaming' | 'input-available' | 'output-available' {
  return V4_TO_V5_STATE_MAP[v4State] ?? 'output-available';
}

// Tool conversion
function convertV4ToolInvocationToV5ToolUIPart(
  toolInvocation: ToolInvocation,
): ToolUIPart {
  return {
    type: `tool-${toolInvocation.toolName}`,
    toolCallId: toolInvocation.toolCallId,
    input: toolInvocation.args,
    output:
      toolInvocation.state === 'result' ? toolInvocation.result : undefined,
    state: convertToolInvocationState(toolInvocation.state),
  };
}

// Part converters
function convertV4ToolInvocationPart(part: V4ToolInvocationPart): V5Part {
  return convertV4ToolInvocationToV5ToolUIPart(part.toolInvocation);
}

function convertV4ReasoningPart(part: V4ReasoningPart): V5Part {
  return { type: 'reasoning', text: part.reasoning };
}

function convertV4SourcePart(part: V4SourcePart): V5Part {
  return {
    type: 'source-url',
    url: part.source.url,
    sourceId: part.source.id,
    title: part.source.title,
  };
}

function convertV4FilePart(part: V4FilePart): V5Part {
  return {
    type: 'file',
    mediaType: part.mimeType,
    url: part.data,
  };
}

function convertPart(part: V4Part | V5Part): V5Part {
  if (isV4ToolInvocationPart(part)) {
    return convertV4ToolInvocationPart(part);
  }
  if (isV4ReasoningPart(part)) {
    return convertV4ReasoningPart(part);
  }
  if (isV4SourcePart(part)) {
    return convertV4SourcePart(part);
  }
  if (isV4FilePart(part)) {
    return convertV4FilePart(part);
  }
  // Already V5 format
  return part;
}

// Message conversion
function createBaseMessage(
  msg: V4Message | MyUIMessage,
  index: number,
): Pick<MyUIMessage, 'id' | 'role'> {
  return {
    id: msg.id || `msg-${index}`,
    role: msg.role === 'data' ? 'assistant' : msg.role,
  };
}

function convertDataMessage(msg: V4Message, index: number): MyUIMessage {
  return {
    ...createBaseMessage(msg, index),
    parts: [
      {
        type: 'data-custom',
        data: msg.data || msg.content,
      },
    ],
  };
}

function buildPartsFromTopLevelFields(msg: V4Message): MyUIMessage['parts'] {
  const parts: MyUIMessage['parts'] = [];

  if (msg.reasoning) {
    parts.push({ type: 'reasoning', text: msg.reasoning });
  }

  if (msg.toolInvocations) {
    parts.push(
      ...msg.toolInvocations.map(convertV4ToolInvocationToV5ToolUIPart),
    );
  }

  if (msg.content && typeof msg.content === 'string') {
    parts.push({ type: 'text', text: msg.content });
  }

  return parts;
}

function convertPartsArray(parts: V4Part[]): MyUIMessage['parts'] {
  return parts.map(convertPart);
}

export function convertV4MessageToV5(
  msg: V4Message | MyUIMessage,
  index: number,
): MyUIMessage {
  if (!isV4Message(msg)) {
    return msg as MyUIMessage;
  }

  if (msg.role === 'data') {
    return convertDataMessage(msg, index);
  }

  const base = createBaseMessage(msg, index);
  const parts = msg.parts
    ? convertPartsArray(msg.parts)
    : buildPartsFromTopLevelFields(msg);

  return { ...base, parts };
}

// V5 to V4 conversion
function convertV5ToolUIPartToV4ToolInvocation(
  part: ToolUIPart,
): ToolInvocation {
  const state =
    part.state === 'input-streaming'
      ? 'partial-call'
      : part.state === 'input-available'
        ? 'call'
        : 'result';

  const toolName = part.type.startsWith('tool-')
    ? part.type.slice(5)
    : part.type;

  const base = {
    toolCallId: part.toolCallId,
    toolName,
    args: part.input,
    state,
  };

  if (state === 'result' && part.output !== undefined) {
    return { ...base, state: 'result' as const, result: part.output };
  }

  return base as ToolInvocation;
}

export function convertV5MessageToV4(msg: MyUIMessage): LegacyUIMessage {
  const parts: V4Part[] = [];

  const base: LegacyUIMessage = {
    id: msg.id,
    role: msg.role,
    content: '',
    parts,
  };

  let textContent = '';
  let reasoning: string | undefined;
  const toolInvocations: ToolInvocation[] = [];

  for (const part of msg.parts) {
    if (part.type === 'text') {
      textContent = part.text;
      parts.push({ type: 'text', text: part.text });
    } else if (part.type === 'reasoning') {
      reasoning = part.text;
      parts.push({
        type: 'reasoning',
        reasoning: part.text,
        details: [{ type: 'text', text: part.text }],
      });
    } else if (part.type.startsWith('tool-')) {
      const toolInvocation = convertV5ToolUIPartToV4ToolInvocation(
        part as ToolUIPart,
      );
      parts.push({ type: 'tool-invocation', toolInvocation: toolInvocation });
      toolInvocations.push(toolInvocation);
    } else if (part.type === 'source-url') {
      parts.push({
        type: 'source',
        source: {
          id: part.sourceId,
          url: part.url,
          title: part.title,
          sourceType: 'url',
        },
      });
    } else if (part.type === 'file') {
      parts.push({
        type: 'file',
        mimeType: part.mediaType,
        data: part.url,
      });
    } else if (part.type === 'data-custom') {
      base.data = part.data;
    }
  }

  if (textContent) {
    base.content = textContent;
  }

  if (reasoning) {
    base.reasoning = reasoning;
  }

  if (toolInvocations.length > 0) {
    base.toolInvocations = toolInvocations;
  }

  if (parts.length > 0) {
    base.parts = parts;
  }
  return base;
}
```

### 步骤 3：读取时转换消息 {#step-3-convert-messages-when-reading}

从数据库加载消息时应用转换：

请根据实际使用的数据库和 ORM 调整这段代码。

```tsx
import { convertV4MessageToV5, type MyUIMessage } from './conversion';

export async function loadChat(chatId: string): Promise<MyUIMessage[]> {
  // Fetch messages from your database (pseudocode - update based on your data access layer)
  const rawMessages = await db
    .select()
    .from(messages)
    .where(eq(messages.chatId, chatId))
    .orderBy(messages.createdAt);

  // Convert on read
  return rawMessages.map((msg, index) => convertV4MessageToV5(msg, index));
}
```

### 步骤 4：保存时转换消息 {#step-4-convert-messages-when-saving}

在阶段 1 中，应用运行在 v5 上，但数据库仍存储 v4 格式。在路由处理函数中内联转换消息，再将其传递给数据库函数：

```tsx
import {
  convertV5MessageToV4,
  convertV4MessageToV5,
  type MyUIMessage,
} from './conversion';
import { upsertMessage, loadChat } from './db/actions';
import { streamText, generateId, convertToModelMessages } from 'ai';

export async function POST(req: Request) {
  const { message, chatId }: { message: MyUIMessage; chatId: string } =
    await req.json();

  // Convert and save incoming user message (v5 to v4 inline)
  await upsertMessage({
    chatId,
    id: message.id,
    message: convertV5MessageToV4(message), // convert to v4
  });

  // Load all messages, including the one just saved (already in v5 format)
  const messages = await loadChat(chatId);

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: convertToModelMessages(messages),
    tools: {
      // Your tools here
    },
  });

  return result.toUIMessageStreamResponse({
    generateMessageId: generateId,
    originalMessages: messages,
    onFinish: async ({ responseMessage }) => {
      // Convert and save assistant response (v5 to v4 inline)
      await upsertMessage({
        chatId,
        id: responseMessage.id,
        message: convertV5MessageToV4(responseMessage),
      });
    },
  });
}
```

保持 `upsertMessage`（或等效函数）不变，以继续处理 v4 消息。

完成步骤 3 和步骤 4 后，便具备了双向转换层：

- **读取：** v4（数据库）→ v5（应用）
- **写入：** v5（应用）→ v4（数据库）

数据库 Schema 保持不变，但应用已经能使用 v5 格式运行。

**接下来：** 按照主迁移指南，将应用的其余代码更新到 AI SDK 5.0，包括 API 路由、组件以及其他使用 AI SDK 的代码。然后进入阶段 2。

详细信息参见[主迁移指南](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-5-0/)。

## 阶段 2：并行 Schema 迁移 {#phase-2-side-by-side-schema-migration}

现在应用已经更新至 AI SDK 5.0，并借助阶段 1 的运行时转换层正常工作，已经是一套功能完整的系统。然而，**转换函数只是临时方案**。数据库仍以 v4 格式存储消息，这意味着：

- 每次读取操作都要承担运行时转换开销。
- 需要无限期维护向后兼容的代码。
- 未来的功能需要兼容旧 Schema。

**阶段 2 将消息历史迁移至 v5 Schema**，消除转换层，以获得更好的性能和长期可维护性。

该阶段采用一种简化的方法：创建一个与当前 `messages` 表结构相同的新 `messages_v5` 表，但用于存储 v5 格式的消息片段。

**根据你的环境调整阶段 2 的示例**

这些代码示例演示迁移模式。具体实现会因数据库（Postgres、MySQL、SQLite）、ORM（Drizzle、Prisma、原生 SQL）、Schema 设计以及数据持久化模式而异。

请将示例作为指导，再根据自己的实际环境调整。

### 概览：迁移策略 {#overview-migration-strategy}

1. **创建 `messages_v5` 表**，与现有的 `messages` 表并存。
2. 向两个 Schema **双写**新消息（通过转换）。
3. 进行**后台迁移**，转换现有消息。
4. **验证**数据完整性。
5. **更新读取函数**，使用 `messages_v5` Schema。
6. 从路由处理函数中**移除转换**。
7. **移除双写**（仅写入 `messages_v5`）。
8. **清理**旧表。

这样可以确保应用在整个迁移过程中保持运行，不存在数据丢失风险。

### 步骤 1：在 V4 旁创建 V5 Schema {#step-1-create-v5-schema-alongside-v4}

创建新的 `messages_v5` 表，使用与现有表相同的结构，但设计为存储 v5 消息片段：

**现有 v4 Schema（保持运行）：**

```typescript
import { UIMessage } from 'ai-legacy';

export const messages = pgTable('messages', {
  id: varchar()
    .primaryKey()
    .$defaultFn(() => nanoid()),
  chatId: varchar()
    .references(() => chats.id, { onDelete: 'cascade' })
    .notNull(),
  createdAt: timestamp().defaultNow().notNull(),
  parts: jsonb().$type<UIMessage['parts']>().notNull(),
  role: text().$type<UIMessage['role']>().notNull(),
});
```

**新的 v5 Schema（同时创建）：**

```typescript
import { MyUIMessage } from './conversion';

export const messages_v5 = pgTable('messages_v5', {
  id: varchar()
    .primaryKey()
    .$defaultFn(() => nanoid()),
  chatId: varchar()
    .references(() => chats.id, { onDelete: 'cascade' })
    .notNull(),
  createdAt: timestamp().defaultNow().notNull(),
  parts: jsonb().$type<MyUIMessage['parts']>().notNull(),
  role: text().$type<MyUIMessage['role']>().notNull(),
});
```

运行迁移以创建新表：

```bash
pnpm drizzle-kit generate
pnpm drizzle-kit migrate
```

### 步骤 2：为新消息实现双写 {#step-2-implement-dual-write-for-new-messages}

更新保存函数，在迁移期间向两个 Schema 写入数据，以确保新消息在两种格式中都可用：

```typescript
import { convertV4MessageToV5 } from './conversion';
import { messages, messages_v5 } from './schema';
import type { UIMessage } from 'ai-legacy';

export const upsertMessage = async ({
  chatId,
  message,
  id,
}: {
  id: string;
  chatId: string;
  message: UIMessage; // Still accepts v4 format
}) => {
  return await db.transaction(async tx => {
    // Write to v4 schema (existing)
    const [result] = await tx
      .insert(messages)
      .values({
        chatId,
        parts: message.parts ?? [],
        role: message.role,
        id,
      })
      .onConflictDoUpdate({
        target: messages.id,
        set: {
          parts: message.parts ?? [],
          chatId,
        },
      })
      .returning();

    // Convert and write to v5 schema (new)
    const v5Message = convertV4MessageToV5(
      {
        ...message,
        content: '',
      },
      0,
    );

    await tx
      .insert(messages_v5)
      .values({
        chatId,
        parts: v5Message.parts ?? [],
        role: v5Message.role,
        id,
      })
      .onConflictDoUpdate({
        target: messages_v5.id,
        set: {
          parts: v5Message.parts ?? [],
          chatId,
        },
      });

    return result;
  });
};
```

### 步骤 3：迁移现有消息 {#step-3-migrate-existing-messages}

创建脚本，将现有消息从 v4 Schema 迁移至 v5 Schema：

```typescript
import { convertV4MessageToV5 } from './conversion';
import { db } from './db';
import { messages, messages_v5 } from './db/schema';

async function migrateExistingMessages() {
  console.log('Starting migration of existing messages...');

  // Get all v4 messages that haven't been migrated yet
  const migratedIds = await db.select({ id: messages_v5.id }).from(messages_v5);

  const migratedIdSet = new Set(migratedIds.map(m => m.id));

  const allMessages = await db.select().from(messages);
  const unmigrated = allMessages.filter(msg => !migratedIdSet.has(msg.id));

  console.log(`Found ${unmigrated.length} messages to migrate`);

  let migrated = 0;
  let errors = 0;
  const batchSize = 100;

  for (let i = 0; i < unmigrated.length; i += batchSize) {
    const batch = unmigrated.slice(i, i + batchSize);

    await db.transaction(async tx => {
      for (const msg of batch) {
        try {
          // Convert message to v5 format
          const v5Message = convertV4MessageToV5(
            {
              id: msg.id,
              content: '',
              role: msg.role,
              parts: msg.parts,
              createdAt: msg.createdAt,
            },
            0,
          );

          // Insert into v5 messages table
          await tx.insert(messages_v5).values({
            id: v5Message.id,
            chatId: msg.chatId,
            role: v5Message.role,
            parts: v5Message.parts,
            createdAt: msg.createdAt,
          });

          migrated++;
        } catch (error) {
          console.error(`Error migrating message ${msg.id}:`, error);
          errors++;
        }
      }
    });

    console.log(`Progress: ${migrated}/${unmigrated.length} messages migrated`);
  }

  console.log(`Migration complete: ${migrated} migrated, ${errors} errors`);
}

// Run migration
migrateExistingMessages().catch(console.error);
```

该脚本：

- 只迁移尚未迁移的消息。
- 使用批处理来提高性能。
- 可以安全地多次运行。
- 可以停止并恢复运行。

### 步骤 4：验证迁移 {#step-4-verify-migration}

创建验证脚本以确保数据完整性：

```typescript
import { count } from 'drizzle-orm';
import { db } from './db';
import { messages, messages_v5 } from './db/schema';

async function verifyMigration() {
  // Count messages in both schemas
  const v4Count = await db.select({ count: count() }).from(messages);
  const v5Count = await db.select({ count: count() }).from(messages_v5);

  console.log('Migration Status:');
  console.log(`V4 Messages: ${v4Count[0].count}`);
  console.log(`V5 Messages: ${v5Count[0].count}`);
  console.log(
    `Migration progress: ${((v5Count[0].count / v4Count[0].count) * 100).toFixed(2)}%`,
  );
}

verifyMigration().catch(console.error);
```

### 步骤 5：从 V5 Schema 读取 {#step-5-read-from-v5-schema}

迁移完成后，更新读取函数以使用新的 v5 Schema。由于数据已经是 v5 格式，因此无需转换：

```typescript
import type { MyUIMessage } from './conversion';

export const loadChat = async (chatId: string): Promise<MyUIMessage[]> => {
  // Load from v5 schema - no conversion needed
  const messages = await db
    .select()
    .from(messages_v5)
    .where(eq(messages_v5.chatId, chatId))
    .orderBy(messages_v5.createdAt);

  return messages;
};
```

### 步骤 6：仅写入 V5 Schema {#step-6-write-to-v5-schema-only}

当读取函数能够使用 v5 且完成后台迁移后，停止双写，仅向 v5 写入：

```typescript
import type { MyUIMessage } from './conversion';

export const upsertMessage = async ({
  chatId,
  message,
  id,
}: {
  id: string;
  chatId: string;
  message: MyUIMessage; // Now accepts v5 format
}) => {
  // Write to v5 schema only
  const [result] = await db
    .insert(messages_v5)
    .values({
      chatId,
      parts: message.parts ?? [],
      role: message.role,
      id,
    })
    .onConflictDoUpdate({
      target: messages_v5.id,
      set: {
        parts: message.parts ?? [],
        chatId,
      },
    })
    .returning();

  return result;
};
```

更新路由处理函数，直接传递 v5 消息：

```tsx
export async function POST(req: Request) {
  const { message, chatId }: { message: MyUIMessage; chatId: string } =
    await req.json();

  // Pass v5 message directly - no conversion needed
  await upsertMessage({
    chatId,
    id: message.id,
    message,
  });

  const messages = await loadChat(chatId);

  const result = streamText({
    model: "anthropic/claude-sonnet-5.5",
    messages: convertToModelMessages(messages),
    tools: {
      // Your tools here
    },
  });

  return result.toUIMessageStreamResponse({
    generateMessageId: generateId,
    originalMessages: messages,
    onFinish: async ({ responseMessage }) => {
      await upsertMessage({
        chatId,
        id: responseMessage.id,
        message: responseMessage, // No conversion needed
      });
    },
  });
}
```

### 步骤 7：完成切换 {#step-7-complete-the-switch}

验证通过并且对迁移结果有信心后：

1. **移除转换函数**：删除 v4↔v5 转换工具函数。
2. **移除 `ai-legacy` 依赖**：卸载 v4 类型包。
3. **全面测试**：确保应用在 v5 Schema 下正常运行。
4. **监控**：关注生产环境中的问题。
5. **清理**：经过一段安全期（1～2 周）后，删除旧表。

```sql
-- After confirming everything works
DROP TABLE messages;

-- Optionally rename v5 table to standard name
ALTER TABLE messages_v5 RENAME TO messages;
```

**阶段 2 至此完成。** 应用已经完全迁移至 v5 Schema，不再存在运行时转换开销。

## 社区资源 {#community-resources}

以下社区成员分享了他们的迁移经验：

- [AI SDK 迁移：处理此前保存的消息](https://jhakim.com/blog/ai-sdk-migration-handling-previously-saved-messages)：详细的转换函数实现。
- [如何将 Atypica.ai 迁移到 AI SDK v5，而不破坏 1000 多万条聊天历史记录](https://blog.web3nomad.com/p/how-we-migrated-atypicaai-to-ai-sdk-v5-without-breaking-10m-chat-histories)：大规模迁移使用的运行时转换方案。

有关 API 变化的更多详细信息，参见[主迁移指南](/zh-doc-ai-sdk/docs/migration-guides/migration-guide-5-0/)。
