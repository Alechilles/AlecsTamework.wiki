# Command Items (TwCommandItemConfig)

Command items let players link NPCs and dispatch commands from one tool.

## Asset Location
`<ModRoot>/Server/Tamework/Items/Commands/*.json`

## Interaction Wiring
```json
"Interactions": {
  "Primary": {
    "Interactions": [
      { "Type": "TameworkCommand" }
    ]
  },
  "Secondary": {
    "Interactions": [
      { "Type": "TameworkCommand", "CommandId": "OpenSelectionMenu" }
    ]
  }
}
```

Built-in overrides:
- `OpenSelectionMenu`
- `CycleSelection`

## Core Config Areas
- Recipient selection and gating:
  - `MembershipMode`
  - `RequireOwner`
  - `RequireTamed`
  - `AllowedRoles`
  - `Radius`, `MaxTargets`, `RequireLineOfSight`
- Linking behavior:
  - `LinkEnabled`
  - `LinkUseTogglesMembership`
- Command execution:
  - `CommandList` with `Steps`, `ModeMapping`, and `Feedback`

## Step Types
- `SetState`
- `SetTarget`
- `ClearTarget`
- `ClearCombat`
- `MoveToPosition`
- `StoreHome`
- `TriggerHook`

## Linked Companions Panel
When opening selection menu:
- Shows linked NPC rows with loaded/unloaded/dead status.
- Supports per-row `Recall`, `Set Home`, `Return Home`, `Unlink`, and `Revive`.
- Rows refresh status/health/cooldowns while open.

## Relocation/Revive
Command relocation and dead-respawn behavior are tuned via `TwGlobalConfig.Command`.

## Inheritance
`TwCommandItemConfig` supports parent fallback inheritance.

## Reload
Run `/tw reloadconfig` after editing command item configs.

## Related Pages
- [Items](Items)
- [Commands and Debugging](Commands-and-Debugging)
- [Config Discovery and Inheritance](Config-Discovery-and-Inheritance)
