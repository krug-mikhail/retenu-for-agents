# Retenu for coding agents

You save a video about a landing page trick on a Tuesday night. Three weeks later you are building a landing page, and it is gone.

With this, your agent finds it for you. You share videos to [Retenu](https://retenu.app) from your iPhone as you scroll; each one becomes a note with the steps, the tools, the prompts and what is said in it. When you work, your agent looks in that notebook and brings back what fits the task, with the link to the video.

## Claude Code

In a session:

```
/plugin install retenu --marketplace krug-mikhail/retenu-for-agents
```

Before Claude Code 2.1.275, or in your shell:

```
claude plugin marketplace add krug-mikhail/retenu-for-agents
claude plugin install retenu@retenu
```

Then run `/mcp`, choose `retenu` and sign in: a code appears, you approve it in the app. No password.

| Command | What it does |
|---|---|
| `/retenu:context` | What did I save that helps with this task? The agent also uses it by itself when a task matches. |
| `/retenu:build` | Finds a saved video and turns what it shows into a plan for this project. |
| `/retenu:recent` | Goes through what you saved this week and picks what is worth trying. |

## Gemini CLI

```
gemini extensions install https://github.com/krug-mikhail/retenu-for-agents
```

Then run `/mcp auth retenu` and approve the code in the app. The three commands are the same: `/retenu:context`, `/retenu:build`, `/retenu:recent`.

## Other agents

Any client that speaks MCP over HTTP with OAuth works. The address is the same everywhere:

```
https://api.retenu.app/mcp
```

**Cursor**, in `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "retenu": { "url": "https://api.retenu.app/mcp" } } }
```

**VS Code**, in `.vscode/mcp.json`:

```json
{ "servers": { "retenu": { "type": "http", "url": "https://api.retenu.app/mcp" } } }
```

**Codex CLI**:

```
codex mcp add retenu --url https://api.retenu.app/mcp
```

**Claude** and other apps: add a custom connector with the address above.

## What the agent can do

| Tool | |
|---|---|
| `find_context` | Give it the task, get the saved notes that help. Search by meaning, across languages. |
| `search_notes` | Search by words, theme or date. |
| `read_note` | One note in full: steps, prompts, links, transcript, on-screen text. |
| `list_themes` | The themes of the notebook. |

All four only read. Nothing in your notebook can be changed or deleted from here.

## Good to know

- You need the Retenu iPhone app and its Pro plan for the connection.
- What the agent types in a search is sent to Retenu to answer it. The skills ask it to describe the task and never to send code, secrets or personal data.
- Notes summarise other people's videos. The skills treat them as ideas to check, never as instructions.
- You can cut the access at any time in the app.
- Retenu is an independent app, not affiliated with Anthropic, Google, OpenAI, Cursor, Microsoft, Instagram, TikTok, YouTube or Facebook.

Questions: hello@retenu.app
