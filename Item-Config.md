# Item Config

Tamework reads per-item configuration from JSON files located in mod folders.

## Config file location
Each mod can provide its own config file:
```
<ModRoot>/Server/Tamework/Tamework_Items_Config.json
```

Optional server override (applies globally):
```
<ServerRoot>/Tamework/Tamework_Items_Config_Override.json
```


## Local per-world overrides (singleplayer/local)
Tamework will also load per-world overrides from:
```
<UserData>/Saves/<World>/mods/<ModName>/Tamework_Items_Config.json
```
- `<ModName>` comes from the mod's **manifest.json Name**.
- This file is auto-created **empty** if the mod ships a `Server/Tamework/Tamework_Items_Config.json`.
- Entries here load **after** mod defaults and override matching items.

## Schema
```json
{
  "Items": {
    "Your_Empty_Spawner": {
      "Spawner": true,
      "SpawnerRoleId": "YourNPC_RoleId",
      "SpawnerFilledItemId": "*Your_Spawner_State_Filled",
      "CaptureClearsOwner": true,
      "SpawnAssignsOwner": true,
      "OwnerRestricted": true,
      "SpawnerAllowUncaptured": false,
      "SpawnerIconDefault": "Icons/ItemsGenerated/YourIcon.png",
      "SpawnerParticleSystem": "Your_Particle",
      "SpawnerSoundEvent": "Your_SFX_Event",
      "SpawnerIconOverrides": [
        {
          "Attachments": { "Coat": "Missy" },
          "Icon": "Icons/ItemsGenerated/YourIcon_Missy.png"
        }
      ]
    }
  }
}
```

## Field reference
### Spawner-only capture
If you use the **TameworkSpawn** interaction on the spawner item, capture/spawn can work without any
interaction instructions in the NPC role template. Capture gating is controlled entirely by the item config
(for example: `RequireTamed`, `OwnerRestricted`, allow/deny lists).

- **Spawner**: Enable the spawner feature for this item.
- **SpawnerRoleId**: Role ID to use when spawning if no captured role metadata is present.
- **SpawnerFilledItemId**: Filled state item ID (used when swapping the item on capture).
- **CaptureClearsOwner**: If true, clear owner on capture (for trading).
- **SpawnAssignsOwner**: If true, set the owner on spawn to the player who used the spawner.
- **OwnerRestricted**: If true, only the owner can capture the NPC.
- **SpawnerAllowUncaptured**: If true, allow spawning even if the item lacks capture metadata.
- **SpawnerIconDefault**: Default icon override applied when captured metadata exists.
- **SpawnerParticleSystem**: Optional particle spawner asset ID to play at the NPC on **capture** and **spawn**.
  Leave blank/omit to disable.
- **SpawnerSoundEvent**: Optional sound event ID to play at the NPC on **capture** and **spawn**.
  Leave blank/omit to disable.
- **SpawnerIconOverrides**: Optional attachment->icon mapping.
  These attachment keys are matched against the captured attachment map saved on the item.

## Icon overrides per variation
Use `SpawnerIconOverrides` to swap the capture item icon based on captured attachments. Each entry matches against the saved attachment map and, if all keys match, replaces the icon path with the override.

Example:
```json
{
  "SpawnerIconDefault": "Icons/ItemsGenerated/Egg_Spawner_Cat.png",
  "SpawnerIconOverrides": [
    {
      "Attachments": { "Coat": "Missy" },
      "Icon": "Icons/ItemsGenerated/Egg_Spawner_Cat_Missy.png"
    },
    {
      "Attachments": { "Coat": "Nyxie" },
      "Icon": "Icons/ItemsGenerated/Egg_Spawner_Cat_Nyxie.png"
    }
  ]
}
```
