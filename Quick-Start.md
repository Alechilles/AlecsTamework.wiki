# Quick-Start

This guide gets a tameable NPC working quickly using the optimized interaction pipeline.

**Step 1: Add the dependency**
In your mod `manifest.json`, add a dependency on Tamework and ensure the mod can load assets:
```json
"Dependencies": {
  "Alechilles:Alec's Tamework!": "1.2.0"
},
"IncludesAssetPack": true
```

**Step 2: Copy a template**
Use one of these:
- `Server/NPC/Roles/_Core/Templates/Template_Tamework_Example_Simple.json` (minimal)
- `Server/NPC/Roles/_Core/Templates/Template_Tamework_Interact_Test.json` (interaction testbed)

**Step 3: Create a role**
Copy one of these:
- `Server/NPC/Roles/Creature/Mammal/Mob_Tamework_Example_Simple.json`
- `Server/NPC/Roles/Creature/Mammal/Mob_Tamework_Interact_Test.json`

Update appearance, name, and any behavior parameters. Set these role params if you use the optimized interactions.
Defaults are defined in `TwGlobalConfig`:
`LovedItems`, `IsHarvestable`, `IsMountable`, `HarvestInteractionContext`.
Optional: `InteractionConfigId` (or your custom `InteractionConfigParam`) to force a specific config.

**Step 4: Create a TwInteractionConfig**
Create a new asset in:
`<ModRoot>/Server/Tamework/Interactions/`
The file name is the config id.

Example:
```json
{
  "RoleIds": ["YourMobRoleId"],
  "Interactions": [
    { "Type": "Tame" },
    { "Type": "ModeCycle" }
  ]
}
```

**Step 4.5: Optional global config override**
If you want to rename role params or change owner damage filtering, add a `TwGlobalConfig` asset under:
`<ModRoot>/Server/Tamework/Global/`

**Step 5: Wire the interaction instruction**
Ensure your template uses `TameworkInteract`:

```json
"InteractionInstruction": {
  "Actions": [
    {
      "Type": "LockOnInteractionTarget",
      "TargetSlot": { "Compute": "MasterTargetSlot" }
    },
    { "Type": "TameworkInteract" }
  ]
}
```

If you want to override config selection or role params, pass optional fields on the action:
`ConfigId`, `LovedItems`, `IsMountable`, `IsHarvestable`, `HarvestInteractionContext`.

**Step 6: Optional spawner capture/spawn**
Add the `TameworkSpawn` interaction to a spawner item and create a `TwSpawnerConfig`.
See [Spawner Config (Assets)](Item-Config).
After editing spawner configs, run:
```
/tw reloadconfig
```

**Step 7: Add translations**
Add translations to `Server/Languages/en-US/server.lang`:
```
npcRoles.YourMob.name=Your Mob Name
items.YourSpawner.name=Your Spawner Name
```
