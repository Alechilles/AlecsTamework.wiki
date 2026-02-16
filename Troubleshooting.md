# Troubleshooting

**Prompt debugging**
- Use `/tw debugprompt [on|off]` to enable prompt diagnostics (selection + alarm state).
- Prompt hint keys are `server.interactionHints.*` and must be defined in `Server/Languages/en-US/server.lang` without the `server.` prefix.

**Spawner debugging**
- Use `/tw debugspawner [on|off]` to enable spawner raycast debug logs.

**Alarm debugging**
- Use `/tw getalarm [AlarmName] [NpcUuid]` to inspect alarm state and remaining cooldowns.

**Hook debugging**
- Use `/tw debughook [on|off]` to enable hook debug logs (or toggle without args).
