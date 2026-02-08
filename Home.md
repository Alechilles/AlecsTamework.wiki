# Alec's Tamework! Wiki

Welcome to **Alec's Tamework!** — a modular framework for taming, ownership, capture/spawn, and pet behaviors for NPCs.

Ownership and tamed state are stored directly on NPCs via Tamework components and persist across reloads.
Captured attachments are stored on the spawner item and restored on spawn, so randomized variants persist through capture and re-spawn.

## Getting Started
- Start here: [Quick-Start](https://github.com/Alechilles/AlecsTamework/wiki/Quick-Start)
- New systems overview: [Actions-and-Sensors](https://github.com/Alechilles/AlecsTamework/wiki/Actions-and-Sensors) and [Item-Config](https://github.com/Alechilles/AlecsTamework/wiki/Item-Config) (includes per-variation icon overrides)
- Want the full reference? See [Components](https://github.com/Alechilles/AlecsTamework/wiki/Components) and [Templates](https://github.com/Alechilles/AlecsTamework/wiki/Templates)




## Commands
- `/tw getowner` prints the owner name + UUID (when available).
- `/tw setowner` sets the owner name + UUID to the current player
- `/tw setowner <UUID>` sets the owner UUID to the specified UUID.
- `/tw gettamed` prints the current tamed status for the targeted NPC.
- `/tw settamed` toggles the tamed flag on the targeted NPC.
- `/tw reloadconfig` reloads item configs (`Tamework_Items_Config.json`).

## Server Settings
Tamework auto-creates a **single settings file for the framework** (not per-mod):

Dedicated server:
```
<ServerRoot>/mods/Alec's Tamework!/tamework-settings.json
```

Local/singleplayer:
```
<UserData>/Saves/<World>/mods/Alec's Tamework!/tamework-settings.json
```

Optional server override (dedicated server only; takes precedence if present):
```
<ServerRoot>/Tamework/tamework-settings.json
```

- `BlockOwnerDamage` (default **true**): blocks pet damage from its owner.
- `BlockAllPlayerDamageIfOwned` (default **false**): blocks any player damage if the pet has an owner.
- `InvulnerableIfOwned` (default **false**): blocks all damage sources if the pet has an owner.


## Local Mod Overrides (Items)
For singleplayer/local worlds, each mod can override item behavior per-world at:
```
<UserData>/Saves/<World>/mods/<ModName>/Tamework_Items_Config.json
```
- `<ModName>` comes from the mod's **manifest.json Name** (not the zip filename).
- This file is auto-created **empty** if the mod ships a `Server/Tamework/Tamework_Items_Config.json`.
- Leave it empty to inherit mod defaults; add only the items you want to override.


## Pages
- [Home](https://github.com/Alechilles/AlecsTamework/wiki)
- [Quick-Start](https://github.com/Alechilles/AlecsTamework/wiki/Quick-Start)
- [Components](https://github.com/Alechilles/AlecsTamework/wiki/Components)
- [Templates](https://github.com/Alechilles/AlecsTamework/wiki/Templates)
- [Interactions-and-Items](https://github.com/Alechilles/AlecsTamework/wiki/Interactions-and-Items)
- [Actions-and-Sensors](https://github.com/Alechilles/AlecsTamework/wiki/Actions-and-Sensors)
- [Item-Config](https://github.com/Alechilles/AlecsTamework/wiki/Item-Config)
- [Plugin-Plan](https://github.com/Alechilles/AlecsTamework/wiki/Plugin-Plan)
- [Troubleshooting](https://github.com/Alechilles/AlecsTamework/wiki/Troubleshooting)

## Examples Included
- `Template_Tamework_Example` + `Mob_Tamework_Example`
- `Template_Tamework_Example_Simple` + `Mob_Tamework_Example_Simple`
- `Template_Tamework_Example_Hytalor` + `Mob_Tamework_Example_Hytalor` (Hytalor patch example)
- `Spawner_Tamework_Example`

These are meant to be copied and customized for your own mobs, or used as a reference to add the components and new capture/spawn systems to your pre-existing mobs.
