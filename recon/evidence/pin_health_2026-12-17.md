# PIN HEALTH SURVEY 2026-12-17 @ v1.0.6 (priority-run, criterion-3 trigger; re-pin OWNER-GATED)

Target: latest non-prerelease release **v1.0.6** (published 2026-12-16T23:03:13Z),
annotated tag obj `adeacc77faed724d112379f8326e1b2f22915a6b` → commit
`bfc3c81caa2837c53baa6930c3c9a458b1c0acc0` (per pin law, GET git/tags cross-checked
against the cache worktree HEAD). Supersedes the 2026-12-15 v1.0.4 costing; the
intervening release **v1.0.5** (published 2026-12-16T13:28:21Z, tag obj
`3e1b7cdd6070` → commit `e84079c39520fd83a678a41cbeaab2c01dc4c114`) is covered by
this same costing — no separate survey was run for it.

Window: pin `3b421578`..v1.0.6 = **25,056 commits** (sub-window v1.0.4..v1.0.6 =
1,776: v1.0.5's own count 1,413 non-merge / 358 PRs; v1.0.6 246 non-merge / 511
files); main ahead_by **25,191** vs pin, and only **135** past v1.0.6 (compare API)
— the release is the practical frontier. Method identical to 12-10/12-14/12-15:
`sync_repo.py <url> --ref v1.0.6 --wt pinhealth-20261217` + `PIN_HEALTH_REPO`
override; pinned `wt/main` untouched; worktree retired after the run.

## Totals (509 anchor cites)

| verdict | 2026-12-15 (v1.0.4) | 2026-12-17 (v1.0.6) | Δ |
|---|---|---|---|
| OK | 264 | 257 | −7 |
| SHIFTED | 149 | 157 | +8 |
| OOB | 29 | 28 | −1 |
| HINT-DEAD | 6 | 6 | 0 |
| DEAD-FILE | 61 | 61 | 0 |
| MOVED | 0 | 0 | 0 |

## Per-cite diff vs 2026-12-15

7 OK→SHIFTED + 1 OOB→SHIFTED — all eight verified LIVE at v1.0.6 as mechanical
relocations, contracts verbatim:

1. agent-turn-loop `agent/conversation_compression.py:3705` — the cited rotation
   docstring clause ("atomic publication failed ... keep the parent live") sits at
   `:3604`; the formerly-cited line now falls inside `_resolve_compress_call`
   plumbing (file grown to 4,152 lines). Re-anchor at re-pin → :3604 zone.
2. cron-background `cron/job_definition.py:13` — `JOB_DEFINITION_FIELDS =
   frozenset({` live at `:21` (import block grew above; symbol list unchanged).
3. cron-background `cron/jobs_invariants.py:70` — `def _script_is_command_line`
   live at `:79`; the creation-time refusal site `:40` (cited alongside) is
   UNCHANGED and still OK.
4. cron-background `agent/delegation_context.py:96` — `def owned_kanban_task` live
   at `:107` with the same "Tool access is not worker identity" docstring clause at
   `:108-109` (+11 shift).
5. cron-background `agent/delegation_context.py:122` — `scrub_kanban_env` live at
   `:133`, its "silently read-only board" docstring clause at `:142`; the sibling
   cites `:20` (marker constant, live) and `:144` remain OK.
6. profiles-isolation `hermes_cli/env_loader.py:669` — the startup-load-target
   line `home_path = Path(hermes_home) if hermes_home else
   get_process_hermes_home()` live at `:1019` (its `:684`/`:685` launch-guard
   siblings were already non-OK at 12-15 — same class, target `:1034`).
7. tools-toolsets `hermes_cli/plugins.py:463` — **file-split relocation**:
   `PluginContext` moved to `hermes_cli/plugins_context.py` (class at `:38`,
   `def register_tool` at `:302`), both verified live at v1.0.6; `plugins.py`
   retains only the docstring reference. Re-anchor at re-pin names
   `hermes_cli/plugins_context.py` as successor.
8. tools-toolsets `hermes_cli/tools_config.py:826` (OOB→SHIFTED; file grown to 848
   lines) — the disabled-toolset coverage zone is live at `:430-434`
   (`_disabled_entry_tools` at `:348`/`:382`, `_covered` at `:432`).

**0 newly DEAD-FILE** (deadset membership identical to the 2026-12-15 deadlist;
`pin_health_2026-12-17_deadlist.json` records `dead_fresh: []`, `dead_healed: []`),
0 healed, 0 newly OOB/HINT-DEAD. **Headline re-pin scope UNCHANGED**: the
delegation-orchestration 31-dead re-anchor wave (`agent/subagents/` successors),
the sessions-state behavioral rewrite, the 28 remaining OOB re-opens, and the two
chained movers all stand as costed on 12-10/12-14/12-15.

## Relnotes + Tier-A re-read (additive-only)

- `relnote_v1.0.5.txt` + `relnote_v1.0.6.txt` staged (per-version file format of
  `relnote_v1.0.4.txt`, target commits in headers; canary prereleases excluded per
  corpus convention).
- Tier-A re-read vs all drafts — CONTRADICTIONS: none. v1.0.5 surfaces (desktop
  reply-viewport keep, plugin skill-edit opt-out of background reviews, named SSH
  machines + `hermes machines`, sidebar-hover option, Codex quota reset times, new
  media models) and v1.0.6 surfaces (mobile push in relay mode + gateway restart
  result memory, desktop crash-recovery notice, inline-image shrink + oversized
  request guard #167519, terminal timeout message wording) are all additive —
  grepped drafts for absence/old-state clauses ("hermes machines", "push
  notification", "relay mode", "completion sound", "oversized", "Codex quota"):
  the only "oversized" hits describe different contracts (hint head+tail
  truncation, delegation batch refusal, store catch-up refusal) — none asserts a
  state v1.0.5/v1.0.6 changed.
- The `/compress` re-pin re-read flag (prepared-summary + v1.0.4
  `compaction_trigger` route) is CARRIED — neither relnote touches compression.

## Disposition

Re-pin remains **OWNER-GATED**: OWNER ACTION (updated): approve re-pin to
**v1.0.6 @ `bfc3c81caa2837c53baa6930c3c9a458b1c0acc0`**, superseding the 12-15
v1.0.4 target. Full cost unchanged (see 12-10/12-14 sections + the 8 mechanical
re-locations above, incl. the new `plugins.py`→`plugins_context.py` split
successor). Pin and fleet/specs UNCHANGED by this survey; survey worktree
`.repo/wt/pinhealth-20261217` retired after the run.
