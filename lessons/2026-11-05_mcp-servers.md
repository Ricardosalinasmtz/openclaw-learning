# 🎓 OpenClaw Lesson: MCP Servers
**Date:** 2026-11-05 | **Day:** 27 of learning streak
**Source:** tools/mcp.md | **Difficulty:** intermediate

## 🎯 What You'll Learn

You'll learn what the Model Context Protocol (MCP) is and how OpenClaw connects to third-party MCP servers so their tools become available to your agents. You'll also see the practical workflow — adding a server from Settings, the composer, or the CLI, then verifying it with `openclaw mcp doctor` — and understand how MCP tools still respect OpenClaw's tool policy.

## 📖 The Concept

MCP is a standard protocol for borrowing tools from other programs. An MCP server exposes tools, resources, and prompts over a transport (Streamable HTTP, SSE, or stdio), and OpenClaw acts as the client: it connects to the server, lists what the server offers, and adds those tools to the catalog your agents can use. This is how you plug a community-made or in-house tool server into OpenClaw without writing an OpenClaw plugin at all.

Server definitions live under `mcp.servers` in config, and that's the key design point: the tools a server exposes go through the same tool-profile and tool-policy controls as built-in tools. Connecting a server does not bypass your policy — you can filter which tools a server contributes (for example `toolFilter.include: ["search", "read_*"]`), disable a definition without removing it, and keep session-level denials in the Control UI. Credentials stay out of config literals and go through the supported secret mechanisms.

There are three ways to add a server: the Control UI (**Settings → MCP**, or **+ → Connectors → Add MCP server…** in a chat), the CLI (`openclaw mcp add …`), or editing config directly. The CLI is nice for stdio servers (`--command node --arg ./dist/mcp-server.js --cwd …`) and for remote HTTP servers with tool filters. Either way, saving a definition proves nothing about reachability — the verification step is `openclaw mcp doctor <name> --probe`, which opens a live connection and reports the tools the server actually advertises.

OpenClaw also handles the messy runtime cases for you: with hot reload, changed or removed servers retire immediately while unchanged ones keep their connections; a crashed stdio server is retried with exponential backoff (30 s doubling up to 10 min); OAuth-protected HTTP servers can be signed in through Settings or `openclaw mcp login`; and if a server drops mid-session, the last successfully listed tools remain in the catalog while recovery runs in the background.

## 🔑 Key Takeaways

- An MCP server is a tool provider that OpenClaw connects to as a client; definitions live under `mcp.servers` and support Streamable HTTP, SSE, and stdio transports.
- MCP tools are not a policy escape hatch — they pass through the same tool-profile and tool-policy controls, and you can filter with `toolFilter.include`/`exclude` or deny tools per session.
- Always verify a saved server with `openclaw mcp doctor <name> --probe`; saving the definition only proves the config is valid, not that the server is reachable and advertising tools.
- OpenClaw's runtime is resilient: hot reload swaps changed servers, crashed servers retry with exponential backoff, and last-known-good tool listings are retained during recovery.

## 💡 Practical Example

Add a remote docs-search server from the CLI, exposing only the tools you want, then verify it:

```bash
openclaw mcp add docs \
  --url https://mcp.example.com/mcp \
  --transport streamable-http \
  --include 'search,read_*'
openclaw mcp doctor docs --probe
```

The equivalent config entry (what the command writes, extended):

```json5
{
  mcp: {
    servers: {
      docs: {
        url: "https://mcp.example.com/mcp",
        transport: "streamable-http",
        enabled: true,
        connectionTimeoutMs: 5000,
        requestTimeoutMs: 20000,
        toolFilter: { include: ["search", "read_*"] },
      },
    },
  },
}
```

Useful companions: `openclaw mcp status --verbose` for a config-only summary, `openclaw mcp probe <name>` for live capabilities, `openclaw mcp login <name>` for OAuth servers, and `openclaw mcp reload` to refresh the runtimes owned by the current process (a separately running Gateway needs its own reload).

## 🔗 Related Concepts

- Tool policies & profiles (tools/index.md) — the same gating MCP tools pass through
- Skills System (tools/skills.md) — OpenClaw-native way to give agents new instructions
- Plugins: Install & Manage (tools/plugin.md) — the in-ecosystem alternative for adding capability
- Secrets & SecretRef (gateway/secrets.md) — where credentials for HTTP servers should live

## 🤔 Quick Check

Your team maintains an internal MCP server that exposes 40 tools, most of them useful but a handful that can write to a shared database. You want your agents to use the search tools but never the write tools, and you want the server disabled for one experiment without deleting its definition. What do you configure, and what do you check afterwards?

<details>
<summary>Click to reveal the answer</summary>

**Answer:** Use `toolFilter.include` on the `mcp.servers` entry to list only the tools you want (e.g. `["search", "read_*"]`) — or `toolFilter.exclude` for the write tools — so the rest are never exposed to the agent at all, then verify with `openclaw mcp doctor <name> --probe` that the advertised tool list matches. To disable for the experiment, set `enabled: false` on the definition, which keeps the config around without connecting; flip it back to `true` afterwards (or use session-level tool denials in the Control UI for the per-session scope).

</details>

---
*Lesson 36 of Phase 3 (Multi-agent, Channels & Extensibility) | Streak: 27 days*
