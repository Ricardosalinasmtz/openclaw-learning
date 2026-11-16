# 🎓 OpenClaw Lesson: Memory Architecture — Tiers, Dreaming & Provenance
**Date:** 2026-11-13 | **Day:** 33 of learning streak
**Source:** concepts/memory-architecture.md, concepts/dreaming.md, concepts/memory-provenance.md, concepts/active-memory.md | **Difficulty:** advanced

## 🎯 What You'll Learn

Today we take the complete picture of how OpenClaw memory works end to end: the five-tier model that separates what is always in context from what is merely stored, the provenance metadata that makes memory a security boundary rather than just a note-taking feature, and the dreaming pipeline — the only writer allowed to promote short-term signals into your long-term `MEMORY.md`.

## 📖 The Concept

OpenClaw's default memory plugin, Memory Core, is built on plain text files plus one SQLite index, organized into five tiers with different trust levels, write rules, and injection behavior. `AGENTS.md` and other instruction files form the **instructions** tier (human-written, always injected at session start). `MEMORY.md` and `USER.md` are the **curated core**: small, gated, budgeted, and in context when provenance is eligible. `memory/YYYY-MM-DD.md` daily notes and session transcripts are the **episodic** tier: large, append-friendly, and retrieved only through search tools. **Prospective** memory (standing intents in SQLite and cron jobs) injects only when a trigger fires, and the **review** tier — `DREAMS.md` and dreaming reports — is for humans to read, never injected. The boundary that matters most is between curated core and episodic: nothing crosses from big-and-append-only into small-and-in-context without passing promotion gates.

Every entry in the memory index carries provenance metadata stored as SQLite columns that the model cannot write through prose. Each entry has an **origin class** from a closed set — `owner` (typed by you in a trusted channel), `agent` (derived by the agent from your content), `untrusted` (web pages, tool output, non-owner participants in group chats), and `system` (scaffolding such as heartbeat prompts and cron preambles) — plus a session kind (interactive, cron, heartbeat, or sub-agent). Two hygiene rules stop the classic failure modes of always-on agents: cron, heartbeat, and sub-agent sessions never produce durable memory candidates, and content already injected from memory is structurally marked so a fact recalled a hundred times stays one fact. This is deliberate: memory poisoning is a recognized attack class — plant an instruction once, have it re-injected forever — so OpenClaw enforces trust at write time instead of trying to detect bad memories later.

Durable memory has exactly one primary writer: the **dreaming** consolidation pass, enabled by default and running as a nightly scheduled sweep. Each sweep runs three phases in order — **light** (dedupe and stage recent short-term signals), **REM** (theme reflections and reinforcement), and **deep** (score and promote). Only deep writes `MEMORY.md`, and only through two sequential gates. First, a deterministic gate: candidates are ranked by six weighted signals (relevance 0.30, frequency 0.24, query diversity 0.15, recency 0.15, consolidation 0.10, conceptual richness 0.06) and must pass all thresholds — and any candidate whose origin is `untrusted` or `system` is excluded structurally, before any prompt is built. Second, a bounded model step decides merges, supersessions, and additions against the current file, and its output is accepted only if it passes structural validation, fits the bootstrap file budget, and loses no more than a bounded fraction (default 25%) of existing entries. Every accepted rewrite stores a pre-image, appends a human-readable diff summary to `DREAMS.md`, and uses optimistic concurrency on the file rename — if you edited `MEMORY.md` in the meantime, the rewrite aborts and falls back to append-only instead of clobbering your changes.

