---
title: "experimental_useRealtime"
slug: "docs/reference/ai-sdk-ui/use-realtime"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-ui/use-realtime"
sourceHash: "2c3dae279647fc7b4d0be550cac4b5a54cf28152095be56d0a275d47e494fa44"
---

`experimental_useRealtime` 是实验性功能。

在浏览器端创建实时会话，与实时供应商模型进行双向音频和文本对话。

该 Hook 支持基于令牌的供应商 WebSocket、应用自身管理的 WebSocket 中继、可选的 WebRTC，以及模型声明支持的供应商自有传输。它提供采集与播放控制，以及受支持的基于轮次的文本输入和工具输出。基于轮次的对话消息使用 `UIMessage[]`，连续对话中的转录片段则保留在 `session` 中。

```tsx
import { openai } from '@ai-sdk/openai';
import { experimental_useRealtime } from '@ai-sdk/react';

const model = openai.experimental_realtime('gpt-realtime');

function Conversation() {
  const realtime = experimental_useRealtime({
    model,
    api: { token: '/api/realtime/setup' },
  });
  return <button onClick={realtime.connect}>Connect</button>;
}
```

对于 AI Gateway，传入 `gateway.experimental_realtime(...)` 作为模型，并将 `api.token` 指向调用 `gateway.experimental_realtime.getToken()` 的服务器端初始化端点。

请使用模块作用域或 `useMemo`，使模型和会话配置在多次渲染之间保持稳定。替换任一对象都会替换该 Hook 的会话。

## 连续对话 {#continuous-conversations}

对于 OpenAI Live，使用 `openai.experimental_realtime('gpt-live-1')` 和应用自有的 WebSocket 中继。中继提供服务器凭据并转发供应商的原生文本帧，且必须在接受连接之前验证客户端身份。在生产环境中使用 `wss:`，将供应商凭据保留在服务器端，并对中继连接实施应用自身的身份验证。

```tsx
import {
  openai,
  type Experimental_OpenAIRealtimeModelLiveOptions,
} from '@ai-sdk/openai';
import { experimental_useRealtime } from '@ai-sdk/react';

const model = openai.experimental_realtime('gpt-live-1');
const sessionConfig = {
  instructions: 'Be a concise, friendly assistant.',
  providerOptions: {
    openai: {
      delegation: { type: 'client' },
    } satisfies Experimental_OpenAIRealtimeModelLiveOptions,
  },
};

function LiveConversation() {
  const realtime = experimental_useRealtime({
    model,
    api: { websocket: 'wss://your-app.example/live' },
    sessionConfig,
  });
  return (
    <>
      <button onClick={realtime.connect}>Connect microphone</button>
      <button onClick={() => realtime.close()}>End conversation</button>
      <p>
        {realtime.status}: {realtime.session?.usage?.seconds} seconds
      </p>
    </>
  );
}
```

