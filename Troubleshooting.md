# Troubleshooting

## Quick Checks
- Verify the NPC role id matches the intended config `RoleIds`.
- Verify config `Enabled` and `Priority` values.
- Verify template includes expected instruction components.
- Check server logs for builder/config decode errors.

## Interaction System
- If no interaction triggers: check `TwInteractionConfig` resolution and requirement gates.
- If prompts are stale/wrong: verify `TameworkInteractPrompt` is running and use `/tw debugprompt`.
- If `Parameter` requirements fail unexpectedly: remember values are string-based in schema (`"true"`, `"false"`, numeric strings).
- If cooldown appears stuck: inspect alarm state with `/tw getalarm`.

## Needs/Breeding/Traits
- Use `/tw getneeds`, `/tw gethappiness`, `/tw gettraits`, `/tw getlifestage` on the same NPC.
- If progression seems absent, verify matching role-scoped configs exist and are enabled.
- If breeding does not start, verify:
  - happiness threshold/effective fertility
  - adult/stage gating
  - sleep/combat gating
  - cooldown state

## Naming Items
- Naming is UI-first with chat fallback.
- If UI does not open, check for fallback prompt and submit name in chat.

## Command Items
- If follow/recall seems inert, ensure command move bridge component is present.
- Validate `MembershipMode`, role filters, tamed/owner requirements, and tool links.
- Use linked panel row status plus `/tw findnpc` for identity/location confirmation.

## Spawner Items
- If capture fails, verify role filter mode/list and tamed/owner policy flags.
- If spawn metadata is missing, verify the item actually carries captured metadata and matched config.

## Debug Toggles
- `/tw debughook`
- `/tw debugprompt`
- `/tw debugspawner`
- `/tw debuglag`

## Reloading
Use `/tw reloadconfig` after item config edits (`Spawner`, `Naming`, `Command`).

## Time/Timestamp Note
World-time values can be negative and still valid. Do not treat negative timer/cooldown timestamps as invalid by default.
