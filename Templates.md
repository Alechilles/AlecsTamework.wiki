# Templates

Templates wire behavior components and interaction instructions.

**Interaction Instruction**
Most templates should call `TameworkInteract` and let `TwInteractionConfig` drive interactions.
Example:
```json
"InteractionInstruction": {
  "Actions": [
    {
      "Type": "LockOnInteractionTarget",
      "TargetSlot": { "Compute": "MasterTargetSlot" }
    },
    { "Type": "TameworkInteract" }
  ]
}
```

If you want to override config selection, set the role param named by `TwGlobalConfig.InteractionConfigParam`
(default `InteractionConfigId`) on the role or pass `ConfigId` on the action.

**Interaction Styles**
- **Optimized interaction system**: `TameworkInteract` + `TwInteractionConfig`. Cleaner setup and centralized behavior.
- **Vanilla interaction flow**: manual instruction chains with standard sensors/actions. Still fully supported and ideal when you want more granular control.

**Required Root Fields**
These are not component parameters and must be set at the template root:
- Appearance (Compute or literal)
- MaxHealth (Compute or literal)
- MotionControllerList
- DefaultPlayerAttitude / DefaultNPCAttitude

**Separation Settings**
The following cannot be parameterized at the Role level (they are not computable):
- ApplySeparation
- SeparationDistance
- SeparationWeight
- SeparationDistanceTarget
- SeparationNearRadiusTarget
- SeparationFarRadiusTarget

**Sleep/Wake Transitions**
At minimum:
- Idle + Hold -> Sleep uses Component_ActionList_Sleep
- Sleep -> Idle/Hold/Defend uses Component_ActionList_Wake

If your mob uses looping sit/lie animations, add another transition to clear or switch the animation when leaving that state.

**Examples**
- Template_Tamework_Example.json (interaction system)
- Template_Tamework_Example_Simple.json (interaction system)
- Template_Tamework_Example_Vanilla.json (vanilla interaction flow)
- Template_Tamework_Example_Simple_Vanilla.json (vanilla interaction flow)
- Template_Tamework_Example_Hytalor.json + patch (Server/Patch/Tamework_Example_Hytalor_Patch.json)
- Template_Tamework_Interact_Test.json
