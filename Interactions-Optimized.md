# Interactions (Optimized System)

This page documents `TwInteractionConfig` + `TameworkInteract`.

If you want fully manual control, see [Interactions (Vanilla Flow)](Interactions-Vanilla).

## Overview
`TameworkInteract` resolves one interaction config, scans entries in order, and executes the first enabled entry whose requirements pass.

## Asset location
`<ModRoot>/Server/Tamework/Interactions/*.json`

## Config resolution order
1. Action override `ConfigId`
2. Role parameter named by `TwGlobalConfig.InteractionDefaults.InteractionConfigParam` (default `InteractionConfigId`)
3. Highest-priority enabled config matching `RoleIds`

## Prompts (optional)
Run `TameworkInteractPrompt` in role instructions to show the first matching entry prompt.

Entry prompt controls:
- `PromptHint`
- `ShowPrompt`

Default hint keys:
- `server.interactionHints.generic`
- `server.interactionHints.tame`
- `server.interactionHints.feed`
- `server.interactionHints.harvest`
- `server.interactionHints.harvestContext`
- `server.interactionHints.mount`
- `server.interactionHints.modeCycle`
- `server.interactionHints.breed`
- `server.interactionHints.custom`

## Cooldowns
- Real-time seconds.
- Entry `CooldownSeconds` overrides config-level cooldown.
- Alarm pattern: `<InteractionCooldownAlarmPrefix>_<ConfigId>_<index>`.

Use `/tw getalarm` for inspection.

## Preset interactions
### `Tame`
- Supports `UseLovedItems`, `ItemsInHand`, `ItemsParam`, optional `Role`/`RoleParam`.

### `Feed`
- Supports per-item heal values.
- Applies shared happiness gain (trait-scaled by `HappinessGainMultiplier`).
- Applies manual needs refill when configured.

### `Harvest`
- Uses harvestability/context/alarm gates and triggers `$Harvest`.

### `Mount`
- Supports tame/owner/crouch/mountable checks and mount-anchor params.
- Mounted nameplate hide/restore safety is built in.

### `ModeCycle`
- Cycles authored state/substate steps and can emit floating text/UI message feedback.

### `Breed`
- Uses effective fertility gating (`Happiness * FertilityMultiplier + FertilityBonus`).
- Enforces breeding config gates (`RequireAdult`, `RequireNotSleeping`, `RequireNotInCombat`, etc.).
- Handles partner matching, pair movement, hearts, delayed offspring spawn, cooldowns, and lifecycle initialization.

## Custom interactions
`Type: "Custom"` gives full `Requires` + `Effects` control.

## Requirement buckets
`Requires` supports:
- `All`
- `Any`

### Basic booleans
- `LovedItems`
- `IsHarvestable`
- `IsMountable`
- `IsTamed`
- `IsNotTamed`
- `PlayerHandEmpty`
- `PlayerCrouching`
- `PlayerIsOwner`
- `HarvestAlarmReady`
- `HarvestInteractionContext`

### Structured requirements
- `ItemsInHand` (includes `Operator: AnyOf|NoneOf`)
- `ItemsInInventory`
- `ItemsEquipped`
- `Parameter`
- `NpcHealthPercent`
- `AlarmState`
- `NpcState`
- `PlayerMovementState`
- `InteractionContext`

## Effects
Common effects include:
- Ownership/taming: `SetOwner`, `SetTamed`
- State/role: `SetState`, `SetRole`, `ModifyStats`
- Item operations: `RemoveItemsHand`, `AddItemsHand`, `RemoveItemsInventory`, `AddItemInventory`
- Presentation: `ShowFloatingText`, `ShowUiMessage`, `PlaySound`, `SpawnParticles`
- Utility: `DropItem`, `Mount`, `TriggerNpcHook`

`SpawnParticles` also supports attachment targeting via `AttachTarget` (`Position`, `Entity`, `Node`), `AttachNode`, and `OffsetParam`.

## Recommended role snippet
```json
"Actions": [
  {
    "Type": "LockOnInteractionTarget",
    "TargetSlot": { "Compute": "MasterTargetSlot" }
  },
  { "Type": "TameworkInteract" }
]
```

Optional action overrides:
- `ConfigId`
- `LovedItems`
- `IsMountable`
- `IsHarvestable`
- `HarvestInteractionContext`

## Related pages
- [Config Discovery and Inheritance](Config-Discovery-and-Inheritance)
- [Actions and Sensors](Actions-and-Sensors)
- [Hooks and Bridges](Hooks-and-Bridges)
- [Happiness System](Happiness-System)
- [Needs System](Needs-System)
- [Breeding and Life Stage](Breeding-and-Life-Stage)
- [Traits System](Traits-System)
