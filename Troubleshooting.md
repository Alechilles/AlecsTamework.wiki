# Troubleshooting

## Item config not loading
Make sure you created:
```
<ModRoot>/Server/Tamework/Tamework_Items_Config.json
```

Local per-world overrides (singleplayer/local):
```
<UserData>/Saves/<World>/mods/<ModName>/Tamework_Items_Config.json
```
- `<ModName>` comes from the mod's **manifest.json Name**.
- The local file is auto-created **empty**; leave it empty to inherit defaults.

Common issues:
- If you edit configs while the server is running, run `/tw reloadconfig` to re-read them.
- Wrong filename or folder casing
- JSON syntax errors

## Capture actions do nothing
- Ensure the empty spawner item is listed in `SpawnerEmptyItemID` on the NPC variant.
- Ensure the item is in your `Tamework_Items_Config.json` with `Spawner: true`.
- Verify `SpawnerFilledItemId` is set so the plugin can swap the item state.

## NPC builder error: Parameters section invalid
You cannot put comments or non-parameter objects inside `Parameters`. Only parameter objects are allowed.

## Parameter ... not computable (yet)
Some root fields do not allow `Compute`:
- `ApplySeparation` and `Separation*` values
Set these as literal values on the template root, not as parameters.

## Item does not exist
Make sure your mod has:
- `"IncludesAssetPack": true` in `manifest.json`
- Correct item IDs in your NPC `Modify` block

## NPC slides instead of walking
Usually a motion controller issue or a looping status animation:
- Ensure `MotionControllerList` includes Gravity/Jump/etc (see Example template)
- Clear Status animations when leaving Hold/Sleep if needed

## NPC attacks player in Defend
Check attitudes:
- Set `DefaultPlayerAttitude` to `Neutral` or `Friendly`
- Ensure your AttitudeGroup is configured appropriately

## Icon override not applying 
Confirm `SpawnerIconDefault` exists and `SpawnerIconOverrides` attachment keys match the captured attachment map exactly.

## Server override not found 
Ensure override files are in `<ServerRoot>/Tamework/...` and mod-level files are in `<ModRoot>/Server/Tamework/...`