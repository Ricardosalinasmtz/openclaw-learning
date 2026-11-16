# Research Summary — 2026-11-16

## Version Status

- **Checked:** `openclaw --version` → `2026.11.3 (847611d)`
- **Baseline (state/progress.json):** `2026.10.9` / hash `8b18b55` (checked 2026-11-09)
- **Result: CHANGED.** Baseline updated to `2026.11.3` / `847611d`, `checkedAt` → `2026-11-16T09:38:02+01:00`, and a new entry appended to `state/version_history.json`.

**What changed (per CHANGELOG.md + full docs-tree diff against the 2026.10.9 npm tarball):**

Security-hardening + reliability release, explicitly "no new configuration options or features":

- **Credential isolation & redaction** across the board: reused/cached plugin results scoped to their connection credentials; Firecrawl/Exa/embedding credentials kept with their scoped endpoints; inline env credentials redacted from config reads; managed Signal daemons and bundled language servers no longer inherit unrelated Gateway secrets; credential-read failures surfaced instead of treated as missing.
- **Private task results:** private subagent completions kept out of streamed chat replies.
- **Reliable child-task handoffs:** a parent can hand off to replacement work after cancelling a child without the cancelled child's completion receipt blocking it.
- **Visible tool failures:** unanswered tool failures reported instead of silently ending a user-addressed turn as success.
- **Bounded authentication:** stalled provider auth stopped at the run deadline, cancellation propagated.
- **Sandboxed image access:** required-sandbox image previews kept inside allowed folders even in Full Access mode.
- **Verified workspace connections:** saved node certificate pins preserved on empty fingerprint; workspace-transfer certificates verified before sending credentials/data.
- **Faster Gateway:** reduced startup module-file loading; no abort-command stalls on long punctuation runs.
- **Safer update recovery:** package-presence-check timeout now recovers, requires fresh valid directory identity before replacement, retains rollback.
- **Cron resilience:** queued cron storage failures no longer exit the Gateway; one-shot cleanup cleared when a job becomes recurring.

**Docs diff (2026.10.9 → 2026.11.3):** 27 new files, 791 modified, **0 removed**. Notable new files: `automation/mcp-events.md` + `plugins/mcp-relay.md` (signed-webhook MCP events can trigger existing Automations; opt-in relay connects ChatGPT/Claude to the Gateway), `install/standalone.md` (Bun standalone executable), `providers/neon.md`, `providers/particle.md`, `providers/poolside.md`, `reference/database-engines.md` (experimental PostgreSQL storage), `plugins/sdk-gateway-ingress.md`, `architecture/writer-admission-authority.md`.

**Curriculum impact:** **No curriculum source doc moved or disappeared** — all 50 curriculum paths from `00_master_strategy.md` still exist and were verified individually. Several docs backing the still-uncovered Phase 4 gaps were substantially revised in this release (noted in the `changes` field of the version-history entry): `gateway/cloud-workers.md` + `gateway/cloud-sessions.md` (new subpages incl. `environment-file.md`), `gateway/remote.md` + `gateway/tailscale.md` (certificate pinning, verified workspace transfers), `tools/code-mode.md` + `tools/swarm.md`.

## Curriculum Gaps (per phase)

| Phase | Status | Curriculum items | Delivered | Queued (pre-run) | Gaps |
|---|---|---|---|---|---|
| `phase_1_core` | completed | 13 | 13 | 0 | none |
| `phase_2_gateway` | completed | 12 | 12 | 0 | none |
| `phase_3_advanced` | completed | 13 | 13 | 0 | none |
| `phase_4_deep` (current) | in_progress | 12 | 2 | 5 | **5** (items 8–12) |

Phase 4 gaps, in curriculum order:

1. ~~Context engine~~ — already queued (2026-11-09)
2. ~~Message queue & run steering~~ — already queued (2026-11-09)
3. ~~Prompt caching & token use~~ — already queued (2026-11-09)
4. ~~Observability: audit, logging, OpenTelemetry~~ — already queued (2026-11-09)
5. ~~Security: threat model & incident response~~ — already queued (2026-11-09)
6. **ACP agents & external harnesses** (item 8) — uncovered
7. **Plugin SDK** (item 9) — uncovered
8. **Remote access & multiple gateways** (item 10) — uncovered
9. **Cloud workers & sessions** (item 11) — uncovered
10. **Code Mode & swarm** (item 12) — uncovered

