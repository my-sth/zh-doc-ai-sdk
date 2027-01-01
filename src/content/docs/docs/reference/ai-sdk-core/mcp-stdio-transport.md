---
title: "StdioMCPTransport"
slug: "docs/reference/ai-sdk-core/mcp-stdio-transport"
original: "https://ai-sdk.dev/docs/reference/ai-sdk-core/mcp-stdio-transport"
sourceHash: "128039a8e5f3160649eb5e1ee426c8146e53139c67a855e99c43c1149b5cb3aa"
---

创建一个传输层，使模型上下文协议（Model Context Protocol，MCP）客户端可以使用标准输入和标准输出流与 MCP 服务端通信。此传输层仅支持 Node.js 环境。

`Experimental_StdioMCPTransport` 是 `StdioMCPTransport` 已弃用的别名。

## 导入 {#import}

```
import { StdioMCPTransport } from "@ai-sdk/mcp/mcp-stdio"
```

## API 签名 {#api-signature}

### 参数 {#parameters}

- `config` (`StdioConfig`)：MCP 客户端的配置。
  - `StdioConfig`
    - `command` (`string`)：运行 MCP 服务端的命令。
    - `args?` (`string[]`)：传递给 MCP 服务端的参数。
    - `env?` (`Record<string, string>`)：为 MCP 服务端设置的环境变量。
    - `stderr?` (`IOType | Stream | number`)：将 MCP 服务端的标准错误输出写入的流。
    - `cwd?` (`string`)：MCP 服务端的当前工作目录。

## 延伸阅读 {#ai-sdk-read-more}

- [jsonSchema](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/json-schema/)：用于创建 JSON Schema 的辅助函数。
- [zodSchema](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/zod-schema/)：用于创建 Zod Schema 的辅助函数。
- [valibotSchema](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/valibot-schema/)：用于创建 Valibot Schema 的辅助函数。
- [Output](/zh-doc-ai-sdk/docs/reference/ai-sdk-core/output/)：Output 的 API 参考。
