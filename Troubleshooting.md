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

## Components failing due to missing state
Components with local states require `DefaultState` and proper wiring in the template.
If you see errors about missing states, verify the `State` and `DefaultSubState` settings.
