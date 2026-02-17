# Components

Tamework includes both ECS components and JSON instruction components.

**ECS Components**
- `TameworkOwnerComponent`: stores owner UUID + owner name.
- `TameworkTamedComponent`: stores the tamed flag.
- `TameworkHookComponent`: stores the latest hook signal for NPC instruction bridges.
- `TameworkNpcNameComponent`: stores custom NPC name metadata (name, owner id, timestamp). Names are re-applied on load and preserved by spawner capture.

**JSON Instruction Components**
- `Component_Tamework_Instruction_Follow_Advanced`: advanced follow behavior with line-of-sight and strafing.
- `Component_Tamework_Instruction_Follow_Simple_TP`: simple follow + teleport when too far.
- `Component_Tamework_Instruction_Follow_Simple`: basic follow without LOS or strafing logic.
- `Component_Tamework_Instruction_Hold`: hold/stay behavior with optional idle flavor animations and naps.
- `Component_Tamework_Instruction_Defend`: combat logic for defending the owner.
- `Component_Tamework_Instruction_Intelligent_Chase`: smart chase used by Defend.
- `Component_Tamework_Instruction_Sleep`: sleep state logic.
- `Component_Tamework_Instruction_Sleep_Nap`: internal nap timing used by Sleep.
