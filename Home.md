# Alec's Tamework! Wiki

Alec's Tamework! is a modular framework for tameable NPCs.

- Taming + ownership (persisted components)
- Optimized interactions via `TwInteractionConfig` + `TameworkInteract`
- Spawner capture/spawn via `TwSpawnerConfig` + `TameworkSpawn`
- NPC instruction bridges via `TriggerNpcHook` + `TameworkHook`

**Getting Started**
- [Quick-Start](Quick-Start)
- [Interactions and Items](Interactions-and-Items)
- [Spawner Config (Assets)](Item-Config)
- [Actions and Sensors](Actions-and-Sensors)
- [Components](Components)
- [Templates](Templates)
- [Hooks and Bridges](Hooks-and-Bridges)
- [Troubleshooting](Troubleshooting)

**Commands**
- `/tw getowner` prints the owner name + UUID (when available).
- `/tw setowner` sets the owner name + UUID to the current player.
- `/tw setowner <UUID>` sets the owner UUID to the specified UUID.
- `/tw gettamed` prints the current tamed status for the targeted NPC.
- `/tw getalarm [AlarmName] [NpcUuid]` prints alarm status + remaining time (uses target NPC if no UUID provided). Defaults to `TwGlobalConfig.HarvestAlarmName` (default `Harvest_Ready`) when no alarm name is supplied.
- `/tw settamed` toggles the tamed flag on the targeted NPC.
- `/tw reloadconfig` reloads spawner config assets from disk.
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
- Template_Tamework_Example + Mob_Tamework_Example
- Template_Tamework_Example_Simple + Mob_Tamework_Example_Simple
- Template_Tamework_Example_Hytalor + Mob_Tamework_Example_Hytalor (Hytalor patch example)
- Template_Tamework_Interact_Test + Mob_Tamework_Interact_Test
- Spawner_Tamework_Example (TwSpawnerConfig)


