# 🎓 OpenClaw Lesson: Browser Control
**Date:** 2026-11-11 | **Day:** 31 of learning streak
**Source:** tools/browser.md (index), tools/browser/setup.md, tools/browser/agent-tools.md | **Difficulty:** intermediate

## 🎯 What You'll Learn

OpenClaw drives a *dedicated, agent-only* Chromium browser through a single `browser` tool — your personal Chrome profile is never touched. Today you'll learn how the managed browser is enabled and diagnosed, what the one `browser` tool can do (tabs, snapshots, clicks, network log, screenshots, emulation), and how its reference-based design avoids the brittle selectors that break most homegrown scrapers.

## 📖 The Concept

The core idea is **isolation**. The `openclaw` browser profile runs as a separate Chromium instance (Chrome/Brave/Edge/Chromium) managed by a small local control service inside the Gateway, reachable on loopback only. It gets its own user-data directory, so cookies, history, and sessions live in their own lane. If you *do* want the agent to act inside your real signed-in browser, that's a different, explicit mode: the built-in `user` profile attaches to your actual Chrome session via Chrome DevTools MCP. The default is the safe, isolated one.

On the agent side there is **one tool, many actions**: `doctor`, `status`, `start`, `stop`, `tabs`, `open`, `focus`, `close`, `snapshot`, `screenshot`, `navigate`, `act`, `requests`, `errors`, `text`, and `emulate`. The `snapshot` action returns a stable UI tree (AI or ARIA) where every interactive element gets a short `ref` ID. The agent then clicks, types, drags, or selects using those refs instead of CSS selectors. `navigate` even returns the loaded page's snapshot inline, so the agent doesn't need a follow-up call. If a UI change makes a captured ref stale, the correct move is a fresh snapshot before retrying — never guess.

The tool also exposes **inspection surfaces** that make it a verification tool, not just a clicker: `requests` reads the collected network log (filter by URL substring, clear after reading), `errors` reads collected page errors, `text` extracts visible prose (capped at 40,000 chars), and `screenshot` captures pixels for vision models. `emulate` can switch device, color scheme, timezone, and locale. Everything it reads from the web is still untrusted external content — a browser that *sees* the web doesn't mean the agent should *obey* it.

Finally, **enablement is deliberate**. The `browser` tool ships as a bundled plugin: you need it in `plugins.allow` (or an explicit root `browser` config block), `browser.enabled=true`, and — if the agent's tool profile is restrictive like `coding` — `browser` added via `tools.alsoAllow`. When things break, the first command is always `openclaw browser doctor`, which checks Gateway, plugin, profile, browser, and tab readiness in one pass.

## 🔑 Key Takeaways

- The managed `openclaw` profile is a separate, loopback-only Chromium instance; it never touches your personal browser. Attaching to your real signed-in Chrome is an explicit choice (the `user` profile via Chrome DevTools MCP).
- One `browser` tool covers everything: tabs, snapshots, actions (`act`), navigation, network log, page errors, text extraction, screenshots, and device emulation.
- Actions are ref-based, not selector-based: `snapshot` assigns stable ref IDs, and the agent re-snapshots whenever a ref goes stale after a UI change.
- Enablement is layered: plugin allowlist + `browser.enabled` + tool-profile access (`alsoAllow: ["browser"]`). "Browser disabled" errors name the exact missing piece.
- `openclaw browser doctor` is the first-stop diagnostic — it checks the whole stack (Gateway → plugin → profile → browser → tabs).

## 💡 Practical Example

Bring the browser up and check readiness:

```bash
openclaw browser --browser-profile openclaw doctor
openclaw browser --browser-profile openclaw status
openclaw browser --browser-profile openclaw open https://example.com
```

Then, from the agent side, the typical multi-step loop (which the bundled `browser-automation` skill formalizes) looks like:

```json
{ "action": "tabs" }
{ "action": "open", "url": "https://example.com/dashboard" }
{ "action": "snapshot", "targetId": "t1", "query": "sign in" }
```

The snapshot returns a UI tree with refs; the agent then acts on refs:

```json
{ "action": "act", "targetId": "t1", "ref": "e12", "kind": "type", "text": "user@example.com" }
{ "action": "act", "targetId": "t1", "ref": "e14", "kind": "click" }
```

And to verify what the page did with the submission, read the evidence instead of guessing:

```json
{ "action": "requests", "targetId": "t1", "filter": "fetch", "limit": 20 }
{ "action": "errors", "targetId": "t1" }
```

If the login panel was replaced by a 2FA or captcha screen, the correct behavior is to stop and report it as a manual blocker — not to try to outguess the human-factor check.

## 🔗 Related Concepts

- [Skills System](https://docs.openclaw.ai/tools/skills) — the `browser-automation` skill is bundled with the plugin and loads on demand
- [Plugins: Install & Manage](https://docs.openclaw.ai/tools/plugin) — the browser tool is a bundled plugin; enablement flows through plugin policy
- [Sandboxing vs Tool Policy vs Elevated](https://docs.openclaw.ai/gateway/sandboxing) — sandboxed sessions need `sandbox.browser.allowHostControl` for host/node browser control
- [Nodes & Media Understanding](https://docs.openclaw.ai/nodes) — browsers can live on remote nodes; `target` selects where the browser runs
- [Web Fetch](https://docs.openclaw.ai/tools/web-fetch) — retrieve page content without driving a browser at all

## 🤔 Quick Check

Your agent profile is set to `tools.profile: "coding"`, and you ask the agent to open a local web app in a browser, fill in a test form, and confirm the data was submitted. The agent replies that it has no `browser` tool available. Which config change would you make to fix this, and — after the agent submits the form — which two browser actions would it use to prove the submission actually happened?

<details>
<summary>Click to reveal the answer</summary>

**Answer:** Add `"browser"` to the profile's allowlist — `tools.alsoAllow: ["browser"]` (or `agents.entries.<agent>.tools.alsoAllow: ["browser"]` for a single agent) — because the `coding` profile includes `web_search` and `web_fetch` but not the full browser tool. To prove the submission, the agent would read the network log with `browser requests` (filtering for the app's submit/fetch URL) and check `browser errors` for page errors; a matching POST/fetch entry with no errors is the evidence.

</details>

---
*Lesson 40 of Phase 3 (Multi-agent, Channels & Extensibility) | Streak: 31 days*
