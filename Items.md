# Items

Tamework's item system includes two primary item types:
- Spawner items (`TwSpawnerConfig` + `TameworkSpawn`)
- Naming items (`TwNameItemConfig` + `TameworkNameNpc`)

## Naming Items
Naming items let players name tamed NPCs via chat. Any item can be a naming item; just add the
`TameworkNameNpc` item interaction and create a matching `TwNameItemConfig` for the item id.

**Asset Location**
Place naming configs in your mod at:
```
<ModRoot>/Server/Tamework/Items/Naming/*.json
```

**Minimal Interaction**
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

Names are stored in `TameworkNpcNameComponent` and re-applied when the NPC is loaded.
Spawner capture preserves the Tamework name and restores it on spawn.

See [Naming Items](Naming-Items) for full settings.

## Spawner Items
Tamework's spawner item system is centered around `TwSpawnerConfig` assets. These assets control
capture/spawn rules, owner restrictions, effects, cooldowns, distance limits, and icon overrides.

### How It Works
- You define an item (empty spawner) in your item assets.
- You create a `TwSpawnerConfig` asset that targets that item via `EmptyItemId`.
- The spawner item uses the `TameworkSpawn` item interaction to capture/spawn without requiring NPC-side interaction instructions.

Spawner logic is entirely driven by the config asset, which makes it reliable even if the NPC role template doesn't include any interaction instructions.

### Asset Location
Place spawner configs in your mod at:
```
<ModRoot>/Server/Tamework/Items/Spawners/*.json
```
The config id is the filename, but **`EmptyItemId`** determines which empty spawner item uses the config.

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

### Allowed Roles
Use `AllowedRoles` to control which NPC roles can be captured/spawned.

```json
"AllowedRoles": {
  "Mode": "AllowAll" | "Allowlist" | "Denylist",
  "Allowlist": ["RoleIdA", "RoleIdB"],
  "Denylist": ["RoleIdX"]
}
```
Notes:
- `Allowlist` is the default.
- If `Allowlist` is selected and the list is empty, nothing can be captured/spawned.

### Capture Settings
```json
"Capture": {
  "ClearsOwner": true,
  "RequireTamed": true,
  "OwnerRestricted": true,
  "RequireOwner": true,
  "ParticleSystem": "Poof_Small",
  "SoundEvent": "SFX_Tamework_Poof",
  "CooldownMs": 0,
  "MaxDistance": 0.0
}
```
Behavior:
- `RequireTamed`: only allow capture if the NPC is tamed.
- `OwnerRestricted`: only the owner can capture.
- `RequireOwner`: requires an owner to exist at all.
- `ClearsOwner`: optionally clears ownership on capture.
- `ParticleSystem` / `SoundEvent`: cosmetic feedback when capture succeeds.
- `CooldownMs` / `MaxDistance`: throttle spam and enforce proximity.

### Spawn Settings
```json
"Spawn": {
  "AssignsOwner": true,
  "OwnerRestricted": true,
  "RequireOwner": true,
  "ParticleSystem": "Poof_Small",
  "SoundEvent": "SFX_Tamework_Poof",
  "CooldownMs": 0,
  "MaxDistance": 0.0
}
```
Behavior:
- `AssignsOwner`: sets the spawned NPC's owner to the player who used the spawner.
- `OwnerRestricted`: only the owner can spawn from this item.
- `RequireOwner`: requires an owner to exist on the spawner item.
- `ParticleSystem` / `SoundEvent`: cosmetic feedback on spawn.
- `CooldownMs` / `MaxDistance`: throttle spam and enforce proximity.

### Icon Overrides
You can customize the spawner icon based on attachments or role.

Default icon override:
```json
"IconDefault": "Icons/ItemsGenerated/Egg_Spawner_Cat.png"
```

Attachment-based overrides:
```json
"IconOverrides": [
  {
    "Attachments": { "Coat": "Missy" },
    "Icon": "Icons/ItemsGenerated/Egg_Spawner_Cat_Missy.png"
  }
]
```

Role-scoped overrides:
```json
"IconOverridesByRole": {
  "Cat_Pet": [
    {
      "Attachments": { "Coat": "Missy" },
      "Icon": "Icons/ItemsGenerated/Egg_Spawner_Cat_Missy.png"
    }
  ]
}
```

### Spawner-Only Capture/Spawn
If you use the `TameworkSpawn` interaction on the spawner item, capture/spawn can work **without any interaction instructions** in the NPC role template. Capture gating is controlled by the spawner config asset (tamed/owner/allowed roles, effects, cooldowns, etc.).

### Reloading
After editing spawner or naming configs, run:
```
/tw reloadconfig
```
This reloads spawner + naming item configs from disk.

### Related Pages
- [Spawner Config (Assets)](Item-Config)
- [Naming Items](Naming-Items)
- [Interactions (Optimized System)](Interactions-Optimized)
- [Interactions (Vanilla Flow)](Interactions-Vanilla)
