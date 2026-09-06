# MCP Clients List — Every App That Supports the Model Context Protocol

A curated list of every **MCP client** — every desktop app, IDE, CLI, browser extension, and SDK that can connect to Model Context Protocol servers. Updated as new clients ship.

> Looking for MCP *servers* to connect from these clients? Browse the registry at [MCPfinder.org](https://mcpfinder.org).

**Last updated:** 2026-05-11 · **Clients tracked:** 25+ · **Status:** community-maintained

---

## What is an MCP client?

An MCP client is any application that consumes [Model Context Protocol](https://modelcontextprotocol.io) servers. Where servers expose tools, resources, and prompts, clients give the LLM (and the user) a way to use them.

The protocol's value comes from its bipartite design: one server can be consumed by many clients, and one client can connect to many servers. Pick the client that fits your workflow; the servers travel with you.

---

## Contents

- [Comparison table](#comparison-table)
- [Desktop clients](#desktop-clients)
- [Code editors and IDEs with MCP](#code-editors-and-ides-with-mcp)
- [Terminal and CLI clients](#terminal-and-cli-clients)
- [Browser extensions](#browser-extensions)
- [Hosted and web clients](#hosted-and-web-clients)
- [Client SDKs (build your own)](#client-sdks-build-your-own)
- [Pick the right client for your use case](#pick-the-right-client-for-your-use-case)
- [Contributing](#contributing)

---

## Comparison table

| Client | Type | Platforms | Pricing | MCP support |
|--------|------|-----------|---------|-------------|
| **Claude Desktop** | Desktop | macOS, Windows | Free + Pro tier | Native, reference impl. |
| **Cursor** | IDE | macOS, Windows, Linux | Free + Pro | Native |
| **Cline** | VS Code ext. | Anywhere VS Code runs | Free | Native |
| **Continue** | VS Code / JetBrains ext. | Cross-IDE | Free + Hub | Native |
| **Zed** | IDE | macOS, Linux | Free | Native |
| **Windsurf** | IDE (Codeium) | macOS, Windows, Linux | Free + Pro | Native |
| **Sourcegraph Cody** | IDE plugin | VS Code, JetBrains, Neovim | Free + Pro | Native |
| **5ire** | Desktop | macOS, Windows, Linux | Free, OSS | Native |
| **FLUJO** | Self-hosted web | Browser; Windows, macOS, Linux host | Free, OSS (MIT) | Native |
| **LibreChat** | Self-hosted web | Browser | Free, OSS | Plugin |
| **TypingMind** | Hosted web | Browser | Paid | Native |
| **Claude Code** | CLI | macOS, Windows, Linux | API metered | Native |
| **OpenWebUI** | Self-hosted web | Browser | Free, OSS | Plugin |

---

## Desktop clients

### Claude Desktop

[Download](https://claude.ai/download) · Reference implementation from Anthropic.

The fastest path to working with MCP. Configure servers in `claude_desktop_config.json` and they appear in Claude's tool list on next launch.

- **Platforms:** macOS, Windows (Linux unofficial)
- **MCP support:** Native, stable for 12+ months
- **Best for:** general-purpose chat with tools; non-developers
- **Limitations:** no extension marketplace; config is JSON-only

### 5ire

[5ire.app](https://5ire.app) · Open-source cross-platform MCP client.

A community alternative to Claude Desktop, supporting multiple LLM providers (Claude, OpenAI, local models). Cleaner for power users who want to swap models.

- **Platforms:** macOS, Windows, Linux
- **License:** AGPL
- **Best for:** developers who want one client across providers

---

## Code editors and IDEs with MCP

### Cursor

[cursor.com](https://cursor.com) · AI-first code editor (VS Code fork).

Cursor was one of the first IDEs to ship native MCP support. Configure under Settings → MCP. Cursor's agent mode uses MCP tools alongside its own code-aware actions.

- **Best for:** professional coding with AI assistance
- **MCP quirk:** Cursor automatically restarts MCP servers on file changes — convenient for development, sometimes surprising in prod

### Cline

[github.com/cline/cline](https://github.com/cline/cline) · Autonomous coding agent for VS Code (formerly Claude Dev).

A VS Code extension that runs as an agent — plans, executes shell commands, reads/writes files, calls MCP tools. Native MCP support since v3.

- **Best for:** agentic workflows, multi-step code changes
- **MCP integration:** picks tools automatically based on user intent

### Continue

[continue.dev](https://continue.dev) · Open-source AI assistant for VS Code + JetBrains.

Continue lets you mix-and-match LLM providers, RAG sources, and MCP servers per workspace. Heavier-weight than Cline but more configurable.

- **Best for:** teams who want shared, version-controlled AI configs

### Zed

[zed.dev](https://zed.dev) · Collaborative editor from the Atom team.

Zed shipped MCP support as part of its assistant feature. Native, fast, no extension required.

- **Best for:** macOS / Linux developers who want a non-Electron editor

### Windsurf

[codeium.com/windsurf](https://codeium.com/windsurf) · Codeium's AI IDE.

Native MCP, agent mode ("Cascade"). The closest competitor to Cursor in feature scope.

- **Best for:** Cursor-style workflows on a different pricing model

### Sourcegraph Cody

[sourcegraph.com/cody](https://sourcegraph.com/cody) · Code intelligence + AI.

Cody's strength is repo-wide code context (Sourcegraph's bread and butter); MCP support is newer but reliable.

- **Best for:** large-codebase code search + AI

---

## Terminal and CLI clients

### Claude Code

[Anthropic's CLI](https://docs.claude.com/en/docs/agents-and-tools/claude-code/overview). Runs in the terminal, calls MCP servers, edits files, runs commands.

- **Best for:** developers who live in the terminal
- **MCP config:** shares the same `mcpServers` format

### mcp-cli

[github.com/wong2/mcp-cli](https://github.com/wong2/mcp-cli) · Lightweight MCP REPL.

For testing servers and exploring tool schemas without a full client.

---

## Browser extensions

### MCP-SuperAssistant

Browser extension that injects MCP tool calls into chat.openai.com, claude.ai, and other web LLM chats. Useful before native clients pick up MCP support.

---

## Hosted and web clients

### FLUJO

[flujo.com.co](https://flujo.com.co/) · [GitHub](https://github.com/mario-andreschak/FLUJO) · Local-first visual AI agent builder and MCP client.

Connect local or remote MCP servers, inspect their tools, resources, and prompts, and combine them with cloud models or local models via Ollama in visual workflows. Run agents through chat, debug execution step by step, or expose them through OpenAI-compatible and MCP endpoints.

- **Platforms:** Browser UI hosted on Windows, macOS, Linux, or Docker
- **License/pricing:** MIT; free software, with model-provider costs depending on the models you connect
- **Best for:** building and debugging private AI agent workflows with multiple models and MCP tools
- **MCP support:** Native stdio, SSE, and Streamable HTTP connections; configured MCP servers can also be proxied to other clients

### LibreChat

[librechat.ai](https://librechat.ai) · Self-hosted ChatGPT-like UI.

Multi-provider (OpenAI, Anthropic, Google, local) with MCP support added via plugin in late 2025.

### OpenWebUI

[openwebui.com](https://openwebui.com) · Self-hosted Ollama UI.

Local-first chat UI; MCP support via the "tools" interface.

### TypingMind

[typingmind.com](https://typingmind.com) · Paid hosted chat client.

Multi-LLM, MCP support, polished UX. Closest to Claude Desktop in quality but in the browser.

---

## Client SDKs (build your own)

Want to embed MCP in your own app? Use one of the official SDKs:

- **TypeScript:** [`@modelcontextprotocol/sdk`](https://github.com/modelcontextprotocol/typescript-sdk)
- **Python:** [`mcp`](https://github.com/modelcontextprotocol/python-sdk)
- **Go:** [`mcp-go`](https://github.com/mark3labs/mcp-go) (community)
- **Rust:** [`mcp-rust-sdk`](https://github.com/jeanlucthumm/mcp-rust-sdk) (community)
- **Kotlin:** [official Kotlin SDK](https://github.com/modelcontextprotocol/kotlin-sdk)
- **C#:** [official .NET SDK](https://github.com/modelcontextprotocol/csharp-sdk)

Each SDK includes both server *and* client primitives — same package, different imports.

---

## Pick the right client for your use case

| Your use case | Best client | Why |
|---------------|-------------|-----|
| General chat with tools | **Claude Desktop** | Lowest friction, official |
| Day-to-day coding | **Cursor** or **Windsurf** | Native MCP + agentic code editing |
| Autonomous task agent | **Cline** | Built around the agent loop |
| Multi-provider, one config | **5ire** or **Continue** | Provider-agnostic |
| Terminal workflows | **Claude Code** | Stays in your editor flow |
| Self-hosted team chat | **LibreChat** | OSS, self-deployable |
| Embed MCP in your app | **TypeScript or Python SDK** | Build a custom client |

For server-side picks once you've chosen a client, [MCPfinder's category browser](https://mcpfinder.org) is the fastest way to find the right MCP for the task.

---

## Contributing

Open a PR when:

- A new client ships MCP support (link release notes).
- A listed client adds/changes its MCP integration meaningfully.
- A client is deprecated or stops working.

Each entry needs: name, URL, platforms, license/pricing, and one sentence on "best for."

---

## Related lists

- [Awesome MCP Servers](https://github.com/YOUR-USERNAME/awesome-mcp-servers) — curated server list
- [Best MCP Servers 2026](https://github.com/YOUR-USERNAME/best-mcp-servers-2026) — ranked picks
- [Claude MCP Config Examples](https://github.com/YOUR-USERNAME/claude-mcp-config-examples) — copy-paste setup
- [MCPfinder.org](https://mcpfinder.org) — searchable registry with reliability data

---

## License

CC0 — public domain. Quote freely.

---

*Companion to the [MCPfinder.org](https://mcpfinder.org) registry — the trust layer for Model Context Protocol.*
