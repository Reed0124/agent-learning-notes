## MCP Basics
MCP = Model Context Protocol (模型上下文协议)

### function
客户端-服务端架构：一个 MCP Server 负责暴露工具、数据源等能力；一个 MCP Client（如 AI Agent）负责发现、选择并调用这些工具。

### protocol
mcp协议有两种基本方式，一种是基于本地的stdio，一种是基于网络的http

