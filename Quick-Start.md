# Quick-Start

This guide walks from zero to full Tamework integration. If you only need interactions, you can stop after Step 6.

## Step 1: Install dependency
Add the dependency in your mod `manifest.json`:

```json
"Dependencies": {
  "Alechilles:Alec's Tamework!": "2.1.2"
},
"IncludesAssetPack": true
```

Tamework ships as a jar with embedded assets and enforces early asset-pack ordering at runtime.

## Step 2: Choose interaction path
- **Optimized**: `TameworkInteract` + `TwInteractionConfig` (recommended).
- **Vanilla**: manual instruction chains for full control.

You can mix paths across different NPCs.

## Step 3: Copy a template
Pick one:
- Optimized: `Template_Tamework_Example_Simple` or `Template_Tamework_Example`
- Vanilla: `Template_Tamework_Example_Simple_Vanilla` or `Template_Tamework_Example_Vanilla`
- Testbed: `Template_Tamework_Interact_Test`

## Step 4: Create a role
Copy a role and point it to your template:
- `Mob_Tamework_Example_Simple`
- `Mob_Tamework_Example`
- `Mob_Tamework_Example_Simple_Vanilla`
- `Mob_Tamework_Example_Vanilla`

Update visuals, display name, and role params.

## Step 5: (Optimized only) Create TwInteractionConfig
Create an asset in:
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

## Step 6: Wire interaction instruction
Optimized flow typically includes:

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

Optional prompt updater:

```json
{
  "Continue": true,
  "Sensor": { "Type": "Any" },
  "Actions": [ { "Type": "TameworkInteractPrompt" } ]
}
```

## Step 7: Spawner items (optional)
1. Add `TameworkSpawn` to your spawner item interactions.
2. Create a `TwSpawnerConfig` under:
   `<ModRoot>/Server/Tamework/Items/Spawners/`

## Step 8: Naming items (optional)
1. Add `TameworkNameNpc` to your naming item interactions.
2. Create a `TwNameItemConfig` under:
   `<ModRoot>/Server/Tamework/Items/Naming/`

## Step 9: Command items (optional)
1. Add `TameworkCommand` to your command item interactions.
2. Create a `TwCommandItemConfig` under:
   `<ModRoot>/Server/Tamework/Items/Commands/`
3. Optional: bind secondary use to command-wheel selection with `CommandId: OpenSelectionMenu`.
4. Linked companions side panel supports per-NPC `Recall`, `Set Home`, `Return Home`, `Unlink`, and `Revive` (when enabled and ready) while the radial menu is open.

Minimal interaction wiring:

```json
"Interactions": {
  "Primary": {
    "Interactions": [ { "Type": "TameworkCommand" } ]
  },
  "Secondary": {
    "Interactions": [ { "Type": "TameworkCommand", "CommandId": "OpenSelectionMenu" } ]
  }
}
```

## Step 10: Reload item configs
After editing spawner, naming, or command item assets, run:

```text
/tw reloadconfig
```

## Step 11: Add translations
Add translations in `Server/Languages/en-US/server.lang`:

```text
npcRoles.YourMob.name=Your Mob Name
items.YourSpawner.name=Your Spawner Name
items.YourNameItem.name=Your Name Item Name
items.YourCommandItem.name=Your Command Item Name
```

