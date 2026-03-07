# Components

Tamework includes ECS components and reusable JSON instruction components.

## ECS Components
- `TameworkOwnerComponent`
- `TameworkTamedComponent`
- `TameworkHookComponent`
- `TameworkNpcNameComponent`
- `TameworkCommandLinksComponent`
- `TameworkHappinessComponent`
- `TameworkNeedsComponent`
- `TameworkBreedingComponent`
- `TameworkTraitsComponent`
- `TameworkAttachmentsComponent`
- `TameworkLifeStageComponent`

## Instruction Components (JSON assets)
Core behavior components under `Server/NPC/Roles/_Core/Components` include:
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
- `Component_Tamework_Instruction_Needs_Seek_Resource`
- `Component_Tamework_Instruction_Needs_Seek_Resource_Sensor`
- `Component_Tamework_Instruction_SeekFood_PlayerFollow`

## Notes
- Follow and defend behavior can be swapped/composed through template params and macro references.
- Needs and breeding are split into sensor-driven entry components and action/consume components.
- Life stage, traits, and attachment components are persisted and used across capture/respawn and role/model transitions.

## Related Pages
- [Actions and Sensors](Actions-and-Sensors)
- [Templates](Templates)
- [Needs System](Needs-System)
- [Breeding and Life Stage](Breeding-and-Life-Stage)
- [Traits System](Traits-System)