## Topics Added (3)

Queue held 5 items (≥5), so the 3-topic rule applied. All 3 are `phase_4_deep` curriculum gaps whose source docs were all touched in 2026.11.3 — the version-change preference and the current-phase-gap preference point at the same set.

| # | Topic | Source (verified to exist, title/summary checked) | Difficulty | Section | Priority |
|---|---|---|---|---|---|
| 1 | Cloud workers & sessions | gateway/cloud-workers.md, gateway/cloud-sessions.md, gateway/cloud-workers/environment-file.md | advanced | phase_4_deep | 1 |
| 2 | Remote access & multiple gateways | gateway/remote.md, gateway/tailscale.md, gateway/multiple-gateways.md | intermediate | phase_4_deep | 1 |
| 3 | Code Mode & swarm | tools/code-mode.md, tools/swarm.md | advanced | phase_4_deep | 2 |

Rationale notes:

- All three source files were opened this run; titles/summaries confirmed to match (Cloud Workers: "Dispatch session work to throwaway cloud machines…"; Cloud Sessions: "Run sessions on paired devices or throwaway cloud machines…"; Cloud environment file: devcontainer-style setup file for cloud sessions; Remote access: "Remote access using Gateway WS, SSH tunnels, and tailnets"; Tailscale: Serve/Funnel integration; Multiple gateways: isolation/ports/profiles; Code Mode index + Swarm: sub-agent fan-out from Code Mode).
- **Cloud workers & sessions (p1):** `environment-file.md` is brand new in 2026.11.3 and both main docs were substantially revised — the most version-change-dense uncovered curriculum item. Priority 1 because it is an uncovered gap in the current phase and its docs moved the most this release.
- **Remote access & multiple gateways (p1):** uncovered gap in the current phase; `remote.md` and `tailscale.md` both revised this release (certificate pinning, verified workspace transfers). Priority 1 as an uncovered current-phase gap.
- **Code Mode & swarm (p2):** both docs revised in 2026.11.3, but the change is smaller than the other two and the curriculum item is later in the phase; p2 keeps it behind the two priority-1 gap topics while still ahead of nothing older (it will be the oldest-added topic left after this week's five existing queue items deliver).
- Remaining Phase 4 gaps for a future run: ACP agents & external harnesses (`tools/acp-agents.md` + `plugins/codex-harness.md` — index page unchanged this release), Plugin SDK (`plugins/sdk-overview.md` unchanged, `plugins/building-plugins.md` revised).

## Queue

- **Before:** 5 items — Context engine, Message queue & run steering, Prompt caching & token use, Observability, Security (all phase_4_deep, p2, added 2026-11-09)
- **After:** 8 items — the 5 above preserved in order with original `addedAt`, + 3 new appended (verified: pre-existing entries byte-identical, relative order preserved, new length = 5 + 3)
- Delivery order (priority asc, then `addedAt` asc): the 5 existing p2 topics (added 2026-11-09) deliver first this week (Mon–Fri); the new p1 items (2026-11-16) start next Monday, Cloud workers & sessions first.

## State Changes

- `state/progress.json`: `currentVersion` → `2026.11.3`/`847611d` (checkedAt 2026-11-16T09:38:02+01:00); `queue` appended with 3 entries. Nothing else touched (`phases`, `stats`, `currentPhase`, `skippedTopics`, `settings`, `lastUpdated` left as written by the daily job).
- `state/version_history.json`: one entry appended (2026.11.3 / 847611d) with full change notes and `prioritizedTopics`.

## Git

- Commit 1: research output (`state/progress.json`, `state/version_history.json`, this summary).
- Commit 2: `lessons/` archive for the week ending 2026-11-13 (5 lesson files written by the daily job, uncommitted since last Monday).
