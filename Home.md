# Alec's Tamework! Wiki

Alec's Tamework! is a modular framework for tameable NPCs.

- Taming + ownership (persisted components)
- Optimized interactions via `TwInteractionConfig` + `TameworkInteract`
- Spawner capture/spawn via `TwSpawnerConfig` + `TameworkSpawn`
- Naming items via `TwNameItemConfig` + `TameworkNameNpc`
- Command tools via `TwCommandItemConfig` + `TameworkCommand`
  - Includes radial selection + linked companions side panel with per-NPC actions (`Recall`, `Set Home`, `Return Home`, `Unlink`, `Revive` when ready)
- Instruction bridge hooks via `TriggerNpcHook` + `TameworkHook`

## Start Here (Recommended Flow)
1. [Quick-Start](Quick-Start)
2. [Templates](Templates)
3. [Components](Components)
4. [Actions and Sensors](Actions-and-Sensors)
5. Choose an interaction path:
   - [Interactions (Optimized System)](Interactions-Optimized)
   - [Interactions (Vanilla Flow)](Interactions-Vanilla)
6. [Items](Items)
7. [Command Items](Command-Items)
8. [Naming Items](Naming-Items)
9. [Hooks and Bridges](Hooks-and-Bridges)
10. [Troubleshooting](Troubleshooting)

## Core Pages
- [Quick-Start](Quick-Start)
- [Templates](Templates)
- [Actions and Sensors](Actions-and-Sensors)
- [Components](Components)
- [Interactions (Optimized System)](Interactions-Optimized)
- [Interactions (Vanilla Flow)](Interactions-Vanilla)
- [Items](Items)
- [Command Items](Command-Items)
- [Spawner Config (Assets)](Item-Config)
- [Naming Items](Naming-Items)
- [Hooks and Bridges](Hooks-and-Bridges)
- [Troubleshooting](Troubleshooting)

## Commands
- `/tw getowner` prints owner name + UUID (when available).
- `/tw setowner` sets owner to the current player.
- `/tw setowner <UUID>` sets owner UUID explicitly.
- `/tw gettamed` prints current tamed status for the targeted NPC.
- `/tw settamed` toggles tamed status for the targeted NPC.
- `/tw getalarm [AlarmName] [NpcUuid]` prints alarm state + remaining time.
- `/tw reloadconfig` reloads spawner + naming + command item config assets from disk.
- `/tw debughook [on|off]` toggles hook debug logging.
- `/tw debugprompt [on|off]` toggles interaction prompt diagnostics.
- `/tw debugspawner [on|off]` toggles spawner raycast diagnostics.

## Global Config
Global defaults live in sectioned `TwGlobalConfig` assets:
`<ModRoot>/Server/Tamework/Global/*.json`

Controls include:
- Ownership damage filters (`BlockOwnerDamage`, `BlockAllPlayerDamageIfOwned`, `InvulnerableIfOwned`)
- Interaction param defaults (`InteractionConfigParam`, `LovedItemsParam`, `IsHarvestableParam`, `IsMountableParam`, `HarvestContextParam`)
- Alarm defaults (`HarvestAlarmName`, `InteractionCooldownAlarmPrefix`)
- Command/runtime tuning (`Command` section):
  - `ReturnHomeTeleportDistance`
  - `ReturnHomePathDistanceBeforeTeleport`
  - `ReturnHomeTeleportDelayMs`
  - `RecallSafeSpawnDistance`
  - `RecallForceRelocateDistance`
  - `RelocationRetryIntervalMs`
  - `RelocationMaxWaitMs`
  - `RelocationMaxRetryAttempts`
  - `DeadRespawnEnabled`
  - `DeadRespawnCooldownMs`
  - `DeadRespawnFollowRetryDelayMs`
  - `DeadRespawnDistanceClose`
  - `DeadRespawnDistanceNear`
  - `DeadRespawnDistanceMid`
  - `DeadRespawnDistanceFar`
  - `PlacementMinRelativeY`
  - `PlacementMaxRelativeY`
  - `LinkedPanelRequireUnlinkConfirm`

Selection rule: highest enabled `Priority` wins (tie-break: lowest asset id, case-insensitive).

## Runtime Architecture (Contributor Snapshot)
- Runtime flow is organized as orchestrators plus focused services to avoid god classes.
- Main orchestrators:
  - `SpawnerFeatureHandler` (with `Spawner*Service` collaborators)
  - `NamingFeatureHandler` (with `Naming*Service` collaborators)
  - `CommandItemFeatureHandler` (with `Command*Service` collaborators)
- Command relocation is handled by `CommandNpcRelocationService` plus `CommandNpcRelocationOnLoadSystem`.
- Command UI composition is handled by `TameworkCommandSelectionPage` with helper services under `ui/`.

## Examples Included
- Template/Mob example pairs for optimized and vanilla interaction flows.
- Hytalor patch example assets.
- Spawner example assets (`TwSpawnerConfig` + item).
- Naming example assets (`TwNameItemConfig` + item).
- Command example assets:
  - `Server/Tamework/Items/Commands/CommandItem_Tamework_Example.json`
  - `Server/Item/Items/Commands/Tamework_Command_Whistle_Example.json`
