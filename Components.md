# Components

Tamework includes both **NPC instruction components** (JSON) and **ECS components** (plugin) that persist through reloads.

## ECS Components (persisted)
These are registered by the plugin and saved on NPCs.

### TameworkOwnerComponent
- Stores owner UUID + owner name.
- Used by owner/stranger sensors and capture gating.

### TameworkTamedComponent
- Stores a boolean tamed flag (defaults to false).
- Set via the **TameworkSetTamed** action.
- Checked by **TameworkIsTamed** sensor.

---

## JSON Instruction Components

### Component_Tamework_Instruction_Follow_Advanced
**Purpose:** Advanced follow behavior that maintains line-of-sight and strafes around the player.

**Required wiring:**
- Use inside `State: Idle`.
- Must pass `MasterTargetSlot` (target slot that stores the owner).

**Key parameters:**
- `MasterTargetSlot`
- `FollowDefaultSpotRange`, `FollowLockOnRange`
- `FollowSeekSlowDownDistance`, `FollowSeekStopDistance`, `FollowSeekRelativeSpeed`
- `FollowMaintainDistanceRange`, `FollowStrafingDurationRange`, `FollowStrafingFrequencyRange`
- `FollowMoveThreshold`, `FollowRelativeForwardsSpeed`, `FollowRelativeBackwardsSpeed`
- `FollowMaintainTimeoutRange`
- `FollowSpinPreDelayRange`, `FollowSpinAnimation`, `FollowSpinIdleDurationRange`

### Component_Tamework_Instruction_Follow_Simple_TP
**Purpose:** Simple follow + teleport when too far (no line-of-sight/strafe logic).

**Required wiring:**
- Use inside `State: Follow`.
- Pass `MasterTargetSlot` (target slot that stores the owner).

**Key parameters:**
- `MasterTargetSlot`
- `FollowLockOnRange`
- `FollowSeekSlowDownDistance`, `FollowSeekStopDistance`, `FollowSeekRelativeSpeed`

### Component_Tamework_Instruction_Follow_Simple
**Purpose:** Basic follow behavior without line-of-sight or strafing.

**Required wiring:**
- Use inside `State: Follow`.
- Pass `MasterTargetSlot`.

**Key parameters:**
- `MasterTargetSlot`
- `FollowSeekSlowDownDistance`, `FollowSeekStopDistance`, `FollowSeekRelativeSpeed`


### Component_Tamework_Instruction_Hold
**Purpose:** Hold/stay behavior with optional idle flavor animations and naps.

**Required wiring:**
- Use inside `State: Hold`.
- Pass `_ExportStates` (at least `Sleep`) so the component can push to sleep.

**Key parameters:**
- `DayFlavorAnimation`, `DayFlavorAnimationAfter`, `DayFlavorAnimationLength`
- `NightFlavorAnimation`, `NightFlavorAnimationAfter`, `NightFlavorAnimationLength`
- `DayTimePeriod`, `DayTimeNapWeight`, `AlwaysSleepAtNight`
- `HearingRange`, `CanHear`, `ReactToNPCs`, `Attitudes`

### Component_Tamework_Instruction_Defend
**Purpose:** Combat logic for defending the owner when in `Defend` state.

**Required wiring:**
- Use inside `State: Defend`.
- Pass view/hearing/alert ranges and `Attack` + `AttackDistance`.

**Key parameters:**
- `HardLeashDistance`, `AlertedRange`, `ViewRange`, `ViewSector`, `HearingRange`, `AbsoluteDetectionRange`
- `Attack`, `AttackDistance`, `AttackPauseRange`, `CombatAttackPreDelay`, `CombatAttackPostDelay`
- `CombatBackOffAfterAttack`, `CombatBackOffDistanceRange`, `CombatBackOffDurationRange`
- `CombatBehaviorDistance`, `CombatMovingRelativeSpeed`
- `CombatStrafeWeight`, `CombatDirectWeight`, `CombatAlwaysMovingWeight`, `CombatRelativeTurnSpeed`
- `ChaseRelativeSpeed`, `AdditionalCombatBehaviorMacroElement`

### Component_Tamework_Instruction_Intelligent_Chase
**Purpose:** Smart chase behavior used by Defend during combat.

**Key parameters:**
- `ViewRange`, `HearingRange`, `RelativeSpeed`, `StopDistance`, `SlowDownDistance`, `AvoidGroup`

### Component_Tamework_Instruction_Sleep
**Purpose:** Sleep state logic including naps and wakeups.

**Required wiring:**
- Use inside `State: Sleep`.
- Pass `_ExportStates` for `OnDamage...`, `OnProximity`, `OnWakeUp`.

**Key parameters:**
- `DayTimePeriod`, `DayTimeNapWeight`, `DayTimeNapTimeRange`
- `HearingRange`, `Attitudes`, `FlockArray`

### Component_Tamework_Instruction_Sleep_Nap
**Purpose:** Internal nap timing used by `Sleep`.

You typically do not call this directly; it is used by `Component_Tamework_Instruction_Sleep`.



