# Interactions (Optimized System)

This page documents the optimized interaction system driven by `TwInteractionConfig` and the `TameworkInteract` action.

If you prefer manual instruction chains, see [Interactions (Vanilla Flow)](Interactions-Vanilla).

## Overview

`TameworkInteract` resolves a `TwInteractionConfig` and executes the first interaction that matches. Interaction order matters.

## Config location and resolution
Configs live at `<ModRoot>/Server/Tamework/Interactions/*.json`. The config id is the filename.

Resolution order:
1. Action override `ConfigId`
2. Role parameter named by `TwGlobalConfig.InteractionConfigParam` (default `InteractionConfigId`)
3. Enabled config whose `RoleIds` contains the role id and has the highest `Priority`

Priority defaults to `0`; higher values win. If multiple configs share the same priority, selection order follows asset map iteration.

## Global defaults
Default parameter names and alarm names are defined by `TwGlobalConfig` assets under:
`<ModRoot>/Server/Tamework/Global/*.json`

## Cooldowns
Cooldowns are enforced in real-time seconds.
`CooldownSeconds` on an entry overrides `Cooldowns.InteractionSeconds` on the config.
Cooldown alarms are stored as:
`<InteractionCooldownAlarmPrefix>_<ConfigId>_<index>`
(`InteractionCooldownAlarmPrefix` comes from `TwGlobalConfig`; default `TameworkInteract_Cooldown`).
Use `/tw getalarm` to inspect them.

Contextual interactions (Harvest with interaction context or InteractionContext requirements) will block fall-through
if their cooldown or harvest alarm is not ready.

## Prompts (optional)
If you include the `TameworkInteractPrompt` action in your role instructions, Tamework will show a
prompt for the first matching interaction entry.

Each entry can override prompt behavior with:
- `PromptHint` (translation key string, e.g. `server.interactionHints.feed`)
- `ShowPrompt` (boolean; hide prompts for entries that should never show UI)

Default prompt keys (used when `PromptHint` is empty):
- `server.interactionHints.generic`
- `server.interactionHints.tame`
- `server.interactionHints.feed`
- `server.interactionHints.harvest`
- `server.interactionHints.harvestContext`
- `server.interactionHints.mount`
- `server.interactionHints.modeCycle`
- `server.interactionHints.breed`
- `server.interactionHints.custom`

Define the keys in `Server/Languages/en-US/server.lang` without the `server.` prefix.

## Preset types
Each preset supports `Enabled` (default true) and optional `CooldownSeconds`.

### Tame
Fields:
- `UseLovedItems` (default true)
- `ItemsInHand` (string or array)
- `ItemsParam` (role param that returns string, string[], or JSON array string of item ids)
- `Role` (optional NPC role id to swap to after taming)
- `RoleParam` (role param that resolves a role id; overrides `Role`)

Requirements:
- NPC must be untamed.
- Held item must match the resolved list.

Effects:
- Sets tamed true and owner to the player.
- Consumes the held item.
- If `Role`/`RoleParam` is provided, swaps the NPC role after taming.

### Feed
Fields:
- `UseLovedItems` (default true)
- `ItemsInHand` (array of string/object entries)
- `Heal` (global fallback)
- `ItemsParam` (role param)

`ItemsInHand` entries are an array of:
- `"ItemId"` (string)
- `{ "Item": "ItemId", "Heal": 8 }`
`ItemsParam` supports:
- role param string array of item ids
- or a JSON array string containing item ids and/or `{ "Item": "...", "Heal": 4 }` objects

Requirements:
- NPC must be tamed.
- Held item must match the resolved list.

Effects:
- Heals the NPC by the per-item override or the global `Heal`.
- Shows floating combat text for healing.
- Consumes the held item.

### Harvest
Fields:
- `RequireTamed` (default true)
- `RequireHarvestable` (default true)
- `RequireHarvestAlarmReady` (default true)
- `RequireHarvestInteractionContext` (default true)

Uses role params named by `TwGlobalConfig.IsHarvestableParam` and `TwGlobalConfig.HarvestContextParam`
(defaults `IsHarvestable`, `HarvestInteractionContext`), plus the `TwGlobalConfig.HarvestAlarmName` alarm
(default `Harvest_Ready`).

Effects:
- Sets state `$Harvest` on the NPC.

### Mount
Fields:
- `RequireTamed` (default true)
- `RequireOwner` (default true)
- `RequireMountable` (default true)
- `RequireCrouching` (default true)

Effects:
- Attempts to mount the NPC using `NPCMountComponent`.
- Uses role params `MountAnchorX`, `MountAnchorY`, `MountAnchorZ`, and optional `MountMovementConfig`.

### ModeCycle
Fields:
- `RequireTamed` (default true)
- `RequireOwner` (default true)
- `ShowFloatingText` (default false)
- `ShowUiMessage` (default false)
- `Cycle` (array of `ModeStep`)

`ModeStep` fields:
- `State`
- `SubState`
- `Message` (used by `ShowFloatingText` / `ShowUiMessage`)

If `Cycle` is empty, default cycle is `Hold -> Idle -> Defend`.

### Breed
Fields:
- `RequireTamed` (default true)
- `MinHappiness` (reserved)
- `FertilityBonus` (reserved)

Effects:
- Not implemented yet (logs a warning).

## Custom interactions
`Type: "Custom"` exposes full `Requires` + `Effects` control.

