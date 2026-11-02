# 🎓 OpenClaw Lesson: Control UI & Dashboards
**Date:** 2026-10-29 | **Day:** 22 of learning streak
**Source:** web/control-ui.md, web/dashboards.md, concepts/session-attachment.md | **Difficulty:** intermediate

## 🎯 What You'll Learn

The Control UI is the browser front end for the Gateway, and every thread in it can own a dashboard of live widgets that your agent builds. You'll learn how the UI connects and authenticates, how dashboards and widget permissions work, and how the same Gateway-owned session can be continued from a terminal or a coding harness.

## 📖 The Concept

The Control UI is a small Vite + Lit single-page app served by the Gateway itself (default `http://<host>:18789/`, optionally under `gateway.controlUi.basePath`). It talks directly to the Gateway WebSocket on the same port. Auth is supplied in the WebSocket handshake (token, password, Tailscale Serve identity, or trusted-proxy headers). Gateway auth runs before device pairing, so even a loopback connection does not bypass token or password auth. After pairing, the browser can use a stored per-device token.

Each thread can own a **dashboard**: a fluid grid of widgets with stable names, organized in tabs. It is stored with the owning agent, survives `/new` and `/reset`, and is deleted only when the thread is deleted. You build one by asking: a native report (text, metrics, tables, charts, links) for pinned data summaries, or an HTML widget when you need interactivity. The agent's `dashboard` tool moves, resizes and removes widgets and manages tabs; updating by the same name replaces content in place. `/dashboards` shows a gallery of dashboard-enabled threads.

Widgets that only render need no approval and have no network access. Widgets wanting reach declare capabilities: `net`, `data`, `actions`, or `prompt`. Your session permission mode decides the outcome (Full access grants, Workspace uses an AI reviewer, Guarded shows Allow/Reject, Read only rejects). Grants are bound to the exact widget bytes, so changed code needs a new decision.

Because the Gateway owns session state, the Control UI, TUI, mobile clients and ACP all project the same session rather than keeping copies. "Continue in terminal…" in the session menu copies a credential-free `openclaw resume` command, and `openclaw attach` launches a coding harness with a temporary session-scoped MCP grant.

## 🔑 Key Takeaways

- The Control UI is served by the Gateway and connects straight to its WebSocket; Gateway auth comes before device pairing.
- Dashboards belong to the thread, live in the agent's database, and survive `/reset`.
- Widget reach (`net`, `data`, `actions`, `prompt`) must be declared and is approved per exact widget bytes under your permission mode.
- Sessions live on the Gateway, so any client can continue the same session; credentials are never embedded in session URLs.

## 💡 Practical Example

```text
You: Create a widget named revenue-graph: an interactive bar chart of monthly
     revenue with "Bars" and "Trend" buttons. Pin it to my dashboard.
You: Update revenue-graph with June's numbers.   # same name = update in place
```

Then continue the same session in a terminal:

```bash
openclaw tui deploy-monitor-6db92d48
openclaw attach deploy-monitor-6db92d48   # coding harness, temporary scoped grant
```

## 🔗 Related Concepts

- [Session Dashboards](/web/dashboards)
- [Session synchronization and attachment](/concepts/session-attachment)
- [Permission modes](/gateway/permission-modes)
- [Session management](/concepts/session)

## 🤔 Quick Check

A teammate pastes a widget that fetches a weather API every minute. It was approved yesterday, but today you ask the agent to tweak its HTML and the widget stops fetching until you respond to a prompt. Why, and what would have happened if the widget only rendered static data?

<details>
<summary>Click to reveal the answer</summary>

**Answer:** The edit changed the widget's bytes, so the earlier `net` grant no longer applies and a new decision is required under your session permission mode. A render-only widget declares no reach, so it needs no approval and appears instantly, with its network access fully disabled.

</details>

---
*Lesson 31 of Phase 3 (Multi-agent, Channels & Extensibility) | Streak: 22 days*
