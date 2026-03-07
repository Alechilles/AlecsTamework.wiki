# Actions and Sensors

This page lists Tamework-specific NPC builder actions/sensors and item interactions.

## NPC Action Builder IDs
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

## NPC Sensor Builder IDs
- `TameworkIsOwner`
- `TameworkHasOwner`
- `TameworkIsTamed`
- `TameworkLifeStage`
- `TameworkHook`
- `TameworkNeedBelow`
- `TameworkNeedsResourceTarget`

## Hook Sensor Context Params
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

## Item Interactions
- `TameworkSpawn`
- `TameworkNameNpc`
- `TameworkCommand`

## Related Pages
- [Interactions (Optimized System)](Interactions-Optimized)
- [Hooks and Bridges](Hooks-and-Bridges)
- [Items](Items)
- [Commands and Debugging](Commands-and-Debugging)
