---
name: webmcp-agent-bridge
description: Bridge agent actions to page-exposed WebMCP tools. If `window?.navigator?.modelContextTesting?.listTools()` returns one or more tools, you MUST execute via WebMCP first to achieve the web operation goal; DOM parsing is fallback-only.
---

# WebMCP Agent Bridge

Use this policy to enforce WebMCP-first execution and prevent DOM-first behavior when tools are available.

## Decision Gate

1. Check API presence at `window?.navigator?.modelContextTesting`.
2. Call `listTools()` before any DOM operation.
3. If tool count is `> 0`, map intent to a tool and execute via `executeTool`.
4. If tool count is `0`, allow DOM strategy.
5. After action execution, use DOM or snapshots only for verification when needed.

## Core API Pattern

```javascript
const mcp = window?.navigator?.modelContextTesting;
if (!mcp) throw new Error("modelContextTesting API is unavailable");

const tools = mcp.listTools();
const result = mcp.executeTool("tool_name", JSON.stringify({ key: "value" }));
```

## Hard Rules (MUST / MUST NOT)

- MUST call `listTools()` before any DOM inspection or selector planning.
- MUST attempt schema-aligned WebMCP invocation first when tools are available.
- MUST serialize invocation args with `JSON.stringify(args)`.
- MUST match tool names exactly from `listTools()` output.
- MUST treat `inputSchema` as the source of truth for payload shape.
- MUST NOT use DOM/source inspection as the primary strategy when available tools can satisfy the task.

## Invocation Checklist

- Locate the exact tool by `name`.
- Read `inputSchema.properties` and `required`.
- Validate argument types and enum values before execution.
- Handle nested objects/arrays according to nested schema.
- Log tool name, payload, and result/error for troubleshooting.

## Fallback Policy

Allow DOM fallback only under one of these conditions:

1. No suitable tool exists for the requested action.
2. The same goal fails twice via WebMCP after payload correction.

When fallback is used, include a short reason log containing:

- Tool(s) evaluated
- Attempt count
- Failure reason(s)

## Task-to-Tool Mapping Heuristic

- Prefer semantic match from tool `name`, `description`, and `inputSchema`.
- Choose the smallest tool set that fully satisfies the user intent.
- Use DOM only for post-action verification, not primary action execution.

## Common Failures

- Tool not found: refresh with `listTools()` and verify exact name.
- Validation error: align payload with `required`, `type`, and `enum`.
- Serialization error: ensure second arg is `JSON.stringify(args)`.
- No visible effect: inspect return text and verify page state after call.

## Reusable Helper

```javascript
function callWebMcpTool(toolName, args = {}) {
  const mcp = window?.navigator?.modelContextTesting;
  if (!mcp) throw new Error("modelContextTesting API is unavailable");

  const tools = mcp.listTools();
  const tool = tools.find((t) => t.name === toolName);
  if (!tool) throw new Error(`Unknown tool: ${toolName}`);

  return mcp.executeTool(toolName, JSON.stringify(args ?? {}));
}
```
