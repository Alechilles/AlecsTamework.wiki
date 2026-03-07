# Commands and Debugging

## /tw Commands
- `/tw getowner`
- `/tw setowner`
- `/tw gettamed`
- `/tw settamed`
- `/tw getalarm [AlarmName] [NpcUuid]`
- `/tw reloadconfig`
- `/tw gethappiness`
- `/tw sethappiness <value>`
- `/tw getneeds`
- `/tw setneeds <hunger> <thirst> [aoe <radius>]`
- `/tw sethunger <value>`
- `/tw setthirst <value>`
- `/tw setbreedingready [true|false|toggle]`
- `/tw gettraits`
- `/tw settraits <TraitId> <Value> [TraitId Value ...]`
- `/tw addtrait <TraitId> <Value>`
- `/tw getlifestage`
- `/tw findnpc <uuid> [mark:on|off]`
- `/tw getflockdebug`
- `/tw debughook [on|off]`
- `/tw debugprompt [on|off]`
- `/tw debugspawner [on|off]`
- `/tw debuglag [on|off]`

## Reload Scope
`/tw reloadconfig` reloads item feature configs only:
- `TwSpawnerConfig`
- `TwNameItemConfig`
- `TwCommandItemConfig`

## High-Value Debug Commands
- `/tw gethappiness` -> happiness source/value, modifiers, breeding readiness context.
- `/tw getneeds` -> hunger/thirst values and timing config context.
- `/tw gettraits` -> trait config id/seed/rolled values.
- `/tw getlifestage` -> stage and growth timing/scaling state.
- `/tw getalarm` -> verify cooldown/alarm state.
- `/tw findnpc` -> resolve a UUID and optionally mark it in world.
- `/tw getflockdebug` -> inspect flock membership/leash-related debug state.

## Debug Toggles
- `debughook` -> hook emission/consumption diagnostics.
- `debugprompt` -> interaction prompt-selection diagnostics.
- `debugspawner` -> spawner raycast/capture diagnostics.
- `debuglag` -> targeted Tamework lag-probe logs.

## Notes
- World-time values in debug output can be negative and still valid.
- Use ordering comparisons and explicit sentinel checks (`0` for unset) rather than `> 0` assumptions when reading cooldown/timer logs.
