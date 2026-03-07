# Hooks and Bridges

Hooks bridge optimized interactions into instruction-driven NPC behavior.

## Core Pattern
1. Interaction effect emits a hook (`TriggerNpcHook`).
2. NPC instruction sensor reads it (`TameworkHook`).
3. Instruction branch executes behavior and optionally consumes hook.

## TriggerNpcHook Effect
Fields:
- `HookId` (required)
- `PlayerOnly` (optional)
- `Consume` (optional)

## TameworkHook Sensor
Fields:
- `HookId` (required)
- `Consume` (optional)

Context params exposed:
- `HookId`
- `HookPlayerId`
- `HookPlayerName`
- `HookHeldItemId`
- `HookTimestampMs`
- `HookHasTargetPosition`
- `HookTargetX`
- `HookTargetY`
- `HookTargetZ`

## Important Validation Note
Use `Sensor` (singular) in instruction nodes, not `Sensors`.

## Command-Bridge Usage
Command move/home flows use hook ids such as:
- `Tamework.Command.MoveToPosition.RaycastHit`
- `Tamework.Command.MoveToPosition.StoredHome`

These are consumed by movement components like `Component_Tamework_Instruction_Command_Move`.

## Related Pages
- [Interactions (Optimized System)](Interactions-Optimized)
- [Actions and Sensors](Actions-and-Sensors)
- [Command Items](Command-Items)
