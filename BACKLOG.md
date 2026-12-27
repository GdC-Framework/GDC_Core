# Backlog

Work to do on GDC Core, in no particular order. A finished item is removed from here; once published, it goes to the [changelog](CHANGELOG.md).

## GDC Core

- Bring back **Fixed Load Casualty Vehicles**: override of `Vehicle_base.et` (any vehicle can take a casualty) and a script to rewrite. The original loads the casualty into a patient seat, then into a passenger seat as well, by validating the action twice.
- Not tested automatically: the live grenade that drops when a player loses consciousness.
- Remove the 14 remaining mission loading screens (`UI/MissionLoadingScreens/`, png + edds + meta) after telling the mission makers. Since 2026-12-19, tanin69's missions point to copies in GDC Missions (new GUIDs); the screens stay in Core for the missions built outside the repository, which will lose their screen when they are removed. The 5 screens that no mission of the repository used have already been deleted.
