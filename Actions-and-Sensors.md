# Actions and Sensors

This page lists plugin-provided NPC actions/sensors and custom item interactions.

## NPC Actions
- `TameworkInteract`: optimized interaction pipeline using `TwInteractionConfig`.
- `TameworkInteractPrompt`: prompt updater based on first matching interaction.
- `TameworkSetOwner`: sets owner to interacting player.
- `TameworkSetTamed`: sets tamed flag.
- `TameworkCaptureOwner`: owner-side capture action (legacy flow).
- `TameworkCaptureStranger`: stranger capture action (legacy flow).
- `TameworkCaptureWild`: wild capture action (legacy flow).
- `TameworkDenyCaptureUntamed`: deny capture when untamed.
- `TameworkDenyInteract`: deny non-owner interaction.

## NPC Sensors
- `TameworkIsOwner`
- `TameworkHasOwner`
- `TameworkIsTamed`
- `TameworkHook`

`TameworkHook` extra params:
- `HookId`
- `HookPlayerId`
- `HookPlayerName`
- `HookHeldItemId`
- `HookTimestampMs`
- `HookHasTargetPosition`
- `HookTargetX`
- `HookTargetY`
- `HookTargetZ`

## Item Interactions
- `TameworkSpawn`: spawner capture/spawn interaction.
- `TameworkNameNpc`: naming-item interaction.
- `TameworkCommand`: command-item interaction (link/select/dispatch).

## Related Pages
- [Interactions (Optimized System)](Interactions-Optimized)
- [Items](Items)
- [Command Items](Command-Items)
- [Hooks and Bridges](Hooks-and-Bridges)
