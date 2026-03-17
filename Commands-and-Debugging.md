# Commands and Debugging

## `/tw` command list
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

## Reload scope
`/tw reloadconfig` reloads item-feature configs only:
- `TwSpawnerConfig`
- `TwNameItemConfig`
- `TwCommandItemConfig`

## High-value debug commands
- `/tw gethappiness` -> happiness value/source + breeding readiness/cooldown context.
- `/tw getneeds` -> hunger/thirst values and timing/config context.
- `/tw gettraits` -> trait config id/seed/rolled values.
- `/tw getlifestage` -> stage and growth timing/scaling state.
- `/tw getalarm` -> cooldown/alarm inspection.
- `/tw findnpc` -> live world lookup for a specific NPC uuid.
- `/tw getflockdebug` -> flock/direct-follow debug state.

## Debug toggles
- `debughook` -> hook emission/consumption diagnostics.
- `debugprompt` -> interaction prompt selection diagnostics.
- `debugspawner` -> spawner targeting/capture diagnostics.
- `debuglag` -> targeted lag-probe diagnostics.

## Notes
- World-time values can be negative and still valid.
- For timers/cooldowns, treat `0` as unset sentinel and compare by ordering (avoid `> 0` checks).
