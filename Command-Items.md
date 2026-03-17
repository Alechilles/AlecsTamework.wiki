# Command Items (TwCommandItemConfig)

Command items let players link companions and dispatch commands from one tool.

## Asset location
`<ModRoot>/Server/Tamework/Items/Commands/*.json`

## Interaction wiring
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

## Core config areas
Recipient/link controls:
- `MembershipMode`
- `RequireOwner`
- `RequireTamed`
- `AllowedRoles`
- `Radius`
- `MaxTargets`
- `MaxActive`
- `RequireLineOfSight`
- `LinkEnabled`
- `LinkUseTogglesMembership`

Execution controls:
- `CommandList` with `Steps`, `ModeMapping`, and `Feedback`

## Step types
- `SetState`
- `SetTarget`
- `ClearTarget`
- `ClearCombat`
- `MoveToPosition`
- `StoreHome`
- `TriggerHook`

## Linked companions panel
When opening the selection menu:
- Supports panel mode toggle: `LinkedMode` / `NearbyMode`.
- Supports nearby radius control in nearby mode.
- Supports sort: `Default`, `Name`, `Species`, `Group`.
- Supports filter: `None`, `Name`, `Species`, `Group`.
- Supports active/inactive linked rows (inactive excluded from bulk dispatch).
- Supports group assignment per row.
- Supports group manager flow (create/rename/recolor/delete groups).
- Shows loaded/unloaded/dead status, progression vitals, and cooldown context.
- Supports per-row `Recall`, `Set Home`, `Return Home`, `Unlink`, and `Revive`.

## Relocation and revive
- Loaded and unloaded relocation flows are both supported.
- Unloaded relocation is queued and retried with chunk-preload handling.
- Dead companion revive uses persisted death snapshots and cooldown policy.

Policy/tuning split:
- Shared relocation infrastructure: `TwGlobalConfig.Command`
- Role-scoped companion behavior policy: `TwCompanionConfig.Command`

## Feedback note
Command feedback sounds play locally for the using player and in-world for nearby players.

## Inheritance
`TwCommandItemConfig` supports parent fallback inheritance.

## Reload
Run `/tw reloadconfig` after editing command item configs.

## Related pages
- [Items](Items)
- [Commands and Debugging](Commands-and-Debugging)
- [Config Discovery and Inheritance](Config-Discovery-and-Inheritance)
