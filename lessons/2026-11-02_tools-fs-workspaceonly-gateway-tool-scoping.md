# 🎓 OpenClaw Lesson: Tools.fs.workspaceOnly & Gateway Tool Scoping
**Date:** 2026-11-02 | **Day:** 24 of learning streak
**Source:** gateway/security/tool-permissions.md, gateway/security/hardened-baseline.md | **Difficulty:** intermediate

## 🎯 What You'll Learn

An agent with filesystem and shell access can reach far beyond the project it is working on. This lesson covers the two main levers OpenClaw gives you to narrow that reach: `tools.fs.workspaceOnly`, which keeps file tools inside the agent's workspace, and per-tool deny lists, which remove control-plane tools such as `gateway` and `cron` from agents that handle untrusted content.

## 📖 The Concept

Filesystem tools (`read`, `write`, `edit`, `apply_patch`) act on whatever path they are given. Setting `tools.fs.workspaceOnly: true` restricts those tools, and native prompt image auto-loading, to the agent's workspace directory. It is optional, so it should be enabled deliberately. `apply_patch` has its own guard: `tools.exec.applyPatch.workspaceOnly` defaults to `true`, which blocks writes or deletes outside the workspace even when sandboxing is off. Only set it to `false` when you intentionally want patches to touch files elsewhere.

Scoping by tool is a separate question. The `gateway` tool reads configuration (`config.get`, `config.schema.lookup`) and starts owner-requested updates (`update.run`). Because config reads can expose secrets and host topology, it stays owner-only. The `cron` tool creates jobs that keep running after the original chat ends. For any agent that handles untrusted content, the docs recommend denying `gateway`, `cron`, `sessions_spawn`, and `sessions_send` by default. Chat-driven turns from non-owner senders already cannot use `cron` or `gateway`, but an explicit deny list is still the clearer guarantee.

Filesystem scope and tool scope are defense in depth, not isolation between mutually hostile users. Sandboxing (`agents.defaults.sandbox`, with `workspaceAccess` set to `none`, `ro`, or `rw`), `tools.elevated` (which runs exec outside the sandbox), and per-agent profiles under `agents.entries.<agentId>.tools` all stack on top. The hardened baseline combines them: `tools.profile: "messaging"`, a deny list covering `group:automation`, `group:runtime`, `group:fs`, `sessions_spawn`, and `sessions_send`, `fs.workspaceOnly: true`, `exec.security: "deny"`, and elevated access disabled.

## 🔑 Key Takeaways

- `tools.fs.workspaceOnly: true` confines `read`, `write`, `edit`, and `apply_patch` to the workspace. It is optional and off unless you turn it on.
- `tools.exec.applyPatch.workspaceOnly` defaults to `true` and keeps patches inside the workspace even without sandboxing.
- Deny `gateway`, `cron`, `sessions_spawn`, and `sessions_send` for any agent that reads untrusted content.
- Tool deny lists reduce what a requester can do. They do not isolate hostile users, so use separate gateways or hosts when participants are mutually adversarial.

## 💡 Practical Example

A public-facing agent should not touch the filesystem, shell, or control plane. A restricted profile in config looks like this (from the per-agent examples in the docs):

```json5
{
  tools: { sessions: { visibility: "tree" } },
  agents: {
    entries: {
      public: {
        workspace: "~/.openclaw/workspace-public",
        sandbox: { mode: "all", scope: "agent", workspaceAccess: "none" },
        tools: {
          allow: ["sessions_list", "sessions_history", "session_status"],
          deny: ["apply_patch", "browser", "cron", "edit", "exec", "gateway", "process", "read", "write"],
        },
      },
    },
  },
}
```

For a general-purpose agent that should stay inside its workspace, a minimal global change is `tools: { fs: { workspaceOnly: true } }`. Keep the workspace root narrow: a workspace rooted at your home directory would expose `~/.openclaw` state and credentials to the filesystem tools.

## 🔗 Related Concepts

- Sandboxing vs tool policy vs elevated (lesson 9 of Phase 2)
- Exec approvals & allowlists (lesson 5 of Phase 2)
- Configuration basics (lesson 7 of Phase 2)
- Hardened baselines (gateway/security/hardened-baseline.md)

## 🤔 Quick Check

Your team wants an agent that summarizes inbound messages from outside users. It must not be able to write files, schedule jobs, or call the gateway tool, but it should still be able to look up its own session history. Which tool settings would you use, and which control would you add if you also wanted to be sure a delegated sub-agent could not escape the sandbox?

<details>
<summary>Click to reveal the answer</summary>

**Answer:** Put the agent under a restricted profile: sandbox it with `workspaceAccess: "none"`, allow `sessions_history` and `session_status`, and deny `write`, `edit`, `apply_patch`, `cron`, and `gateway` (plus `sessions_spawn` and `sessions_send` for the untrusted case). To stop a delegated child from running unsandboxed, call `sessions_spawn` with `sandbox: "require"`, which fails fast if the child runtime is not sandboxed. The allow/deny list limits what the requester can do, and the sandbox limits where the work runs.

</details>

---
*Lesson 33 of Phase 2 (Gateway, Configuration & Safety) | Streak: 24 days*
