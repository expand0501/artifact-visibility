# Artifact Visibility: history

Version notes, build progress, test runs and regression plans, moved from `CLAUDE.md` on 2026-12-08.
New entries: a dated section at the end. Read only when a task needs the past.

## Tests
1.1.3 local validation: mod-check and ALAO, all 16 FOMOD combinations and ZIP comparison against source.
A LuaJIT 2.0 fixture executed the packaged scripts with engine stubs and checked ranked drops, live settings,
new binders, nil casts and the rank-zero fast path. The updated in-game runner has yet to run on 1.1.3.

In-game suite `run.ps1 -Suite av` (7 scenarios, one launch; plan, proofs and what stays manual in `tests.md`).
First runs 2026-11-26 on 1.1.0 (profile `Claude Test`, save `claude_test`; run by the coordinating session):
- `20261126-164440` (`basics`): 21 PASS checks, 4 FAIL = installer files missed 46 sections (fixed in 1.1.1, below).
- `20261126-164620` (all): `visible_on`, `disabled`, `live_toggle` PASS. `drop` FAIL = mod bug (fixed in 1.1.1, below).
  `no_mcm` and `saveload` FAIL = runner bugs (fixed in the runner, rerun pending).
Run `20261126-224954` on 1.1.1 (installed zip, options No Glow Light + No Particles, profile `Claude Test`, save
`claude_test`): all 7 scenarios PASS (86 checks), 0 FAIL / UNCLEAR, 0 Lua errors, 0 FATAL. `drop`: 0 of 4 dropped
artefacts hidden (1.1.0: 4 of 4); `basics`: `*_all` and `*_file_covers` PASS (no section missed). Not run in profile
`G.A.M.M.A` (no save there yet).

## Fixed in 1.1.1 (found by the suite, verified in game on 1.1.0)
- Dropped artefacts blinked: 4 of 4 hidden 10-40 ms after the drop, shown again 190-1550 ms later with the show
  particles + sound (af_medusa `6832:V 6861:H 8468:V`). Cause: the wrapper set `socart_next` also while the artefact
  was in an inventory (where it skips `SwitchVisibility`), so after the drop (`CArtefact::OnH_B_Independent` shows it,
  hide timer old) the refresh wasn't due and `UpdateOnFrame` hid it in the next tick. Fix: `socart_next` is set only
  for artefacts without a parent, so the refresh stays due while carried and runs in the first tick after the drop,
  before the hide check. Cost: one `obj:parent()` per binder update of a carried artefact.
- Installer files missed 46 sections in `Claude Test` (29 kept light, 7 particles; 42 in `G.A.M.M.A`, **inference**):
  `gen_sections.py` merged every `.ltx` (`grok_items_tier.ltx` of `G.A.M.M.A. Expert toolkits tier 5`, a separate
  treasure_manager ini, replaced 28 Perk-Based junk artefacts with parent-less sections) and read no vanilla `.db`
  (14 vanilla-only sections + 4 DOGMA glowsticks inheriting `af_signet`). Now: only `system.ltx`'s include tree +
  `mod_system_*.ltx`, with `reference\anomaly-1.5.3\configs` as the vanilla layer (`--vanilla`). Its counts equal the
  game's `system_ini` exactly for `Claude Test` (268 sections, ranks 221/23/21/3, 29 lit, 7 particles; **verified**
  against run `20261126-164440`). Files regenerated from `G.A.M.M.A` (252), `Claude Test` (268), `v31.1 - radiation
  rework` (268): 268 sections; `hide_bloodsucjer` dropped (not in system_ini).
