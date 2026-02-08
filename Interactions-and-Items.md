# Interactions and Items

Tamework templates include an example interaction flow that supports:
- Picking up the NPC with an empty spawner item
- Feeding with one of several food items
- Toggling Hold / Follow / Defend
- Owner-only gating and non-owner warnings

## New interaction flow (recommended)
The updated templates use these plugin actions/sensors:
- `TameworkCaptureOwner`, `TameworkCaptureStranger`, `TameworkCaptureWild`
- `TameworkIsOwner`, `TameworkHasOwner`
- `TameworkDenyInteract`
- `TameworkDenyCaptureUntamed` (blocks capture until tamed; optional food list)
- `TameworkSetOwner` (set owner on tame)
- `TameworkSetTamed` + `TameworkIsTamed`

## Spawner items
Spawner items use the **TameworkSpawn** interaction when filled:

```json
"Interactions": {
  "Primary": {
    "Interactions": [
      {
        "Type": "TameworkSpawn",
        "SpawnerRoleId": "Mob_Tamework_Example",
        "EmptyItemId": "Spawner_Tamework_Example",
        "SpawnAssignsOwner": true,
        "AllowUncaptured": false
      }
    ]
  }
}
```

The spawn interaction uses metadata captured by the plugin (attachments, owner, etc.).
Captured NPC attachments are serialized and restored on spawn, so random variants keep their attachment setup.

## Spawner-only capture/spawn (no role interaction chain)
You can rely on the spawner item alone for capture and spawn without adding any capture logic to the NPC template.
Use the **TameworkSpawn** interaction on the spawner item; the plugin will:
- Capture when the item is empty and you click a valid NPC
- Spawn when the item is filled

Capture gating (tamed/owner/allowlist/denylist) is driven by `Tamework_Items_Config.json`.
Role templates can skip capture instructions entirely when using this flow.

### Capture/spawn effects (optional)
You can play a particle and/or sound at the NPC when **capture** or **spawn** succeeds.
Configure these per item in `Tamework_Items_Config.json` using:
- `SpawnerParticleSystem` (particle spawner asset ID)
- `SpawnerSoundEvent` (sound event ID)
If omitted or blank, nothing plays.

## Item parameters used by templates
Configured on the NPC variant:
- `SpawnerEmptyItemID` (array of item IDs)
- `FoodItemIDs` (array of acceptable foods)
- `InteractSoundHold`, `InteractSoundFollow`, `InteractSoundDefend`, `InteractSoundFeed`, `InteractSoundPickUp`

## Example items included
- `Server/Item/Items/EggSpawner/Spawner_Tamework_Example.json`

## Example interaction order
1) **Pick up** if player holds an empty spawner (when tamed)
2) **Deny capture** if player holds a spawner but the NPC is not tamed
3) **Feed** if player holds a food item (often sets owner + tamed)
4) **Toggle** hold/follow/defend

If you want a different order or logic, edit the `InteractionInstruction` block in your template.

## Mounting (optional)
For mountable NPCs, gate mounting behind tamed/owner state and a player movement filter.
Example (crouch to mount):
```json
{
  "Type": "And",
  "Sensors": [
    { "Type": "TameworkIsTamed" },
    { "Type": "TameworkIsOwner" },
    {
      "Type": "Target",
      "TargetSlot": { "Compute": "MasterTargetSlot" },
      "Filters": [
        { "Type": "MovementState", "State": "CROUCHING" }
      ]
    }
  ]
}
```

