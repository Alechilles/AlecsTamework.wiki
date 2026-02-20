# Command Items

### Note: Command items are a beta feature. Changes to core systems are likely. Expect breaking changes if you implement this in your mod currently.

`TwCommandItemConfig` defines command-tool behavior for `TameworkCommand` items.

## Asset Location
```text
<ModRoot>/Server/Tamework/Items/Commands/*.json
```

## What It Handles
- Link/unlink NPCs per command tool.
- Command selection (cycle or radial menu).
- Command execution with per-step failure policies.
- Feedback (chat/HUD/sound/particles).
- Off-screen queueing for relocation-style commands.

## Item Interaction Wiring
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

Built-in `CommandId` overrides:
- `OpenSelectionMenu`
- `CycleSelection`

## Key Config Fields
- `ItemIds`
- `MembershipMode`
- `LinkEnabled`
- `LinkUseTogglesMembership`
- `RequireOwner`
- `RequireTamed`
- `AllowedRoles`
- `Radius`
- `MaxTargets`
- `CooldownSeconds`
- `RequireLineOfSight`
- `CommandList`

## Command Entries
Each command entry supports:
- `Id`, `DisplayName`, `Default`
- `Feedback`
- `ModeMapping`
- `Steps`

Step types:
- `SetState`
- `SetTarget`
- `ClearTarget`
- `ClearCombat`
- `MoveToPosition`
- `StoreHome`
- `TriggerHook`

## Radial Selection UI
Secondary use can open `TameworkCommandRadialMenu.ui`.
- Click a slice to set the selected command.
- Current implementation supports up to 8 visible command options.

## Move/Home/Recall
`MoveToPosition` and `StoreHome` enable:
- Move to ping location (`RaycastHit`)
- Set home (`StoreHome`)
- Return home (`MoveToPosition: StoredHome`)
- Recall flows (commonly via `ClearCombat` + owner reassignment)

For distant NPCs:
- Loaded NPCs use hybrid relocation behavior (path then teleport, or force relocate for recall).
- Unloaded linked NPCs queue relocation and retry with chunk preload requests.

## Global Tuning (TwGlobalConfig)
- `CommandReturnHomeTeleportDistance`
- `CommandReturnHomePathDistanceBeforeTeleport`
- `CommandReturnHomeTeleportDelayMs`
- `CommandRecallSafeSpawnDistance`
- `CommandRecallForceRelocateDistance`
- `CommandRelocationRetryIntervalMs`
- `CommandRelocationMaxWaitMs`
- `CommandRelocationMaxRetryAttempts`

## NPC-Side Movement Bridge
For command move/home behavior, include:
- `Component_Tamework_Instruction_Command_Move`

This bridge consumes command move hooks and drives seek movement.

## Reloading
After edits, run:

```text
/tw reloadconfig
```
