# Traits System (`TwTraitConfig`)

`TwTraitConfig` defines trait selection, inheritance/mutation behavior, and effect-key mappings used by runtime systems.

## Asset Location
`<ModRoot>/Server/Tamework/Traits/*.json`

## Resolution
Role-scoped via `RoleIds` + `Priority`.

## Main Sections
- `Selection`
  - `MaxTraitsPerNpc`
  - `RollCountWeights` (`Count0..Count4`)
  - `AllowDuplicateTraits`
  - `UseSeededRandom`
- `Inheritance`
  - `AllowInheritance`
  - `InheritanceChance`
  - `MutationChance`
  - `PairAlignmentRangeInfluence`
  - `PreferParentTraits`
- `Traits[]`
  - identity/display fields
  - optional `IconPath`
  - `EffectKey`
  - selection/inheritance weights
  - natural and breeding bounds
  - default value

## Runtime Component
- `TameworkTraitsComponent` stores resolved trait config id, seed, and rolled trait values.

## Natural vs Breeding Ranges
- Natural spawn/non-inherited rolls use `NaturalMin`/`NaturalMax`.
- Inherited/mutated rolls use `BreedingMin`/`BreedingMax`.

## Example Effect Keys
- `HappinessGainMultiplier` (Disposition)
- `FertilityMultiplier`
- `MaxHealthMultiplier`
- `SizeMultiplier`
- `MoveSpeedMultiplier`
- `DamageTakenMultiplier`
- `DamageDealtMultiplier`
- `HarvestDoubleDropChanceMultiplier` (Bounty)

## UI Integration
Trait rings in linked companions panel can render icon textures from `Traits[].IconPath`.
If no icon path is provided, UI falls back to glyph behavior.

## Debugging
- `/tw gettraits`
- `/tw settraits <TraitId> <Value> [TraitId Value ...]`
- `/tw addtrait <TraitId> <Value>`

## Related Pages
- [Happiness System](Happiness-System)
- [Breeding and Life Stage](Breeding-and-Life-Stage)
