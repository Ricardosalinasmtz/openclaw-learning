# 🎓 OpenClaw Lesson: Channels Overview & Routing
**Date:** 2026-10-28 | **Day:** 21 of learning streak
**Source:** channels/index.md, channels/channel-routing.md, channels/telegram.md | **Difficulty:** intermediate

## 🎯 What You'll Learn

OpenClaw doesn't have to live in the terminal — it can talk to you in the chat apps you already use. This lesson covers the channel model (what a channel is, the bundled/official/external plugin tiers), how inbound messages are routed deterministically to an agent and a session, and how to configure Telegram as the concrete example, including the access controls that keep a bot safe.

## 📖 The Concept

A **channel** is a chat-platform plugin — Telegram, Discord, Slack, WhatsApp, Signal, iMessage, Matrix, and ~30 others — that connects to the Gateway. Text works everywhere; media and reactions vary by channel. Channels come in three tiers: **bundled plugins** ship with the core install (Telegram, A2A, Reef), **official plugins** install with one command (`openclaw plugins install @openclaw/<id>`) or on demand during onboarding, and **external plugins** are maintained outside the OpenClaw repo (WeChat, WeCom, Zalo ClawBot). Regardless of tier, a new channel is only picked up after a Gateway restart, and WebChat is the internal UI channel rather than a configurable outbound target. The docs recommend starting with Telegram: it needs only a BotFather token, no plugin install and no QR pairing, so it's the fastest channel to get working (`openclaw channels add --channel telegram --token <bot-token>`).

Routing is the core idea, and it is **deterministic: the model never picks a channel**. A reply always goes back to the channel the message came from. For each inbound message, OpenClaw picks one agent by walking a ranked list: exact peer match via `bindings`, then parent peer (thread inheritance), peer wildcard, Discord guild+roles, Discord guild, Slack team, account match, channel-wide wildcard, and finally the fallback owner. When a binding includes multiple match fields, all of them must match. The matched agent decides which workspace and session store are used, and `bindings[]` in the config is where you map channels, teams, and specific peers to agents.

Sessions are where routing becomes visible in the key shapes. By default (`session.dmScope: "main"`), DMs from every channel collapse into the agent's single **main** session — `agent:<agentId>:main` — so context is shared across platforms, which is also why WebChat gives you a cross-channel view. Groups stay isolated per group: `agent:<agentId>:<channel>:group:<id>`, and threads extend that key (Discord/Slack append `:thread:<threadId>`, Telegram forum topics embed `:topic:<topicId>`). You can change DM collapsing with `dmScope` (`per-peer`, `per-channel-peer`, `per-account-channel-peer`) and group isolation with `session.groupScope: "main"`, with per-route binding overrides winning over the global value. There is also a safety pin: with `dmScope: "main"` and exactly one non-wildcard `allowFrom` entry, DMs from anyone else are recorded but never overwrite the main session's `lastRoute`.

Telegram is the canonical example, and it shows the access-control pattern every channel follows. Two independent gates: **who may DM the bot** (`dmPolicy`: `pairing` default, `allowlist`, `open`, `disabled`, with `allowFrom` holding numeric user IDs) and **which groups** (`channels.telegram.groups` allowlist, with per-group `groupPolicy`, `groupAllowFrom`, and `requireMention`). The classic trap: negative supergroup IDs starting with `-100` are group IDs and belong under `groups`, never under `groupAllowFrom` — that key filters *which senders inside an allowed group* may trigger the bot. Group replies require an `@botusername` mention by default, pairing approval grants DM access only (group authorization comes from explicit config allowlists), and long polling with a durable update queue is the default transport, guarded so only one active poller uses a bot token at a time.

## 🔑 Key Takeaways

- Channels are Gateway-connected platform plugins in three tiers: bundled (Telegram), official (Discord, Slack, WhatsApp, …), external (WeChat). Text works everywhere; adding a channel requires a Gateway restart.
- Routing is deterministic: replies return to the originating channel, and the agent is chosen by ordered `bindings` matches — the model never selects a channel.
- Session keys encode routing: DMs collapse into the `main` session by default, groups are isolated per channel and group, and threads/topics extend the key.
- Access control is layered: DM policy + `allowFrom` for direct messages; group allowlist + `groupAllowFrom` + `requireMention` for groups. Negative `-100…` IDs are group IDs and go under `groups`.
- Pairing is DM-only authorization — group access still requires explicit config allowlists, and `groupAllowFrom` never substitutes for the group allowlist.

## 💡 Practical Example

Connect a single-owner Telegram bot and put it in one project group:

```bash
# 1. Create the bot in @BotFather, then:
openclaw channels add --channel telegram --token <bot-token>
openclaw gateway restart

# 2. DM the bot and approve the pairing request (codes expire after 1h)
openclaw pairing list telegram
openclaw pairing approve telegram <CODE>
```

```json5
// 3. ~/.openclaw/openclaw.json — single-owner setup
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "123:abc",
      dmPolicy: "pairing",
      allowFrom: ["8734062810"],          // your numeric user ID
      groupPolicy: "allowlist",
      groups: {
        "-1001234567890": { requireMention: true }
      }
    }
  }
}
```

Now `@your_bot ping` in the group triggers the agent (session key `agent:main:telegram:group:-1001234567890`), plain group chatter stays silent, and your DMs continue to share the main session with WebChat. To route that one group to a dedicated agent instead, add a `bindings[]` entry matching the group peer — the matched agent then gets its own workspace and session store.

## 🔗 Related Concepts

- [Multi-agent Routing & Bindings](2026-10-26_multi-agent-routing-bindings.md) — the binding layer this lesson builds on
- [Session Management & Routing](2026-09-11_session-management-routing.md) — session keys and `dmScope`
- [Sub-agents & Delegation](2026-09-18_sub-agents-delegation.md)
- [Exec Approvals & Allowlists](2026-10-14_exec-approvals-allowlists.md) — approvals can be delivered over Telegram DMs

## 🤔 Quick Check

You're deploying a support bot for a small company: a Telegram bot where DMs must stay owner-only, one client group should accept messages from any of its members without an @mention, and every other group must be blocked. Which config keys would you set for that, and why can't `groupAllowFrom: ["*"]` on its own serve as the "allow this group" switch?

<details>
<summary>Click to reveal the answer</summary>

**Answer:** Set `dmPolicy: "allowlist"` with your numeric user ID in `allowFrom` (owner-only DMs), keep the default `groupPolicy: "allowlist"`, list the client group's negative `-100…` chat ID under `channels.telegram.groups` with `groupAllowFrom: ["*"]` and `requireMention: false` so any member of that one allowed group can trigger the bot without mentioning it. The reason is that `groupAllowFrom` filters which senders inside a group may trigger the bot — it does not decide which groups the bot operates in at all. A group not listed under `channels.telegram.groups` is rejected by the group allowlist before any sender check runs, so `groupAllowFrom: ["*"]` alone would admit no group anywhere.

</details>

---
*Lesson 30 of Phase 3 (Multi-agent, Channels & Extensibility) | Streak: 21 days*
