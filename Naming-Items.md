# Naming Items (TwNameItemConfig)

Naming items are driven by `TwNameItemConfig` + `TameworkNameNpc`.

## Asset Location
`<ModRoot>/Server/Tamework/Items/Naming/*.json`

## Interaction Wiring
```json
{
  "Interactions": {
    "Primary": [
      { "Type": "TameworkNameNpc" }
    ]
  }
}
```

## Runtime Flow
- UI-first naming via `TameworkNameInputPage`.
- If UI cannot open, falls back to chat input mode.
- `cancel` aborts pending fallback chat naming.

## Common Config Controls
- Tame/owner requirements:
  - `RequireTamed`
  - `RequireOwner`
  - `AllowUnownedWhenRequireOwner`
- Rename/replace behavior:
  - `AllowRename`
  - `ReplaceExisting`
- Validation:
  - `MinLength`, `MaxLength`, `AllowedChars`, `TrimWhitespace`
- Item/effects:
  - `ConsumeItem`, `CooldownMs`, `SoundEvent`, `ParticleSystem`
- Role filters:
  - `AllowedRoles` (`AllowAll`, `Allowlist`, `Denylist`)

## Persistence
- Stored on NPC in `TameworkNpcNameComponent`.
- Name data is reapplied on load.
- Capture/spawn preserves and restores naming metadata.

## Inheritance
`TwNameItemConfig` supports parent fallback inheritance.

## Reload
Run `/tw reloadconfig` after editing naming item configs.

## Related Pages
- [Items](Items)
- [Config Discovery and Inheritance](Config-Discovery-and-Inheritance)
