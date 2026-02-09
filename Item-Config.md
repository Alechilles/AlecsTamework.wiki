# Spawner Config (Assets)

Tamework spawner items are configured via **SpawnerConfig** assets (not Tamework_Items_Config.json).
Each asset describes capture/spawn rules, effects, and icon overrides for a single spawner item.

## Asset location
Place spawner configs in your mod at:
~~~
<ModRoot>/Server/Tamework/Items/Spawners/*.json
~~~

**Asset Id should match the empty spawner item ID.**
Example: an empty item Egg_Spawner_Cat_Empty should have a config with Id = Egg_Spawner_Cat_Empty.

## Minimal example
~~~json
{
  "Id": "Spawner_Tamework_Example",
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
~~~

## Allowed Roles
~~~json
"AllowedRoles": {
  "Mode": "AllowAll" | "Allowlist" | "Denylist",
  "Allowlist": ["RoleIdA", "RoleIdB"],
  "Denylist": ["RoleIdX"]
}
~~~
Notes:
- **Allowlist** (default): only roles in Allowlist are allowed.
- **AllowAll**: all roles allowed (use sparingly).
- **Denylist**: all roles allowed **except** those in Denylist.
- If Allowlist is selected and the list is empty, nothing can be captured/spawned.

## Capture settings
~~~json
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
~~~
Defaults (if omitted):
- ClearsOwner: **true**
- RequireTamed: **true**
- OwnerRestricted: **true**
- RequireOwner: **unset** (uses global default behavior)
- ParticleSystem / SoundEvent: **none**
- CooldownMs / MaxDistance: **0** (no extra cooldown/limit)

## Spawn settings
~~~json
"Spawn": {
  "AssignsOwner": true,
  "OwnerRestricted": true,
  "RequireOwner": true,
  "ParticleSystem": "Poof_Small",
  "SoundEvent": "SFX_Tamework_Poof",
  "CooldownMs": 0,
  "MaxDistance": 0.0
}
~~~
Defaults (if omitted):
- AssignsOwner: **true**
- OwnerRestricted: **true**
- RequireOwner: **unset** (uses global default behavior)
- ParticleSystem / SoundEvent: **none**
- CooldownMs / MaxDistance: **0**

## Icon overrides
### Default icon override
~~~json
"IconDefault": "Icons/ItemsGenerated/Egg_Spawner_Cat.png"
~~~

### Attachment-based overrides
~~~json
"IconOverrides": [
  {
    "Attachments": { "Coat": "Missy" },
    "Icon": "Icons/ItemsGenerated/Egg_Spawner_Cat_Missy.png"
  },
  {
    "Attachments": { "Coat": "Nyxie" },
    "Icon": "Icons/ItemsGenerated/Egg_Spawner_Cat_Nyxie.png"
  }
]
~~~

### Role-scoped overrides
~~~json
"IconOverridesByRole": {
  "Cat_Pet": [
    {
      "Attachments": { "Coat": "Missy" },
      "Icon": "Icons/ItemsGenerated/Egg_Spawner_Cat_Missy.png"
    }
  ],
  "Cat": [
    {
      "Attachments": { "Coat": "Nyxie" },
      "Icon": "Icons/ItemsGenerated/Egg_Spawner_Cat_Nyxie.png"
    }
  ]
}
~~~

## Spawner-only capture/spawn
If you use the **TameworkSpawn** interaction on the spawner item, capture/spawn can work without any
interaction instructions in the NPC role template. Capture gating is controlled entirely by the spawner
config asset (tamed/owner/allowed roles, effects, cooldowns, etc.).

## Reloading
After editing spawner configs, run:
~~~
/tw reloadconfig
~~~
This reloads spawner config assets from disk.
