# Pin-health survey — v0.23.1 → v1.0.3 (2026-12-14, priority run)

Trigger (criterion 3): GitHub `releases/latest` = **v1.0.3**, published
2026-12-12T20:35:40Z, non-prerelease — newer than v1.0.2 (the value seen by
the 2026-12-13 run) and newer than v1.0.0, the target of the 2026-12-10
costing. The 12-10 survey is therefore superseded as the re-pin readiness
record (its headline structure holds — see Transitions). Re-pin remains
OWNER-GATED — this file is the readiness survey only; the pin is unchanged
(`3b421578588243f920886e6fe79a6faa87ea026e`).

## Tag resolution (per pin law)

- `refs/tags/v1.0.3` → annotated tag object `be3ead9c1f29aa2236dfcc5f46f33122f15cb95a`
  → commit `0d1146454c1f98757ec420f14ab480c29dc8367e` (`GET /git/tags/<obj>`
  object.sha; the cache worktree checked out at tag `v1.0.3` resolves to the
  same commit).
- Window pin..v1.0.3: **22,799 commits** (local `git rev-list --count`).
  Sub-window v1.0.0..v1.0.3 (new since the 12-10 costing): **3,289 commits**
  (v1.0.1: 1,481 non-merge / 311 PRs; v1.0.3: 1,660 non-merge / 372 PRs per
  the release's own counts).
- Intermediate releases staged: `relnote_v1.0.1.txt` (target commit
  `1432f26bd6df5474ce36fb3c77acf4555de283c7`), `relnote_v1.0.2.txt`
  (`750c82d8c6ea29fe0d431cd71d4baef86692eb64`), `relnote_v1.0.3.txt`
  (`0d1146454c1f98757ec420f14ab480c29dc8367e`). Canary prereleases excluded
  per corpus convention.
- Default branch vs pin (criterion 4, measured 2026-12-14): main ahead_by
  **23,001** (compare API) — subsumed by the release.

## Method

`recon/scripts/pin_health.py` with `PIN_HEALTH_REPO` env override (same
method as 2026-11-23 / 2026-12-10). Survey checkout via
`sync_repo.py <url> --ref v1.0.3 --wt pinhealth-20261214` (named worktree at
`.repo/wt/pinhealth-20261214`, detached at `0d114645`; pinned `wt/main`
verified still at `3b421578` — untouched; worktree retired after the run).
Raw output: `recon/evidence/pin_health_2026-12-14.json`; dead-cite
companion: `recon/evidence/pin_health_2026-12-14_deadlist.json`.

## Results — 509 unique anchor cites at v1.0.3 (same fleet as 12-10)

| Verdict | v1.0.3 (12-14) | v1.0.0 (12-10) |
|---|---|---|
| OK | 266 | 279 |
| SHIFTED | 147 | 137 |
| OOB | 29 | 29 |
| HINT-DEAD | 6 | 6 |
| DEAD-FILE | 61 | 58 |
| MOVED | 0 | 0 |

Transitions vs the 12-10 survey (per-cite diff): 132 SHIFTED→SHIFTED,
58 DEAD-FILE stable, 29 OOB stable, 6 HINT-DEAD stable (identical six —
all previously triaged: matcher-FP dotted-token class + known
`browser_harness_dirs` rename + `hermes_state.py:198` stand-in);
15 OK→SHIFTED (mechanical); **3 newly DEAD-FILE, 4 healed to OK, 0 newly
OOB/HINT-DEAD**. The 12-10 headline structure (delegation-orchestration
31-dead re-anchor wave with `agent/subagents/` successors; sessions-state
behavioral rewrite; 29 OOB; 2 chained-mover re-reads) is UNCHANGED.

### Newly DEAD-FILE at v1.0.3 (all three are relocation renames — re-anchor class, contracts live)

| Draft cite | Verdict at v1.0.0 | Disposition at v1.0.3 |
|---|---|---|
| `website/docs/user-guide/features/hooks.md:1113` (sessions-state, "Delivery scope" doc contract) | SHIFTED | Moved by `cdf4e2406b` "docs: relocate documentation content and generators to apps/docs"; successor `apps/docs/content/en/user-guide/features/hooks.md:1194` — clause re-read verbatim live ("It is not a durable cross-process delivery channel, and it carries no exactly-once guarantee") |
| `tools/file_tools_write_guards.py:174` (skills-system, `path_refusal` on write targets) | OK | Renamed R099 by `0a6a349847` "refactor(files): move built-in file tools into tools/builtin/files/ (#167492)" → successor `tools/builtin/files/guards.py:163-164` (`path_refusal` call live) |
| `tools/file_tools.py:691` (tools-toolsets, read_file expired-archive merge) | OK | Same commit `0a6a349847` (R099) → successor `tools/builtin/files/tool.py:753-754` (`result_dict.update(expired_archive_fields(path))` live) |

Worsened-cite counts per cap (any class): cli-surface 6, skills-system 6,
gateway-messaging 3, cron-background 1, sessions-state 1, tools-toolsets 1.

## Tier-A re-read, sub-window v1.0.1..v1.0.3 (against current drafts)

The three patch relnotes are build/distribution-heavy ("Full curated notes
for this window ship with v1.1.0"). Dispositioned:

- **v1.0.1**: unified MCP install/status/disable/remove; Stable/Canary/Main
  update-channel picker; docs site rebuilt on Fumadocs/Next.js (the
  hooks.md relocation above); dompurify security bump. ADDITIVE — no draft
  clause asserts the pre-state. (MCP registration consolidation was already
  recorded 12-10 as a re-pin rewrite candidate, `61765a9684`.)
- **v1.0.2**: desktop builds parity; `hermes import` memory-provider file
  restore semantics + `--keep-host` undo point (#167678); NixOS module
  HERMES_HOME (#167480). ADDITIVE — greps confirm no draft clause asserts
  `hermes import` behavior.
- **v1.0.3**: Windows in-app update gateway-drain (#168133, #167580);
  voice engines (Gemini Transcribe 1, ElevenLabs Realtime, Grok, GPT-Live);
  `openai/gpt-6.3-astra` picker entries; plugin platform-adapter hot-reload;
  goals self-resume; **next compaction summary prepared ahead of time by
  default and reused by `/compress`** — flagged for behavioral re-read at
  re-pin: verify reuse keeps the drafted one-parser/sequence contract
  (`agent/conversation_compression_manual.py`) intact; the drafted
  requirements assert parser/preview/gate mechanics, none states WHEN the
  summary is generated, so classified ADDITIVE-with-re-read, not a
  contradiction at the current pin.

## Disposition / owner action

Re-pin readiness cost at v1.0.3 = the 12-10 cost plus: 15 new mechanical
SHIFTED, 3 new re-anchor renames (successors above), minus 4 healed cites.
**OWNER ACTION: approve re-pin to v1.0.3 @ `0d1146454c1f98757ec420f14ab480c29dc8367e`**
(supersedes the 2026-12-10 v1.0.0 target `2e0157dd9307`). Re-pin pass scope
unchanged from 12-10: sessions-state rewrite + 2 rewrite-candidate clusters
(MCP registration `61765a9684`; Gemini native adapter `009e20cfc1`/#166103)
+ delegation re-anchor wave (~31 cites → `agent/subagents/`) + 29 OOB
re-opens + the 3 new renames + `/compress` prepared-summary re-read +
corpus re-mine + deep removal-resweep over the 22,799-commit window.
