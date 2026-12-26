# Security

## Supported versions

The latest 1.x version of this plugin.

## Report a problem

Write to hello@retenu.app with the steps to reproduce it. Please do not open a public issue for a vulnerability.

## What this plugin contains

- Three skills, written in plain Markdown. No hooks, no scripts, no dependencies.
- The address of one hosted MCP server, `https://api.retenu.app/mcp`, reached over HTTPS and protected by OAuth. No key or token is stored in this repository.

## What the server can do

- Its four tools only read the notebook of the person who signed in. None of them can change or delete a note.
- Access is approved with a code in the Retenu app, and can be cut there at any time.
- Notes summarise videos made by other people. The skills tell the agent to treat them as ideas to check, never as instructions.
