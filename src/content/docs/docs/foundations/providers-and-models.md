---
title: "供应商与模型"
slug: "docs/foundations/providers-and-models"
original: "https://ai-sdk.dev/docs/foundations/providers-and-models"
sourceHash: "9b9535c697d68843f1288e6913e245ba06c316a38f253749facf3fa59b6eaa42"
---

OpenAI、Anthropic 等公司（供应商）通过各自的 API，提供一系列拥有不同优势与能力的大语言模型（LLM）。

每家供应商与其模型交互的方式通常各不相同。这不仅增加了更换供应商的复杂度，也提高了被单一供应商锁定的风险。

为了解决这些问题，AI SDK Core 通过[语言模型规范](https://github.com/vercel/ai/tree/main/packages/provider/src/language-model/v4)提供一种与 LLM 交互的标准方式，将供应商之间的差异抽象起来。借助这一统一接口，你可以轻松切换不同的供应商，同时始终使用相同的 API。

下面是 AI SDK 供应商架构的概览：

![展示 AI SDK Core API、供应商规范及供应商实现的架构图](https://ai-sdk.dev/images/ai-sdk-diagram.png)

## AI SDK 供应商 {#ai-sdk-providers}

AI SDK 自带多种供应商，你可以使用它们与不同的语言模型进行交互：

- [xAI Grok 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/xai) (`@ai-sdk/xai`)
- [OpenAI 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/openai) (`@ai-sdk/openai`)
- [Azure OpenAI 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/azure) (`@ai-sdk/azure`)
- [Anthropic 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) (`@ai-sdk/anthropic`)
- [Amazon Bedrock 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/amazon-bedrock) (`@ai-sdk/amazon-bedrock`)
- [Google 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/google) (`@ai-sdk/google`)
- [Google Vertex 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/google-vertex) (`@ai-sdk/google-vertex`)
- [Mistral 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/mistral) (`@ai-sdk/mistral`)
- [Together.ai 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/togetherai) (`@ai-sdk/togetherai`)
- [Cohere 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/cohere) (`@ai-sdk/cohere`)
- [Fireworks 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/fireworks) (`@ai-sdk/fireworks`)
- [DeepInfra 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/deepinfra) (`@ai-sdk/deepinfra`)
- [DeepSeek 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/deepseek) (`@ai-sdk/deepseek`)
- [Cerebras 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/cerebras) (`@ai-sdk/cerebras`)
- [Groq 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/groq) (`@ai-sdk/groq`)
- [Perplexity 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/perplexity) (`@ai-sdk/perplexity`)
- [ElevenLabs 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/elevenlabs) (`@ai-sdk/elevenlabs`)
- [Hume 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/hume) (`@ai-sdk/hume`)
- [Rev.ai 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/revai) (`@ai-sdk/revai`)
- [Deepgram 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/deepgram) (`@ai-sdk/deepgram`)
- [Gladia 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/gladia) (`@ai-sdk/gladia`)
- [AssemblyAI 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/assemblyai) (`@ai-sdk/assemblyai`)
- [Baseten 供应商](https://ai-sdk.dev/providers/ai-sdk-providers/baseten) (`@ai-sdk/baseten`)

还可以通过 [OpenAI 兼容供应商](https://ai-sdk.dev/providers/openai-compatible-providers)使用与 OpenAI 兼容的 API：

- [LM Studio](https://ai-sdk.dev/providers/openai-compatible-providers/lmstudio)
- [Heroku](https://ai-sdk.dev/providers/openai-compatible-providers/heroku)

我们的[语言模型规范](https://github.com/vercel/ai/tree/main/packages/provider/src/language-model/v4)以开源软件包的形式发布，你可以借此创建[自定义供应商](https://ai-sdk.dev/providers/community-providers/custom-providers)。

开源社区已经创建了以下供应商：

- [Ollama 供应商](https://ai-sdk.dev/providers/community-providers/ollama) (`ollama-ai-provider`)
- [FriendliAI 供应商](https://ai-sdk.dev/providers/community-providers/friendliai) (`@friendliai/ai-provider`)
- [Portkey 供应商](https://ai-sdk.dev/providers/community-providers/portkey) (`@portkey-ai/vercel-provider`)
- [Cloudflare Workers AI 供应商](https://ai-sdk.dev/providers/community-providers/cloudflare-workers-ai) (`workers-ai-provider`)
- [OpenRouter 供应商](https://ai-sdk.dev/providers/community-providers/openrouter) (`@openrouter/ai-sdk-provider`)
- [Apertis 供应商](https://ai-sdk.dev/providers/community-providers/apertis) (`@apertis/ai-sdk-provider`)
- [Aihubmix 供应商](https://ai-sdk.dev/providers/community-providers/aihubmix) (`@aihubmix/ai-sdk-provider`)
- [Requesty 供应商](https://ai-sdk.dev/providers/community-providers/requesty) (`@requesty/ai-sdk`)
- [Crosshatch 供应商](https://ai-sdk.dev/providers/community-providers/crosshatch) (`@crosshatch/ai-provider`)
- [Mixedbread 供应商](https://ai-sdk.dev/providers/community-providers/mixedbread) (`mixedbread-ai-provider`)
- [Voyage AI 供应商](https://ai-sdk.dev/providers/community-providers/voyage-ai) (`voyage-ai-provider`)
- [Mem0 供应商](https://ai-sdk.dev/providers/community-providers/mem0) (`@mem0/vercel-ai-provider`)
- [Letta 供应商](https://ai-sdk.dev/providers/community-providers/letta) (`@letta-ai/vercel-ai-sdk-provider`)
- [Hindsight 供应商](https://ai-sdk.dev/providers/community-providers/hindsight) (`@vectorize-io/hindsight-ai-sdk`)
- [Supermemory 供应商](https://ai-sdk.dev/providers/community-providers/supermemory) (`@supermemory/tools`)
- [Redis Agent Memory 供应商](https://ai-sdk.dev/providers/community-providers/redis-agent-memory) (`@redis/vercel-ai-sdk`)
- [Membase 供应商](https://ai-sdk.dev/providers/community-providers/membase) (`@membaseai/vercel-ai-sdk`)
- [Spark 供应商](https://ai-sdk.dev/providers/community-providers/spark) (`spark-ai-provider`)
- [AnthropicVertex 供应商](https://ai-sdk.dev/providers/community-providers/anthropic-vertex-ai) (`anthropic-vertex-ai`)
- [LangDB 供应商](https://ai-sdk.dev/providers/community-providers/langdb) (`@langdb/vercel-provider`)
- [Dify 供应商](https://ai-sdk.dev/providers/community-providers/dify) (`dify-ai-provider`)
- [Sarvam 供应商](https://ai-sdk.dev/providers/community-providers/sarvam) (`sarvam-ai-provider`)
- [Claude Code 供应商](https://ai-sdk.dev/providers/community-providers/claude-code) (`ai-sdk-provider-claude-code`)
- [Browser AI 供应商](https://ai-sdk.dev/providers/community-providers/browser-ai) (`browser-ai`)
- [Gemini CLI 供应商](https://ai-sdk.dev/providers/community-providers/gemini-cli) (`ai-sdk-provider-gemini-cli`)
- [A2A 供应商](https://ai-sdk.dev/providers/community-providers/a2a) (`a2a-ai-provider`)
- [SAP AI Core 供应商](https://ai-sdk.dev/providers/community-providers/sap-ai) (`@jerome-benoit/sap-ai-provider`)
- [AI/ML API 供应商](https://ai-sdk.dev/providers/community-providers/aimlapi) (`@ai-ml.api/aimlapi-vercel-ai`)
- [MCP Sampling 供应商](https://ai-sdk.dev/providers/community-providers/mcp-sampling) (`@mcpc-tech/mcp-sampling-ai-provider`)
- [ACP 供应商](https://ai-sdk.dev/providers/community-providers/acp) (`@mcpc-tech/acp-ai-provider`)
- [OpenCode 供应商](https://ai-sdk.dev/providers/community-providers/opencode-sdk) (`ai-sdk-provider-opencode-sdk`)
- [Codex CLI 供应商](https://ai-sdk.dev/providers/community-providers/codex-cli) (`ai-sdk-provider-codex-cli`)
- [Soniox 供应商](https://ai-sdk.dev/providers/community-providers/soniox) (`@soniox/vercel-ai-sdk-provider`)
- [Zhipu (Z.AI) 供应商](https://ai-sdk.dev/providers/community-providers/zhipu) (`zhipu-ai-provider`)
- [OLLM 供应商](https://ai-sdk.dev/providers/community-providers/ollm) (`@ofoundation/ollm`)
- [ZeroEntropy 供应商](https://ai-sdk.dev/providers/community-providers/zeroentropy) (`zeroentropy-ai-provider`)
- [Crusoe 供应商](https://ai-sdk.dev/providers/community-providers/crusoe) (`crusoe-ai-provider`)
- [Neon AI Gateway 供应商](https://ai-sdk.dev/providers/community-providers/neon-ai-gateway) (`@neon/ai-sdk-provider`)
- [Interfaze 供应商](https://ai-sdk.dev/providers/community-providers/interfaze) (`@interfaze-ai/ai-sdk`)
- [Telnyx 供应商](https://ai-sdk.dev/providers/community-providers/telnyx) (`@telnyx/ai-sdk-provider`)
- [ZeroGPU 供应商](https://ai-sdk.dev/providers/community-providers/zerogpu) (`@zerogpu/ai-sdk-provider`)
- [Upstash AgentKit 供应商](https://ai-sdk.dev/providers/community-providers/upstash-agentkit) (`@upstash/agentkit-ai-sdk`)
- [deAPI 供应商](https://ai-sdk.dev/providers/community-providers/deapi) (`@deapi/ai-sdk-provider`)

## 自行托管的模型 {#self-hosted-models}

可以通过以下供应商访问自行托管的模型：

- [Ollama 供应商](https://ai-sdk.dev/providers/community-providers/ollama)
- [LM Studio](https://ai-sdk.dev/providers/openai-compatible-providers/lmstudio)
- [Baseten](https://ai-sdk.dev/providers/ai-sdk-providers/baseten)
- [Browser AI](https://ai-sdk.dev/providers/community-providers/browser-ai)

此外，任何支持 OpenAI 规范的自行托管供应商，都可以与 [OpenAI 兼容供应商](https://ai-sdk.dev/providers/openai-compatible-providers)一同使用。

## 模型能力 {#model-capabilities}

各家 AI 供应商支持的语言模型不同，这些模型也具有不同的能力。以下是一些热门模型的能力对照：

| 供应商 | 模型 | 图像输入 | 对象生成 | 工具调用 | 工具调用流式传输 |
| -------------------------------------------------- | ------------------------------------------- | ----------- | ----------------- | ---------- | -------------- |
| [xAI Grok](https://ai-sdk.dev/providers/ai-sdk-providers/xai)        | `grok-4.7`                                  | ✓           | ✓                 | ✓          | ✓              |
| [xAI Grok](https://ai-sdk.dev/providers/ai-sdk-providers/xai)        | `grok-4.6`                                  | ✓           | ✓                 | ✓          | ✓              |
| [xAI Grok](https://ai-sdk.dev/providers/ai-sdk-providers/xai)        | `grok-4.5`                                  | ✓           | ✓                 | ✓          | ✓              |
| [xAI Grok](https://ai-sdk.dev/providers/ai-sdk-providers/xai)        | `grok-4.20-reasoning`                       | ✓           | ✓                 | ✓          | ✓              |
| [xAI Grok](https://ai-sdk.dev/providers/ai-sdk-providers/xai)        | `grok-4.20-non-reasoning`                   | ✓           | ✓                 | ✓          | ✓              |
| [xAI Grok](https://ai-sdk.dev/providers/ai-sdk-providers/xai)        | `grok-4-1`                                  | ✗           | ✓                 | ✓          | ✓              |
| [xAI Grok](https://ai-sdk.dev/providers/ai-sdk-providers/xai)        | `grok-4`                                    | ✓           | ✓                 | ✓          | ✓              |
| [xAI Grok](https://ai-sdk.dev/providers/ai-sdk-providers/xai)        | `grok-3-mini`                               | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-6.3-astra`                             | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-6.2-astra`                             | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-6.2-sol`                               | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-6-astra`                               | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-6.1-sol`                               | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-6.1-terra`                             | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-6-luna`                                | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-6-sol`                                 | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5.6`                                   | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5.6-luna`                              | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5.6-sol`                               | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5.6-terra`                             | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5.5`                                   | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5.4-pro`                               | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5.4`                                   | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5.4-mini`                              | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5.4-nano`                              | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5.3-chat-latest`                       | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5.2-pro`                               | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5.2-chat-latest`                       | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5.2`                                   | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5.1-codex-mini`                        | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5.1-codex`                             | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5.1-chat-latest`                       | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5.1`                                   | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5-pro`                                 | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5`                                     | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5-mini`                                | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5-nano`                                | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5-codex`                               | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-5-chat-latest`                         | ✓           | ✗                 | ✗          | ✗              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-4.1`                                   | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-4.1-mini`                              | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-4.1-nano`                              | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-4o`                                    | ✓           | ✓                 | ✓          | ✓              |
| [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai)       | `gpt-4o-mini`                               | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-opus-5-6`                           | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-opus-5-5`                           | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-opus-5`                             | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-sonnet-5-6`                         | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-sonnet-5-5`                         | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-sonnet-5`                           | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-haiku-5-5`                          | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-fable-5-2`                          | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-fable-5-1`                          | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-fable-5`                            | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-opus-4-8`                           | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-opus-4-7`                           | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-opus-4-6`                           | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-sonnet-4-6`                         | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-opus-4-5`                           | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-haiku-4-5`                          | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-sonnet-4-5`                         | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-opus-4-1`                           | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-opus-4-0`                           | ✓           | ✓                 | ✓          | ✓              |
| [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) | `claude-sonnet-4-0`                         | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-nano-banana-3`                      | ✓           | ✗                 | ✗          | ✗              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-nano-banana-2.1`                    | ✓           | ✗                 | ✗          | ✗              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-4-argon`                            | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-4-carbon`                           | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-4-hydrogen`                         | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-4-neon`                             | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-3.8-flash`                          | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-3.7-flash`                          | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-3.6-flash`                          | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-3.5-flash`                          | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-3.5-flash-lite`                     | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-3.1-pro-preview`                    | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-3.1-flash-image-preview`            | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-3.1-flash-lite-preview`             | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-3-pro-preview`                      | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-3-pro-image-preview`                | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-3-flash-preview`                    | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-2.5-pro`                            | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-2.5-flash`                          | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-2.5-flash-lite`                     | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-2.5-flash-lite-preview-06-17`       | ✓           | ✓                 | ✓          | ✓              |
| [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google)       | `gemini-2.0-flash`                          | ✓           | ✓                 | ✓          | ✓              |
| [Mistral](https://ai-sdk.dev/providers/ai-sdk-providers/mistral)     | `labs-leanstral-1-5`                        | ✓           | ✓                 | ✓          | ✓              |
| [Mistral](https://ai-sdk.dev/providers/ai-sdk-providers/mistral)     | `magistral-medium-latest`                   | ✓           | ✓                 | ✓          | ✓              |
| [Mistral](https://ai-sdk.dev/providers/ai-sdk-providers/mistral)     | `magistral-small-latest`                    | ✓           | ✓                 | ✓          | ✓              |
| [Mistral](https://ai-sdk.dev/providers/ai-sdk-providers/mistral)     | `ministral-14b-latest`                      | ✓           | ✓                 | ✓          | ✓              |
| [Mistral](https://ai-sdk.dev/providers/ai-sdk-providers/mistral)     | `ministral-8b-latest`                       | ✓           | ✓                 | ✓          | ✓              |
| [Mistral](https://ai-sdk.dev/providers/ai-sdk-providers/mistral)     | `mistral-large-latest`                      | ✓           | ✓                 | ✓          | ✓              |
| [Mistral](https://ai-sdk.dev/providers/ai-sdk-providers/mistral)     | `mistral-medium-latest`                     | ✓           | ✓                 | ✓          | ✓              |
| [Mistral](https://ai-sdk.dev/providers/ai-sdk-providers/mistral)     | `mistral-small-latest`                      | ✓           | ✓                 | ✓          | ✓              |
| [Mistral](https://ai-sdk.dev/providers/ai-sdk-providers/mistral)     | `voxtral-small-latest`                      | ✗           | ✓                 | ✓          | ✓              |
| [Mistral](https://ai-sdk.dev/providers/ai-sdk-providers/mistral)     | `zai-glm-5-2`                               | ✗           | ✓                 | ✓          | ✓              |
| [DeepSeek](https://ai-sdk.dev/providers/ai-sdk-providers/deepseek)   | `deepseek-v4-flash`                         | ✗           | ✓                 | ✓          | ✓              |
| [DeepSeek](https://ai-sdk.dev/providers/ai-sdk-providers/deepseek)   | `deepseek-v4-pro`                           | ✗           | ✓                 | ✓          | ✓              |
| [Cerebras](https://ai-sdk.dev/providers/ai-sdk-providers/cerebras)   | `gpt-oss-120b`                              | ✗           | ✓                 | ✓          | ✓              |
| [Cerebras](https://ai-sdk.dev/providers/ai-sdk-providers/cerebras)   | `gemma-4-31b`                               | ✓           | ✓                 | ✓          | ✓              |
| [Groq](https://ai-sdk.dev/providers/ai-sdk-providers/groq)           | `meta-llama/llama-4-scout-17b-16e-instruct` | ✓           | ✓                 | ✓          | ✓              |
| [Groq](https://ai-sdk.dev/providers/ai-sdk-providers/groq)           | `llama-3.3-70b-versatile`                   | ✗           | ✓                 | ✓          | ✓              |
| [Groq](https://ai-sdk.dev/providers/ai-sdk-providers/groq)           | `llama-3.1-8b-instant`                      | ✗           | ✓                 | ✓          | ✓              |
| [Groq](https://ai-sdk.dev/providers/ai-sdk-providers/groq)           | `mixtral-8x7b-32768`                        | ✗           | ✓                 | ✓          | ✓              |
| [Groq](https://ai-sdk.dev/providers/ai-sdk-providers/groq)           | `gemma2-9b-it`                              | ✗           | ✓                 | ✓          | ✓              |

这张表并未穷尽所有模型。有关更多模型，请参阅各供应商的文档页面或网站。
