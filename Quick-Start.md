# Quick-Start (2.4.2)

This guide gets a new NPC integrated with Tamework quickly.

## 1) Add dependency
In your mod `manifest.json`:

```json
"Dependencies": {
  "Alechilles:Alec's Tamework!": "2.4.2"
},
"IncludesAssetPack": true
```

## 2) Choose interaction path
- Recommended: optimized interactions (`TameworkInteract` + `TwInteractionConfig`).
- Alternative: manual vanilla instruction chains.

## 3) Copy template and role
Start from included examples:
- `Template_Tamework_Example`
- `Template_Tamework_Example_Simple`
- `_Vanilla` variants if you want manual interaction flow

Create/copy a role and point it to your template.

## 4) Add optimized interaction config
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

## 5) Wire interaction action in template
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

## 6) Optional item systems
- Spawner: add `TameworkSpawn` and `TwSpawnerConfig`.
- Naming: add `TameworkNameNpc` and `TwNameItemConfig`.
- Command tool: add `TameworkCommand` and `TwCommandItemConfig`.

Command tool wiring:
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

## 7) Optional progression systems
For full companion progression, add role-matching assets:
- `Server/Tamework/Happiness/`
- `Server/Tamework/Needs/`
- `Server/Tamework/Breeding/`
- `Server/Tamework/Traits/`

## 8) Optional role policy + coop overlays
- `Server/Tamework/Companion/` (`TwCompanionConfig`) for role-scoped ownership and command behavior policy.
- `Server/Tamework/Farming/Coops/` (`TwCoopConfig`) for coop intake policy overlays.

## 9) Optional tranquilizer asset sets
Enable desired gates under `TwGlobalConfig.AssetSets`:
- `TranquilizerShortbow`
- `TranquilizerArrow`
- `TranquilizerPotion`

## 10) Add translations
Add prompt/item/role keys in `Server/Languages/en-US/server.lang`.

## 11) Reload item-feature configs when needed
After editing spawner/naming/command item configs:

```text
/tw reloadconfig
```

Reload scope:
- `TwSpawnerConfig`
- `TwNameItemConfig`
- `TwCommandItemConfig`

## 12) Fast debug checklist
- `/tw getowner`
- `/tw gettamed`
- `/tw gethappiness`
- `/tw getneeds`
- `/tw gettraits`
- `/tw getlifestage`
- `/tw getalarm`
