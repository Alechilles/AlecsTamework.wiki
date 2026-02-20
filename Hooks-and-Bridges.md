# Hooks and Bridges

Hooks let `TwInteractionConfig` (or command steps) trigger NPC instruction chains without directly mutating role state/alarm logic.

## How It Works
1. A hook source writes `TameworkHookComponent` onto the NPC.
2. `TameworkHook` sensor matches by `HookId`.
3. Sensor can consume the hook so it only fires once.

Hook sources:
- `TriggerNpcHook` effect in `TwInteractionConfig`.
- Command item step `TriggerHook`.
- Command item move step internals (`MoveToPosition`) which emit movement hook ids.

## Hook Payload
- `HookId`
- `HookPlayerId`
- `HookPlayerName`
- `HookHeldItemId`
- `HookTimestampMs`
- `HookHasTargetPosition`
- `HookTargetX`
- `HookTargetY`
- `HookTargetZ`

When target-position values exist, `TameworkHook` also exposes them through its position provider (useful for seek/move instruction logic).

## Triggering a Hook (TwInteractionConfig)
```json
{
  "Type": "Custom",
  "Effects": {
    "TriggerNpcHook": {
      "HookId": "FeedHook",
      "PlayerOnly": true,
      "Consume": true
    }
  }
}
```

## Handling the Hook (Template)
```json
{
  "Sensor": { "Type": "TameworkHook", "HookId": "FeedHook", "Consume": true },
  "Actions": [
    { "Type": "TameworkSetTamed", "Value": true }
  ]
}
```

## Command Move Bridge Example
Command move hooks commonly use ids:
- `Tamework.Command.MoveToPosition.RaycastHit`
- `Tamework.Command.MoveToPosition.StoredHome`

`Component_Tamework_Instruction_Command_Move` is the built-in bridge that listens for those hooks and runs seek behavior.

## Notes
- Use `Sensor` (singular) in instructions. `Sensors` is invalid and can create always-match behavior.
- Only one hook payload is stored per NPC at a time; newer hook writes replace older values.
