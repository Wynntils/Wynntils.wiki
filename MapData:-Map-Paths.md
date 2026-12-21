# Map Paths

Map paths are the replacement to lootrun paths. Whilst very similar to lootrun paths they feature a few new things:
- The color of the path can be customized per path instead of being global including support for a few Wynncraft shader colors.
  - Shader support is only for the in-world paths.
- Customize the path and border width of the path on maps.
- A custom texture for the in-world path.
- Minimap rendering.
- Option to only show on the map/minimap and not in-world.
- Toggle for automatic highlight recording from opening loot chests.
- Create path notes via a custom screen with text styling options and preview.

## Migrating Lootrun Paths

Wynntils automatically converts lootrun paths in `wynntils/lootruns` into local map providers. Each converted path starts disabled so you can choose which routes to show on your map.

After a successful conversion, Wynntils moves the original file to `wynntils/lootruns/migrated`. Files that couldn't be converted stay in `wynntils/lootruns`. A valid route needs at least two recorded points.

See [[MapData: Providers]] for how to enable providers.

# Creating Paths

The old `/lootrun` command has been removed and in its place comes `/map path`. It features most of the same options as before but not all. Editing of paths is mostly done through the path UI accessible with `/map path` but some actions can be performed with the map path command.

Once recording of a path begins it acts the same way as lootrun paths, walk the path you wish to make and the trail will follow.

The screen offers options to automatically record opened loot chests as highlights and to place notes wherever you wish as well as customization of how the path should look.
