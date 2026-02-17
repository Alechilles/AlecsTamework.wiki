# Alec's Tamework! Wiki

Alec's Tamework! is a modular framework for tameable NPCs.

- Taming + ownership (persisted components)
- Optimized interactions via `TwInteractionConfig` + `TameworkInteract`
- Spawner capture/spawn via `TwSpawnerConfig` + `TameworkSpawn`
- Naming items via `TwNameItemConfig` + `TameworkNameNpc`
- NPC instruction bridges via `TriggerNpcHook` + `TameworkHook`

**Start Here (Recommended Flow)**
1. [Quick-Start](Quick-Start)
2. [Templates](Templates)
3. [Components](Components)
4. [Actions and Sensors](Actions-and-Sensors)
5. Choose an interaction path:
   - [Interactions (Optimized System)](Interactions-Optimized)
   - [Interactions (Vanilla Flow)](Interactions-Vanilla)
6. [Items](Items)
7. [Naming Items](Naming-Items)
8. [Hooks and Bridges](Hooks-and-Bridges)
9. [Troubleshooting](Troubleshooting)

**Core Pages**
- [Quick-Start](Quick-Start)
- [Templates](Templates)
- [Actions and Sensors](Actions-and-Sensors)
- [Components](Components)
- [Interactions (Optimized System)](Interactions-Optimized)
- [Interactions (Vanilla Flow)](Interactions-Vanilla)
- [Items](Items)
- [Spawner Config (Assets)](Item-Config)
- [Naming Items](Naming-Items)
- [Hooks and Bridges](Hooks-and-Bridges)
- [Troubleshooting](Troubleshooting)

**Commands**
- `/tw getowner` prints the owner name + UUID (when available).
- `/tw setowner` sets the owner name + UUID to the current player.
- `/tw setowner <UUID>` sets the owner UUID to the specified UUID.
- `/tw gettamed` prints the current tamed status for the targeted NPC.
- `/tw getalarm [AlarmName] [NpcUuid]` prints alarm status + remaining time (uses target NPC if no UUID provided). Defaults to `TwGlobalConfig.HarvestAlarmName` (default `Harvest_Ready`) when no alarm name is supplied.
- `/tw settamed` toggles the tamed flag on the targeted NPC.
- `/tw reloadconfig` reloads spawner + naming item config assets from disk.
- `/tw debughook [on|off]` toggles hook debug logging (or explicitly enables/disables it).

**Global Config**
Global defaults live in `TwGlobalConfig` assets:
`<ModRoot>/Server/Tamework/Global/*.json`

Controls:
- BlockOwnerDamage (default true)
- BlockAllPlayerDamageIfOwned (default false)
- InvulnerableIfOwned (default false)
- InteractionConfigParam (default InteractionConfigId)
- LovedItemsParam (default LovedItems)
- IsHarvestableParam (default IsHarvestable)
- IsMountableParam (default IsMountable)
- HarvestContextParam (default HarvestInteractionContext)
- HarvestAlarmName (default Harvest_Ready)
- InteractionCooldownAlarmPrefix (default TameworkInteract_Cooldown)

Missing or blank fields will log a warning on startup.

Selection: the enabled TwGlobalConfig asset with the highest `Priority` wins. If priorities tie, the lowest asset id (case-insensitive) is selected.

**Examples Included**
- Template_Tamework_Example + Mob_Tamework_Example (interaction system)
- Template_Tamework_Example_Simple + Mob_Tamework_Example_Simple (interaction system)
- Template_Tamework_Example_Vanilla + Mob_Tamework_Example_Vanilla (vanilla interaction flow)
- Template_Tamework_Example_Simple_Vanilla + Mob_Tamework_Example_Simple_Vanilla (vanilla interaction flow)
- Template_Tamework_Example_Hytalor + Mob_Tamework_Example_Hytalor (Hytalor patch example)
- Template_Tamework_Interact_Test + Mob_Tamework_Interact_Test
- Spawner_Tamework_Example (TwSpawnerConfig)
- NameItem_Tamework_Example + Tamework_Nametag_Example (naming item example)

The vanilla interaction flow is fully supported and is a great choice when you want more granular control over instruction chains. The optimized interaction system is optional.
