# PIN HEALTH SURVEY 2026-12-15 @ v1.0.4 (priority-run, criterion-3 trigger; re-pin OWNER-GATED)

Target: latest non-prerelease release **v1.0.4** (published 2026-12-14T15:00:28Z),
annotated tag obj `1afa1d5329a971289fd52f00210d4b4b98e85da6` → commit
`3158e0779add50282a6fa69e16e4eb2a26a9a623` (per pin law, GET git/tags + type=commit
cross-checked against the cache). Supersedes the 2026-12-14 v1.0.3 costing.

Window: pin `3b421578`..v1.0.4 = **23,280 commits** (sub-window v1.0.3..v1.0.4 = 481);
main ahead_by **23,397** (compare API). Method identical to 12-10/12-14:
`sync_repo.py <url> --ref v1.0.4 --wt pinhealth-20261215` + `PIN_HEALTH_REPO`
override; pinned `wt/main` untouched; worktree retired after the run.

## Totals (509 anchor cites)

| verdict | 2026-12-14 (v1.0.3) | 2026-12-15 (v1.0.4) | Δ |
|---|---|---|---|
| OK | 266 | 264 | −2 |
| SHIFTED | 147 | 149 | +2 |
| OOB | 29 | 29 | 0 |
| HINT-DEAD | 6 | 6 | 0 |
| DEAD-FILE | 61 | 61 | 0 |
| MOVED | 0 | 0 | 0 |

## Per-cite diff vs 2026-12-14

2 newly SHIFTED — both verified LIVE at v1.0.4 as mechanical relocations, contracts verbatim:

1. tools-toolsets `agent/inline_tool_executors.py:346` (cited region :346-355,
   prune-then-wrap zone): raw executor dict now at `:353`
   (`_RAW_INLINE_TOOL_EXECUTORS`), `_coerced` def at `:410`, wrap map
   `INLINE_TOOL_EXECUTORS` at `:420-421` (`name: _coerced(name, executor) for
   ... _RAW_INLINE_TOOL_EXECUTORS.items()`) — the shared coercion-wrap contract is
   unchanged, region shifted ~70 lines.
2. gateway-messaging `gateway/session_group_controls.py:457` (nearest hint :518):
   moved by gateway refactor `5c80aeac73` ("route groups.list_all beside _group");
   file and symbols live at v1.0.4.

0 newly DEAD-FILE, 0 healed, 0 newly OOB/HINT-DEAD. DEAD-FILE membership is
identical to the 2026-12-14 deadlist (`pin_health_2026-12-15_deadlist.json`
records `dead_fresh: []`). **Headline re-pin scope UNCHANGED** from the
12-10/12-14 costing: delegation-orchestration 31-dead re-anchor wave
(`4ae91d1a13` → `agent/subagents/*` successors), sessions-state behavioral
rewrite (`be3d6affc8`, successor map re-verified 12-10), 29 OOB re-opens,
2 chained movers (MCP registration `61765a9684`; Gemini native adapter
`009e20cfc1`).

## Tier-A re-read (relnote v1.0.4, staged `relnote_v1.0.4.txt`)

Additive-only vs the drafts: no draft clause asserts the old state for any
v1.0.4 change checked (no config-write lock absence, no model-list
timer-refresh, no plain-http download default, no `compaction_trigger`
assertion). Grep sweep over all `specs_draft/*.md`: zero hits for
`compaction_trigger|no lock|does not lock|without lock|no cross-process|
compare-and-set|require_https|plain-http|refresh.*timer` classes
(single cron-background CAS hit is the cron-fire claim contract, unrelated).

Carried re-pin re-read flag (extended): manual `/compress` — v1.0.3 flagged the
prepared-summary reuse vs the one-parser/sequence contract; v1.0.4 adds
"Responses-API `compaction_trigger` for manual `/compress` on eligible routes",
a new route class for the same parser contract — re-pin pass must re-read the
three agent-turn-loop `/compress` requirements against both windows.

## Disposition

Evidence-only survey: fleet/specs UNCHANGED (191 reqs / 190 VERIFIED / 7 debt /
297 grounded scenarios), pin stays `3b421578` @ v0.23.1. Re-pin stays
OWNER-GATED: **OWNER ACTION: approve re-pin to v1.0.4 @
`3158e0779add50282a6fa69e16e4eb2a26a9a623`** (supersedes the 2026-12-14 v1.0.3
target; scope as costed, evidence current through v1.0.4).
