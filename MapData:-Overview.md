# MapData

## What's changed?

### Beacon Beam and World Waypoint Distance features

These features have been merged into one World Markers and Beacons feature. Some config options from the previous features have not been ported to this merged feature and are instead configurable elsewhere.

The merged feature deals with the rendering of beacons and in-world waypoints, disabling it will prevent both from being displayed.

### Lootrun Paths

Lootrun paths have migrated into the new map system as Map Paths. Any existing lootrun paths you had have been migrated to map paths as local providers and are disabled by default. The lootrun command has also been removed, being replaced with `/map path`.

### Custom POIs

All previous custom POIs (with the exception of loot chest POIs) have been migrated to Waypoints, which are enhanced POIs with support for extra customization. Appropriate default values are set for these new Waypoints.

Loot chests are instead migrated to a loot chest specific provider which will now automatically collect all loot chest tiers but you can edit the loot chest category to choose which tiers are actually displayed and turn them on/off as and when you need them.

### POI Providers

POI providers have been upgraded to support areas and paths but existing providers will not be migrated to the new system and will need to be remade in the new format and setup again on the client.

## What's new?

### Categories

Now you can group your custom waypoints into categories and define the default appearance for individual categories. See [[MapData: Categories]] for more information.

### Local & Remote Providers

POI Providers have been upgraded to now support areas and paths as well as waypoints. See [[MapData: Providers]] for more information.

### Map Paths

Lootrun paths have been migrated to the new map system as Map Paths. These paths can feature custom textures for their in-world paths and as they come from providers they will remain loaded until the provider is disabled. See [[MapData: Map Paths]] for more information.

### Upgraded Waypoints

Waypoints are no longer just limited to built-in icons and a name, now you can categorize them and provide your own textures or give them no texture at all. See [[MapData: Waypoints]] for more information.