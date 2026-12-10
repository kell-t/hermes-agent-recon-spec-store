# Pin-health survey — v0.23.1 → v1.0.0 (2026-12-10, priority run)

Trigger (criterion 3): GitHub `releases/latest` = **v1.0.0**, published
2026-12-08T12:23:18Z, non-prerelease — newer than the pin v0.23.1 and newer
than v0.23.3, the target of the 2026-11-23 costing. The 11-23 survey is
therefore superseded as the re-pin readiness record. Re-pin remains
OWNER-GATED — this file is the readiness survey only; the pin is unchanged
(`3b421578588243f920886e6fe79a6faa87ea026e`).

## Tag resolution (per pin law)

- `refs/tags/v1.0.0` → annotated tag object `c53eb4ed1981d8343aa7f64dbdf2444b3628a7a1`
  → commit `2e0157dd930767521e3f9ed1a7f61a7b59a0576d` (`GET /git/tags/<obj>`
  object.sha; the cache worktree checked out at tag `v1.0.0` resolves to the
  same commit).
- Window pin..v1.0.0: **19,510 commits** (local `git rev-list --count`).
  Tree-level diff: 7,635 added / 8,279 modified / 845 deleted / ~357 detected
  renames. Release notes stored `recon/evidence/relnote_v1.0.0.txt` (103.7 KB
  body, includes the release's own waived-test notes — one of them confirms
  the Gemini native provider removal, #166103).
- Default branch vs pin (criterion 4, measured 2026-12-10): main ahead_by
  **20,566** (compare API) — subsumed by the release.

## Method

`recon/scripts/pin_health.py` with `PIN_HEALTH_REPO` env override (same
method as 2026-11-23). Survey checkout via
`sync_repo.py --ref v1.0.0 --wt pinhealth-20261210` (named worktree at
`.repo/wt/pinhealth-20261210`, detached at `2e0157dd`; pinned `wt/main`
verified still at `3b421578` before and after — untouched; worktree retired
after the run). Raw output: `recon/evidence/pin_health_2026-12-10.json`;
dead-cite companion: `recon/evidence/pin_health_2026-12-10_deadlist.json`.

## Results — 509 unique anchor cites at v1.0.0 (same fleet as 11-23)

| Verdict | v1.0.0 | v0.23.3 (11-23) |
|---|---|---|
| OK | 279 | 363 |
| SHIFTED | 137 | 113 |
| OOB | 29 | 6 |
| HINT-DEAD | 6 | 5 |
| DEAD-FILE | 58 | 21 |
| MOVED | 0 | 1 |

Transitions vs the 11-23 survey: 37 cites **freshly dead** (30 OK→DEAD,
6 SHIFTED→DEAD, 1 MOVED→DEAD); 55 newly SHIFTED; 13 newly OOB + 10
SHIFTED→OOB; 15 cites non-OK at v0.23.3 are **OK again** at v1.0.0.

Per-cap collapse zones: **delegation-orchestration** 31/37 cites DEAD-FILE
(+2 OOB, only 6 OK); **sessions-state** unchanged in character (19 DEAD,
5 OOB, 4 OK — behavioral-rewrite class carried from 11-23); tools-toolsets
15 OOB + 3 DEAD; cron-background 6 OOB. agent-turn-loop and
profiles-isolation carry 1–4 DEAD each (chained movers, below). All other
caps are OK/SHIFTED only (mechanical band).

## HEADLINE 1 — `4ae91d1a13` "refactor(agent): the delegation runtime moves
to agent/subagents/" (2026-11-30): re-anchor class, not death

All 8 dead delegation files have live successors verified in the v1.0.0 tree
(rename-detected with `git show -M` per file; the pathspec-filtered window
diff had suppressed the pairing — lesson recorded):

| Dead at v1.0.0 (cites) | Successor (live at v1.0.0) |
|---|---|
| tools/delegate_tool.py (12) | agent/subagents/spawn.py |
| tools/delegate_tool_config.py (5) | agent/subagents/config.py |
| tools/subagent_worktree.py (5) | agent/subagents/worktree.py |
| tools/delegate_tool_child_run.py (2) | agent/subagents/child_run.py |
| tools/delegate_tool_toolsets.py (2) | agent/subagents/toolsets.py |
| tools/delegation_live_log.py (2) | agent/subagents/live_log.py |
| tools/async_delegation.py (2) | agent/subagents/background.py |
| tools/delegate_tool_prefix_gate.py (1) | agent/subagents/prefix_gate.py |

Durable-contract spot-check: successor files carry the same module content
(zero-change renames for live_log/output_schema/prefix_gate/recovery_hints/
tuning in the refactor stat). Line numbers must be re-located at re-pin —
the gate will re-verify; no requirement death expected in this class.

## HEADLINE 2 — sessions-state: the 11-23 behavioral rewrite stands, successor map re-verified

All 13 dead `hermes_state_*.py` files died in `be3d6affc8` refactor(state)!
(inside the v0.23.2..v0.23.3 window, already surveyed). At v1.0.0 the 11-23
successor map still resolves: `persistence/sqlite/_state/{readpool,errors,
repair,guard}.py`, `sqlite_support.py` (WAL), `_schema.py`/`_schema_ddl.py`
(FTS), `persistence/sqlite/conversation/{sessions,messages}.py` +
`_store/{sessions,messages,messages_sql,session_list,media,identity,
prune_rewrite}.py`, `persistence/sqlite/admin/_reconcile.py` (note: full
path — the 11-23 record's bare `admin/_reconcile.py` is this file),
`session_rules/` — each re-listed live at v1.0.0. Three files also gained
git rename pairs (`hermes_state_errors/readpool/repair` →
`persistence/sqlite/_state/*`). sessions-state (13 reqs) remains a
behavioral rewrite at re-pin, not a re-anchor wave.

## HEADLINE 3 — two chained movers need clause re-reads at re-pin

- **tools/mcp_tool_registration.py** (3 cites, profiles-isolation) →
  `tools/mcp/registration.py` (775a797e2a) → then GONE: deleted by the MCP
  consolidation wave (`61765a9684` "replace 20 client.py globals with typed
  MCPRuntimeStore … (23->16 modules)"). `tools/mcp/` tree at v1.0.0 is
  17 modules (manager/runtime/connection/auth/*…). The registration-
  lifecycle clauses must be re-read against the surviving package;
  candidates `tools/mcp/manager.py`, `runtime.py`, `connection.py`.
- **agent/gemini_native_adapter.py** (1 cite, agent-turn-loop compression
  cluster) → `plugins/model-providers/google/native_adapter.py`
  (5829608b49) → deleted by `009e20cfc1` "remove bundled google provider
  and wire left-core migration" (v1.0.0 relnote waived-test note names
  #166103 for the same move). No in-tree `native_adapter` remains;
  gemini-family code lives at `agent/gemini_model_family.py` + provider
  plugins. Likely a requirement rewrite onto the surviving contract.

## Mechanical classes

- `tools/environments/docker.py` (profiles-isolation) →
  `terminal_backends/docker.py` (b85ac0f579 "terminal backends move from
  tools/environments"), live — re-anchor.
- `utils.py:679` → `utils/` package (a1bbd329ea, known since 11-17);
  `utils/files.py` live — same MOVED class, now reported DEAD-FILE because
  the root path itself is gone.
- OOB 6→29 across 10 files: model_tools.py (6), toolsets.py (4),
  kanban_db_dispatch.py (6), cron set, tools/tool_result_storage.py (2 new),
  tools/process_registry.py:1803 (new), tools_config.py:826,
  tools/mcp_tool_agent.py:100, hermes_state stand-ins (5, sessions class).
  Re-open each at re-pin; nearest-hint distances recorded in the JSON.
- HINT-DEAD 6: five carried from 11-23 (`hermes_cli/commands.py:211`,
  `cron/quota_hold.py:56`, `cron/scheduler_liveness.py:76` = dotted-token
  matcher FPs re-verified as FPs then; `hermes_state.py:198` = real
  old-store removal; `tools/browser_harness_dirs.py:98` = known rename)
  plus 1 new `toolsets.py:11` — re-verify all at re-pin.

## Verdict — re-pin cost at v1.0.0

Behavioral rewrite: sessions-state 13 reqs (carried). Rewrite candidates:
1 agent-turn-loop req (gemini native adapter), 1 profiles-isolation req
cluster (MCP registration consolidation). Mechanical re-anchors: ~31
delegation cites (table above), docker + utils + ~137 SHIFTED. OOB
re-opens: 29. Plus the standing re-pin machinery: corpus re-mine across
the 19,510-commit window, deep removal-resweep, Tier-A re-reads of the
v1.0.0 relnotes (staged). **OWNER ACTION: approve re-pin to v1.0.0 @
`2e0157dd930767521e3f9ed1a7f61a7b59a0576d`** (supersedes the 2026-11-23
v0.23.3 target). Fleet/specs UNCHANGED by this survey run (evidence only).
