# Interactions (Vanilla Flow)

This page covers manual instruction chains using the base NPC sensor/action system, with optional Tamework components and sensors for ownership/taming.

Use the vanilla flow when you want more granular control over instruction order, branching, or per-state interaction behavior.
The optimized interaction system is optional.

## Starting points
- `Template_Tamework_Example_Vanilla`
- `Template_Tamework_Example_Simple_Vanilla`

These mirror the old flow and are fully supported.

## Typical pattern
A vanilla interaction flow usually looks like:
- `HasInteracted` or `InteractionContext` sensors at the top level.
- `LockOnInteractionTarget` to bind the player or target slot.
- Manual branches for tame/feed/mount/harvest using base sensors (items in hand, crouching, etc.).
- Optional Tamework sensors/actions for ownership/taming (see [Actions and Sensors](Actions-and-Sensors) and [Components](Components)).

## Example outline
```json
"InteractionInstruction": {
  "Instructions": [
    {
      "Sensor": { "Type": "HasInteracted" },
      "Instructions": [
        { "Actions": [ { "Type": "LockOnInteractionTarget" } ] },
        { "Instructions": [ "...your manual interaction branches..." ] }
      ]
    }
  ]
}
```

For a complete example, reference the `_Vanilla` templates listed above.
