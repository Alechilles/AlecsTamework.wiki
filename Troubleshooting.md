# Troubleshooting

## Spawner config asset not loading
Make sure you created a SpawnerConfig asset at:
~~~
<ModRoot>/Server/Tamework/Items/Spawners/<YourSpawnerId>.json
~~~

Common issues:
- Asset Id does not match the **empty spawner item ID**
- Wrong filename or folder casing
- JSON syntax errors
- After editing assets, run /tw reloadconfig

## Capture actions do nothing
- Ensure the empty spawner item is listed in SpawnerEmptyItemID on the NPC variant.
- Ensure there is a SpawnerConfig asset whose Id matches the empty spawner item.
- Confirm AllowedRoles permits the NPC role.
- Check Capture.RequireTamed and owner restrictions.

## Spawn does nothing
- The spawner item must be in its **filled** state (captured metadata present).
- FilledItemId must point to the filled state item.
- Check Spawn.OwnerRestricted / Spawn.RequireOwner if you are testing with a non-owner.

## NPC builder error: Parameters section invalid
You cannot put comments or non-parameter objects inside Parameters. Only parameter objects are allowed.

## Parameter ... not computable (yet)
Some root fields do not allow Compute:
- ApplySeparation and Separation* values
Set these as literal values on the template root, not as parameters.

## Item does not exist
Make sure your mod has:
- "IncludesAssetPack": true in manifest.json
- Correct item IDs in your NPC Modify block

## NPC slides instead of walking
Usually a motion controller issue or a looping status animation:
- Ensure MotionControllerList includes Gravity/Jump/etc (see Example template)
- Clear Status animations when leaving Hold/Sleep if needed

## NPC attacks player in Defend
Check attitudes:
- Set DefaultPlayerAttitude to Neutral or Friendly
- Ensure your AttitudeGroup is configured appropriately

## Icon override not applying
Confirm IconDefault exists and IconOverrides attachment keys match the captured attachment map exactly.
For role-scoped overrides, confirm IconOverridesByRole uses the correct role ID key.
