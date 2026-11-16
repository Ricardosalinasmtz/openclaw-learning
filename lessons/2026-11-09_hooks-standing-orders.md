# 🎓 OpenClaw Lesson: Hooks & Standing Orders
**Date:** 2026-11-09 | **Day:** 29 of learning streak
**Source:** automation/hooks.md, automation/standing-orders.md, concepts/standing-intents.md | **Difficulty:** advanced

## 🎯 What You'll Learn

Today we look at three complementary mechanisms that let your agent act without you prompting it for every task: internal hooks, which react to events inside the Gateway process; standing orders, which grant the agent permanent operating authority for defined programs; and standing intents, which remember event-conditioned instructions like "when X is mentioned, do Y." Understanding when to use each one — and keeping them out of each other's way — is the difference between an agent that feels autonomous and one that feels like a chatbot with a schedule.

## 📖 The Concept

The core idea is a division of labor. **Standing orders** define *what* the agent is authorized to do autonomously: programs with an explicit scope, triggers, approval gates, and escalation rules. **Automations** (cron jobs) define *when* things happen. **Hooks** react to *events* as they occur. A standing order without a trigger is just a suggestion, and a trigger without defined authority is an accident waiting to happen — the docs recommend combining them.

**Internal hooks** are small JavaScript or TypeScript handlers that run directly in the Gateway process when OpenClaw emits an event: `/new`, `/reset`, `/stop`, session and message lifecycle events. You start with the bundled `command-logger` hook: `openclaw hooks list`, `openclaw hooks info command-logger`, `openclaw hooks enable command-logger`, then send `/new` in a conversation and confirm a JSON line with `"action":"new"` appears in `~/.openclaw/logs/commands.log`. That log line — not `openclaw hooks check` — is the proof that a handler actually ran. Keep this distinction sharp: the CLI's `ready`, `eligible`, and `loadable` fields only prove requirements are satisfied and the hook is enabled by config; they don't prove the running Gateway loaded the handler or that the event ever fired. Also remember internal hooks are trusted code, not sandboxed scripts — they inherit the Gateway's full filesystem, network, and environment access, so review hook code before enabling it. Don't confuse internal hooks with *plugin hooks* (`api.on(...)`, for intercepting prompts and tools) or *webhooks* (HTTP ingress from external services); the names overlap but they are separate systems.

**Standing orders** live in your agent workspace — the recommended home is `AGENTS.md` itself, because workspace bootstrap files are auto-injected every session (arbitrary files in subdirectories are *not*). Each program specifies scope, triggers, approval gates, and escalation rules, plus a "What NOT to do" section. The docs' best practice is the **Execute-Verify-Report** loop: do the work, verify the result (file exists, message delivered, data parsed), then report. "I'll do that" is not execution; "done" without verification is not acceptable. Start with narrow authority and expand as trust builds — never "do whatever you think is best" on day one.

**Standing intents** are a third, subtler mechanism: event-conditioned memory. "When the release candidate is mentioned, remind me to verify rollback ownership" is not a clock job — it has no time attached. OpenClaw stores intents in the agent's SQLite database and, on each eligible user turn, runs a deterministic full-text-search keyword prefilter (no model call in the matching path). When a trigger matches, the main reply receives a bounded hidden context block, and the intent's fire budget ticks down. Defaults are deliberately conservative: 24-hour cooldown, maximum 3 fires, 90-day expiry. The mental model for choosing between the tiers: clock time → scheduled task; future event mention → standing intent; vague aspiration → a Markdown note with a review date. Cancellation is always explicit; OpenClaw never infers it from conversation.

## 🔑 Key Takeaways

