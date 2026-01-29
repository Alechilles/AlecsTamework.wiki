Tamework templates include an example interaction flow that supports:
- Picking up the NPC with an empty spawner item
- Feeding with one of several food items
- Toggling Hold / Follow / Defend

## Item parameters
These are typically configured on the NPC variant:
- `SpawnerEmptyItemID` (array of item IDs)
- `SpawnerItemID` (filled spawner item)
- `FoodItemIDs` (array of acceptable foods)
- `InteractSoundHold`, `InteractSoundFollow`, `InteractSoundDefend`, `InteractSoundFeed`, `InteractSoundPickUp`

## Spawner items
The repo includes example spawner items:
- `Spawner_Tamework_Example`
- `Spawner_Tamework_Example_Empty`

You can reuse them or create your own by copying the JSON in:
`Server/Item/Items/EggSpawner/`

## Interaction flow summary
1) **Pick up** if player is holding an empty spawner
2) **Feed** if player is holding a food item
3) **Toggle** states when interacting normally

If you want a different interaction order or context, edit the `InteractionInstruction` block in your template.
