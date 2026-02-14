# Troubleshooting

**No interactions matched**
- Ensure the NPC has a `TwInteractionConfig` with matching `RoleIds` or set the role param named by `TwGlobalConfig.InteractionConfigParam` (default `InteractionConfigId`).
- Ensure the config and specific interaction entry are `Enabled`.
- Check the order of `Interactions` (first match wins).
- Verify requirements like `LovedItems`, `IsHarvestable`, the harvest alarm, and `HarvestInteractionContext` (names defined by `TwGlobalConfig`).

**Interactions never fire**
- Confirm `TameworkInteract` is present in `InteractionInstruction`.
- Ensure `LockOnInteractionTarget` is used if your interactions need player context.
- `TwInteractionConfig` assets are managed by the asset registry and do not use `/tw reloadconfig`.

**Harvest always works or always fails**
- Ensure the template sets and resets the `TwGlobalConfig.HarvestAlarmName` alarm (default `Harvest_Ready`) when `$Harvest` runs.
- Ensure `IsHarvestable` and `HarvestInteractionContext` role params are set (or your custom param names).
- The basic `HarvestInteractionContext` toggle allows blank context; the custom `InteractionContext` requirement does not.

**ModeCycle does nothing**
- Ensure the role actually has the target states. Missing states are skipped.
- If you rely on the default cycle, the role must include Hold, Idle, and Defend.

**Mount or Breeding not working**
- `Mount` and `StartBreeding` are reserved but not implemented yet.

**Spawner config asset not loading**
- Ensure you created a `TwSpawnerConfig` asset at `<ModRoot>/Server/Tamework/Items/Spawners/<EmptySpawnerItemId>.json`.
- Check `EmptyItemId`, `AllowedRoles`, and JSON syntax.
- After editing assets, run `/tw reloadconfig`.

**Spawn does nothing**
- The spawner item must be in its filled state (captured metadata present).
- `FilledItemId` must point to the filled state item.
- Check `Spawn.OwnerRestricted` and `Spawn.RequireOwner` if testing with a non-owner.

**Global config warnings**
- If `TwGlobalConfig` is missing required fields, the server logs a warning listing which fields are blank.

**Useful log messages**
- "TameworkInteract: no config resolved or config disabled" -> role id mismatch or disabled config.
- "TameworkInteract: no interactions matched" -> requirements did not pass (log includes summary).
- "Mount preset effect not yet implemented" or "StartBreeding effect not yet implemented" -> feature stub.



