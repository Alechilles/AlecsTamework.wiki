# Items

Tamework item systems are asset-driven and centered on three custom item interactions.

## Interaction Types
- `TameworkSpawn` -> spawner capture/spawn behavior
- `TameworkNameNpc` -> naming flow
- `TameworkCommand` -> command tool flow

## Config Asset Families
- `TwSpawnerConfig` (`Server/Tamework/Items/Spawners/*.json`)
- `TwNameItemConfig` (`Server/Tamework/Items/Naming/*.json`)
- `TwCommandItemConfig` (`Server/Tamework/Items/Commands/*.json`)

All three support parent fallback inheritance.

## Reloading
`/tw reloadconfig` reloads item-feature configs:
- spawner
- naming
- command

## Pages
- [Spawner Config (TwSpawnerConfig)](Item-Config)
- [Naming Items](Naming-Items)
- [Command Items](Command-Items)
- [Config Discovery and Inheritance](Config-Discovery-and-Inheritance)
