# Weekly Research Summary — 2026-11-02

## Version Status

**CHANGE DETECTED:** `openclaw --version` reports **2026.10.9 (8b18b55)**; baseline was **2026.9.3 (1391f7c)** (last checked 2026-10-26).

- Appended entry to `state/version_history.json` `versions`.
- Updated `currentVersion` in `state/progress.json` to 2026.10.9 / 8b18b55 / checkedAt 2026-11-02T16:24:42+01:00.

### What changed in 2026.10.9 (CHANGELOG.md — single entry, maintenance release)

Security + recovery focus, 48 in-range PRs:

- `tools.fs.workspaceOnly` now applied to **Gateway-built tools** — delegate changes still require approval; media tools stay inside the workspace.
- **Safe update rollbacks**: git-source rollbacks preserve operator edits (no checkout reset); npm rollbacks retry transient Windows denials and report the exact move that restores a bootable install.
- Live credentials kept out of MCP CLI inspection; Google OAuth client secrets masked in logs.
- SQLite tokenizer-change recovery: intact agent databases and stale full-text indexes recovered, including update snapshots.
- Agent recovery after a full disk without restart.
- Misc fixes: ACP sessions start in the requested working directory; skill metadata preserved with trailing YAML comments; reapproved node connections kept alive.

### Curriculum items affected (source docs moved or disappeared)

Verified all 99 curriculum source paths against the installed docs. Two are **missing**:

| Curriculum item | Phase | Missing doc | What replaced it |
|---|---|---|---|
| 12. Background tasks & run history | phase_2_gateway | `automation/tasks.md` | `automation/cron-jobs/managing-jobs.md` (sibling path in the same item, still present) covers job management; general run-history content now lives in the automation/cron-jobs pages |
| 11. Task Flow | phase_3_advanced | `automation/taskflow.md` | `tools/lobster.md` (sibling path, still present). `automation/index.md` now documents that **the shared Tasks ledger, TaskFlow orchestration API, and TaskFlow Webhooks plugin have been removed**; Lobster is the remaining local pipeline runtime. `gateway/doctor/config-migrations.md` documents the retired TaskFlow Webhooks plugin. |

The queued **"Task Flow"** entry was affected: its source `automation/taskflow.md` no longer exists. I corrected its `source` field in place to `tools/lobster.md, automation/index.md` (no other field touched) so the daily lesson job delivers from live docs. The phase_2 item 12 source `automation/tasks.md` will need the same treatment at delivery time — the lesson should lean on `automation/cron-jobs/managing-jobs.md` plus the automation/cron-jobs pages.

## Gaps Found Per Phase

Phase 1 (13/13) and Phase 2 (12/12) curricula fully covered. `currentPhase` = **phase_3_advanced** (7/13 done).

**Phase 3 (in progress) — 6 gaps:**

1. Nodes & media understanding (item 13) — not completed, not queued
2. MCP servers (item 8) — queued
3. Skill Workshop & self-learning (item 9) — queued
4. Hooks & standing orders (item 10) — queued
5. Task Flow (item 11) — queued (source corrected this week)
6. Browser control (item 12) — queued

**Phase 4 (locked) — all 12 items open:** Gateway WebSocket protocol & TypeBox; Memory architecture (tiers/dreaming/provenance); Context engine; Message queue & run steering; Prompt caching & token use; Observability (audit/logging/OTel); Security (threat model & incident response); ACP agents & external harnesses; Plugin SDK; Remote access & multiple gateways; Cloud workers & sessions; Code Mode & swarm. (All phase-4 source paths verified to exist.)

## Topics Added This Week (3 — queue had 5 ≥ 5, so the 3-topic rule applied)

Priority 1, newest `addedAt` after the existing entries, so they deliver after this week's already-queued gaps but ahead of anything added later; version-change topics first, then the currentPhase gap.

1. **Tools.fs.workspaceOnly & Gateway tool scoping** — `gateway/security/tool-permissions.md, gateway/security/hardened-baseline.md` — intermediate, phase_2_gateway, priority 1
   - Directly covers the 2026.10.9 highlight: `tools.fs.workspaceOnly` now enforced on Gateway-built tools. `tool-permissions.md` documents the flag (line 128) and per-agent access profiles; `hardened-baseline.md` shows it in the recommended baseline config.
2. **Safe update rollback & recovery** — `install/updating/rollback-and-recovery.md, cli/update/repair-and-recovery.md` — intermediate, phase_2_gateway, priority 1
   - Directly covers the 2026.10.9 highlight on safe update rollbacks (git-source rollback preserving operator edits, npm rollback retry behavior, `openclaw update repair`). Both docs' titles/frontmatter verified to match.
3. **Nodes & media understanding** — `nodes/index.md, nodes/media-understanding.md, tools/media-overview.md` — intermediate, phase_3_advanced, priority 1
   - Fills the only unqueued gap in `currentPhase` (phase 3, item 13). All three source docs verified: nodes pairing/capabilities, inbound media understanding, and the media capability overview.

**Skipped in favor of the above:** phase 4 candidates (context engine, message queue & run steering, observability, etc.) are solid but phase-4 is locked and the queue must not starve currentPhase gaps or version-change topics.

## Queue

- **Before:** 5 items (all added 2026-10-26)
- **After:** 8 items (5 preserved in order with original `addedAt`, +3 appended)
- Additionally: the existing "Task Flow" entry's `source` field was corrected (doc removed upstream) — no other existing entry was modified.

## State Files Touched

- `state/progress.json` — `currentVersion` updated; queue appended (8 items); "Task Flow" source corrected. (Note: the file also carried uncommitted lesson-completion edits from the daily lesson job, which are preserved and will be committed together as part of this research commit's staged path.)
- `state/version_history.json` — 2026.10.9 entry appended.
