[page under construction]

## On-Demand Load Style (*NEW!*)
#### Load Tags
> `item_data` 
>
> Loads small bundles containing only initial asset data (FVRObjects, ISIDs, Ammo Data, etc). Not intended for large assets (guns, items, textures)
   
&nbsp;

> `item_first_late`
>
> Loads large assets, but only when the player tries to spawn the items. Loading a bundle with this tag will load any dependency `item_first_late` bundles in the order they appear

&nbsp;

> `item_unordered_late`
>
> Loads large assets, but only when the player tries to spawn the items. Loading a bundle with this tag will load all dependency `item_first_late` bundles

&nbsp;

> `item_last_late`
> 
> Loads large assets, but only when the player tries to spawn the items. Loading a bundle with this tag will load all dependency `item_first_late` and `item_unordered_late` bundles, as well as any `item_last_late` bundles before it

&nbsp;

#### Example `project.yaml` File

```yaml
version: 1
dependencies:
  hard:
    h3vr.otherloader: 1.0.0
assets:
  runtime:
    sequential: true
    nested:
      - assets:
        - path: example_*
          plugin: h3vr.otherloader
          loader: item_data
      - assets:
        - path: late_*
          plugin: h3vr.otherloader
          loader: item_first_late
```

#### Notes
- You should use the `sequential=true` tag in the `project.yaml` file. See above for example
- Both the `item_data` and `item_[order]_late` bundles need a copy of each FVRObject
    - In `item_[order]_late` bundles, the FVRObjects are linked to the items directly (placed in the object wrapper field)
    - In `item_data` bundles, there must be a copy of the FVRObjects, which get linked indirectly through the ItemID
- Treat the two bundle types as pairs. For each `item_data` bundle, there should be a paired `item_[order]_late` bundle
- `item_[order]_late` bundles must have the same file name as their `item_data` pair, with "late_" added to the front
    - Ex. "glock" paired with "late_glock"

&nbsp;
---
&nbsp;

## Full Injection Load Style
#### Load Tags
> `item`
> 
> Loads bundles before other tagged bundles, and will load sequentially in the order you declare them.

&nbsp;

> `item_unordered`
> 
> Loads bundles after the `item` bundles, and will load in parallel with other `item_unordered` bundles 

&nbsp;

> `item_last`
>
> Loads bundles after the `item_unordered` bundles, and will load sequentially in the order you declare them.

&nbsp;

#### Example `project.yaml` File

```yaml
version: 1
dependencies:
  hard:
    h3vr.otherloader: 1.0.0
assets:
  runtime:
    nested:
      - assets:
        - path: first_*
          plugin: h3vr.otherloader
          loader: item
      - assets:
        - path: any_*
          plugin: h3vr.otherloader
          loader: item_unordered
      - assets:
        - path: last_*
          plugin: h3vr.otherloader
          loader: item_last
```