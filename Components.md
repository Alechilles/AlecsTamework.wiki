Tamework is built from a few reusable NPC instruction components. Your template wires these into states.

## Component_Tamework_Instruction_IdleFollow
**Purpose:** Follow/idle behavior while tamed and in `Idle` state.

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

## Component_Tamework_Instruction_Hold
**Purpose:** Hold/stay behavior with optional idle flavor animations and naps.

**Required wiring:**
- Use inside `State: Hold`.
- Pass `_ExportStates` (at least `Sleep`) so the component can push to sleep.

**Key parameters:**
- `DayFlavorAnimation`, `DayFlavorAnimationAfter`, `DayFlavorAnimationLength`
- `NightFlavorAnimation`, `NightFlavorAnimationAfter`, `NightFlavorAnimationLength`
- `DayTimePeriod`, `DayTimeNapWeight`, `AlwaysSleepAtNight`
- `HearingRange`, `CanHear`, `ReactToNPCs`, `Attitudes`

## Component_Tamework_Instruction_Defend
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

## Component_Tamework_Instruction_Intelligent_Chase
**Purpose:** Smart chase behavior used by Defend during combat.

**Key parameters:**
- `ViewRange`, `HearingRange`, `RelativeSpeed`, `StopDistance`, `SlowDownDistance`, `AvoidGroup`

## Component_Tamework_Instruction_Sleep
**Purpose:** Sleep state logic including naps and wakeups.

**Required wiring:**
- Use inside `State: Sleep`.
- Pass `_ExportStates` for `OnDamage...`, `OnProximity`, `OnWakeUp`.

**Key parameters:**
- `DayTimePeriod`, `DayTimeNapWeight`, `DayTimeNapTimeRange`
- `HearingRange`, `Attitudes`, `FlockArray`

## Component_Tamework_Instruction_Sleep_Nap
**Purpose:** Internal nap timing used by `Sleep`.

You typically do not call this directly; it is used by `Component_Tamework_Instruction_Sleep`.
