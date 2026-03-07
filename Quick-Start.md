# Quick-Start (2.2.0)

This guide gets a new NPC integrated with Tamework quickly.

## 1) Add dependency
In your mod `manifest.json`:

```json
"Dependencies": {
  "Alechilles:Alec's Tamework!": "2.2.0"
},
"IncludesAssetPack": true
```

## 2) Choose interaction path
- Recommended: optimized interactions (`TameworkInteract` + `TwInteractionConfig`).
- Alternative: manual/vanilla instruction chains.

## 3) Copy a template and role
Start from one of the included examples:
- `Template_Tamework_Example`
- `Template_Tamework_Example_Simple`
- `_Vanilla` variants if you want manual interaction flow

Create/copy a role and point it to your template.

## 4) Add interaction config (optimized path)
Create `Server/Tamework/Interactions/<YourConfigId>.json`.
Minimal example:

```json
{
  "RoleIds": ["YourRoleId"],
  "Interactions": [
    { "Type": "Tame" },
    { "Type": "ModeCycle" }
  ]
}
```

## 5) Wire interaction instruction in template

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
  "Actions": [
    { "Type": "TameworkInteractPrompt" }
  ]
}
```

## 6) Add optional item systems
- Spawner: add `TameworkSpawn` and create `TwSpawnerConfig`.
- Naming: add `TameworkNameNpc` and create `TwNameItemConfig`.
- Commands: add `TameworkCommand` and create `TwCommandItemConfig`.

Command tool interaction wiring:

```json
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
```

## 7) Add progression configs (optional but recommended)
If you want full progression behavior, add role-matching assets under:
- `Server/Tamework/Happiness/`
- `Server/Tamework/Needs/`
- `Server/Tamework/Breeding/`
- `Server/Tamework/Traits/`

## 8) Add translations
Add item/role/prompt keys in `Server/Languages/en-US/server.lang`.

## 9) Reload item feature configs (when needed)
After editing item feature config assets:

```text
/tw reloadconfig
```

This reloads:
- `TwSpawnerConfig`
- `TwNameItemConfig`
- `TwCommandItemConfig`

## 10) Debug quickly
Useful commands while integrating:
- `/tw getowner`
- `/tw gettamed`
- `/tw gethappiness`
- `/tw getneeds`
- `/tw gettraits`
- `/tw getlifestage`
- `/tw getalarm`
