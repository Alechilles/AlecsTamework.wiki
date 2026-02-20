# Troubleshooting

## Prompt debugging
- Use `/tw debugprompt [on|off]` to enable prompt diagnostics.
- Prompt hint keys are `server.interactionHints.*` and must be present in `Server/Languages/en-US/server.lang` without the `server.` prefix.

## Spawner debugging
- Use `/tw debugspawner [on|off]` to enable spawner raycast diagnostics.

## Alarm debugging
- Use `/tw getalarm [AlarmName] [NpcUuid]` to inspect alarm state and remaining cooldowns.

## Hook debugging
- Use `/tw debughook [on|off]` to enable hook diagnostics.
- Ensure instruction nodes use `Sensor` (singular), not `Sensors`.

## Command item debugging
- Verify the item id is registered in `TwCommandItemConfig.ItemIds`.
- If right click does nothing, confirm secondary interaction uses:
  - `{ "Type": "TameworkCommand", "CommandId": "OpenSelectionMenu" }`
- If move/home commands do nothing, ensure your NPC includes `Component_Tamework_Instruction_Command_Move`.
- If command execution says no matches, verify:
  - link state (`LinkEnabled`, `LinkUseTogglesMembership`)
  - `MembershipMode`
  - `RequireOwner`, `RequireTamed`
  - `AllowedRoles`
  - radius and max targets
- If unloaded pets are not relocating, verify command feedback shows queued counts and check command relocation fields in `TwGlobalConfig`.

## Reloading configs
After editing item config assets, run:

```text
/tw reloadconfig
```

This reloads:
- `TwSpawnerConfig`
- `TwNameItemConfig`
- `TwCommandItemConfig`
