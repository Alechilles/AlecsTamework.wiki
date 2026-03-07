# Happiness System (`TwHappinessConfig`)

`TwHappinessConfig` defines shared per-NPC happiness behavior used by progression and breeding eligibility.

## Asset Location
`<ModRoot>/Server/Tamework/Happiness/*.json`

## Resolution
Role-scoped via `RoleIds` + `Priority`.

## Main Sections
- `Values`
  - `CurrentDefault`, `Min`, `Max`
- `Equilibrium`
  - `BaseSetpoint`
  - `ConvergencePerMinute`
- `Impulses`
  - `GainOnFeed`, `GainOnPet`, `LoseOnDamage`
- `Modifiers`
  - `Hunger` bands
  - `Thirst` bands
  - `Population` bands (with radius)
  - `OwnerNearbyOffset`

## Runtime Component
- `TameworkHappinessComponent` stores config id, current value, and update timing.

## Trait Interaction
Disposition (`HappinessGainMultiplier`) affects happiness deltas:
- Positive deltas are scaled directly.
- Negative deltas are inversely scaled so higher disposition softens detractors, lower disposition amplifies them.

This applies to both direct gains/losses and equilibrium modifier contributions.

## Debugging
- `/tw gethappiness`
- `/tw sethappiness <value>`

## Related Pages
- [Needs System](Needs-System)
- [Breeding and Life Stage](Breeding-and-Life-Stage)
- [Traits System](Traits-System)
