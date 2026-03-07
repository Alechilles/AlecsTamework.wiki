# Breeding and Life Stage (`TwBreedingConfig`)

`TwBreedingConfig` controls breeding eligibility, pairing, cooldowns, inheritance behavior, and offspring lifecycle.

## Asset Location
`<ModRoot>/Server/Tamework/Breeding/*.json`

## Resolution
Role-scoped via `RoleIds` + `Priority`.

## Main Sections
- `Happiness`
  - `Threshold`
- `Eligibility`
  - `RequireTamed`
  - `RequireAdult`
  - `RequireNotInCombat`
  - `RequireNotSleeping`
- `Pairing`
  - `BreedRadius`
  - owner/role matching gates
  - nearby cap
- `Cooldowns`
  - `BaseCooldownSeconds`
  - delay randomization range
- `PassiveBreeding`
  - enable/sweep interval/timing basis
- `Timing`
  - cooldown/lifecycle timestamp basis
- `Inheritance`
  - owner/tamed/attachment/trait inheritance toggles
  - attachment inheritance weighting/mutation
- `OffspringLifecycle`
  - growth duration and scale defaults
  - optional family mapping for explicit adult->baby role pairs

## Runtime Components
- `TameworkBreedingComponent`
- `TameworkLifeStageComponent`
- `TameworkAttachmentsComponent` (for inherited appearance persistence)

## Breeding Flow (high level)
1. NPC becomes breeding-ready through happiness/fertility eligibility.
2. Partner matching occurs within configured pairing radius/gates.
3. Parent pair movement runs (role component or fallback movement).
4. Hearts play.
5. Offspring spawns after delay.
6. Parent/offspring cooldown and lifecycle state initialize.

## Timing Notes
- Config durations are authored in seconds.
- Runtime stores/computes as timestamps using selected timing basis.
- World-time timestamps can be negative and still valid.

## Debugging
- `/tw gethappiness` (includes breeding readiness/cooldown context)
- `/tw setbreedingready [true|false|toggle]`
- `/tw getlifestage`

## Related Pages
- [Happiness System](Happiness-System)
- [Traits System](Traits-System)
- [Components](Components)