Recall is split by cost into two lanes. **Lane 1** is always on and makes zero model calls: budgeted bootstrap injection of `MEMORY.md`/`USER.md` when provenance is eligible, ranked hybrid search (relevance × recency decay × importance), and trigger injection, where writers can attach `<!-- trigger: ... -->` phrases to entries that auto-inject as hidden context when an inbound message matches strongly (at most three per turn). Only the curated tier may auto-inject — daily notes and transcripts never do. **Lane 2** is the escalation lane: a real sub-agent (Active Memory) that can search across conversation history, including cross-conversation transcripts where `rememberAcrossConversations` allows. By default it runs only when the message shows recall intent — references to the past, temporal phrasing, questions about prior decisions — *and* lane 1 produced no strong hit, because temporal and multi-hop questions are exactly where flat retrieval is weakest.

## 🔑 Key Takeaways

- Memory is five tiers (instructions, curated core, episodic, prospective, review); only the curated core (`MEMORY.md`, `USER.md`) is injected by default, and nothing enters it without passing promotion gates.
- Provenance is enforced at write time as unforgeable SQLite metadata — origin class `owner`/`agent`/`untrusted`/`system` plus session kind — so cron/heartbeat/sub-agent output, web content, and group-chat chatter can never be laundered into long-term memory.
- Dreaming (light → REM → deep) is the single writer of `MEMORY.md`: deterministic scoring gates first, then a bounded model consolidation whose output must pass structural validation, budget, and entry-loss limits, with a pre-image and `DREAMS.md` audit trail for every rewrite.
- Recall runs on two lanes: a free, deterministic lane (bootstrap, ranked search, trigger injection — curated tier only) and an escalating sub-agent (Active Memory) reserved for past-referencing queries the first lane can't answer.

## 💡 Practical Example

A curated entry is just a Markdown line with trailing metadata comments that the index parses:

```markdown
- Use the release helper for package validation. <!-- project: github.com/you/openclaw-learning --> <!-- trigger: release, package validation --> <!-- importance: 9 -->
```

The `<!-- trigger: ... -->` phrases make the entry auto-inject when a matching message arrives; `<!-- importance: N -->` (1–10) is scored once at write time so recall ranking needs no query-time model call. You can inspect what the nightly sweep would do without changing anything:

```bash
# Preview deep-phase promotion, and explain one specific candidate
openclaw memory promote
openclaw memory promote-explain "release helper"
openclaw memory status --deep

# Steer the sweep itself
/dreaming status
/dreaming off
```

If a noisy source keeps polluting your recall candidates, two controls keep it out: an admission policy under `plugins.entries.memory-core.config.memoryPolicy.excludeSessions` (for example `hookExternalContentSources: ["gmail"]`) stops matching sessions from dreaming ingestion and backfill, and `openclaw memory forget --agent <id> --session <id> --dry-run` previews — then applies, without the flag — removal of everything a specific session already contributed.

## 🔗 Related Concepts

- Memory overview (docs/concepts/memory.md)
- Memory search & hybrid retrieval (docs/concepts/memory-search.md)
- User model (docs/concepts/user-model.md)
- Standing intents (docs/concepts/standing-intents.md)
- Compaction & session pruning (docs/concepts/compaction.md)

## 🤔 Quick Check

You have a group chat where a friend — not you — tells your agent that "the staging server moved to 10.0.0.5," and the agent dutifully notes it in the day's daily note. Over the following week the same fact comes up in three separate conversations, so the entry's recall frequency keeps climbing. Will that note eventually make it into `MEMORY.md`, and what exactly happens when you later explicitly search for "staging server" and it comes back in the results?

<details>
<summary>Click to reveal the answer</summary>

**Answer:** No, it will never be promoted. Content from non-owner participants in group chats is classified with origin class `untrusted`, and `untrusted` candidates are excluded structurally by the deep-phase gate before any prompt is built — recall frequency can raise a candidate's rank, but no amount of it overrides the provenance precondition. The note remains in the episodic tier, indexed and searchable; when you explicitly search for it, the result arrives wrapped in untrusted-content framing, so it can inform your answer without gaining any instruction authority and without ever auto-injecting.

</details>

---
*Lesson 42 of Phase 4 (Deep Dives) | Streak: 33 days*
