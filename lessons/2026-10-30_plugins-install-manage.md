# 🎓 OpenClaw Lesson: Plugins: Install & Manage
**Date:** 2026-10-30 | **Day:** 23 of learning streak
**Source:** tools/plugin.md, plugins/architecture.md | **Difficulty:** intermediate

## 🎯 What You'll Learn

Plugins are how OpenClaw grows: channels, model providers, tools, skills, speech, media generation, and more all arrive as installable units. Today you'll learn the install lifecycle (find → install → enable → reload → verify), the policy knobs that gate what loads, and the architectural split between plugin ownership and core capability contracts.

## 📖 The Concept

A plugin is a package that OpenClaw discovers, enables, and loads **in-process** with the Gateway. Two formats are recognized: **native OpenClaw plugins** (an `openclaw.plugin.json` manifest plus a runtime module loaded in the process) and **compatible bundles** (Agent Plugins, Codex, Claude, or Cursor layouts mapped into the plugin inventory, mostly as skills and content). A loaded native plugin has the same process-level trust boundary as core code — it is not sandboxed — so the whole install flow is built around trust: prefer pinned versions, treat ClawHub and the bundled/official catalog as trusted sources, and require `--force` (after you have reviewed the source) for arbitrary npm, git, or local installs.

The lifecycle is five steps. **Find** the plugin (`openclaw plugins search "calendar"` against ClawHub, the primary discovery surface). **Install** from a chosen source — `clawhub:`, `npm:`, `git:github.com/<owner>/<repo>@<ref>`, a local path (with `--link` for development checkouts), or a compatible marketplace. **Configure and enable** it under `plugins.entries.<id>.config` and `openclaw plugins enable <id>`; if `plugins.allow` is set, the id must be in that list, and the install command adds it for you. **Let the Gateway reload** — installing, updating, or uninstalling plugin *code* requires a Gateway restart (a managed Gateway does it automatically), while enable/disable and ordinary config changes hot-reload under the default hybrid mode. **Verify** with `openclaw plugins inspect <id> --runtime --json` — and note the trap: plain `list` or a cold `inspect` reads config, manifest, and registry state only; it does *not* prove the running Gateway imported the same code. After a restart, trigger the hook or tool and observe the actual effect.

Policy rules decide what actually loads: `plugins.deny` wins over everything, `plugins.allow` is an exclusive allowlist (plugin tools outside it stay unavailable even under `tools.allow: ["*"]`), `plugins.entries.<id>.enabled: false` disables one plugin while keeping its config, and workspace-origin plugins are disabled by default. Exclusive slots like `plugins.slots.memory` pick one plugin for a category and force-enable it. Architecturally, OpenClaw treats a plugin as an **ownership boundary** (a company or a feature) and a **capability** as the core contract (text inference, speech, image generation, channel, web search, and so on). Plugins register against typed capability contracts via `api.registerProvider(...)`, `api.registerChannel(...)`, and friends; the registry rejects duplicate ownership. The plugin shape reported by `inspect` — plain-capability, hybrid-capability, hook-only, or non-capability — is derived from actual registration behavior, not from static metadata.

## 🔑 Key Takeaways

- Installing plugin code is like running code: pin versions, trust the source, and restart the Gateway — then verify with `plugins inspect --runtime --json` and a real trigger, not just `plugins list`.
- Policy order is deny → allow → per-plugin enablement; `plugins.allow` is an exclusive allowlist, and workspace plugins start disabled.
- A plugin is an ownership boundary over typed capability contracts: core defines the contract, vendor/feature plugins register implementations, and channels consume the shared behavior.
- Cold commands (`list`, plain `inspect`) read config and manifests only — they never prove what the live Gateway has loaded.

## 💡 Practical Example

Adding a community channel plugin from ClawHub, end to end:

```bash
# 1. Find it
openclaw plugins search "calendar"

# 2. Install from a trusted source, pinned where possible
openclaw plugins install clawhub:my-calendar-plugin

# 3. Configure + enable (install adds the id to plugins.allow if that list exists)
openclaw plugins enable my-calendar-plugin
# plugin settings live under plugins.entries.my-calendar-plugin.config

# 4. Code changes require a restart (managed Gateways auto-restart)
openclaw gateway restart

# 5. Verify runtime registration, then trigger the capability
openclaw plugins inspect my-calendar-plugin --runtime --json
openclaw gateway status --deep --require-rpc
```

If the plugin shows as installed but nothing happens in live chat, that is the classic cold-state trap: restart, re-inspect with `--runtime`, and if channel or tool ownership overlaps another plugin, compare ownership with `openclaw plugins list --enabled --verbose` — use a manifest `preferOver` declaration for an intentional replacement, and let `openclaw doctor --fix` clean stale plugin state.

## 🔗 Related Concepts

- [Sub-agents & Delegation](2026-09-18_sub-agents-delegation.md) — how work is distributed across agents (Phase 3)
- [Skills System — Tool Instruction Files](2026-09-22_skills-system-tool-instruction-files.md) — the other lightweight extension mechanism
- MCP Servers — next lesson in this phase; the external tool-protocol alternative to native plugins
- Source docs: `tools/plugin.md` and `plugins/architecture.md` in the OpenClaw docs tree

## 🤔 Quick Check

You installed a community channel plugin from a git repo, and `openclaw plugins list` shows it as installed and enabled, but messages still don't flow through the new channel. What verification steps would you run, in what order, to find where the chain broke?

<details>
<summary>Click to reveal the answer</summary>

**Answer:** Start by proving whether the *running* Gateway actually loaded the code, because `list` only reads cold state. Run `openclaw plugins inspect <id> --runtime --json` to see what the plugin registers at runtime, then check the live Gateway with `openclaw gateway status --deep --require-rpc` and restart it (`openclaw gateway restart`), since code installs only take effect after a restart. If registration looks right and the Gateway is current, compare channel ownership with `openclaw plugins list --enabled --verbose` — a duplicate owner or a stale copy loading instead of your pinned install will surface there, and `openclaw doctor --fix` can clean up the state.

</details>

---
*Lesson 32 of Phase 3 (Multi-agent, Channels & Extensibility) | Streak: 23 days*
