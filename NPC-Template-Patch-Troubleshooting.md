# NPC Template Patch Troubleshooting

Use this page when a patch does not apply, validation fails, or an NPC behaves differently after `/tw patches reload`.

## First Checks

Run:

```text
/tw patches status
```

Then check the server log for the patch id, operation id, target path, and failure reason.

## Patch File Is Not Found

Likely causes:

- The file is not under `Server/Tamework/Patches`.
- The file extension is not `.json`.
- The JSON is invalid.
- The mod containing the patch file is not loaded.
- The patch has `"Enabled": false`.

## Target Is Not Found

Check that the `Target` path exactly matches the asset path inside the loaded mod, that the target file exists before Tamework patches are applied, and that the source mod is installed.

Do not target the generated patch output. Target the original source asset.

## Anchor Is Not Found

Check that `Path` points to the correct array, `Find` matches the actual JSON shape, and the anchor is unique enough to avoid matching the wrong branch.

Good anchor:

```json
{
  "$Comment": "Patch anchor: command behaviors"
}
```

Use `Required: false` only if the behavior is truly optional for that target.

## Parameter Is Missing

Example symptom:

```text
Parameter MasterTargetSlot does not exist or is private
```

Fix by merging the parameter earlier in the same patch or in a lower-priority patch.

## State Is Missing

Example symptom:

```text
State required by a parameter does not exist: Follow
```

Fix by adding the state before adding transitions or branches that reference it.

## Behavior Duplicates After Reload

Likely cause: a raw `Insert` operation does not have an `Existing` matcher.

```json
{
  "Id": "add-follow-behavior",
  "Op": "Insert",
  "Path": "/Instructions",
  "Position": "After",
  "Find": {
    "$Comment": "Patch anchor: command behaviors"
  },
  "Existing": {
    "Instructions": {
      "$Contains": {
        "Reference": "Component_Tamework_Instruction_Follow"
      }
    }
  },
  "Value": {
    "Instructions": [
      {
        "Reference": "Component_Tamework_Instruction_Follow"
      }
    ]
  }
}
```

Macros add their own idempotency matchers for generated branches. Raw inserts should usually define `Existing`.

## Spawn Fails After Reload

Runtime reload refreshes generated patch files in place. It does not safely unregister the generated pack while the server is running, because NPC validation can still hold references to loaded builders.

If startup works but spawning after reload fails, run `/tw patches status`, check whether the target failed during reload, verify the generated target still exists, and restart after changing target identities, target paths, or asset names.

## Macro Fails

Check that `Op` is `"Macro"`, the macro name is supported, `Path` points to an existing array, placement has a matching `Find`, and required options are present.

Required macro options:

- `TameworkInteractionBridge`: no required option, but `Options.ActionFields.ConfigId` is normally needed.
- `TameworkHookInstruction`: `Options.HookId`.
- `TameworkStateInstruction`: `Options.Component`.

## Interaction Fires Every Tick

Prefer `TameworkInteractionBridge` for normal `TwInteractionConfig` wiring. It creates a prompt branch and a separate `HasInteracted` branch.

If writing raw operations, make sure the final `TameworkInteract` action is gated by an interaction sensor such as `HasInteracted`, not by a sensor that remains true every tick.

## Follow Mode Does Not Work

Check that the follow command state or flag is created, required target-slot parameters are merged before use, the branch is inserted into the instruction array that actually runs, and base wandering or idle behavior still exists as a fallback.
