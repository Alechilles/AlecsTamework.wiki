# Spawner Config (Assets)

Tamework spawner items are configured via `TwSpawnerConfig` assets.
Each asset describes capture/spawn rules, effects, and icon overrides for a single spawner item.

**Asset Location**
Place spawner configs in your mod at:
```
<ModRoot>/Server/Tamework/Items/Spawners/*.json
```

The config id is the filename, but `EmptyItemId` determines which empty spawner item uses this config.

**Runtime Architecture (Contributor View)**
- Orchestrator: `SpawnerFeatureHandler`
- Policy + validation: `SpawnerCapturePolicyService`, `SpawnerRolePolicyService`, `SpawnerOwnershipPolicyService`
- Metadata + identity/state: `SpawnerCaptureMetadataService`, `SpawnerNpcIdentityService`, `SpawnerNpcStateService`, `SpawnerItemStackMetadataService`
- Placement/effects/inventory: `SpawnerSpawnPositionService`, `SpawnerEffectService`, `SpawnerPlayerInventoryService`
- Capture finalization and linked-companion sync: `SpawnerCaptureFinalizerService`, `SpawnerLinkedNpcSyncService`

Spawner behavior changes should be implemented in these focused services rather than adding branching logic to a single class.

**Minimal Example**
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

**Allowed Roles**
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

**Capture Settings**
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

**Spawn Settings**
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

Captured Tamework NPC names are stored on the spawner item and restored on spawn.

**Icon Overrides**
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

**Spawner-only Capture/Spawn**
If you use the `TameworkSpawn` interaction on the spawner item, capture/spawn can work without any
interaction instructions in the NPC role template. Capture gating is controlled by the spawner
config asset (tamed/owner/allowed roles, effects, cooldowns, etc.).

**Reloading**
After editing spawner, naming, or command item configs, run:
```
/tw reloadconfig
```
This reloads spawner + naming + command item config assets from disk.

**Related Pages**
- [Items](Items)
- [Naming Items](Naming-Items)
- [Command Items](Command-Items)

