# Rii for AI agents

[Rii](https://getrii.app) is your library for links, pictures, videos, PDFs, notes and boards. This repository connects
it to your AI tools: one connector (MCP) and one skill. Sign in with your Rii account the first time; nothing else to set up.

Connector URL: `https://app.getrii.app/mcp`

## Claude Code (connector and skill in one)

```bash
claude plugin marketplace add getrii-app/rii-plugin
claude plugin install getrii@getrii
```

Then run `/mcp` once and sign in to Rii.

## Claude, ChatGPT, Codex, Grok and others

| Tool | How |
|---|---|
| Claude (web, desktop, phone) | Settings › Connectors › Add custom connector › `https://app.getrii.app/mcp` |
| ChatGPT | Settings › Apps & Connectors › Create › `https://app.getrii.app/mcp` |
| Codex | `codex mcp add rii --url https://app.getrii.app/mcp` |
| Grok | grok.com › Connectors › New connector › Custom › `https://app.getrii.app/mcp` |
| Cursor, Gemini CLI and other MCP tools | Add a remote MCP server with the URL above |
| Only the skill (Codex, Cursor and 40+ agents) | `npx skills add getrii-app/rii-plugin` |

## What your agent can do

Search and read your cards, save links, notes and highlights into the right folder, show your pictures, and work on
your boards: read them with their open tasks, add notes, mind maps and tables, connect things.

Privacy: [getrii.app/privacy](https://getrii.app/privacy) · Terms: [getrii.app/terms](https://getrii.app/terms) · Help: [getrii.app/docs](https://getrii.app/docs)
