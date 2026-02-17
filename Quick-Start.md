# Quick-Start

This guide walks from zero to full Tamework integration. If you only need interactions, you can stop after Step 5.

## Step 1: Install and load assets
Add the dependency in your mod `manifest.json` and ensure the Tamework asset pack is available.

```json
"Dependencies": {
  "Alechilles:Alec's Tamework!": "2.0.0"
},
"IncludesAssetPack": true
```

If your mod references Tamework assets (UI, particles, models, sounds), make sure the Tamework assets zip is present and loaded.

## Step 2: Choose your interaction path
- **Optimized system**: `TameworkInteract` + `TwInteractionConfig` (recommended for simplicity).
- **Vanilla flow**: manual instruction chains for full control.

You can mix and match across different NPCs.

## Step 3: Copy a template
Pick one:
- **Optimized**: `Template_Tamework_Example_Simple` or `Template_Tamework_Example`
- **Vanilla**: `Template_Tamework_Example_Simple_Vanilla` or `Template_Tamework_Example_Vanilla`
- **Testbed**: `Template_Tamework_Interact_Test`

## Step 4: Create a role
Copy a role and point it to your template:
- `Mob_Tamework_Example_Simple`
- `Mob_Tamework_Example`
- `Mob_Tamework_Example_Simple_Vanilla`
- `Mob_Tamework_Example_Vanilla`

Update appearance, name, and any behavior parameters.

## Step 5: (Optimized only) Create a TwInteractionConfig
Create a new asset in:
`<ModRoot>/Server/Tamework/Interactions/`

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

If you want to rename role params or change defaults, add a `TwGlobalConfig` asset under:
`<ModRoot>/Server/Tamework/Global/`

## Step 6: Wire the interaction instruction
For optimized flow, your template should include:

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

Optional (prompts): add a lightweight prompt updater so the first matching interaction shows a hint.
See `Template_Tamework_Example` for the full pattern.

```json
{
  "Continue": true,
  "Sensor": { "Type": "Any" },
  "Actions": [
    { "Type": "TameworkInteractPrompt" }
  ]
}
```

For vanilla flow, use manual instruction chains (see [Interactions (Vanilla Flow)](Interactions-Vanilla)).

## Step 7: Spawner capture/spawn (optional)
1. Add the `TameworkSpawn` interaction to your spawner item.
2. Create a `TwSpawnerConfig` under:
   `<ModRoot>/Server/Tamework/Items/Spawners/`

See [Items](Items) and [Spawner Config (Assets)](Item-Config).

## Step 8: Naming items (optional)
1. Add the `TameworkNameNpc` interaction to your naming item.
2. Create a `TwNameItemConfig` under:
   `<ModRoot>/Server/Tamework/Items/Naming/`

See [Naming Items](Naming-Items).
After editing spawner or naming configs, run:
```
/tw reloadconfig
```

## Step 9: Add translations
Add translations to `Server/Languages/en-US/server.lang`:
```
npcRoles.YourMob.name=Your Mob Name
items.YourSpawner.name=Your Spawner Name
items.YourNameItem.name=Your Name Item Name
```

## Step 10: Hooks (optional)
If you need instruction-bridge behavior, use `TriggerNpcHook` + `TameworkHook`.
See [Hooks and Bridges](Hooks-and-Bridges).
