# Actions and Sensors

This page lists the plugin-provided **actions** and **sensors** you can use in NPC templates.

## Actions

### TameworkCaptureOwner
Captures a tamed NPC if the interacting player is the owner. Requires an empty spawner item in hand.

### TameworkCaptureStranger
Attempts to capture a tamed NPC owned by someone else. The capture is blocked and a chat warning is sent.

### TameworkCaptureWild
Captures a wild NPC (no owner). Requires an empty spawner item in hand.

### TameworkSetOwner
Sets the NPC owner to the interacting player. Typically used on the tame/feeding interaction.

### TameworkDenyInteract
Sends a non-owner interaction warning in chat. Use this to block interaction feedback without capture.


### TameworkDenyCaptureUntamed
Blocks capture if the NPC is not tamed and shows a warning. Optional food list:
```json
{
  "Type": "TameworkDenyCaptureUntamed",
  "FoodItemIDs": { "Compute": "FoodItemIDs" }
}
```
If `FoodItemIDs` is omitted, the message is the default untamed warning.

### TameworkSetTamed
Sets the tamed flag on the NPC. Default is **false**.

Config options:
```json
{
  "Type": "TameworkSetTamed",
  "Value": true
}
```

---

## Sensors

### TameworkIsOwner
True when the interacting player is the owner.

### TameworkHasOwner
True when the NPC has an owner.

### TameworkIsTamed
True when the NPC's tamed flag is set.

---

## Commands
- `/tw getowner` prints the owner name + UUID (when available).
- `/tw setowner` sets the owner name + UUID to the current player
- `/tw setowner <UUID>` sets the owner UUID to the specified UUID.
- `/tw gettamed` prints the current tamed status for the targeted NPC.
- `/tw settamed` toggles the tamed flag on the targeted NPC.
