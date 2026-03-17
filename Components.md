# Components

Tamework includes persisted ECS components and reusable JSON instruction components.

## ECS components
- `TameworkOwnerComponent`
- `TameworkTamedComponent`
- `TameworkHookComponent`
- `TameworkNpcNameComponent`
- `TameworkMountedNameplateComponent`
- `TameworkCommandLinksComponent`
- `TameworkHappinessComponent`
- `TameworkNeedsComponent`
- `TameworkBreedingComponent`
- `TameworkTraitsComponent`
- `TameworkAttachmentsComponent`
- `TameworkLifeStageComponent`

## Instruction components (JSON assets)
Core assets under `Server/NPC/Roles/_Core/Components` include:
- `Component_Tamework_Instruction_Ambient_Idle`
- `Component_Tamework_Instruction_Wander`
- `Component_Tamework_Instruction_Hold`
- `Component_Tamework_Instruction_Sleep`
- `Component_Tamework_Instruction_Sleep_Nap`
- `Component_Tamework_Instruction_Follow_Simple`
- `Component_Tamework_Instruction_Follow_Simple_TP`
- `Component_Tamework_Instruction_Follow_Advanced`
- `Component_Tamework_Instruction_Defend`
- `Component_Tamework_Instruction_Intelligent_Chase`
- `Component_Tamework_Instruction_Command_Move`
- `Component_Tamework_Instruction_Breeding_Pair`
- `Component_Tamework_Instruction_Flock_Follow_Wander`
- `Component_Tamework_Instruction_Needs_Seek_Resource_Sensor`
- `Component_Tamework_Instruction_Needs_Seek_Resource`
- `Component_Tamework_Instruction_SeekFood_PlayerFollow`
- `Component_Tamework_Instruction_Aggressive`
- `Component_Tamework_Sensor_Defend_Attacked_MasterTarget`
- `Component_Tamework_Sensor_Defend_Hostile_To_MasterTarget`

## Notes
- Life-stage, traits, needs, breeding, and attachment state persist through capture/spawn and death/respawn restore flows.
- Mounted nameplate visibility handling is separated into `TameworkMountedNameplateComponent` for safe hide/restore transitions.

## Related pages
- [Actions and Sensors](Actions-and-Sensors)
- [Templates](Templates)
- [Needs System](Needs-System)
- [Breeding and Life Stage](Breeding-and-Life-Stage)
- [Traits System](Traits-System)
