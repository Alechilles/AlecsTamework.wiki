# Alec's Tamework! Wiki (2.2.0)

Alec's Tamework! is a modular companion framework for Hytale focused on asset-driven behavior.

## 2.2.0 Highlights
- Progression systems: happiness, needs, breeding/life stage, and traits.
- Coop intake policy overlays via `TwCoopConfig`.
- Expanded commands for progression debugging and balancing.
- Linked companions UI updates (trait/needs icons and compact status rings).
- Parent-fallback inheritance support across Tamework asset types.

## Start Here
1. [Quick-Start](Quick-Start)
2. [Config Discovery and Inheritance](Config-Discovery-and-Inheritance)
3. [Interactions (Optimized System)](Interactions-Optimized)
4. [Interactions (Vanilla Flow)](Interactions-Vanilla)
5. [Templates](Templates)

## Progression Systems
- [Happiness System](Happiness-System)
- [Needs System](Needs-System)
- [Breeding and Life Stage](Breeding-and-Life-Stage)
- [Traits System](Traits-System)
- [Coop Integration](Coop-Integration)

## Interaction and Behavior Surface
- [Actions and Sensors](Actions-and-Sensors)
- [Components](Components)
- [Hooks and Bridges](Hooks-and-Bridges)

## Items
- [Items Overview](Items)
- [Spawner Config (TwSpawnerConfig)](Item-Config)
- [Naming Items](Naming-Items)
- [Command Items](Command-Items)

## Commands and Debugging
- [Commands and Debugging](Commands-and-Debugging)
- [Troubleshooting](Troubleshooting)

## Asset Families (at a glance)
- `Server/Tamework/Global/*.json` -> `TwGlobalConfig`
- `Server/Tamework/Interactions/*.json` -> `TwInteractionConfig`
- `Server/Tamework/Items/Spawners/*.json` -> `TwSpawnerConfig`
- `Server/Tamework/Items/Naming/*.json` -> `TwNameItemConfig`
- `Server/Tamework/Items/Commands/*.json` -> `TwCommandItemConfig`
- `Server/Tamework/Happiness/*.json` -> `TwHappinessConfig`
- `Server/Tamework/Needs/*.json` -> `TwNeedsConfig`
- `Server/Tamework/Breeding/*.json` -> `TwBreedingConfig`
- `Server/Tamework/Traits/*.json` -> `TwTraitConfig`
- `Server/Tamework/Farming/Coops/*.json` -> `TwCoopConfig`

## Notes
- `/tw reloadconfig` reloads item-feature configs only (`TwSpawnerConfig`, `TwNameItemConfig`, `TwCommandItemConfig`).
- Interaction and progression assets are loaded through the asset registry and update via normal asset-load flows.
