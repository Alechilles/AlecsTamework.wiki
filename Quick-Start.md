# Quick-Start

This guide gets a tameable NPC working quickly using the included **Simple** template.

## 1) Add the dependency
In your mod `manifest.json`, add a dependency on Tamework and ensure the mod can load assets:

```json
"Dependencies": {
  "Alechilles:Alec's Tamework!": "1.0.0"
},
"IncludesAssetPack": true
```

## 2) Create a new template (minimal)
Copy and customize:
- `Server/NPC/Roles/_Core/Templates/Template_Tamework_Example_Simple.json`

Keep the structure intact. This template already wires all components (IdleFollow, Hold, Defend, Sleep).

## 3) Create a new NPC role
Copy and customize:
- `Server/NPC/Roles/Creature/Mammal/Mob_Tamework_Example_Simple.json`

At minimum, set these:
- `Appearance`
- `NameTranslationKey`
- `SpawnerEmptyItemID`, `SpawnerItemID` (if you want pickup)
- `FoodItemIDs` (if you want feeding)

## 4) Add translations
Add to your `Server/Languages/en-US/server.lang`:
```
npcRoles.YourMob.name=Your Mob Name
items.YourSpawner.name=Your Spawner Name
```

## 5) Spawn and test
Use the existing spawner items or your own to spawn the NPC in-game.

---

If you want the full configuration reference, jump to **Components** and **Templates**.
