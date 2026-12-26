# Changelog

Versions publiées sur le Workshop Bohemia, de la plus récente à la plus ancienne. Le texte de chaque version reprend celui publié sur le Workshop, en anglais : `ADDED`, `FIXED`, `CHANGED`

À compléter à chaque publication.

## GDC Core

[Historique sur le Workshop](https://reforger.armaplatform.com/workshop/663710CD8BEB01D4/changelog)

### 2.10.0 - 2026-12-26

- ADDED: ACE Wirecutters. Replacement for Wirecutters 2 (deprecated).

### 2.9.0 - 2026-12-20

- CHANGED: denser contour lines on the map: every 2 m (major every 10 m) at the closest zoom, instead of 20 m, in brown. Override of the base game `Configs/Map/MapFullscreen.conf`, so it also reaches the Reforger Lobby briefing map, which inherits from it.

### 2.8.0 - 2026-12-09

- ADDED: dead players hear the living around their spectator camera. Under Reforger Lobby a dead player keeps his corpse, and Coalition VON cut every voice of a dead listener: he heard nobody until the end of the game. Direct voice only, once the camera has left the body; no radios. Needs Coalition VON 3.2.6 or later.
- FIXED: COALITION Squad Interface color teams work again under Reforger Lobby. The lobby's game mode skips CSI's player registration: no player had CSI data, and clicking a color did nothing. Every player is now registered when connecting, whatever the lobby.

### 2.7.0 - 2026-12-02

- ADDED: every player is registered in Coalition VON when connecting, whatever the lobby. Reforger Lobby's game mode skips this registration, and without it nobody is heard in game. Taken over from GDC RL-CVON; both together register each player only once.

### 2.6.0 - 2026-11-29

- ADDED: weather state "Haze" for missions: thick low fog (fog amount 0.72 to 0.87), light wind, no rain, lasting 6 to 10 hours.

### 2.5.1 - 2026-11-18

- ADDED: dependency OpsTrack (6660ABEECE887CC5), loaded in every GDC mission. Its settings stay on each server (OpsTrackSettings.json in the server profile); without an API key it records nothing.

### 2.5.0 - 2026-11-15

- REMOVED: dependencies No Icon For Uncon, No Weapon Drop Unconscious, FNG GM Budgetless and No Supply System. Their effects are now built into GDC Core.
- ADDED: name tags never show that a player is unconscious, including the role icon of COALITION Squad Interface. The Game Master and spectators still see the real state.
- ADDED: a player who falls unconscious puts his weapon away instead of dropping it. A live grenade in hand is still dropped.
- ADDED: Game Master budgets raised to 100 000 (entities, AI, vehicles, systems).
- ADDED: supplies disabled for every game mode; the repair kit repairs up to 100 %.

### 2.4.0 - 2026-11-11

- REMOVED: Realism Overhaul - AI

### 2.3.2 - 2026-11-06

- Fixed: Project Name

### 2.3.1 - 2026-11-05

- REMOVED : GameMasterFX (5994AD5A9F33BE57), until fix for 1.9 version
