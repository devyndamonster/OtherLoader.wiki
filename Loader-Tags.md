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

#### For more info on building you mod for On-Demand loading, see [this wiki page!](https://github.com/devyndamonster/OtherLoader/wiki/Building-Mods-For-On-Demand-Loading)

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

&nbsp;

## Other Load Tags

> `assembly` 
>
> Loads a given assembly file during the setup stage

&nbsp;

#### Example `project.yaml` File with assembly loading

```yaml
dependencies:
  hard:
    h3vr.otherloader: 1.0.0
assets:
  setup:
    - path: Schockhammer.dll
      plugin: h3vr.otherloader
      loader: assembly
  runtime:
    nested:
    - assets:
      - path: w2_schockhammer
        plugin: h3vr.otherloader
        loader: item
```
   