# Quick-Start

This guide gets a tameable NPC working quickly using the included **Simple** template and the new plugin systems.

## 1) Add the dependency
In your mod `manifest.json`, add a dependency on Tamework and ensure the mod can load assets:

```json
"Dependencies": {
  "Alechilles:Alec's Tamework!": "1.1.0"
},
"IncludesAssetPack": true
```

## 2) Create a new template (minimal)
Copy and customize:
- `Server/NPC/Roles/_Core/Templates/Template_Tamework_Example_Simple.json`

This template already wires the new capture actions, owner checks, and tamed flag with the core behavior components.

If you customize the tame/feeding interaction, keep **TameworkSetOwner** and **TameworkSetTamed** so ownership and the tamed flag persist.

## 3) Create a new NPC role
Copy and customize:
- `Server/NPC/Roles/Creature/Mammal/Mob_Tamework_Example_Simple.json`

At minimum, modify:
- `Appearance`
- `NameTranslationKey`
- `SpawnerEmptyItemID` (the empty spawner item IDs)
- `FoodItemIDs` (if you want feeding)

## 4) Create a spawner item
Copy and customize:
- `Server/Item/Items/EggSpawner/Spawner_Tamework_Example.json`

The filled state uses the **TameworkSpawn** interaction. This spawns whatever the plugin captured into the item.
Captured attachments are preserved automatically (no extra config required).

**Spawner-only capture:**
If you don't want capture logic in the NPC template, you can use **TameworkSpawn** on the spawner item alone.
When the item is empty, Tamework will attempt capture on click; when filled, it will spawn.
All capture gating is driven by the item config (`RequireTamed`, `OwnerRestricted`, allow/deny lists).

## 5) Add your item config
Create a config file in your mod:
```
<ModRoot>/Server/Tamework/Tamework_Items_Config.json
```

At minimum:
```json
{
  "Items": {
    "Your_Empty_Spawner": {
      "Spawner": true,
      "SpawnerRoleId": "YourNPC_RoleId",
      "SpawnerFilledItemId": "*Your_Spawner_State_Filled",
      "CaptureClearsOwner": true,
      "SpawnAssignsOwner": true
    }
  }
}
```

Optional capture/spawn effects (disabled by default):
```json
"SpawnerParticleSystem": "Poof_Small",
"SpawnerSoundEvent": "Your_SFX_Event"
```

Optional server override (global):
```
<ServerRoot>/Tamework/Tamework_Items_Config_Override.json
```


Local per-world override (auto-created empty):
```
<UserData>/Saves/<World>/mods/<ModName>/Tamework_Items_Config.json
```
- `<ModName>` is the **Name** in the mod's manifest.
- Leave this file empty to keep mod defaults; add only overrides.


## 5.5) Server settings (optional)
Tamework writes a **single settings file for the framework** (not per-mod).

Dedicated server:
```
<ServerRoot>/mods/Alec's Tamework!/tamework-settings.json
```

Local/singleplayer:
```
<UserData>/Saves/<World>/mods/Alec's Tamework!/tamework-settings.json
```

Optional server override (dedicated server only; takes precedence if present):
```
<ServerRoot>/Tamework/tamework-settings.json
```

Current options:
- `BlockOwnerDamage` (default **true**): prevents a pet's owner from damaging it.
- `BlockAllPlayerDamageIfOwned` (default **false**): blocks any player damage if the pet has an owner.
- `InvulnerableIfOwned` (default **false**): blocks all damage sources if the pet has an owner.


## 6) Add translations
Add to your `Server/Languages/en-US/server.lang`:
```
npcRoles.YourMob.name=Your Mob Name
items.YourSpawner.name=Your Spawner Name
```

## 7) Spawn and test
Use the spawner item to capture and spawn your NPC in-game.

---

If you want the full configuration reference, jump to **Actions-and-Sensors**, **Item-Config**, **Components**, and **Templates**.

## CurseForge dependency setup (when uploading your mod)
At the end of your file list, click **Add related project**, choose **Alec's Tamework!** for **Project Name**, and set **Dependency Type** to **Required Dependency** so CurseForge downloads Tamework automatically with your mod.

