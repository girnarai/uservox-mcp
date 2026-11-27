# uservox-mcp

Claude Code plugin that connects your AI client to the Uservox MCP server — leads, call
transcripts, analytics, agents and WhatsApp. Remote MCP over OAuth 2.1 with PKCE; no API key.

## Install

```
/plugin marketplace add girnarai/uservox-mcp
/plugin install uservox-mcp@uservox
```

(Override with `--scope user` to install for every project instead of just the current one.)

Then run `/mcp` and approve the consent screen in the browser tab that opens.
The plugin adds one remote server, `uservox`, at `https://mcp.uservox.ai/mcp`.

## What it gives you

Read and act on your Uservox workspace from Claude Code: find and update leads, read call
transcripts and recordings, run funnel and cohort reports, read and edit agent prompts and
processes, manage FAQ sets, WhatsApp templates, and test cases.

Tools are scoped to the token: a read-only grant never sees admin, billing or bulk tools.

## Authentication

OAuth 2.1 with PKCE and dynamic client registration — no API key. The first `/mcp` call opens
a browser for sign-in and consent. Access tokens last 15 minutes and refresh tokens rotate.
Revoke a client any time in Uservox under Account Settings -> MCP Connection.

## Other clients

Cursor, VS Code, claude.ai, ChatGPT, Codex CLI and Claude Desktop setups are documented at
https://docs.uservox.ai/essentials/mcp-clients

## Layout

```
.claude-plugin/marketplace.json          marketplace index
plugins/uservox-mcp/.claude-plugin/plugin.json   plugin manifest + mcpServers
plugins/uservox-mcp/.mcp.json            same server, for clients that read .mcp.json
```
