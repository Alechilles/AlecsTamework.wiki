# Hooks and Bridges

Hooks let `TwInteractionConfig` trigger full NPC instruction chains without changing state or alarms.

**How It Works**
- A `TriggerNpcHook` effect writes a `TameworkHookComponent` on the NPC.
- A `TameworkHook` sensor matches the hook and can optionally consume it.

**Hook Payload**
- `HookId`
- `HookPlayerId`
- `HookPlayerName`
- `HookHeldItemId`
- `HookTimestampMs`

**Triggering a Hook (TwInteractionConfig)**
```json
{
  "Type": "Custom",
  "Requires": {
    "All": {
      "ItemsInHand": [
        { "Items": ["Plant_Fruit_Apple"] }
      ]
    }
  },
  "Effects": {
    "TriggerNpcHook": {
      "HookId": "FeedHook",
      "PlayerOnly": true,
      "Consume": true
    }
  }
}
```

**Handling the Hook (Template)**
```json
{
  "Sensor": { "Type": "TameworkHook", "HookId": "FeedHook", "Consume": true },
  "Actions": [
    { "Type": "TameworkSetTamed", "Value": true }
  ]
}
```

**Notes**
- NPC instructions use Sensor (singular). Sensors is not a valid instruction field and will behave as always-match.
- Only one hook is stored per NPC; triggering a new hook overwrites the previous one.
- Use `PlayerOnly` on the effect and `Consume` on the effect or sensor to control behavior.

