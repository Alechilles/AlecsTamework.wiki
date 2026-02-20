# Components

Tamework includes ECS components and reusable JSON instruction components.

## ECS Components
- `TameworkOwnerComponent`: stores owner UUID + owner name.
- `TameworkTamedComponent`: stores tamed flag.
- `TameworkHookComponent`: stores latest hook payload used by `TameworkHook`.
- `TameworkNpcNameComponent`: stores custom NPC naming metadata.
- `TameworkCommandLinksComponent`: stores per-owner linked command tool ids on NPCs.

## JSON Instruction Components
- `Component_Tamework_Instruction_Follow_Simple_TP`: simple follow + teleport when too far.
- `Component_Tamework_Instruction_Follow_Simple`: basic follow behavior.
- `Component_Tamework_Instruction_Follow_Advanced`: advanced follow behavior.
- `Component_Tamework_Instruction_Defend`: defend behavior (now supports configurable follow macro fallback).
- `Component_Tamework_Instruction_Intelligent_Chase`: chase logic used by defend.
- `Component_Tamework_Instruction_Hold`: hold/stay behavior.
- `Component_Tamework_Instruction_Sleep`: sleep behavior.
- `Component_Tamework_Instruction_Sleep_Nap`: nap sub-behavior for sleep.
- `Component_Tamework_Instruction_Command_Move`: command hook bridge for move-to-ping and return-home movement.

## Notes
- Follow components expose `Tamework.Instruction.Follow` interfaces for computed-follow references.
- `Component_Tamework_Instruction_Defend` can delegate non-combat follow via `DefendFollowMacroElement` (default: `Component_Tamework_Instruction_Follow_Simple_TP`).
- `Component_Tamework_Instruction_Command_Move` is the recommended bridge when using command steps with `MoveToPosition`.
