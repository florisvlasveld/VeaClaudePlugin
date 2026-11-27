# Vea Claude Plugin

Public distribution of the Claude Code / Claude Cowork **skills** for
[Vea](https://vea.dev), a personal knowledge operating system. This repo
exists so Claude Cowork can install the skills from a public marketplace;
the main Vea codebase stays private.

This plugin ships **skills only**. The Vea MCP server (which the skills
call into) must be configured separately — see _MCP server setup_ below.

## Skills

| Skill | What it does |
|-------|--------------|
| `process-transcript` | Turn a meeting transcript (pasted text, a file, a Granola meeting or a Meet notes doc) into a name-checked, linked summary with action items, saved to the Logseq journal. (KG extraction and topic pages are separate follow-ups.) |
| `meeting-prep` | Brief you before a meeting: who's coming, what happened last time and which actions are open, recent related activity, and linked documents, in the conversation. |
| `kg-curate` | Review and clean up the Knowledge Graph one item at a time — duplicate entities and aliases, implausible facts, low-confidence or stale items — using Vea's cleanup queues. |

## Install

### Claude Cowork (macOS desktop app)

1. Open **Customize → Plugins → Add marketplace**.
2. Enter `florisvlasveld/VeaClaudePlugin`.
3. Install the `vea` plugin from the added marketplace.

### Claude Code CLI

You don't need this plugin in Claude Code: the Vea MCP server serves the same
skills itself (Skills over MCP), as `/vea:meeting-prep` and so on. Installing
the plugin as well would list every skill twice, since both are named `vea`.
To use the plugin anyway:

```
/plugin marketplace add florisvlasveld/VeaClaudePlugin
/plugin install vea@vea
```

## MCP server setup

The skills invoke tools (`vea-search`, `vea-kg-query`, `vea-kg-extract`,
`vea-run-pipeline`, …) exposed by the Vea MCP server. Point Claude at it
by adding the server to your Claude Desktop config at
`~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "vea": {
      "command": "/opt/homebrew/bin/node",
      "args": [
        "/absolute/path/to/Vea/packages/mcp-server/dist/main.js"
      ]
    }
  }
}
```

Use absolute paths for both the Node interpreter and the script — macOS
desktop apps launch with a minimal `PATH` that excludes Homebrew and
nvm directories. Fully quit and relaunch the Claude desktop app after
editing the config.

Build the MCP server first if you haven't already:

```bash
npm install
npm run build --workspace @vea/mcp-server
```

## Relationship to the main Vea repo

The skill sources of truth live in the main (private) Vea repository
alongside the MCP server and the rest of the system. This repo mirrors
the skills for public distribution only — edits should be made in the
main repo and synced here.
