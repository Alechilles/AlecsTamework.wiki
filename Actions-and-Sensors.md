# Actions and Sensors

This page lists Tamework-specific NPC builder actions/sensors/filters and item interactions.

## NPC action builder IDs
- `TameworkInteract`
- `TameworkInteractPrompt`
- `TameworkSetOwner`
- `TameworkSetTamed`
- `TameworkCaptureOwner`
- `TameworkCaptureStranger`
- `TameworkCaptureWild`
- `TameworkDenyCaptureUntamed`
- `TameworkDenyInteract`
- `TameworkNeedsResourceConsume`
- `TameworkHarvestDrop`
- `TameworkDebugMessage`

## NPC sensor builder IDs
- `TameworkIsOwner`
- `TameworkHasOwner`
- `TameworkIsTamed`
- `TameworkLifeStage`
- `TameworkHook`
- `TameworkEffectActive`
- `TameworkNeedBelow`
- `TameworkNeedsResourceTarget`

## NPC entity filter builder IDs
- `TameworkAttitudeFromTargetSlot`
- `TameworkAttackedTargetSlotRecently`

## Hook sensor context params
`TameworkHook` exposes:
- `HookId`
- `HookPlayerId`
- `HookPlayerName`
- `HookHeldItemId`
- `HookTimestampMs`
- `HookHasTargetPosition`
- `HookTargetX`
- `HookTargetY`
- `HookTargetZ`

## Item interactions
- `TameworkSpawn`
- `TameworkNameNpc`
- `TameworkCommand`

## Related pages
- [Interactions (Optimized System)](Interactions-Optimized)
- [Hooks and Bridges](Hooks-and-Bridges)
- [Items](Items)
- [Commands and Debugging](Commands-and-Debugging)
