# Templates

Templates wire Tamework components and the new plugin actions into your NPC states.

## Recommended structure
- StartState: usually Hold for tamed mobs
- DefaultSubState: Default
- Type: Abstract
- MotionControllerList: required for walk/run animations
- StateTransitions: sleep/wake transitions
- Instructions: state-specific component wiring
- InteractionInstruction: capture/feed/hold/follow/defend logic

## Owner & Tamed wiring
In InteractionInstruction, the example templates wire:
- Owner capture: TameworkCaptureOwner
- Stranger capture: TameworkCaptureStranger
- Wild capture: TameworkCaptureWild
- Non-owner message: TameworkDenyInteract
- Owner set on tame: TameworkSetOwner
- Tamed flag: TameworkSetTamed (Value: true) and TameworkIsTamed

These actions expect a matching **SpawnerConfig** asset to be present and the empty spawner item in hand.
If you rely on **TameworkSpawn-only** capture (no role interaction chain), you can omit capture actions in the template.

## Required root fields
These are not component parameters and must be set at the template root:
- Appearance (Compute or literal)
- MaxHealth (Compute or literal)
- MotionControllerList
- DefaultPlayerAttitude / DefaultNPCAttitude

## Separation settings (important)
The following cannot be parameterized at the Role level (they are not computable):
- ApplySeparation
- SeparationDistance
- SeparationWeight
- SeparationDistanceTarget
- SeparationNearRadiusTarget
- SeparationFarRadiusTarget

Set them as literal values on the template root.

## Sleep/wake transitions
At minimum:
- Idle + Hold -> Sleep uses Component_ActionList_Sleep
- Sleep -> Idle/Hold/Defend uses Component_ActionList_Wake

If your mob uses looping sit/lie animations, add another transition to clear or switch the animation when leaving that state.

## Examples
- Full: Template_Tamework_Example.json
- Minimal: Template_Tamework_Example_Simple.json
- Hytalor: Template_Tamework_Example_Hytalor.json + patch (Server/Patch/Tamework_Example_Hytalor_Patch.json)
