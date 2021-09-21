## What is it?
On-Demand loading allows large assets to only be loaded the moment players need them. This results in much faster initial load times, and less RAM usage overall. This is achieved by dividing asset bundles into two separate bundles: A 'data' bundle, and a 'late' bundle. The data bundle contains all the important information about items and spawner entries, while the late bundle contains the large assets (prefabs, textures, audio)

## Key Requirements for On-Demand Loading
- Data and Late bundles should be treated as pairs. For every late bundle, there must be a matching data bundle
- Late bundles must have the same file name as the matching data bundle, but with 'late_' as a prefix in the name

![Files](https://raw.githubusercontent.com/devyndamonster/OtherLoader/stratum_port/Docs/bundles.png)

## Building The Bundles

#### The Data Bundle
Below is an example of what contents belong in the data bundle. You can put pretty much everything in these bundles except for the prefabs, audio, textures, materials, and any other large assets.

![Files](https://raw.githubusercontent.com/devyndamonster/OtherLoader/stratum_port/Docs/data.png)

#### The Late Bundle
Below is an example of what contents belong in the late bundle. Prefabs, audio, textures, materials, and any other large assets belong in this bundle. Also, notice that the bundle has the prefix 'late_' in it's name, but otherwise has the same name as the matching data bundle.

![Files](https://raw.githubusercontent.com/devyndamonster/OtherLoader/stratum_port/Docs/late.png)