当前连续对话浏览器运行时支持 JSON/PCM16 WebSocket 媒体配置，通过应用中继（`api.websocket`）连接；对于声明支持 `client-secret-websocket` 连接的模型，可以使用短期令牌（`api.token`）直接连接到供应商。AI Gateway Live 模型支持令牌流程，参见 [AI Gateway Live 模型](https://ai-sdk.dev/providers/ai-sdk-providers/ai-gateway#live-models)。仅有连续对话语义并不保证支持所有编解码器或传输方式。拥有自有音频管线的应用，可使用底层供应商接口处理其他受支持的编解码器。OpenAI 专用设置位于 `providerOptions.openai` 下，使用驼峰命名的字段；供应商会将其转换为传输协议中的名称。

### 应用处理的客户端委托 {#application-handled-client-delegation}

Live 通过 `session.delegations` 和归一化事件报告客户端委托元数据。应用负责所有文本对话、Agent 上下文、工具执行以及结果验证。SDK 不会为 Live 运行通用 Agent 执行器，Live 委托也不会调用 `onToolCall`。

使用 `sendEvent` 追加上下文或结果。将 `delegationId` 设为当前会话中的已知客户端委托，或设为 `null` 以提供整个会话的上下文：

```tsx
await realtime.sendEvent({
  type: 'context-append',
  delegationId: null,
  content: 'The application has confirmed that the appointment is at 3 PM.',
  providerOptions: { openai: { channel: 'commentary' } },
});
```

示例使用应用提供的内容，而不是根据委托元数据推断的任务参数。OpenAI 的上下文通道是 `commentary`、`thinking` 和 `instructions`；请将 `instructions` 专用于可信的应用指令。发送成功仅确认本地提交，不代表供应商接受，也不代表音频已播放给用户。

### 可选 WebRTC {#optional-webrtc}

若要从浏览器直接传输 Live 音频，请将 `api.websocket` 替换为 `api: { session: '/api/realtime-live' }`。Hook 向该应用端点 POST JSON 数据 `{ sdp, sessionConfig }`，并期望收到 JSON 数据 `{ sdp, sessionId }`。在服务器上验证应用用户身份，并验证 offer 及允许的设置。

请使用通过应用会话 Cookie 验证身份的同源代理。内置的初始化请求使用浏览器默认的同源凭据；`api.session` 不接受自定义身份验证标头、自定义 fetch 或跨源凭据选项。因此，仅使用 bearer token 或跨源 Cookie 的代理需要在其前面设置一个应用自有的同源端点。answer 必须包含非空的 `sdp` 和 `sessionId` 字符串（验证时去除首尾空白），JSON 响应体限制为 1 MiB。

使用服务器保存的供应商密钥交换 SDP：

```ts
const answer = await openai
  .experimental_realtime('gpt-live-1')
  .doCreateWebRTCSession({
    sdp,
    sessionConfig: {
      providerOptions: {
        openai: {
          delegation: { type: 'client' },
          client: {
            dataChannel: {
              allowedClientEvents: ['session.close', 'session.thinking.append'],
              allowedServerEvents: [
                { type: 'session.started' },
                { type: 'session.closed' },
                { type: 'session.usage.updated' },
                { type: 'session.delegation.created' },
                { type: 'session.input_transcript.delta' },
                { type: 'session.output_transcript.delta' },
                { type: 'session.thinking.appended' },
                { type: 'error' },
              ],
            },
          },
        },
      },
    },
  });
// Return Response.json(answer) from the application endpoint.
```

权限由服务器负责，应覆盖浏览器提供的委托和数据通道策略。允许 UI 所需的生命周期、字幕、委托、命令确认及错误事件。`examples/ai-e2e-next` 中可运行的 `/realtime-live` 示例还支持协议层静音和三个上下文通道。

WebRTC 通过 SDP 协商音频，因此应省略固定音频格式和仅供 PCM 使用的 `maxPlaybackBufferSeconds`。音频通过媒体传输，而不是通过 JSON 音频命令。`connect({ capture: false })` 启动时不会采集麦克风音频，但会保留可复用的音频发送器；之后可以调用 `resumeAudioCapture()` 接入麦克风。访问麦克风需要浏览器权限和安全上下文。自动播放可能需要先由用户触发手势，再调用 `resumePlayback()`。

每次接入选择一条活动音频轨道，优先选择启用且未静音的轨道。`isCapturing` 跟踪该发送器轨道，包括静音和结束事件；它不会自动切换轨道。调用方拥有的轨道在分离时不会停止或禁用。采集控制会串行执行发送器的变更；只有分离成功或 peer 关闭后，才会报告停止。如果分离失败，会关闭 peer 以停止传输，同时不触碰借用的轨道。

无论使用哪种传输，客户端委托仍由应用处理；Live 会话更新仍不受支持。

## 生命周期和故障处理 {#lifecycle-and-failure-handling}

### 供应商自有会话 {#provider-owned-sessions}

对于 [Mistral 语音 Agent](https://ai-sdk.dev/providers/ai-sdk-providers/mistral#realtime-voice-agents)，使用 `api: { provider: '/api/mistral-realtime' }`。Mistral 供应商内部处理 LiveKit。

该 Hook 对此端点发出 `POST` 来创建会话，并通过 `DELETE ?sessionId=...` 关闭会话。服务器使用 API 密钥调用 `mistral.experimental_realtime.createSession()` 和 `closeSession()`。将模型、语音、指令以及允许的设置保留在服务器上。

`connect()` 开始麦克风采集和远端音频播放。Mistral 转录填充到 `messages` 中；音频通过供应商的 LiveKit 传输方式传输。等待 `close()` 完成服务器端清理。`disconnect()` 和卸载会释放本地媒体资源并发起清理，但不会等待。客户端工具使用 `onToolCall` 和 `addToolOutput`。文本、手动音频缓冲区和响应命令不受支持。完整路由和客户端示例见供应商指南。

### 共享生命周期 {#shared-lifecycle}

使用 `status === 'connected'` 作为就绪信号；`connect()` 并不保证等待供应商就绪。启动过程中的运行错误通过 `onError` 和 `status` 报告；保留原有的 Promise 正常 resolve 并报告错误的行为。

对于连续 Live 会话，`close()` 停止本地采集和提交，随后继续消费事件，直到供应商确认最终用量或关闭期限到期。如果关闭命令发送失败，会使用更短的已接受事件排空期限，而不是等待从未发送的命令得到确认。请读取 `session.finalization`：关闭 Promise 成功兑现本身并不确认用量。`disconnect()` 和卸载会立即释放资源。

Hook 控制函数在多次渲染和供应商事件之间保持稳定的标识。被保留的控制函数始终针对当前**已提交**的会话，包括模型或端点变更之后。尚未提交的渲染不能替换活动会话或其回调。仅回调发生更新时，其变更在提交阶段生效，无需重新连接。

组件卸载之后，`connect`、`close`、`resumeAudioCapture` 和 `resumePlayback` 会以 Hook 已卸载错误拒绝 Promise。其他控制函数同步抛出该错误，包括 `sendEvent`；后者保留同步验证，并为已接受的提交返回 Promise。保留的控制函数不能重新开启已卸载的会话。

命令拒绝和播放失败是可恢复的，不会将健康的协议连接标记为失败。不可恢复的传输故障和协议队列溢出会停止提交和采集，排空已接受的事件前缀，并执行清理。不会随意丢弃事件并在不可靠的状态下继续运行。替换连接时，不会透明地重放命令或具有副作用的工具。

连续 Live WebSocket 会话对传出协议帧设有 128 KiB 的上限，合计缓冲发送预算也是 128 KiB，包括下一帧和 JSON/base64 编码开销。超大的控制消息会被拒绝，而不是静默拆分为多个命令。请将 Live 上下文提交限制在这个预算内；示例中继的 128 KiB `maxPayload` 与帧上限一致。这些字节数限制不适用于传统的基于轮次的会话（仍保留 Live 引入之前的无限制字节策略），也不适用于可选的 WebRTC 传输。

连续 WebSocket 的 PCM 播放预算限制本地延迟和内存占用。溢出时会丢弃队列中过时的音频，暂停播放，并通过 `onError` 报告可听见的音频间断。连接保持活跃；`resumePlayback()` 从实时流前沿的新音频恢复播放。字幕以及委托工作完成，并不能证明对应音频已被听到。

## 导入 {#import}

```
import { experimental_useRealtime } from "@ai-sdk/react"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `model` (`Experimental_RealtimeModel`): 要连接的实时模型。
- `api` (`{ token: string } | { websocket: string; protocols?: string[] } | { session: string } | { provider: string }`): 选择一种受支持的连接机制：令牌初始化、WebSocket 中继、WebRTC SDP 端点或供应商管理的会话端点。对话语义与连接能力彼此独立。
  - `Object`
    - `token?` (`string`): 返回 Experimental_RealtimeSetupResponse 的初始化端点。
    - `session?` (`string`): 应用的 WebRTC 初始化端点。接受 JSON `{ sdp, sessionConfig }` 并返回 JSON `{ sdp, sessionId }`。
    - `provider?` (`string`): 应用中针对供应商自有传输的端点。Mistral 使用 POST 创建会话，并使用带 sessionId 查询参数的 DELETE 关闭会话。
    - `websocket?` (`string`): 应用自有的原始协议中继 URL。生产环境中使用 wss，绝不要将供应商凭据放入 URL。
    - `protocols?` (`string[]`): 可选的中继子协议，仅与 websocket 一起使用时受支持。
- `sessionConfig?` (`Partial<Experimental_RealtimeSessionConfig>`): 与供应商无关的会话配置，例如指令、语音、音频格式、输入音频转录、轮次检测、工具和 providerOptions。
- `sampleRate?` (`number`): 未指定 inputAudioFormat.rate 或 outputAudioFormat.rate 时使用的默认音频采样率。默认为 24000。
- `maxEvents?` (`number`): 要在 events 数组中保留的供应商事件最大数量。默认为 500。
- `startupTimeoutMs?` (`number`): 就绪期限，包括传输初始化。默认为 30000。
- `closeTimeoutMs?` (`number`): 优雅关闭后等待供应商确认最终状态的期限。默认为 15000。
- `rtcDisconnectTimeoutMs?` (`number`): WebRTC peer 断开连接后的恢复宽限期。默认为 5000。ICE 失败会立即终止连接。
- `maxPlaybackBufferSeconds?` (`number`): 连续 WebSocket PCM 播放预算，超出时会报告可恢复的音频间断并暂停播放。默认为 2。WebRTC 不支持。
- `onToolCall?` (`(options: { toolCall: { toolCallId: string; toolName: string; args: unknown } }) => unknown | Promise<unknown> | undefined`): 仅适用于基于轮次的工具。返回值会自动作为工具输出提交，或者返回 undefined 并在之后手动调用 addToolOutput。Live 客户端委托由应用通过会话元数据和事件处理。
- `onEvent?` (`(event: Experimental_RealtimeServerEvent) => void`): 每次收到归一化的实时服务器事件时调用。
- `onError?` (`(error: Error) => void`): 实时会话遇到错误时调用。

### 返回值 {#returns}

- `status` (`'disconnected' | 'connecting' | 'connected' | 'closing' | 'error'`): 当前连接状态。
- `messages` (`UIMessage[]`): 根据基于轮次的响应文本、转录及工具事件组装的消息。连续 Live 的转录片段通过 session.transcripts 单独暴露。
- `events` (`Experimental_RealtimeServerEvent[]`): 最近的归一化供应商事件，可用于检查或调试 UI。
- `isCapturing` (`boolean`): 通过 SDK 控制和所选音频轨道事件观察到的采集状态。借用轨道的外部变更可能需要显式刷新；参见采集所有权。
- `isPlaying` (`boolean`): 模型音频播放是否处于活动状态。
- `session` (`Experimental_RealtimeSessionState | undefined`): 在受支持时提供会话生命周期元数据：sessionId、转录片段、客户端委托元数据、累积语音用量、输入静音、terminationReason，以及待确认/已确认/未确认的最终状态。转录片段可能重叠或延迟到达，并不是完整轮次。
- `connect` (`(options?: { stream?: MediaStream; capture?: boolean }) => Promise<void>`): 启动所选连接。连续 Live 和 Mistral 会话默认获取麦克风音频；使用 capture: false 可退出采集。在这些路径中，提供的轨道仍归调用方所有。不带参数的重载仍可用作事件处理函数。
- `close` (`(options?: { eventId?: string }) => Promise<void>`): 停止采集/提交，并在受支持时等待有期限的优雅结束。供应商自有传输会等待会话清理。对于 Live，请检查 session.finalization 以确认用量；模型不支持关闭确认时会立即断开连接。
- `disconnect` (`() => void`): 立即释放传输及自有媒体资源。供应商自有传输会发起服务器端清理，但不会等待。除非收到供应商的终止事件，否则会将最新用量保留为未确认状态。
- `addToolOutput` (`(callId: string, result: unknown) => void`): 仅适用于基于轮次的对话：将工具结果提交回实时供应商。连续 Live 会话拒绝该控制；请改用 sendEvent 追加由应用处理的客户端委托结果。
- `sendEvent` (`(event: Experimental_RealtimeClientEvent) => Promise<void>`): 按顺序发送归一化命令。在本地序列化/提交后 resolve，而非供应商接受后。验证可能同步抛错；异步发送失败会 reject，并通过 onError 报告。Live 上下文/结果通过 context-append 发送，使用已知客户端委托 ID 或 null。
- `sendTextMessage` (`(text: string) => void`): 仅适用于基于轮次的对话：发送用户文本并请求响应。连续 Live 会话拒绝该控制。应用自行管理文本对话，并通过 sendEvent 提供 Live 上下文。
- `sendAudio` (`(base64Audio: string) => void`): 通过 WebSocket 将 base64 编码的音频数据块发送到供应商输入音频缓冲区。WebRTC 使用媒体轨道，拒绝 JSON 音频命令。
- `commitAudio` (`() => void`): 仅适用于基于轮次的对话：提交供应商的输入音频缓冲区。
- `clearAudioBuffer` (`() => void`): 仅适用于基于轮次的对话：清空供应商的输入音频缓冲区。
- `requestResponse` (`(options?: { modalities?: string[] }) => void`): 仅适用于基于轮次的对话：请求新的模型响应。
- `cancelResponse` (`() => void`): 仅适用于基于轮次的对话：取消活动模型响应。
- `startAudioCapture` (`(stream: MediaStream) => void`): 使用提供的 MediaStream 开始或替换采集。Live 路径借用轨道；现有传统采集 API 保有其提供的流的所有权。异步接入失败通过 onError 报告。
- `stopAudioCapture` (`() => void`): 停止本地采集并释放 SDK 自有的麦克风轨道。调用方自有的 Live 轨道仅会分离。不改变供应商输入静音状态。
- `resumeAudioCapture` (`() => Promise<void>`): 重新开始采集，复用提供的 Live 流或获取新的 SDK 自有麦克风。不重新连接供应商。
- `stopPlayback` (`() => void`): 停止队列中的模型音频播放。
- `resumePlayback` (`() => Promise<void>`): 在中断、挂起或缓冲区溢出后重试浏览器播放。不会重放已丢弃的过时音频。

## 工具调用 {#tool-calling}

对于 `gpt-realtime` 等基于轮次的模型，工具执行由客户端驱动。使用 `onToolCall` 处理工具调用并返回工具输出。在回调更新时保持模型稳定：

```tsx
const model = openai.experimental_realtime('gpt-realtime');

function WeatherConversation() {
  const realtime = experimental_useRealtime({
    model,
    api: { token: '/api/realtime/setup' },
    onToolCall: async ({ toolCall }) => {
      if (toolCall.toolName === 'getWeather') {
        const response = await fetch('/api/weather', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(toolCall.args),
        });

        return response.json();
      }
    },
  });
  return <button onClick={realtime.connect}>Connect</button>;
}
```

对于需要用户交互的工具，从 `onToolCall` 返回 `undefined`，之后再调用 `addToolOutput`。

基于轮次的供应商保留自动继续的行为。Live 使用前面描述的由应用处理的客户端委托流程，而不是这些工具回调或轮次控制函数。

未完成命令的数量限制与保留的近期 ID 历史记录独立。已完成的工作不会造成会话生命周期的命令配额限制。使用新 ID，并在应用中进行持久的操作去重；有限的历史记录并不保证整个会话内恰好执行一次。

## 采集所有权 {#capture-ownership}

SDK 获取的轨道会在停止本地采集或清理时停止。调用方自有的 Live 轨道会被分离，但不会停止或禁用。`stopAudioCapture()` 控制本地硬件采集；供应商的 `input-audio-mute` 控制远程音频处理，其状态通过确认事件跟踪。二者是独立的操作：协议静音不会释放麦克风，恢复本地采集也不会取消供应商输入静音。使用 `resumeAudioCapture()` 复用调用方提供的流，或获取新的 SDK 自有麦克风，无需重新连接。应用仍然负责在不再使用自己的轨道时将其停止。

`isCapturing` 反映 SDK 采集控制以及所选音频轨道上的事件；它不会持续观察调用方自有媒体。给 `track.enabled` 赋值不会发出事件，调用 `track.stop()` 也不会发出 `ended` 事件。在外部改变借用轨道后，调用 `startAudioCapture(stream)` 或 `resumeAudioCapture()` 刷新采集状态并按需重新接入。如果轨道已停止，请提供包含活动音频轨道的流；停止的轨道无法重新启动。SDK 不会轮询外部轨道状态。

## 实验性兼容性 {#experimental-compatibility}

此次更新添加显式的中继选项，并将实验性 `sendEvent` 改为返回 Promise。现有令牌初始化方式和不带参数的 `connect` 调用仍受支持。新会话状态使用 `session`，而非以供应商品牌命名的状态对象。

通用实时模型使用者必须在调用可选连接方法之前检查它们是否存在。模型接口和事件联合类型是实验性的；外部穷尽式 switch 可能需要处理新增事件。OpenAI 对 Realtime 和 Live 模型均使用 `experimental_realtime`，并针对未知或提前体验的 Live 模型 ID 提供供应商专用的 `{ api: 'live' }` 覆盖选项。该工厂选项选择供应商 API；Hook 的 `api.websocket` 选项选择应用的传输端点。OpenAI Live 启动选项以 `Experimental_OpenAIRealtimeModelLiveOptions` 导出。

使用服务器支持的应用专用工具端点的完整示例，参见[实时交互](/zh-doc-ai-sdk/docs/ai-sdk-core/realtime/#tool-calling)。

## 延伸阅读 {#ai-sdk-read-more}

- [pruneMessages](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/prune-messages/)：pruneMessages 的 API 参考。
- [createUIMessageStream](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/create-ui-message-stream/)：createUIMessageStream 的 API 参考。
- [createUIMessageStreamResponse](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/create-ui-message-stream-response/)：createUIMessageStreamResponse 的 API 参考。
- [pipeUIMessageStreamToResponse](/zh-doc-ai-sdk/docs/reference/ai-sdk-ui/pipe-ui-message-stream-to-response/)：了解如何使用 pipeUIMessageStreamToResponse 辅助函数将流式数据传输到 ServerResponse 对象。
