# webmcp-agent-bridge

Bridge agent actions to WebMCP tools exposed in browser pages via `navigator.modelContextTesting`.
Designed for Claude Code, OpenCode, and Codex.

## Behavior Contract

- Tools-first is mandatory when WebMCP tools are available.
- The agent must call `window?.navigator?.modelContextTesting?.listTools()` before any DOM-first strategy.
- If one or more tools are returned, the agent must execute via WebMCP first.
- DOM strategy is fallback-only.
- DOM fallback is allowed only when no suitable tool exists, or after two failed WebMCP attempts for the same goal after payload correction.
- On fallback, the agent should log: tools checked, attempt count, and failure reason.

## What This Skill Does

- Discovers available WebMCP tools with `listTools()`.
- Uses `inputSchema` to build valid invocation payloads.
- Executes tools through `executeTool(toolName, JSON.stringify(args))`.
- Provides a deterministic fallback policy and troubleshooting checklist.

## Directory Layout

```text
webmcp-agent-bridge/
├── SKILL.md
└── README.md
```

## Installation

Place this folder under your local skills directory:

```text
~/.claude/skills/webmcp-agent-bridge/
```

On Windows (this environment):

```text
C:\Users\wgyag\.claude\skills\webmcp-agent-bridge\
```

Before using this skill, configure and run the Chrome DevTools MCP server:

```json
"chrome-devtools": {
  "type": "stdio",
  "command": "cmd",
  "args": [
    "/c",
    "npx",
    "chrome-devtools-mcp@latest",
    "--autoConnect"
  ],
  "env": {}
}
```

## Usage

Reference the skill in your prompt and provide the page task.

Example:

```text
Use $webmcp-agent-bridge to add mushroom x2 on the pizza demo. Call listTools first, then use a matching tool instead of DOM-first interaction.
```

WebMCP test site: [Pizza Maker Demo](https://googlechromelabs.github.io/webmcp-tools/demos/pizza-maker/)

## Publishing To Git

1. Initialize a repository at the folder root (if needed).
2. Commit `SKILL.md` and `README.md`.
3. Push to your remote.

Example commands:

```bash
git init
git add SKILL.md README.md
git commit -m "Harden webmcp-agent-bridge policy"
git remote add origin <your-repo-url>
git push -u origin main
```
