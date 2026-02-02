# Alec's Tamework! Wiki

Welcome to **Alec's Tamework!** — a modular framework for taming, ownership, capture/spawn, and pet behaviors for NPCs.

Ownership and tamed state are stored directly on NPCs via Tamework components and persist across reloads.
Captured attachments are stored on the spawner item and restored on spawn, so randomized variants persist through capture and re-spawn.

## Getting Started
- Start here: [Quick-Start](https://github.com/Alechilles/AlecsTamework/wiki/Quick-Start)
- New systems overview: [Actions-and-Sensors](https://github.com/Alechilles/AlecsTamework/wiki/Actions-and-Sensors) and [Item-Config](https://github.com/Alechilles/AlecsTamework/wiki/Item-Config) (includes per-variation icon overrides)
- Want the full reference? See [Components](https://github.com/Alechilles/AlecsTamework/wiki/Components) and [Templates](https://github.com/Alechilles/AlecsTamework/wiki/Templates)


## Server Settings
Tamework auto-creates:
```
<ServerRoot>/mods/Alec's Tamework!/tamework-settings.json
```

Optional server override (takes precedence if present):
```
<ServerRoot>/Tamework/tamework-settings.json
```

- `BlockOwnerDamage` (default **true**): blocks pet damage from its owner.
- `BlockAllPlayerDamageIfOwned` (default **false**): blocks any player damage if the pet has an owner.
- `InvulnerableIfOwned` (default **false**): blocks all damage sources if the pet has an owner.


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
- `Spawner_Tamework_Example`

These are meant to be copied and customized for your own mobs, or used as a reference to add the components and new capture/spawn systems to your pre-existing mobs.


