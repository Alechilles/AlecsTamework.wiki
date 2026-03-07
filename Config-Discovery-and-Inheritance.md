# Config Discovery and Inheritance

This page documents where Tamework config assets live, how they resolve, and how parent fallback behaves.

## Asset Locations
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

Asset id is the filename (standard Hytale asset behavior).

## Resolution Models

### Role-scoped configs
Used by:
- `TwInteractionConfig`
- `TwHappinessConfig`
- `TwNeedsConfig`
- `TwBreedingConfig`
- `TwTraitConfig`

These resolve against NPC role id (usually from `RoleIds`) and `Priority`.

### Item-id scoped configs
Used by:
- `TwSpawnerConfig` (`EmptyItemId` binding)
- `TwNameItemConfig` (`ItemId`/`ItemIds` binding)
- `TwCommandItemConfig` (`ItemIds` binding)

### Coop-id scoped configs
Used by:
- `TwCoopConfig` (`CoopId` binding)

### Single active global config
Used by:
- `TwGlobalConfig` (`Enabled` + highest `Priority`; tie-break by lowest asset id case-insensitive).

## Priority and Tie-Break Notes
- Higher `Priority` wins across all config families.
- For several config types, equal-priority tie-break uses case-insensitive asset id ordering.
- `TwInteractionConfig` role selection should be treated as priority-first, then asset-map iteration behavior when priorities tie.

## Parent Fallback Inheritance
Tamework assets support parent fallback inheritance through parent references.

Supported types include:
- `TwGlobalConfig`
- `TwInteractionConfig`
- `TwSpawnerConfig`
- `TwNameItemConfig`
- `TwCommandItemConfig`
- `TwHappinessConfig`
- `TwNeedsConfig`
- `TwBreedingConfig`
- `TwTraitConfig`
- `TwCoopConfig`

Behavior summary:
- Parent is resolved by parent asset id.
- Child keeps explicitly-authored fields.
- Missing top-level fields inherit from parent.
- For sectioned assets (for example `TwGlobalConfig`), nested section fallback is applied field-by-field.

Practical result:
- A child config can override only a few fields and inherit everything else from parent.
- Parent chains are resolved and repaired before cache-based selection.

## Direct by-id Resolution
Several progression/co-op systems support explicit config-id resolution (for example, metadata/persistence/restoration paths), in addition to role/co-op scoped selection.

## Reloading Behavior
`/tw reloadconfig` reloads item-feature config registries:
- `TwSpawnerConfig`
- `TwNameItemConfig`
- `TwCommandItemConfig`

Other config families are asset-registry driven and refreshed by normal asset load events.
