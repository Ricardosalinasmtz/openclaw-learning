# 🎓 OpenClaw Lesson: Multi-agent Routing & Bindings
**Date:** 2026-10-26 | **Day:** 19 of learning streak
**Source:** concepts/multi-agent.md, concepts/agent-bindings.md | **Difficulty:** intermediate

## 🎯 What You'll Learn

How a single OpenClaw Gateway can host multiple fully isolated agents — each with its own workspace, auth profiles, and session store — and how **bindings** deterministically route inbound messages to the right agent. You'll learn the three routing keys (`agentId`, `accountId`, `peer`), the precedence rules, and the most common configuration mistakes.

## 📖 The Concept

In single-agent mode everything is simple: one `main` agent, one workspace, and every message lands in the main session. Multi-agent mode lets you run several isolated personas inside one Gateway process. Each agent is a full per-persona scope: its own workspace files (`AGENTS.md`, `SOUL.md`, `USER.md`), its own state directory (`agentDir`) holding auth profiles and the model registry, and its own SQLite session store. Never reuse an `agentDir` across agents — it causes auth and session state collisions.

When a message arrives on a channel, the channel first applies its normal access rules (pairing, `dmPolicy`, group policy, allowlists). **Only after the message is admitted** does OpenClaw decide which agent answers it. That decision is made by **bindings**: each binding names an `agentId` and matches channel facts — `accountId`, `peer` (a specific direct, group, or channel), `guildId`, `teamId`, or Discord `roles`. If no binding matches, the agent marked `default: true` receives the message.

Routing is deterministic and most-specific-wins: a concrete peer match beats account and channel fallbacks. Within the same tier, the first binding in config order wins, so put narrow rules before broad ones when they share a tier. Two subtle gotchas: an omitted `accountId` matches *only* the channel's default account (use `"*"` for an explicit channel-wide fallback), and bindings are routing, not access control — a binding pointing at an account the channel never accepts does nothing.

Because each agent can carry its own sandbox mode, tool allow/deny lists, and even its own model, one Gateway can serve multiple people or multiple personas while keeping core state cleanly separated: a fast everyday agent on WhatsApp, a deep-work agent on Telegram, a sandboxed family agent bound to a single group.

## 🔑 Key Takeaways

- **Three routing keys:** `agentId` (the brain: workspace + auth + sessions), `accountId` (a channel login, e.g. two WhatsApp numbers), and `peer` (a specific conversation). Bindings route by these facts.
- **Most-specific wins:** peer > guild/team/roles > account > channel > default agent; config order only breaks ties within the same tier.
- **Bindings ≠ access control:** pairing, `dmPolicy`, and allowlists decide whether a message is admitted at all — configure them independently of bindings.
- **Omitted `accountId` = default account only.** Use `accountId: "*"` for a channel-wide fallback.
- **One `agentDir` per agent**, never shared, and exactly one agent should be `default: true` — a binding to a missing agent misroutes silently.

## 💡 Practical Example

Route two Telegram bots to two different agents — a default everyday agent and an alerts specialist:

```json5
{
  agents: {
    entries: {
      main: { default: true, workspace: "~/.openclaw/workspace-main" },
      alerts: { workspace: "~/.openclaw/workspace-alerts" },
    },
  },
  bindings: [
    { agentId: "alerts", match: { channel: "telegram", accountId: "alerts" } },
  ],
  channels: {
    telegram: {
      accounts: {
        default: { botToken: "123456:ABC...", dmPolicy: "pairing" },
        alerts: { botToken: "987654:XYZ...", dmPolicy: "allowlist", allowFrom: ["tg:123456789"] },
      },
    },
  },
}
```

Then restart and verify:

```bash
openclaw gateway restart
openclaw agents list --bindings
openclaw channels status --probe
```

Messages from the `alerts` bot now resolve to the alerts agent with its own workspace and session store; everything else falls through to `main`.

## 🔗 Related Concepts

- [Channel routing](channels/channel-routing.md)
- [Sub-agents & delegation](tools/subagents.md)
- [Sandboxing](gateway/sandboxing.md)
- [Configuration basics](gateway/configuration.md)

## 🤔 Quick Check

You run a Gateway with a default `home` agent and a `work` agent, both on WhatsApp accounts `personal` and `biz`. You want one specific WhatsApp group to be handled by `work` while all other messages on `personal` go to `home`. You write two bindings — the group `peer` binding for `work`, and an account binding for `home` — but you leave the broader `home` binding first in config order. Does your setup work, and why?

<details>
<summary>Click to reveal the answer</summary>

**Answer:** Yes — the group binding wins regardless of config order, because peer matches are a more specific tier than account matches, and routing is most-specific-wins, not first-match-wins. Config order only breaks ties *within* the same tier, so the broader `home` rule listed first does not shadow the narrower group rule. Just make sure the group binding explicitly includes `accountId: "personal"` — an omitted `accountId` would match only the default account.

</details>

---
*Lesson 28 of Phase 3 (Multi-agent, Channels & Extensibility) | Streak: 19 days*
