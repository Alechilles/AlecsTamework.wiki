# Needs System (`TwNeedsConfig`)

`TwNeedsConfig` defines hunger/thirst progression, passive refill behavior, and needs-driven happiness penalty shaping.

## Asset Location
`<ModRoot>/Server/Tamework/Needs/*.json`

## Resolution
Role-scoped via `RoleIds` + `Priority`.

## Main Sections
- `Values`
  - `HungerDefault/Min/Max`
  - `ThirstDefault/Min/Max`
- `Decay`
  - `HungerPerMinute`
  - `ThirstPerMinute`
- `HappinessImpact`
  - `HungerPenaltyAtMin`
  - `ThirstPenaltyAtMin`
  - `PenaltyCurvePower`
- `PassiveRefill`
  - sweep interval
  - nearby container feed settings
  - nearby water drink settings
  - search radius + vertical scan radius controls
- `ManualRefill`
  - interaction-driven gains
  - optional water-bucket item ids
- `Timing`
  - `Basis` (`REAL_TIME` or `WORLD_TIME_SCALED`)

## Runtime Component
- `TameworkNeedsComponent` stores hunger/thirst state and sweep/update timestamps.

## Needs Seek Behavior
Core assets:
- `Component_Tamework_Instruction_Needs_Seek_Resource_Sensor`
- `Component_Tamework_Instruction_Needs_Seek_Resource`
- `TameworkNeedsResourceConsume` action

These allow low-needs NPCs to seek eligible water/container resources and consume/refill through Tamework logic.

## Debugging
- `/tw getneeds`
- `/tw setneeds <hunger> <thirst>`
- `/tw setneeds <hunger> <thirst> aoe <radius>`
- `/tw sethunger <value>`
- `/tw setthirst <value>`

## Related Pages
- [Happiness System](Happiness-System)
- [Actions and Sensors](Actions-and-Sensors)
- [Components](Components)
