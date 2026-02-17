# Actions and Sensors

This page lists the plugin-provided actions and sensors you can use in NPC templates.

**Actions**
- `TameworkInteract`: runs the optimized interaction pipeline driven by `TwInteractionConfig`. Optional fields: `ConfigId`, `LovedItems`, `IsMountable`, `IsHarvestable`, `HarvestInteractionContext`. Defaults are defined by `TwGlobalConfig`.
- `TameworkInteractPrompt`: updates the NPC interaction prompt based on the first matching interaction entry (supports `PromptHint` and `ShowPrompt`).
- `TameworkSetOwner`: sets the NPC owner to the interacting player.
- `TameworkSetTamed`: sets the NPC tamed flag.
- `TameworkCaptureOwner`: captures a tamed NPC if the interacting player is the owner. Requires an empty spawner item in hand. (Legacy flow.)
- `TameworkCaptureStranger`: attempts to capture a tamed NPC owned by someone else and sends a warning. (Legacy flow.)
- `TameworkCaptureWild`: captures a wild NPC (no owner). Requires an empty spawner item in hand. (Legacy flow.)
- `TameworkDenyCaptureUntamed`: blocks capture if the NPC is not tamed and shows a warning. Optional `FoodItemIDs`.
- `TameworkDenyInteract`: sends a non-owner interaction warning in chat.

**Sensors**
- `TameworkIsOwner`: true when the interacting player is the owner.
- `TameworkHasOwner`: true when the NPC has an owner.
- `TameworkIsTamed`: true when the NPC's tamed flag is set.
- `TameworkHook`: true when a hook matching `HookId` is present. Optional `Consume` clears the hook after a match. Provides parameters `HookId`, `HookPlayerId`, `HookPlayerName`, `HookHeldItemId`, `HookTimestampMs`.

**Item Interactions**
- `TameworkSpawn`: item interaction used by spawner items to capture/spawn. See [Spawner Config (Assets)](Item-Config).
- `TameworkNameNpc`: item interaction used by naming items to name tamed NPCs via chat input. See [Naming Items](Naming-Items).
