# Items

Tamework's item system includes three primary item types:
- Spawner items (`TwSpawnerConfig` + `TameworkSpawn`)
- Naming items (`TwNameItemConfig` + `TameworkNameNpc`)
- Command items (`TwCommandItemConfig` + `TameworkCommand`)

## Command Items
Command items let players link NPCs and issue commands through configurable command lists.

### Asset Location
```text
<ModRoot>/Server/Tamework/Items/Commands/*.json
```

### Minimal Item Interaction
```json
{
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
}
```

### Command Config Highlights
- `ItemIds`: binds config to one or more item ids.
- `MembershipMode`: `LinkedOnly`, `OwnerScope`, `MasterTarget`, `LinkedOrMasterTarget`.
- `RequireOwner`, `RequireTamed`, `AllowedRoles`.
- `CommandList`: commands with `Steps`, `ModeMapping`, and `Feedback`.
- Step types: `SetState`, `SetTarget`, `ClearTarget`, `ClearCombat`, `MoveToPosition`, `StoreHome`, `TriggerHook`.

See [Command Items](Command-Items) for the full schema and relocation behavior.

## Naming Items
Naming items let players name tamed NPCs via chat. Any item can be a naming item; add `TameworkNameNpc` and create a matching `TwNameItemConfig`.

### Asset Location
```text
<ModRoot>/Server/Tamework/Items/Naming/*.json
```

### Minimal Interaction
```json
{
  "Id": "Item_Naming_Tag",
  "Interactions": {
    "Primary": [
      { "Type": "TameworkNameNpc" }
    ]
  }
}
```

Names are stored in `TameworkNpcNameComponent` and reapplied on load. Spawner capture preserves/restores Tamework names.

See [Naming Items](Naming-Items) for full settings.

## Spawner Items
Spawner item behavior is driven by `TwSpawnerConfig`.

### Asset Location
```text
<ModRoot>/Server/Tamework/Items/Spawners/*.json
```

### Minimal Example
```json
{
  "EmptyItemId": "Spawner_Tamework_Example",
  "FilledItemId": "*Spawner_Tamework_Example_State_Filled",
  "AllowedRoles": {
    "Mode": "Allowlist",
    "Allowlist": ["YourNPC_RoleId"]
  },
  "Capture": {
    "ClearsOwner": true,
    "RequireTamed": true,
    "OwnerRestricted": true
  },
  "Spawn": {
    "AssignsOwner": true,
    "OwnerRestricted": true
  }
}
```

Spawner capture/spawn can work without NPC-side interaction instructions when using `TameworkSpawn`.

See [Spawner Config (Assets)](Item-Config) for full field details.

## Reloading
After editing spawner, naming, or command item configs, run:

```text
/tw reloadconfig
```
