# Coop Integration (`TwCoopConfig`)

`TwCoopConfig` provides optional Tamework capture-policy overlays for coop intake.

## Asset Location
`<ModRoot>/Server/Tamework/Farming/Coops/*.json`

## Keying
Configs bind by coop id (`CoopId`, for example `Coop_Chicken`).

## Main Fields
- `Enabled`
- `Priority`
- `CoopId`
- `CapturePolicy`
  - `RequireTamed`
  - `OwnerRestricted`
  - `RequireOwner`
  - optional `ParticleSystem`
  - optional `SoundEvent`

## Runtime Behavior
- Tamework overlay logic runs when a matching `TwCoopConfig` is enabled.
- Vanilla coop admission (`tryPutResident`) remains the final gate for resident-capacity/species acceptance parity.
- This keeps vanilla coop limits/acceptance while adding optional Tamework policy checks/effects.

## Inheritance
`TwCoopConfig` supports parent fallback inheritance.

## Related Pages
- [Config Discovery and Inheritance](Config-Discovery-and-Inheritance)
- [Items](Items)
