Artifact Visibility 1.1.3 by Expand
===================================

Artefacts lying in the world are always visible, like in Shadow of Chernobyl: no detector needed to see them.
Glow light, idle particles and detector tiers are chosen in the installer.

Remake of "SoC-style Artefacts (DLTX)" by MaxSpringer: one mod with installer options instead of several
variants, covering G.A.M.M.A.'s own artefacts, junk artefacts, storyline artefacts and artefacts from other mods.

Features
- Artefacts stay visible without a detector.
- Installer visibility options: "Keep detector tiers" uses the MCM keeper for supported ranked artefacts.
  "Always visible via rank 0" sets rank 0 for covered sections. Detectors still use their configured artefact lists.
- "No glow light" and "No idle particles" are independent options. The optional KLONDAIK patch extends coverage.
- MCM: "Enable mod" applies live. When off, ranked artefacts resume normal hiding. Rank-zero artefacts stay visible
  in either state. "Debug log" reports the effective settings for Vaselisk and the keeper state on save load.
- The keeper refreshes supported ranked artefacts on the ground every two seconds. The game draws visible
  artefacts and their optional lights. "No glow light" disables that lighting.

Requirements
- Anomaly 1.5.x with modded exes (DLTX), e.g. G.A.M.M.A. Also works on the Quark engine.
- MCM is optional (without it the mod is on and the debug log off).

Install
- Close Anomaly, then install the ZIP in Mod Organizer 2 and choose your options. For changes or upgrades,
  choose Replace when MO2 asks how to reinstall. This clears files from any options you deselect. Relaunch Anomaly.
- Disable the old "SoC-style Artefacts (DLTX)" mod and its variants and patches
  (Main, No Lights, No Particles, Junkies, BAM).
- You can add or remove Artifact Visibility during an existing playthrough.
- The main option files cover 268 sections. Optional artefact mods that are absent can leave harmless DLTX
  warnings about missing sections.
- With KLONDAIK 1.4e, choose "KLONDAIK" under Patches to cover its 318 extra sections. In MO2's Conflicts tab,
  verify that KLONDAIK supplies mod_system_zzzzzzzzzzzzzzzzz_grok_artifacts.ltx. If the WIP GAMMA Artefact
  Container Revamp wins that file, give KLONDAIK higher priority or disable the revamp.

Bug reports
Turn on "Debug log" in MCM, load a save, and send the [SoCArts] lines from <Anomaly folder>/appdata/logs/xray_*.log
together with the installer options you picked.

Version history
- 1.1.3: clarified the rank-zero option and MCM behavior, added KLONDAIK load-order and MO2 Replace instructions,
  and removed recurring engine calls for artefacts already identified as rank zero.
- 1.1.2: new installer option "KLONDAIK" (Patches): KLONDAIK's 318 artefact sections get the light, particle and
  detector options too (before, its artefacts kept their glow, particles and detector tiers). Corrected the next
  entry: DOGMA glowsticks were never changed (they have no light, particles or detector rank of their own).
- 1.1.1: a dropped artefact no longer blinks (hidden, then shown again with the detector effect and sound).
  The installer options now cover 268 artefact sections (was 223): junk artefacts from Perk-Based Artefacts,
  Shadow of Chernobyl artefacts and others kept their glow and particles. Reinstall to apply.
- 1.1.0: glow light, particles and detector tiers are now installer options (DLTX files); the mod no
  longer edits the game config while it runs. MCM keeps "Enable mod" (now applies immediately) and the debug log.
- 1.0.2: removed the "Artefacts always visible" MCM option: artefacts are always visible while the mod is enabled.
- 1.0.1: "Detectors keep their tiers" is now on by default.
- 1.0.0: first public release (version label only, no code changes).
- 0.3.0: renamed to "Artifact Visibility" (no functional changes).
- 0.2.0: new MCM option "Detectors keep their tiers".
- 0.1.0: first version.

Credits
- MaxSpringer: original idea and mod "SoC-style Artefacts (DLTX)".
- Expand: this remake.
