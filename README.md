# GDC Core

Base addon of the GDC modset: the mods that everyone loads, and GDC's own game settings. Arma Reforger mod made by the Grèce de canards community, [published on the Workshop](https://reforger.armaplatform.com/workshop/663710CD8BEB01D4).

What it brings and changes in game: [GDC Core on the GDC wiki](https://wiki.grecedecanards.fr/arma:createurs_de_missions:arma_reforger:gdc_core_et_rl_fixes) (in French).

[Changelog](CHANGELOG.md) · [Backlog](BACKLOG.md)

## For maintainers

**Keep ACE All in One before Coalition VON** in the dependencies of `addon.gproj`: this is what loads ACE before CVON and Reforger Lobby. Otherwise ACE Radio's `ActivateVON` would run instead of CVON's and turn the base game voice back on, and ACE Medical's `UpdateConsciousness` would replace Reforger Lobby's. `Tools/ModSync/mod_supervision.py order`, in GDC_AR_Mods, checks it.

Where each built-in setting is:

| Setting | File | Replaces |
|---|---|---|
| Name tags hide unconsciousness | `GDC_SCR_NameTagData_NoUnconscious.c` | No Icon For Uncon |
| Unconscious players keep their weapon | `GDC_SCR_CharacterControllerComponent_NoWeaponDrop.c` | No Weapon Drop Unconscious |
| Game Master budgets at 100,000 | `Prefabs/Editor/EditorManager.et` | FNG GM Budgetless |
| No supplies, repair kit up to 100 % | `Prefabs/MP/Modes/GameMode_Base.et`, `RepairKit_01_base.et` | No Supply System |
| Every player registered in Coalition VON | `GDC_CVON_VONGameModeComponent_PlayerRegistration.c` | part of GDC RL-CVON |
| Dead players hear the living (needs Coalition VON 3.2.6) | `GDC_SCR_VONController_DeadHearing.c` | |
| Fuel consumption at normal scale | `GDC_FuelConsumption.c` | |
| Ground drying times, Haze weather state | `Terrains/Common/WeatherPresets/` | |
| Denser contour lines, also on the Reforger Lobby map | `Configs/Map/MapFullscreen.conf` | |
| Mission loading screens | `UI/MissionLoadingScreens/` | |

OpsTrack is set on each server (`OpsTrackSettings.json` in the server profile, with an API key); without a key it records nothing.

The tools to test and publish this mod are in [GDC_AR_Mods](https://github.com/GdC-Framework/GDC_AR_Mods): clone both in the same parent folder.

## License

[Arma Public License Share Alike (APL-SA)](LICENSE), © 2025-2026 tanin69 / Grèce de canards. When you reuse this work, credit **"tanin69 / Grèce de canards"**.

APL-SA in short (only the full text is binding): you may adapt and share this material if you credit the author, do not use it commercially, use it in Arma games only, and share what you build from it under the same license.

Exceptions:

- **CPC badge**, the GDC emblem, in `GDC_AR_Core/UI/Thumbnails/cpc_badge.*` and `GDC_AR_Core/thumbnail.png`: derived from the *Canard PC* magazine and used with its permission. Do not reuse it without Canard PC's permission.
- **Bohemia Interactive content**: some files modify or build on Arma Reforger files. Our changes are under APL-SA; the original content remains Bohemia Interactive's, under its own terms.
- **Other mods' content**: some files replace a file of another mod at the same path (RHS - Status Quo, COALITION Squad Interface, Chungus Launchers, REAPER AI Helicopters) and only work with that mod. They hold only our changes, which are under APL-SA; the mod's content remains its authors'.
- **Screenshots**: the loading screens and Workshop images are in-game screenshots taken by tanin69. They show Arma Reforger and mod content, which remains its authors'.

## History

Until December 2026 this mod was in [GDC_AR_Mods](https://github.com/GdC-Framework/GDC_AR_Mods), with the other GDC mods. Its history was kept.
