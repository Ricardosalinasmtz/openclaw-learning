# 🎓 OpenClaw Lesson: Safe update rollback & recovery
**Date:** 2026-11-03 | **Day:** 25 of learning streak
**Source:** install/updating/rollback-and-recovery.md, cli/update/repair-and-recovery.md | **Difficulty:** intermediate

## 🎯 What You'll Learn

How OpenClaw protects you when an update goes wrong: automatic rollback to the previous package, the conditions that make rollback impossible, and the supported recovery paths (verified backups, `update repair`, `update cleanup`) when you need to go back or finish a broken update.

## 📖 The Concept

OpenClaw's updater is designed so that a bad update is usually not a disaster. During activation, `openclaw update` retains the previous package, and if the newly activated version fails verification, the updater can perform an automatic schema-neutral rollback: it stops the new version and restores the previous generation — package, command shim, service definition, and the exact pre-activation config bytes (including the previous config writer stamp). The run then finishes as `rolled-back`, and the CLI still exits nonzero: recovery gets you back to a working Gateway, but it does not turn a rejected version into a successful update.

The critical constraint is that rollback is only automatic when the *state* didn't move forward. The updater compares the shared and per-agent SQLite `user_version` values against their pre-activation values and checks that the config still matches what the new version's activation Doctor reported. If a migration already changed the schema — or the config was edited after activation — the old release simply cannot read the new state, so rollback is refused with `state-migrated-no-rollback`. Restoring code alone can never undo a migration. That is why the docs treat a verified pre-update backup as the real safety net: a complete recovery point must cover the matching package version, `openclaw.json`, the shared `state/openclaw.sqlite`, every per-agent `openclaw-agent.sqlite`, and the workspaces and credentials — all restored from the same backup generation, never mixed across generations.

For downgrades, `openclaw update --tag <known-good-version>` is the supported route: it validates the target, runs required Doctor migrations, and verifies the activated Gateway, and it will ask for explicit downgrade confirmation. A raw `npm i -g` replacement is not a recovery path — it does not retain the previous package or run the recovery workflow. If the older release can't read the current state at all, the supported action is restoring your verified pre-update backup together with its matching older release, with the Gateway stopped throughout.

Finally, two companion subcommands close the loop. `openclaw update repair` finishes interrupted finalization — Doctor fixes, plugin sync, registry refresh — when the core package already changed but the follow-up work didn't converge, and it can also settle stranded recovery records left by older updaters. `openclaw update cleanup` retires the retained migration recovery originals *after* you've verified the upgrade works; always preview with `--dry-run` first, stop the Gateway (and any SQLite readers) before applying, and remember cleanup permanently deletes the rollback originals — they are evidence and recovery material, not a full backup. If you're stuck with no obvious failure, `openclaw triage` hands local diagnostics and the recorded failed-update outcome to a coding agent (Claude Code, Codex, OpenCode, or Pi, in that order) to repair and verify the installation.

## 🔑 Key Takeaways

- Automatic rollback restores the previous package, shim, service definition, and exact pre-activation config — but only if database schemas and config are unchanged; migrated state means `state-migrated-no-rollback`, and only a verified backup + matching release gets you back.
- Always create an independent verified backup before a significant update: `openclaw backup create --output ~/Backups/openclaw --verify`. The updater's automatic config copy is *not* a full-state recovery point.
- After any recovery, verify before cleaning up: `openclaw --version`, `openclaw health`, `openclaw gateway status --deep --json`, `openclaw doctor --lint --json`, then `openclaw update cleanup --dry-run`. During recovery, set `OPENCLAW_NO_AUTO_UPDATE=1` so the auto-updater doesn't immediately re-apply the broken release.
- `openclaw update repair` finishes interrupted post-update work (Doctor, plugin convergence); `openclaw update cleanup` permanently retires recovery originals only after you've verified the install. Neither rewrites a failed update's history — the original run keeps its nonzero exit even if the repair succeeds.

## 💡 Practical Example

A Tuesday update leaves the Gateway broken. First, read the recorded reason rather than guessing:

```bash
openclaw update status --json   # what failed, and was it rolled back?
```

If the updater already performed a verified rollback, the Gateway should be serving the old version again — verify it:

```bash
openclaw --version
openclaw gateway status --deep --json
```

If instead the report shows `state-migrated-no-rollback` (a migration ran forward and the old release can't read the new state), the package rollback is off the table. Restore your verified backup with its matching release:

```bash
openclaw gateway stop
openclaw backup create --verify        # preserve current (migrated) state too, separately
# restore the pre-update backup archive (see /install/backups) and reinstall the
# matching older package, then:
openclaw doctor --fix --non-interactive
openclaw gateway start
openclaw update cleanup --dry-run      # preview retiring recovery originals
```

If the update instead failed *after* the core package changed (e.g., plugin sync or Doctor never converged), finish it with:

```bash
openclaw update repair
```

And if you're genuinely stuck with a failed update on the Gateway host, `openclaw triage` starts the first available coding agent with your local diagnostics and the captured failure so it can repair and re-verify the install.

## 🔗 Related Concepts

- [Doctor, Health & Troubleshooting](/cli/doctor) — the verification and repair checks that run around updates
- [Backup](/cli/backup) — creating the verified pre-update archive rollback depends on
- [Triage](/cli/triage) — agent-assisted repair of a failed update
- [Updating](/install/updating) — the broader update guide, including automatic updates

## 🤔 Quick Check

You run `openclaw update` and the new version activates, but its activation Doctor completes a database migration and then Gateway verification fails. The update report says rollback was refused with `state-migrated-no-rollback`. Why was automatic rollback impossible in this case, and what is the supported path to get back to the previous working release?

<details>
<summary>Click to reveal the answer</summary>

**Answer:** The Doctor migration moved the database schema (and possibly config) forward, so the older release can no longer read the current state — the updater refuses to restore old code on top of migrated state, because restoring code alone cannot undo a migration. The supported path is to restore a verified pre-update backup together with its matching older OpenClaw release: stop the Gateway, restore the backup set (config, shared database, per-agent databases) from one backup generation, reinstall the corresponding package, then verify with health and doctor checks before touching recovery originals.

</details>

---
*Lesson 34 of Phase 2 (Gateway, Configuration & Safety) | Streak: 25 days*
