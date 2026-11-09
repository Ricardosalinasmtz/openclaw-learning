# Research Summary — 2026-11-09

## Version Status

- **Checked:** `openclaw --version` → `2026.10.9 (8b18b55)`
- **Baseline (state/progress.json):** `2026.10.9` / hash `8b18b55`
- **Result: unchanged.** `currentVersion.checkedAt` updated to `2026-11-09T09:36:18+01:00`.
- No `version_history.json` entry needed. No curriculum source docs moved or disappeared since 2026-10.9 was detected on 2026-11-02 (the prior run already handled the `automation/tasks.md` / `automation/taskflow.md` removals).

## Curriculum Gaps (per phase)

| Phase | Status | Curriculum items | Delivered | Queued | Gaps |
|---|---|---|---|---|---|
| `phase_1_core` | completed | 13 | 13 | 0 | none |
| `phase_2_gateway` | completed | 12 | 12 | 0 | none |
| `phase_3_advanced` (current) | in_progress | 13 | 10 | 3 | none (all 3 remaining are already queued) |
| `phase_4_deep` | locked | 12 | 0 | 0 | **all 12** |

- Phase 3 remaining items — Hooks & standing orders, Task Flow, Browser control — are already in the queue (added 2026-10-26), so no new Phase 3 topics are needed this week.
- Phase 4 is the next phase with uncovered curriculum. 7 of its 12 items were added (curriculum order 1–7); the remaining 5 (ACP agents & external harnesses, Plugin SDK, Remote access & multiple gateways, Cloud workers & sessions, Code Mode & swarm) stay for future weekly runs.

## Topics Added (7)

Queue had 3 items (<5), so the 7-topic rule applied. All 7 are Phase 4 curriculum gaps, added in curriculum order. Priority 2 (gap priority, but kept below no-priority-1 so the three already-queued Phase 3 lessons — older `addedAt`, same priority band — deliver first and the current phase completes before Phase 4 opens).

| # | Topic | Source (verified to exist) | Difficulty | Section | Priority |
|---|---|---|---|---|---|
| 1 | Gateway WebSocket protocol & TypeBox | gateway/protocol.md, concepts/typebox.md | advanced | phase_4_deep | 2 |
| 2 | Memory architecture: tiers, dreaming, provenance | concepts/memory-architecture.md, concepts/dreaming.md, concepts/memory-provenance.md, concepts/active-memory.md | advanced | phase_4_deep | 2 |
| 3 | Context engine | concepts/context-engine.md | advanced | phase_4_deep | 2 |
| 4 | Message queue & run steering | concepts/queue.md, concepts/queue-steering.md, tools/steer.md | advanced | phase_4_deep | 2 |
| 5 | Prompt caching & token use | reference/prompt-caching.md, reference/token-use.md, concepts/usage-tracking.md | intermediate | phase_4_deep | 2 |
| 6 | Observability: audit, logging, OpenTelemetry | gateway/audit.md, gateway/logging.md, gateway/opentelemetry.md | advanced | phase_4_deep | 2 |
| 7 | Security: threat model & incident response | security/THREAT-MODEL-ATLAS.md, security/incident-response.md, gateway/operator-scopes.md | advanced | phase_4_deep | 2 |

Rationale notes:

- Every source file was opened and its title/summary confirmed to match the topic before recording the path.
- Item 2 maps to Phase 4 curriculum #2 ("Memory architecture: tiers, dreaming, provenance" — memory-architecture, dreaming, memory-provenance, active-memory).
- Item 5's `concepts/usage-tracking.md` fits "token use / usage" (usage tracking surfaces, token/model attribution); prompt-caching + token-use cover the cost/latency half of the curriculum item.
- Item 7 bundles the threat model atlas, incident response, and operator scopes per the curriculum's single lesson entry.

## Queue

- **Before:** 3 items (Hooks & Standing Orders, Task Flow, Browser Control — all phase_3_advanced, p2, added 2026-10-26)
- **After:** 10 items (3 existing preserved in original order with original `addedAt` + 7 new above)
- Delivery order (priority asc, then `addedAt` asc): the 3 Phase 3 lessons first (Mon–Wed of this week), then Phase 4 topics 1–4 (Thu–Fri), with topics 5–7 spilling into next week's window.

## State Changes

- `state/progress.json`: `currentVersion.checkedAt` → 2026-11-09T09:36:18+01:00; `queue` appended with 7 entries; `lastUpdated` → 2026-11-09. No other fields touched (`phases`, `stats`, `currentPhase` unchanged).
- `state/version_history.json`: unchanged.