## Requirements
`Requires` has two buckets: `All` and `Any`.
- `All` must pass.
- `Any` is optional; if present, at least one requirement must pass.
Within each requirement array, any entry can satisfy that requirement type. Empty arrays are ignored.

Basic toggles:
- `LovedItems` (uses `TwGlobalConfig.LovedItemsParam`)
- `IsHarvestable` (uses `TwGlobalConfig.IsHarvestableParam`)
- `IsMountable` (uses `TwGlobalConfig.IsMountableParam`)
- `IsTamed`
- `IsNotTamed`
- `PlayerCrouching`
- `PlayerIsOwner`
- `HarvestAlarmReady` (checks `TwGlobalConfig.HarvestAlarmName`)
- `HarvestInteractionContext` (checks `TwGlobalConfig.HarvestContextParam`; blank is allowed)

Custom requirements (arrays):
- `ItemsInHand`: `Items` (array), optional `ItemsParam`, optional `Quantity`.
- `ItemsInInventory`: `Items` (array), optional `ItemsParam`, optional `Quantity`.
- `ItemsEquipped`: `Items` (optional array), `ItemsParam` (optional), and `Slots` (enum array). If `Items` is empty, any item in the slot passes.

Slot values:
`Head`, `Chest`, `Hands`, `Legs`, `Armor`, `Equipped`, `Utility`, `Accessory`, `Accessories`

- `Parameter`: `Name`, `Operator`, `Value` (single or array), `Match` (`Any` or `All`).

Numeric comparison is used if both the param and value parse as numbers; otherwise string equality is used for `Equals` and `NotEquals`.

- `AlarmState`: `AlarmParam`, `Name`, and `State` (`Unset`, `Active`, `Passed`).

If an alarm does not exist, it is treated as `Unset`.

- `NpcState`: `State` and `SubState`. `State` can be `Primary.SubState`. If `State` is blank, `SubState` matches the current substate only.
- `PlayerMovementState`: `State` with enum values `Crouching`, `Walking`, `Running`, `Sprinting`, `Idle`, `Mounting`, `Sleeping`.
- `InteractionContext`: `Context` or `ContextParam`.

If `ContextParam` resolves to a value, it is used. Otherwise `Context` is used. The context must exist and match a contextual interaction on the NPC.

`ItemsParam` for item requirements accepts a role param that returns:
- a string array of item ids
- or a JSON array string of item ids and/or objects with `Item`/`item` fields

## Effects
Available effects for custom interactions:
- `SetTamed` `{ "Value": true | false }`
- `SetOwner` `{ "Source": "Player" | "None" | "Custom", "Uuid": "...", "Name": "..." }`
- `ModifyStats` `{ "Stats": [ { "StatId": "...", "Amount": 5 } ] }`
- `SetState` `{ "State": "...", "SubState": "..." }`
- `SetRole` `{ "Role": "...", "RoleParam": "RoleIdParam" }` (RoleParam overrides Role when resolved; role swaps run before other effects)
- `RemoveItemsHand` `{ "Quantity": 1 }`
- `AddItemsHand` `{ "Items": [ { "Item": "...", "Quantity": 1 } ] }`
- `RemoveItemsInventory` `{ "Items": [ { "Item": "...", "Quantity": 1 } ] }`
- `AddItemInventory` `{ "Items": [ { "Item": "...", "Quantity": 1 } ] }`
- `Mount` `true`
- `PlaySound` `{ "SoundEvent": "...", "Volume": 1, "Pitch": 1, "Offset": [0,0,0], "PlayerOnly": false }`
- `SpawnParticles` `{ "ParticleSystem": "...", "Offset": [0,0,0], "Color": "#RRGGBB", "PlayerOnly": false }`
- `DropItem` `{ "Item": "...", "DropList": "...", "QuantityMin": 1, "QuantityMax": 1, "ThrowSpeed": 0 }`
- `TriggerNpcHook` `{ "HookId": "...", "PlayerOnly": true, "Consume": true }`
- `ShowFloatingText` `{ "Message": "+10 HP" }`
- `ShowUiMessage` `{ "Message": "Mode: Defend" }`

Item list resolution for inventory effects:
- `RemoveItemsHand`, `AddItemsHand`, `RemoveItemsInventory`, and `AddItemInventory` accept `ItemsParam`.
- `ItemsParam` supports string arrays of item ids, or a JSON array string of item ids and/or objects
  with `Item`/`Quantity` fields (quantity defaults to 1).

## Action overrides
`TameworkInteract` can override role params:
- `ConfigId`
- `LovedItems`
- `IsMountable`
- `IsHarvestable`
- `HarvestInteractionContext`

Defaults for these param names are defined in `TwGlobalConfig`.

## Example
```json
{
  "RoleIds": ["Mob_Tamework_Interact_Test"],
  "Interactions": [
    { "Type": "Tame" },
    {
      "Type": "Custom",
      "Requires": {
        "All": {
          "IsTamed": true,
          "ItemsInHand": [
            { "Items": ["Tool_Shears_Basic"] }
          ],
          "HarvestAlarmReady": true,
          "HarvestInteractionContext": true
        }
      },
      "Effects": {
        "SetState": { "State": "$Harvest" }
      }
    },
    { "Type": "ModeCycle" }
  ]
}
```

For item-related behavior (spawners, capture/spawn rules), see [Items](Items).
