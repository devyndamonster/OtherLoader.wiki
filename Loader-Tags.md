[page under construction]

## On-Demand Load Style (*NEW!*)
#### Load Tags
- `item_data` : Loads small bundles containing only initial asset data (FVRObjects, ISIDs, Ammo Data, etc). Not intended for large assets (guns, items, textures)
- `item_late` : Loads large assets, but only when the player tries to spawn the items
- [NOT YET IMPLEMENTED]`item_unordered_late` : 
- [NOT YET IMPLEMENTED]`item_last_late` : 
#### Notes
- Both the `item_data` and `item_late` bundles need a copy of each FVRObject
    - In `item_late` bundles, the FVRObjects are linked to the items directly (placed in the object wrapper field)
    - In `item_data` bundles, there must be a copy of the FVRObjects, which get linked indirectly through the ItemID
- Treat the two bundle types as pairs. For each `item_data` bundle, there should be a paired `item_late` bundle
- `item_late` bundles must have the same file name as their `item_data` pair, with "late_" added to the front
    - Ex. "glock" paired with "late_glock"


## Full Injection Load Style
#### Load Tags
- `item` : Loads bundles before other tagged bundles, and will load sequentially in the order you declare them.
- `item_unordered` : Loads bundles after the `item` bundles, and will load in parallel with other `item_unordered` bundles 
- `item_last` : Loads bundles after the `item_unordered` bundles, and will load sequentially in the order you declare them.