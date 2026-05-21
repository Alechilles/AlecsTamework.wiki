# NPC Template Patches

NPC template patches let a mod ship Tamework-powered NPC behavior as an optional integration. The base role/template stays valid without Tamework, while patch files under `Server/Tamework/Patches/**/*.json` are applied only when Tamework is installed.

Use subdirectories under `Server/Tamework/Patches` to group patches by mod, integration, or feature.

Tamework scans patch files before NPC validation, applies them to their target role/template JSON, writes patched copies, and loads those generated copies into the NPC builder manager. At runtime, `/tw patches reload` rescans patch files and refreshes generated files in place.

## Pages

- [NPC Template Patch Operations](NPC-Template-Patch-Operations): `Add`, `Merge`, `Replace`, `Remove`, `Insert`, JSON paths, anchors, and idempotency.
- [NPC Template Patch Macros](NPC-Template-Patch-Macros): compact helpers for common Tamework instruction branches.
- [NPC Template Patch Workflow](NPC-Template-Patch-Workflow): how to design patchable templates and test them safely.
- [NPC Template Patch Troubleshooting](NPC-Template-Patch-Troubleshooting): common validation, reload, and spawn failures.

## Minimal Example

The target template should include stable anchors where optional behavior can be inserted:

```json
{
  "Type": "Abstract",
  "StartState": "Idle",
  "Parameters": {
    "MaxSpeed": { "Value": 4 }
  },
  "Instructions": [
    { "$Comment": "Patch anchor: behaviors" }
  ]
}
```

The patch targets that template and inserts Tamework behavior only when Tamework is present:

```json
{
  "Id": "MyCow_Tamework_Follow",
  "Target": "Server/NPC/Roles/_Core/Templates/MyCow.json",
  "Operations": [
    {
      "Id": "add-follow-flag",
      "Op": "Merge",
      "Path": "/Parameters",
      "Value": {
        "CanFollow": { "Value": true }
      }
    },
    {
      "Id": "add-follow-behavior",
      "Op": "Insert",
      "Path": "/Instructions",
      "Position": "After",
      "Find": { "$Comment": "Patch anchor: behaviors" },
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
  ]
}
```

## Diagnostics

Use `/tw patches status` to inspect the last patch run and `/tw patches reload` to refresh generated files from currently loaded mods.

If a required anchor is missing, Tamework logs the patch id, operation id, target, and failure reason. The failed target is not published as a partial generated template.
