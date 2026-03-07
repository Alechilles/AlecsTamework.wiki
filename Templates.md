# Templates

Templates wire instruction components, interaction entry points, and role parameters.

## Recommended Pattern
Use `TameworkInteract` as the interaction entrypoint and keep interaction logic in `TwInteractionConfig`.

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

## Example Template Families
- Optimized:
  - `Template_Tamework_Example`
  - `Template_Tamework_Example_Simple`
- Vanilla/manual:
  - `Template_Tamework_Example_Vanilla`
  - `Template_Tamework_Example_Simple_Vanilla`
- Test/patch examples are also included in Tamework resources.

## Common Component Composition
Typical companion templates compose:
- idle/ambient (`Ambient_Idle`, `Wander`, `Hold`, `Sleep`)
- follow/defend (`Follow_*`, `Defend`, `Intelligent_Chase`)
- optional command bridge (`Command_Move`)
- optional progression behavior components (needs seek, breeding pair, flock follow)

## Role-Param Driven Behavior
Use role params to bind:
- interaction config ids
- command behavior values
- mount anchors and movement values
- needs seek tuning
- breeding pair/flock behavior tuning

## Related Pages
- [Components](Components)
- [Interactions (Optimized System)](Interactions-Optimized)
- [Interactions (Vanilla Flow)](Interactions-Vanilla)
- [Needs System](Needs-System)
- [Breeding and Life Stage](Breeding-and-Life-Stage)
