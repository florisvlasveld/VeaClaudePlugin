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
| `vea-process-transcript` | Process a meeting transcript into summary, KG entities, detected topics, enriched content, and optionally a Logseq page. |
| `vea-meeting-prep` | Compile a briefing for an upcoming meeting from KG, calendar, Slack, Jira, and Confluence. |
| `vea-kg-explore` | Explore, audit, and curate the Knowledge Graph — find duplicates, low-confidence facts, orphans, and type mismatches. |

## Install

### Claude Cowork (macOS desktop app)

1. Open **Customize → Plugins → Add marketplace**.
2. Enter `florisvlasveld/VeaClaudePlugin`.
3. Install the `vea` plugin from the added marketplace.

### Claude Code CLI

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