- Three mechanisms, three jobs: standing orders define *authority* (what), automations define *timing* (when), hooks react to *events* — use each for its lane.
- Put standing orders in `AGENTS.md` so they're injected every session; a standing order without an enforcing automation is a suggestion, not a program.
- Verify hooks by their side effect (a log line, a saved file), not by `hooks check` — `eligible`/`loadable` ≠ loaded ≠ fired.
- Internal hooks are trusted, in-process code with the Gateway's full access; keep handlers short, bounded, and idempotent, and never log message bodies or credentials.
- Standing intents are for event triggers, with conservative defaults (24h cooldown, 3 max fires, 90-day expiry); for anything clock-based, use a scheduled task instead.
- Every standing-order task should follow Execute-Verify-Report, with explicit "What NOT to do" boundaries and an escalation clause that says when to stop and ask.

## 💡 Practical Example

A weekly status report, built from the pieces:

```markdown
<!-- In AGENTS.md -->
## Program: Weekly Status Report

**Authority:** Compile data, generate report, deliver to stakeholders
**Trigger:** Every Friday at 4 PM (enforced via automation job)
**Approval gate:** None for standard reports. Flag anomalies for human review.
**Escalation:** If data source is unavailable or metrics look unusual (>2σ from norm)

### Execution steps

1. Pull metrics from configured sources
2. Compare to prior week and targets
3. Generate report in Reports/weekly/YYYY-MM-DD.md
4. Deliver summary via configured channel
5. Log completion to Agent/Logs/

### What NOT to do

- Do not send reports to external parties
- Do not modify source data
- Do not skip delivery if metrics look bad - report accurately
```

The automation enforces the trigger; the job prompt references the order instead of duplicating it:

```bash
openclaw automations add \
  --name weekly-status-report \
  --cron "0 16 * * 5" \
  --tz Europe/Rome \
  --announce \
  --message "Execute weekly status report per standing orders."
```

And a one-liner event reaction: enable the bundled `command-logger` hook so every `/new` and `/reset` lands in `~/.openclaw/logs/commands.log` — useful for auditing when sessions get reset and why:

```bash
openclaw hooks enable command-logger
tail -n 5 ~/.openclaw/logs/commands.log   # expect a JSON line with "action":"new"
```

Meanwhile, a standing intent covers the event-based gap neither of those handles: "When someone mentions the launch checklist, remind me to confirm the rollback owner" — stored, matched by keyword, and fired at most 3 times over 90 days without any schedule involved.

## 🔗 Related Concepts

- [Automations & Scheduling](/automation/cron-jobs)
- [Skills System — Tool Instruction Files](/tools/skills)
- [Memory System Overview](/concepts/memory)
- [Agent Workspace](/concepts/agent-workspace)
- [Multi-agent Routing & Bindings](/concepts/multi-agent)

## 🤔 Quick Check

You run a small SaaS and want your OpenClaw agent to check every morning whether last night's deploy pipeline succeeded and, on failure, draft a rollback plan and alert you. Separately, you want to be pinged whenever anyone in the team chat says "staging is down", and you want the agent to be allowed to restart a failed deploy service on its own — but to call you immediately if a restart fails twice. Which mechanism from today handles each of those three requirements, where would the restart authority actually live, and what discipline keeps the agent from merely promising the morning check instead of performing it?

<details>
<summary>Click to reveal the answer</summary>

**Answer:** The morning pipeline check is time-based, so it belongs in a scheduled automation job; the "staging is down" ping is event-based, so it belongs in a standing intent (keyword-matched, bounded by its fire budget and cooldown); the authority to restart a service belongs in a standing order defined in `AGENTS.md`, with an approval gate that allows automatic restarts and an escalation rule requiring immediate contact after a second failed restart — enforced by the morning automation (or a heartbeat) referencing that order. The discipline that keeps the agent from just promising the check is the Execute-Verify-Report loop: execute the check, verify the result (pipeline status actually read, alert actually delivered), then report — "I'll do that" is not execution, and "done" without verification is not acceptable.

</details>

---
*Lesson 38 of Phase 3 (Multi-agent, Channels & Extensibility) | Streak: 29 days*
