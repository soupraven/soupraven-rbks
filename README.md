<img src="assets/logo.png" width="96" alt="SoupRaven">

# SoupRaven-RBKS

Tested install runbooks for AI coding agents, from [SoupRaven](https://soupraven.com).

Before your agent installs or sets up software on Linux, it asks SoupRaven and gets steps that were run on a fresh machine, with checks that prove the install works. Every runbook is re-run on a schedule.

In our test of 50 installs on Ubuntu 24.04, the installs that finished both ways used about a third fewer tokens with the runbook (9.5M vs 6.3M).

## What's inside

- An MCP server connection: `https://mcp.soupraven.com/mcp`
- A skill that tells the agent to check SoupRaven before installing software

## Install

Claude Code (plugin, includes the skill):

```
/plugin install soupraven-rbks --marketplace soupraven/soupraven-rbks
```

Claude Code (server only): `claude mcp add --transport http soupraven https://mcp.soupraven.com/mcp`

Grok Build: listing coming soon.

Cursor and other MCP clients: add `https://mcp.soupraven.com/mcp` to your `mcp.json`.

## Tools

| Tool | What it does |
|---|---|
| `find_install` | The tested guide for installing a tool, in one call |
| `search_guides` | Search every tested guide: installs, stacks, fixes |
| `get_guide` | One guide in full by name |

## Limits

Free while we grow: 30 calls a day without a key. More at [soupraven.com/rbks](https://soupraven.com/rbks).

SoupRaven is run by MinakiLabs LLC.
