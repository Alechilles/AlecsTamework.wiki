Templates wire Tamework components to your NPC states and expose parameters that variants can override.

## Recommended structure
- `StartState`: usually `Hold` for tamed mobs
- `DefaultSubState`: `Default`
- `Type`: `Abstract`
- `MotionControllerList`: required for walk/run animations
- `StateTransitions`: sleep/wake transitions
- `Instructions`: state-specific component wiring
- `InteractionInstruction`: pickup/feed/hold/follow/defend logic

## Required root fields
These are not component parameters and must be set at the template root:
- `Appearance` (Compute or literal)
- `MaxHealth` (Compute or literal)
- `MotionControllerList`
- `DefaultPlayerAttitude` / `DefaultNPCAttitude`

## Separation settings (important)
The following **cannot be parameterized** at the Role level (they are not computable):
- `ApplySeparation`
- `SeparationDistance`
- `SeparationWeight`
- `SeparationDistanceTarget`
- `SeparationNearRadiusTarget`
- `SeparationFarRadiusTarget`

Set them as **literal values** on the template root.

## Sleep/wake transitions
At minimum:
- `Idle` + `Hold` -> `Sleep` uses `Component_ActionList_Sleep`
- `Sleep` -> `Idle`/`Hold`/`Defend` uses `Component_ActionList_Wake`

If your mob uses looping sit/lie animations, add another transition to clear or switch the animation when leaving that state.

## Examples
- Full: `Template_Tamework_Example.json`
- Minimal: `Template_Tamework_Example_Simple.json`
