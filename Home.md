# Alec's Tamework! Wiki (2.4.4)

Alec's Tamework! is a modular companion framework for Hytale focused on asset-driven behavior and reusable NPC systems.

## 2.4.x highlights
- Interaction requirements now include `NpcHealthPercent` comparisons.
- New sensor `TameworkEffectActive` with optional `MinRemainingSeconds`.
- Tranquilizer asset set support (`TwGlobalConfig.AssetSets`) plus recipe visibility reconciliation.
- Command tools support `MaxActive` linked recipients.
- Linked panel UX added mode/sort/filter controls, active/inactive rows, group assignment, and group manager flows.
- Role-scoped companion policy (`TwCompanionConfig`) is now the preferred home for ownership/command behavior tuning.
- HStats integration for anonymous usage metrics with server-owner opt-out (`hstats-server-uuid.txt`).
- Linked panel now supports strict lost-companion recovery (`LOST` status + stale-original suppression mapping) and nearby-only `Release`/`Cull` actions.
- Command travel policy is role-scoped under `TwCompanionConfig.Command.Travel` (`CrossWorldRecallEnabled`, `OnTransferFailure`, `FollowMasterOnWorldChange`, `FollowMasterOnWorldChangeStateFilter`).
- Feed trough support now includes staged water variants, bucket refill mappings, and needs hydration consumption from trough water charges.
- `/tw debugdespawn` now supports optional role filters (`RoleName`, `all`, `clear`) while default mode tracks all tamed companions.

## Start here
1. [Quick-Start](Quick-Start)
2. [Config Discovery and Inheritance](Config-Discovery-and-Inheritance)
3. [Interactions (Optimized System)](Interactions-Optimized)
4. [Interactions (Vanilla Flow)](Interactions-Vanilla)
5. [Templates](Templates)

## Progression systems
- [Happiness System](Happiness-System)
- [Needs System](Needs-System)
- [Breeding and Life Stage](Breeding-and-Life-Stage)
- [Traits System](Traits-System)
- [Coop Integration](Coop-Integration)

## Interaction and behavior surface
- [Actions and Sensors](Actions-and-Sensors)
- [Components](Components)
- [Hooks and Bridges](Hooks-and-Bridges)
- [NPC Template Patches](NPC-Template-Patches)
- [NPC Template Patch Operations](NPC-Template-Patch-Operations)
- [NPC Template Patch Macros](NPC-Template-Patch-Macros)
- [NPC Template Patch Workflow](NPC-Template-Patch-Workflow)
- [NPC Template Patch Troubleshooting](NPC-Template-Patch-Troubleshooting)

## Items and command UI
- [Items Overview](Items)
- [Spawner Config (TwSpawnerConfig)](Item-Config)
- [Spawner Icon Generation](Spawner-Icon-Generation)
- [Naming Items](Naming-Items)
- [Command Items](Command-Items)

## Commands and troubleshooting
- [Commands and Debugging](Commands-and-Debugging)
- [Troubleshooting](Troubleshooting)

## Asset families (at a glance)
- `Server/Tamework/Global/*.json` -> `TwGlobalConfig`
- `Server/Tamework/Companion/*.json` -> `TwCompanionConfig`
- `Server/Tamework/Interactions/*.json` -> `TwInteractionConfig`
- `Server/Tamework/Items/Spawners/*.json` -> `TwSpawnerConfig`
- `Server/Tamework/Items/Naming/*.json` -> `TwNameItemConfig`
- `Server/Tamework/Items/Commands/*.json` -> `TwCommandItemConfig`
- `Server/Tamework/Happiness/*.json` -> `TwHappinessConfig`
- `Server/Tamework/Needs/*.json` -> `TwNeedsConfig`
- `Server/Tamework/Breeding/*.json` -> `TwBreedingConfig`
- `Server/Tamework/Traits/*.json` -> `TwTraitConfig`
- `Server/Tamework/Farming/Coops/*.json` -> `TwCoopConfig`
- `Server/Tamework/Patches/**/*.json` -> optional NPC template patches

## Notes
- `/tw reloadconfig` reloads item-feature configs only (`TwSpawnerConfig`, `TwNameItemConfig`, `TwCommandItemConfig`).
- Interaction/progression/policy configs are asset-registry driven and refresh through normal loaded/removed asset events.
