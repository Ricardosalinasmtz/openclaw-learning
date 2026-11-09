# 🎓 OpenClaw Lesson: Skill Workshop & Self-learning
**Date:** 2026-11-06 | **Day:** 28 of learning streak
**Source:** tools/skill-workshop.md, tools/self-learning.md | **Difficulty:** intermediate

## 🎯 What You'll Learn

How OpenClaw agents learn: the Skill Workshop is where an agent stores its own "learned skills" — reusable procedures for repeated tasks — and self-learning is the mechanism that captures those procedures automatically from real conversations. You'll learn how a skill gets created, patched, undone, and archived, and what a background review actually sees and does.

## 📖 The Concept

A learned skill is a *procedure*, not memory. It is the "how" of a task the user repeats, saved as a `SKILL.md` so the agent doesn't have to re-derive the method every time. Facts about the user belong in memory; conventions of one codebase belong in that repo's `AGENTS.md`. Only transferable workflows become skills, and each skill belongs to exactly one agent, where it is always visible (it bypasses skill allowlists).

Skills are created three ways: the foreground agent saves a procedure in the same turn after hard multi-step work (or patches a skill that misled it); a background review looks back over a conversation and saves what the agent didn't; and the `/learn` command forces a learning pass now, optionally from sources you name. Every change applies immediately, saves the previous version first (up to 10 versions kept), and can be undone — by saying "undo", via the Control UI, or with `openclaw skills workshop restore <name>`.

The background review is the heart of self-learning. It is on by default (`skills.workshop.autonomous.mode: "auto"`). OpenClaw counts model iterations per session and queues a review after 10 iterations since the last one; any turn that used a learned skill queues a review immediately. The review runs only after 30 seconds of inactivity, in a private forked session that reuses the foreground provider and model (so the prompt cache still helps) but has write access only through `skill_workshop` — acting tools like `exec` or `write` just return "not available". Cron, heartbeat, subagent, and sandboxed sessions don't count toward reviews. The reviewer hunts for corrections, non-obvious fixes that worked after trial and error, and outdated skills — and it deliberately skips transient failures, one-off tasks, codebase-specific knowledge, and secrets.

Finally, skills decay: learned skills with no activity for 30 days (no reads, views, or changes) are automatically archived by a built-in cleanup, and can be restored at any time. You can inspect everything from the Control UI (Plugins → Skill workshop) or the CLI (`openclaw skills workshop list | changes | show | archive | restore`), and turn all of it off with the mode switch while keeping manual `/learn` available.

## 🔑 Key Takeaways

- Learned skills are agent-specific procedures, versioned on every change, always visible to their agent, and undoable — "undo" in chat or `openclaw skills workshop restore` restores the previous version.
- Background reviews fire after ~10 model iterations (or any turn that used a skill), run in a private idle session with only `skill_workshop` write access, and silently skip routine or ineligible work like cron and subagent sessions.
- The system is self-pruning: 30 days of no activity archives a skill, duplicates get merged into one umbrella skill with `absorbed_into`, and `off` mode disables background learning but not `/learn`.

## 💡 Practical Example

You just spent a session getting your agent to deploy to staging correctly after two failed attempts. The next time it helps, you'll likely see:

```text
💾 Learned: updated `deploy-staging` (tightened the rollback step). Say "undo" to revert this skill change.
```

To verify, inspect what it learned and its history:

```bash
openclaw skills workshop list          # live + archived skills
openclaw skills workshop show deploy-staging
openclaw skills workshop changes       # who changed what, and why
openclaw skills workshop restore deploy-staging   # undo the last change
```

Want it to save a procedure right now instead of waiting for the background review?

```text
/learn docs/runbook.md; focus on recovery
```

If the agent keeps saving things you don't want, flip the switch:

```bash
openclaw config set skills.workshop.autonomous.mode off   # no background reviews or 30-day cleanup
openclaw config set skills.workshop.autonomous.mode auto  # back on
```

## 🔗 Related Concepts

- Skills System — Tool Instruction Files (delivered 2026-09-22)
- Memory System Overview (delivered 2026-09-14)
- Creating skills (docs: tools/creating-skills)
- Skills config — `skills.workshop` schema (docs: tools/skills-config)
- Skills CLI (docs: cli/skills)

## 🤔 Quick Check

Your agent has quietly archived a learned skill called `release-notes-drafting` with the reason "unused for 30 days", but a teammate now needs exactly that workflow for tomorrow's release. Without re-running the whole original task, what is the fastest correct way to bring the skill back, and how would you confirm beforehand that the archive really is the 30-day cleanup and not an accidental merge of the skill into another one?

<details>
<summary>Click to reveal the answer</summary>

**Answer:** Restore it with `openclaw skills workshop restore release-notes-drafting`, which brings back its newest saved version (or a specific version with `--version`), and since archive is a versioned operation the skill is live again immediately. To confirm the cause first, check the change feed with `openclaw skills workshop changes`: a 30-day cleanup records actor `curator` with reason `unused for 30 days`, whereas a merge would show the skill archived with an `absorbed_into` field naming the live skill that absorbed it.

</details>

---
*Lesson 37 of Phase 3 (Multi-agent, Channels & Extensibility) | Streak: 28 days*
