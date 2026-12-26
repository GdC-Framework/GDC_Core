# Backlog

Travaux à faire sur GDC Core, sans ordre de priorité imposé. Un point terminé est retiré d'ici ; s'il est publié, il passe dans le [changelog](CHANGELOG.md).

## GDC Core

- Réintégrer **Fixed Load Casualty Vehicles** : surcharge de `Vehicle_base.et` (tout véhicule peut recevoir un blessé) et script à réécrire. Le sien charge le blessé dans une place patient puis aussi dans une place passager, en validant l'action deux fois.
- Non testé automatiquement : la grenade dégoupillée qui tombe quand un joueur perd connaissance.
- Retirer les 14 écrans de chargement de mission restants (`UI/MissionLoadingScreens/`, png + edds + meta) après avoir prévenu les MM. Depuis le 19/12/2026, les missions de tanin69 pointent vers des copies dans GDC Missions (nouveaux GUID) ; les écrans restent dans Core pour les missions construites hors du dépôt, qui perdront leur écran au retrait. Les 5 écrans que n'utilisait aucune mission du dépôt ont déjà été supprimés.
