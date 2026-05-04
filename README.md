# GitHub Agent

A repository exploring **Model Context Protocol (MCP)** — the open standard that enables AI models to connect with external tools, data sources, and services.

---

## What is Model Context Protocol (MCP)?

**Model Context Protocol (MCP)** is an open standard introduced by Anthropic in November 2024. It provides a universal, structured way for AI language models (like Claude, GPT, etc.) to communicate with external systems — such as databases, APIs, file systems, and custom tools — in a consistent and secure manner.

Think of MCP as a **USB-C port for AI**: just as USB-C provides a standardized interface for connecting devices, MCP provides a standardized interface for connecting AI models to the tools and data they need.

---

## Why MCP Matters

Before MCP, every AI integration required custom, one-off implementations. Developers had to write bespoke connectors for each combination of AI model and external service. This led to:

- **Fragmentation**: No consistent way to describe tools or pass context
- **Duplication of effort**: Every team solved the same integration problems independently
- **Security risks**: Ad-hoc integrations lacked standardized permission models
- **Poor scalability**: Adding a new tool meant rewriting integration logic

MCP solves these problems by defining a universal protocol that any AI model and any tool can implement once and interoperate seamlessly.

---

## Core Architecture

MCP uses a **client-server architecture** with three primary roles:

### 1. MCP Host
The application that contains or orchestrates the AI model (e.g., Cursor IDE, Claude Desktop, a custom chatbot). The host manages connections to MCP servers and routes requests.

### 2. MCP Client
A protocol client embedded in the host that maintains a 1:1 connection with an MCP server. It handles the communication layer (message formatting, transport, lifecycle).

### 3. MCP Server
A lightweight program that exposes specific capabilities — tools, resources, or prompts — to the AI model via the MCP protocol. Servers can be local processes or remote services.

```
┌─────────────────────────────────────┐
│            MCP Host                 │
│  (e.g., Cursor IDE, Claude Desktop) │
│                                     │
│  ┌──────────┐    ┌──────────┐       │
│  │MCP Client│    │MCP Client│       │
│  └────┬─────┘    └────┬─────┘       │
└───────┼──────────────┼─────────────┘
        │              │
        ▼              ▼
┌───────────┐   ┌───────────────┐
│MCP Server │   │  MCP Server   │
│(GitHub)   │   │(File System)  │
└───────────┘   └───────────────┘
```

---

## Key Primitives

MCP defines three core primitives that servers can expose:

### Tools
Executable functions the AI model can invoke. Tools allow the model to **take actions** in the world.

- Examples: `create_file`, `search_web`, `query_database`, `send_email`
- Each tool has a name, description, and a JSON Schema defining its input parameters
- The model decides when and how to call tools based on context

### Resources
Read-only data sources the AI model can access for additional context.

- Examples: file contents, database records, API responses, documentation pages
- Resources are identified by URIs (e.g., `file:///path/to/file`, `github://repo/README.md`)
- They provide **context** to the model without triggering side effects

### Prompts
Pre-defined prompt templates or workflows that servers expose to the host.

- Examples: code review templates, debugging workflows, summarization prompts
- Allow servers to guide the AI toward specific behaviors or tasks
- Can be parameterized and reused across sessions

---

## Transport Layer

MCP supports multiple transport mechanisms:

| Transport | Description | Use Case |
|-----------|-------------|----------|
| **stdio** | Communication over standard input/output | Local processes, CLI tools |
| **HTTP + SSE** | HTTP with Server-Sent Events for streaming | Remote servers, cloud services |
| **WebSocket** | Full-duplex communication channel | Real-time, bidirectional use cases |

---

## MCP Message Types

MCP uses **JSON-RPC 2.0** as its message format. Key message types include:

- `initialize` — Establish connection and negotiate capabilities
- `tools/list` — Discover available tools from the server
- `tools/call` — Invoke a specific tool with arguments
- `resources/list` — List available resources
- `resources/read` — Read the contents of a resource
- `prompts/list` — List available prompt templates
- `prompts/get` — Retrieve a specific prompt template

---

## Security Model

MCP is designed with security as a first-class concern:

- **Explicit consent**: Users must approve server connections and tool invocations
- **Least privilege**: Servers only expose what they need to; the model only gets what it requests
- **Isolation**: Each MCP server runs in its own process, limiting blast radius
- **No ambient authority**: The model cannot act beyond the tools explicitly provided
- **Auditability**: All tool calls and resource accesses can be logged and reviewed

---

## Popular MCP Servers

The MCP ecosystem includes a growing library of pre-built servers:

| Server | Description |
|--------|-------------|
| **GitHub** | Manage repos, issues, PRs, and code |
| **File System** | Read/write local files and directories |
| **PostgreSQL** | Query and manage PostgreSQL databases |
| **Slack** | Send messages and interact with Slack workspaces |
| **Google Maps** | Location search, directions, and geocoding |
| **Brave Search** | Web search via Brave's API |
| **Puppeteer** | Browser automation and web scraping |
| **Sentry** | Error monitoring and debugging |
| **Linear** | Project and issue tracking |
| **Datadog** | Metrics, logs, and observability |

---

## Building an MCP Server

Here's a minimal example of an MCP server in Python using the official SDK:

```python
from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp.types import Tool, TextContent

app = Server("my-mcp-server")

@app.list_tools()
async def list_tools() -> list[Tool]:
    return [
        Tool(
            name="say_hello",
            description="Returns a greeting message",
            inputSchema={
                "type": "object",
                "properties": {
                    "name": {"type": "string", "description": "Name to greet"}
                },
                "required": ["name"]
            }
        )
    ]

@app.call_tool()
async def call_tool(name: str, arguments: dict) -> list[TextContent]:
    if name == "say_hello":
        return [TextContent(type="text", text=f"Hello, {arguments['name']}!")]
    raise ValueError(f"Unknown tool: {name}")

if __name__ == "__main__":
    import asyncio
    asyncio.run(stdio_server(app))
```

---

## MCP in Cursor IDE

Cursor has native support for MCP servers. You can configure them in your Cursor settings under **Settings → MCP**. Once connected, the AI agent in Cursor can:

- Call tools on any connected MCP server
- Read resources to gather context
- Chain multiple tool calls across servers in a single session

Example `mcp.json` configuration:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "your_token_here"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"]
    }
  }
}
```

---

## Resources & Further Reading

- [MCP Official Documentation](https://modelcontextprotocol.io)
- [MCP Specification (GitHub)](https://github.com/modelcontextprotocol/specification)
- [Anthropic MCP Announcement](https://www.anthropic.com/news/model-context-protocol)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)

---

## License

MIT License — see [LICENSE](LICENSE) for details.
