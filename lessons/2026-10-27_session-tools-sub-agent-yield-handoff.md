# 🎓 OpenClaw Lesson: Session Tools & Sub-agent Yield Handoff
**Date:** 2026-10-27 | **Day:** 20 of learning streak
**Source:** concepts/session-tool.md, concepts/subagent-yield-handoff.md | **Difficulty:** intermediate

## 🎯 What You'll Learn

How OpenClaw's session tools let one agent work *across* sessions — listing, reading, messaging, and orchestrating sub-agents — and what actually happens when a busy orchestrator calls `sessions_yield` and its turn ends. You'll learn the distinction between sessions and conversations, the visibility scoping that controls what an agent can see, and how the subagent registry guarantees a child's completion always reaches the original requester even after the requester's turn is gone.

## 📖 The Concept

A **session** is local model context — the conversation an agent is thinking in. A **conversation** is an exact external address: one peer, channel, or thread. They're linked but not interchangeable: several direct messages can share one `main` session while each keeps its own conversation address. The session tools split along that line. `sessions_*` tools operate on local context (list, search, history, send, spawn, yield, status), while `conversations_*` tools address external delivery. `conversations_turn` is the interesting one: it sends to an exact conversation and waits for the correlated reply *inside* the current model turn, instead of starting a second agent run when the reply arrives.

The discovery and management tools are deliberately bounded. `sessions_list` returns focused rows (key, agent, kind, label, token counts, run status) with filters for kind, label, agent, recency, and archive state, plus optional preview fields for mailbox-style triage. `sessions_history` returns a redacted, byte-capped transcript — credential-like text is scrubbed, thinking signatures and inline image data are omitted, long blocks truncate — so it's structured recall, not a raw dump. The `sessions` tool patches settings (label, icon, group, pin, model, thinking level) in batches of up to 100 targets, resets, archives, deletes, or reassigns ownership, and `expectedSessionId` guards every destructive operation against stale keys.

All of this is gated by **visibility**: `self`, `tree`, `agent`, or `all`. The default is `all`, which means an unsandboxed agent can list, read, and message sessions across agents on the Gateway — a powerful default that `tools.agentToAgent` exists to restrict. Incognito sessions stay hidden from every cross-session tool.

The subtle part is what happens when you delegate. `sessions_spawn` returns immediately with a run id and child session key; the child runs in the background and its completion is *announced* back to the parent. But an announced completion is a new message to a parent that may be mid-turn or gone entirely. That's what `sessions_yield` is for: it intentionally ends the current turn so the next message can be a child completion event. Under the hood, the subagent registry takes ownership: when the requester yields, the registry persists the yield intent, freezes the set of child run IDs, and detaches completion from the (now closed) requester turn. When the children settle, the registry schedules a **successor turn** for the requester, and the Gateway admits it while preserving the original requester lineage. The invariants that make this safe: one completion owner (no double settlement), no revived authority (the successor gets fresh admission, not the dead turn's credentials or callbacks), a stable audience (the result always goes to the original requester), and deterministic batches (frozen, sorted run IDs with tie-breakers). Even a cron-spawned orchestrator works this way — cron owns delivery of the scheduled result while the registry owns the nested continuation.

## 🔑 Key Takeaways

- **Sessions ≠ conversations:** a session is model context; a conversation is an external address. Use `conversations_send`/`conversations_turn` for exact external delivery, `sessions_send` for local cross-session messaging.
- **Yield is the orchestrator's primitive:** `sessions_yield` ends your turn so child completion events arrive as messages instead of being lost. The registry, not your turn, owns delivery of the result to the original requester.
- **Visibility is a dial:** `self` → `tree` → `agent` → `all` (default). Cross-agent access is on by default — tighten with `tools.agentToAgent` or a narrower scope.
- **Bounded by design:** history reads are redacted and capped (80 KB), list rows are focused, and yield settlement has hard delivery limits (three attempts, bounded finding sizes).
- **Identity matters:** use the returned `sessionId` as `expectedSessionId` for archive/delete, and session keys for messaging/history.

## 💡 Practical Example

Spawn three research sub-agents, yield, and let their completions wake you back up:

```
1. sessions_spawn  task="Summarize the 2026.9.3 release notes"  (hidden)
   → runId A, childSessionKey agent:main:subagent:…
2. sessions_spawn  task="Diff current config against defaults"
   → runId B
3. sessions_spawn  task="Collect error counts from last 7 days of logs"
   → runId C
4. sessions_yield  (ends your turn; no announcement is pending yet)
```

The parent is now paused. As A, B, C finish, the registry settles the frozen batch and starts a successor turn carrying their results — even though the turn that spawned them no longer exists. You wake up with all three findings, in deterministic order. For an announced single child you'd just wait with `sessions_yield`; for larger fan-out you can instead collect results explicitly with `agents_wait` — collectors send no completion notification, so you must pick one style per batch.

## 🔗 Related Concepts

- [Session management](concepts/session.md)
- [Session state awareness](concepts/session-state.md)
- [Sub-agents](tools/subagents.md)
- [Queue & run steering](concepts/queue.md)

## 🤔 Quick Check

An orchestrator spawns two sub-agents and immediately calls `sessions_yield`. One child finishes in 20 seconds, the other after 30 minutes. Meanwhile the user sends the orchestrator a direct human message in the channel that arrives at minute 5 — while the parent is still paused waiting for the batch. Which message order should the orchestrator expect, and why doesn't the fast child's announcement trigger a competing continuation that would race the batch settlement?

<details>
<summary>Click to reveal the answer</summary>

**Answer:** The direct human message follows ordinary inbound dispatch and is queued/steered into the session normally — it does not wait for the registry batch. The fast child's individual announcement deliberately must not start a competing continuation; only the requester-settle wake delivers the frozen, deterministic batch (child A's result plus child B's, once both settle at minute 30) in one successor turn. That single-owner settlement rule is exactly what prevents the 20-second announcement from racing the 30-minute one.

</details>

---
*Lesson 29 of Phase 3 (Multi-agent, Channels & Extensibility) | Streak: 20 days*
