# Spawner Config (TwSpawnerConfig)

`TwSpawnerConfig` defines capture/spawn policy, metadata behavior, and presentation feedback for spawner items.

## Asset Location
`<ModRoot>/Server/Tamework/Items/Spawners/*.json`

## Binding
- Spawner config resolves by empty item id (`EmptyItemId`).

## Typical Fields
- Identity/binding:
  - `EmptyItemId`
  - `FilledItemId`
- Role filter:
  - `AllowedRoles` (`AllowAll`, `Allowlist`, `Denylist`)
- Capture policy:
  - `ClearsOwner`, `RequireTamed`, `OwnerRestricted`, `RequireOwner`
  - optional effects/cooldown/range
- Spawn policy:
  - `AssignsOwner`, `OwnerRestricted`, `RequireOwner`
  - optional effects/cooldown/range
- Icon behavior:
  - `IconDefault`
  - `IconOverrides`
  - `IconOverridesByRole`
  - `IconOverrideGroups`

## Inheritance
`TwSpawnerConfig` supports parent fallback inheritance. Child configs can override only selected fields and inherit the rest.

## Runtime Notes
- Tamework preserves companion metadata on capture/spawn, including progression state and persisted name/trait/attachment context.
- Spawner capture/spawn can run without NPC-side interaction instruction chains when item interaction uses `TameworkSpawn`.

## Reload
Run `/tw reloadconfig` after editing spawner config assets.

## Related Pages
- [Items](Items)
- [Spawner Icon Generation](Spawner-Icon-Generation)
- [Config Discovery and Inheritance](Config-Discovery-and-Inheritance)
