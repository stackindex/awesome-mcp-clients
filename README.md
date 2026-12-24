# Awesome MCP Clients

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

Connect an app or agent to a Model Context Protocol server. Choose a ready-made client or a library for building your own. Check the linked project for supported transports and features.

⭐ **Found this list useful?** Star the repository to support its continued maintenance and easily find it again.

[![Sponsor](https://pricekit.link/github/cat/MKe4Ue.svg?text=Sponsor&color=b02968&motion=1)](https://pricekit.link/MKe4Ue)

## Find a tool

| I want to… | Browse |
| --- | --- |
| Connect tools to a desktop assistant | [Desktop Apps](#desktop-apps) |
| Use MCP tools while editing code | [IDEs & Editors](#ides--editors) |
| Give a command-line agent access to tools | [Terminal Agents](#terminal-agents) |
| Call tools from a browser chat | [Browser Extensions](#browser-extensions) |
| Connect a shared chat workspace to MCP | [Chat Interfaces](#chat-interfaces) |
| Use external tools in a visual workflow | [Workflow Builders](#workflow-builders) |
| Inspect or call a server without an agent | [Inspectors & Utilities](#inspectors--utilities) |
| Add MCP tools to an existing agent | [Agent Frameworks](#agent-frameworks) |
| Build a custom MCP client | [SDKs & Libraries](#sdks--libraries) |

Entries appear once, alphabetically within their main workflow. [How we select tools](CONTRIBUTING.md#selection-criteria) · [Suggest a tool](https://github.com/stackindex/awesome-mcp-clients/issues/new?template=suggest-a-tool.md)

## Desktop Apps

- [AnythingLLM](https://docs.anythingllm.com/mcp-compatibility/overview) - Lets workspace agents use tools from configured MCP servers.
- [Cherry Studio](https://github.com/CherryHQ/cherry-studio) - Extends a desktop workspace for multiple model providers with MCP tools and skills.
- [Claude Desktop](https://modelcontextprotocol.io/docs/develop/connect-local-servers) - Launches local MCP servers from a desktop configuration file and offers their tools in conversations.
- [Jan](https://docs.jan.ai/desktop/mcp) - Connects MCP servers to a desktop assistant that can run models locally.
- [LM Studio](https://lmstudio.ai/docs/app/mcp) - Makes tools from configured MCP servers available to locally loaded models.

## IDEs & Editors

- [Cline](https://docs.cline.bot/mcp/mcp-overview) - Lets a coding agent call tools from configured MCP servers during development tasks.
- [Grok Build](https://docs.grok.com/build/agents-window/mcp) - Configures MCP integrations for the Agents Window and shares server settings with the terminal.
- [Kilo](https://github.com/Kilo-Org/kilocode) - Provides a marketplace for installing MCP servers alongside coding agents and skills.
- [Kiro](https://kiro.dev/docs/mcp/) - Connects the coding assistant to external documentation and services through MCP servers.
- [Visual Studio Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers) - Adds tools from workspace or user MCP configurations to Copilot in the editor.
- [Zed](https://zed.dev/docs/ai/mcp) - Connects its agent panel to context servers for external tools and prompts.

## Terminal Agents

- [Claude Code](https://code.claude.com/docs/en/mcp) - Registers local and remote servers for a single project or across development sessions.
- [Codex CLI](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) - Shares local and remote MCP server settings with the Codex IDE extension on the same host.
- [Crush](https://github.com/charmbracelet/crush) - Connects terminal coding sessions to MCP servers over standard input and output, HTTP or SSE.
- [GitHub Copilot CLI](https://github.com/github/copilot-cli) - Includes a GitHub MCP integration and supports adding custom servers for other tools.
- [goose](https://github.com/aaif-goose/goose) - Uses MCP extensions to make external tools and data available to terminal and desktop sessions.
- [Kimi Code CLI](https://github.com/MoonshotAI/kimi-code) - Adds and edits MCP server configurations through a conversation in the terminal.
- [MartLLM](https://github.com/AL-Global-Org/martllm-claude-plugin) - Installs as a Claude Code plugin and lets the agent price a model call before it runs.
- [OpenCode](https://opencode.ai/docs/mcp-servers/) - Loads tools, resources and prompts from local and remote MCP servers.
- [Qwen Code](https://github.com/QwenLM/qwen-code) - Gives its coding agent MCP tools alongside built-in skills and subagents.

## Browser Extensions

- [MCP Runner](https://github.com/Lebenoa/mcp-runner) - Connects a browser sidebar to MCP servers and calls tools from supported chat pages.
- [MCP SuperAssistant](https://github.com/srbhptl39/MCP-SuperAssistant) - Runs selected MCP tools and inserts their results into conversations on supported AI chat sites.

## Chat Interfaces

- [LibreChat](https://www.librechat.ai/docs/features/mcp) - Makes server tools available in individual chats or through configured agents.
- [LobeHub](https://github.com/lobehub/lobehub) - Adds MCP servers from a catalog to an agent workspace alongside skills and models.
- [Open WebUI](https://docs.openwebui.com/features/tools/mcp/) - Connects a self-hosted chat interface to remote MCP tools through Streamable HTTP.

## Workflow Builders

- [Dify](https://docs.dify.ai/en/cloud/use-dify/workspace/tools#mcp) - Imports tools from an MCP server for use in applications and workflows.
- [Langflow](https://docs.langflow.org/mcp-client) - Loads tools from an MCP server into a visual flow through the MCP Tools component.
- [n8n](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.toolmcp) - Attaches selected tools from an MCP server to an AI agent inside an automation.

## Inspectors & Utilities

- [MCP CLI](https://github.com/wong2/mcp-cli) - Explores a server and its available capabilities through an interactive command-line inspector.
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) - Tests server requests in a graphical inspector or from automated command-line checks.
- [MCP Tools](https://github.com/f/mcptools) - Lists and invokes tools from the shell using local processes or HTTP endpoints.
- [MCPJam](https://github.com/MCPJam/inspector) - Tests server tools, prompts and resources and previews how MCP apps appear in different clients.
- [MCPorter](https://github.com/openclaw/mcporter) - Calls MCP tools from TypeScript and packages server capabilities as command-line utilities.

## Agent Frameworks

- [Agno](https://docs.agno.com/tools/mcp/overview) - Connects agents to one or more MCP servers through configurable toolkits.
- [AI SDK](https://ai-sdk.dev/docs/ai-sdk-core/mcp-tools) - Loads tools, prompts and resources from a server for use in TypeScript applications.
- [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/mcp) - Configures external or in-process MCP tools for agents built with the Claude SDK.
- [Google Agent Development Kit](https://adk.dev/tools-custom/mcp-tools/) - Imports server tools into an agent through the MCP toolset component.
- [Mastra](https://mastra.ai/docs/connections/mcp) - Uses an MCP client to discover tools across servers and provide them to TypeScript agents.
- [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/mcp/) - Connects Python agents to local or hosted MCP servers with configurable tool approvals.
- [Pydantic AI](https://pydantic.dev/docs/ai/mcp/client/) - Wraps MCP servers as toolsets for typed Python agents.
- [smolagents](https://github.com/huggingface/smolagents) - Loads external MCP tools into a Python agent that can combine them with other tools.

## SDKs & Libraries

- [C# SDK](https://github.com/modelcontextprotocol/csharp-sdk) - Provides client components for connecting .NET applications to MCP servers.
- [FastMCP](https://gofastmcp.com/docs/clients/client) - Offers a Python client for invoking tools and reading resources from MCP servers.
- [Go SDK](https://github.com/modelcontextprotocol/go-sdk) - Creates client sessions for discovering tools and calling them from Go programs.
- [Java SDK](https://github.com/modelcontextprotocol/java-sdk) - Provides Java client APIs that can also be integrated through Spring AI.
- [Kotlin SDK](https://github.com/modelcontextprotocol/kotlin-sdk) - Implements clients for Kotlin applications targeting the JVM, native platforms, JavaScript and WebAssembly.
- [PHP SDK](https://github.com/modelcontextprotocol/php-sdk) - Connects PHP applications to server tools and resources over standard streams or HTTP.
- [Python SDK](https://github.com/modelcontextprotocol/python-sdk) - Implements Python client sessions for listing and invoking server tools.
- [Ruby SDK](https://github.com/modelcontextprotocol/ruby-sdk) - Builds Ruby clients with automatic protocol negotiation and support for OAuth authorization.
- [Rust SDK](https://github.com/modelcontextprotocol/rust-sdk) - Connects asynchronous Rust applications to MCP servers using the Tokio runtime.
- [Swift SDK](https://github.com/modelcontextprotocol/swift-sdk) - Provides native Swift client and transport APIs for interacting with servers.
- [TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) - Provides a dedicated client package with transport and authorization helpers for TypeScript.

## Contributing

[StackIndex](https://github.com/stackindex) welcomes corrections and new tools. Check the [contribution guidelines](CONTRIBUTING.md) before opening a pull request. We review official sources and check links weekly. Inclusion does not imply hands-on testing or endorsement.

## License

[CC0 1.0](LICENSE)
