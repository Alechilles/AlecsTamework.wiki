# Interactions (Optimized System)

This page documents `TwInteractionConfig` + `TameworkInteract`.

If you want fully manual control, see [Interactions (Vanilla Flow)](Interactions-Vanilla).

## Overview
`TameworkInteract` resolves one interaction config, scans entries in order, and executes the first enabled entry whose requirements pass.

## Asset Location
`<ModRoot>/Server/Tamework/Interactions/*.json`

## Config Resolution
Order:
1. Action override `ConfigId`
2. Role parameter named by `TwGlobalConfig.InteractionConfigParam` (default `InteractionConfigId`)
3. Highest-priority enabled config whose `RoleIds` includes the NPC role id

## Prompt Updates (optional)
Run `TameworkInteractPrompt` in role instructions to show the first matching entry's prompt.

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
- Entry `CooldownSeconds` overrides config-level `Cooldowns.InteractionSeconds`.
- Alarm naming pattern:
  `<InteractionCooldownAlarmPrefix>_<ConfigId>_<index>`
- Prefix comes from `TwGlobalConfig.InteractionDefaults.InteractionCooldownAlarmPrefix`.

Use `/tw getalarm` to inspect cooldown alarms.

## Preset Interaction Types

### `Tame`
- Typical fields: `UseLovedItems`, `ItemsInHand`, `ItemsParam`, optional `Role`/`RoleParam`.
- Effects: set tamed/owner, consume held item, optional role swap.

### `Feed`
- Supports per-item heal values.
- Applies manual needs refill rules (if configured).
- Applies happiness gain through shared happiness progression.
- Trait key `HappinessGainMultiplier` scales feed happiness gain.

### `Harvest`
- Uses harvestability/context/alarm gates.
- Sets NPC state to `$Harvest` when valid.

### `Mount`
- Supports tamed/owner/crouch/mountable checks.
- Uses mount anchor role params.

### `ModeCycle`
- Cycles configured state/substate steps.
- Supports floating text/UI messages.

### `Breed`
- Implemented in 2.2.0.
- Uses shared happiness + fertility gating.
- Applies config state gates (`RequireAdult`, `RequireNotSleeping`, `RequireNotInCombat`, etc.).
- Supports partner matching, pair movement, hearts, delayed offspring spawn, cooldowns, lifecycle initialization, and inheritance.

See [Breeding and Life Stage](Breeding-and-Life-Stage) and [Traits System](Traits-System).

## Custom Interactions
`Type: "Custom"` exposes full `Requires` + `Effects`.

## Requirement Buckets
`Requires` supports:
- `All`: all specified checks must pass.
- `Any`: at least one specified check must pass.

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
- `ItemsInHand`
- `ItemsInInventory`
- `ItemsEquipped`
- `Parameter`
- `AlarmState`
- `NpcState`
- `PlayerMovementState`
- `InteractionContext`

### Parameter requirement notes
- `Parameter.Value` values are string-based in config schema.
- Matching supports numeric operators when both sides parse as numbers.
- For booleans, use string values like `"true"` / `"false"`.
- Parameter matching evaluates across resolved role/global/exec/sensor fallback scopes.

## Effects
Common effects include:
- Ownership/taming: `SetOwner`, `SetTamed`
- State/role: `SetState`, `SetRole`
- Item ops: `RemoveItemsHand`, `AddItemsHand`, `RemoveItemsInventory`, `AddItemInventory`
- Presentation: `ShowFloatingText`, `ShowUiMessage`, `PlaySound`, `SpawnParticles`
- Utility: `ModifyStats`, `Mount`, `DropItem`, `TriggerNpcHook`

## Recommended Role Instruction Snippet
```json
"Actions": [
  {
    "Type": "LockOnInteractionTarget",
    "TargetSlot": { "Compute": "MasterTargetSlot" }
  },
  { "Type": "TameworkInteract" }
]
```

Optional action-level overrides:
- `ConfigId`
- `LovedItems`
- `IsMountable`
- `IsHarvestable`
- `HarvestInteractionContext`

## Related Pages
- [Config Discovery and Inheritance](Config-Discovery-and-Inheritance)
- [Actions and Sensors](Actions-and-Sensors)
- [Hooks and Bridges](Hooks-and-Bridges)
- [Happiness System](Happiness-System)
- [Needs System](Needs-System)
- [Breeding and Life Stage](Breeding-and-Life-Stage)
- [Traits System](Traits-System)
