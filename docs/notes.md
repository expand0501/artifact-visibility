# Artifact Visibility: design details and technical notes

Moved from `CLAUDE.md` on 2026-12-08. Read only the section the task needs; the current state stays in `CLAUDE.md`.

## How it works (keep)
- Engine (xray-monolith and Quark `src/xrGame/Artefact.cpp`, same code): `CArtefact::Load` reads `af_rank`,
  `lights_enabled` (+ `trail_light_color/range` only when true) and `particles` from `pSettings` every time an
  artefact object comes online. `SArtefactDetectorsSupport::UpdateOnFrame` hides a visible artefact 5 s after the last
  `SetVisible` when `af_rank != 0`; with 0 it is never hidden. `CAfList::feel_touch_contact` requires a detector section-list entry and a rank within the
  detector threshold. Rank 0 passes the rank check. The installer preserves detector section lists. Detector support exists only when
  `can_be_controlled` is true (`CArtefact::net_Spawn`).
- Lua API of `CArtefact` (both engines): only `SwitchVisibility`, `GetAfRank`, `FollowByPath`, `ActivateArtefact`,
  `CanBeActivated` and some fields. No light or idle-particle switch. `game_object:stop_particles` only stops
  particles started by script (sender id 9999, the name argument is ignored), so it can't stop an artefact's idle
  particles. Hence installer options for light/particles.
- Visibility keeper: `item_artefact.artefact_binder.update` is wrapped in `on_game_start` (axr_main runs all
  top-level code first, so Perk-Based Artefacts' `zz_item_artefact` replacement is already in place and gets
  wrapped). While MCM `enabled`, every 2 s, for artefacts without parent and `GetAfRank() ~= 0`:
  `cast_Artefact():SwitchVisibility(true)`. `SetVisible` stores the time before its "already visible" early return,
  so on a visible artefact it only resets the 5 s hide timer. `CArtefact::shedule_Update` -> ... ->
  `CGameObject::shedule_Update` calls the script binder before `UpdateOnFrame` (hide check) in the same tick.
  Never call it in binder `net_spawn`: `CPhysicItem::net_Spawn` sets visible only after the binder's net_spawn, so
  the artefact is still invisible there (show particles + sound, second StartLights). All sections found use
  `item_artefact.bind` (2026-11-14, again 268 of 268 on 2026-11-26). The binder caches the rank from the engine
  when first needed. The engine loads rank once per artefact object. Rank-zero items bypass the clock and refresh.
- DLTX (xray-monolith `src/xrCore/Xr_ini.cpp`): overrides must use `![sec]` (merges keys, override wins per key;
  missing section = warning only). A plain duplicate `[sec]` is a fatal "Duplicate section" crash. Mod files of one
  root file load alphabetically, later override wins: our `zzzzzzzzzzzzzzzzzz` (18 z) sorts after GAMMA's
  `mod_system_zzzzzzzzzzzzzzzzz_grok_artifacts.ltx` (17 z, sets `af_rank = 2` on ~10 artefacts).
- Particles off = empty value `particles =` (DLTX stores NULL, `r_string` returns NULL, `m_sParticlesName` stays
  empty, `SwitchAfParticles` does nothing). Not `!particles`: a deleted key may fall back to a parent's value.
  No script in GAMMA reads `particles` of artefacts (checked 2026-11-14).
- Section list = every section with `af_rank` and `can_be_controlled = true` after DLTX merge and inheritance, from
  profiles `G.A.M.M.A` (252 since 1.1.1) and `Claude Test` / `v31.1 - radiation rework` (268; extra: mag pouches, side saddles,
  `af_grid_prototype`, monolith/prometheus container variants). Every section redefines `af_rank` itself, so a parent
  override would not cover children. Includes non-artefact `af_base` items (hides, `marker`, attachments), same
  as the 1.0.x runtime scan.

## Why the original failed (found 2026-11-14)
- Profile `v31.1 - radiation rework` had only variant 0.2 (`SoCStyleArtefacts_NoLights`, 44 sections). 33 more lit
  artefact sections exist (all junk artefacts from Perk-Based Artefacts, `af_ah_*`, `af_tlf_*`, `af_sun`,
  `af_lighthouse`, storyline / New Tasks artefacts): they kept light and stayed invisible.
- `G.A.M.M.A. Artefacts Reinvention` ships `mod_system_zzzzzzzzzzzzzzzzz_grok_artifacts.ltx`, loaded after
  `mod_system_soclikearts*` (alphabetical DLTX order), setting `af_rank = 2` for fireball, baloon, electra_flash,
  black_spray and others: those were hidden again. `[WIP] GAMMA Artefact Container Revamp` ships the same file name.
- The "No Lights" variant keeps idle particles, which look like glow on many artefacts.

## KLONDAIK 1.4e (archive reference)
- Script: compatible (**verified** by reading). KLONDAIK's `zz_item_artefact.script` (and the Variationizer variants'
  `zz_item_artefact_var.script`) replace `artefact_binder.update` at file load; we wrap in `on_game_start`, so we wrap
  theirs. They never call `SwitchVisibility` or touch `af_rank`. All 579 sections with KLONDAIK use `item_artefact.bind`.
- Configs: its own `mod_system_zzzzzzzzzzzzzzzzz_grok_artifacts.ltx` (17 z, replaces GAMMA's file of that name)
  defines 318 new artefact sections: 108 base (all lit + particles, 70 rank != 0), 210 `*_af_aac/aam/iam` container
  variants (particles, rank 0). Ours (18 z) still loads after, so the 25 ranks it changes stay overridden by `03`.
  Replacing GAMMA's file drops 6 sections we list (`af_monolith_af_*`, `af_tlf_prometheus_af_*`): harmless warnings.
  `KlondaikNewBalance` variant: same sections and same light/particle/rank values. The WIP GAMMA Artefact Container
  Revamp also ships this path. It wins in `v34 - fatal error mod setup` before adding KLONDAIK. For the patch to
  apply, KLONDAIK must win the file in MO2. The FOMOD script probe checks for the presence of KLONDAIK.
- Not tested in game.
