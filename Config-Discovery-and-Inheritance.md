# Config Discovery and Inheritance

This page documents where Tamework config assets live, how they resolve, and how parent fallback works.

## Asset locations
- `Server/Tamework/Global/*.json` -> `TwGlobalConfig`
- `Server/Tamework/Companion/*.json` -> `TwCompanionConfig`
- `Server/Tamework/Interactions/*.json` -> `TwInteractionConfig`
- `Server/Tamework/Items/Spawners/*.json` -> `TwSpawnerConfig`
- `Server/Tamework/Items/Naming/*.json` -> `TwNameItemConfig`
- `Server/Tamework/Items/Commands/*.json` -> `TwCommandItemConfig`
- `Server/Tamework/Happiness/*.json` -> `TwHappinessConfig`
- `Server/Tamework/Needs/*.json` -> `TwNeedsConfig`
- `Server/Tamework/Breeding/*.json` -> `TwBreedingConfig`
- `Server/Tamework/Traits/*.json` -> `TwTraitConfig`
- `Server/Tamework/Farming/Coops/*.json` -> `TwCoopConfig`

Asset id is filename (standard Hytale asset behavior).

## Resolution models
### Single active global config
- `TwGlobalConfig`: highest enabled `Priority`; equal-priority tie uses lowest asset id (case-insensitive).

### Role-scoped configs
- `TwCompanionConfig`
- `TwInteractionConfig`
- `TwHappinessConfig`
- `TwNeedsConfig`
- `TwBreedingConfig`
- `TwTraitConfig`

Resolved by role id + priority.

### Item-scoped configs
- `TwSpawnerConfig` (`EmptyItemId`)
- `TwNameItemConfig` (`ItemId`/`ItemIds`)
- `TwCommandItemConfig` (`ItemIds`)

### Coop-scoped configs
- `TwCoopConfig` (`CoopId`)

## Priority and ties
- Higher `Priority` wins.
- Most families use deterministic id-based tie breaks when priorities match.
- `TwInteractionConfig` should be treated as priority-first, then current asset-map iteration behavior for ties.

## Parent fallback inheritance
All families above support parent fallback inheritance.

Behavior summary:
- Parent resolves by parent key/id.
- Child keeps explicitly authored fields.
- Missing fields inherit from parent.
- Nested section configs (`TwGlobalConfig`, `TwCompanionConfig`) inherit field-by-field inside sections.

## Companion policy scope
- `TwCompanionConfig` is the preferred role-scoped policy layer for ownership protection and command behavior.
- `TwGlobalConfig` still provides fallback defaults for compatibility when no role-scoped companion policy resolves.

## Asset-set gates
`TwGlobalConfig.AssetSets` gates optional bundled sets:
- `TranquilizerShortbow`
- `TranquilizerArrow`
- `TranquilizerPotion`

Gate resolution is OR-based across enabled global configs.

## Reloading behavior
`/tw reloadconfig` reloads item-feature config registries only:
- `TwSpawnerConfig`
- `TwNameItemConfig`
- `TwCommandItemConfig`

Other families are asset-registry driven and refresh via normal asset load events.
