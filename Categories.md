# Categories

Wynntils includes various categories by default to support the different types of waypoints, areas and paths it comes with, however you are free to create your own categories and put your own waypoints, areas and paths in them.

Categories can have subcategories, which can have their own subcategories. When creating a waypoint or path in-game, you can use its starting category or choose or create a subcategory under it.

| Feature | Starting category | Example subcategory |
| --- | --- | --- |
| Custom waypoint | `wynntils:personal:waypoint` | `wynntils:personal:waypoint:fishing` |
| Map path | `wynntils:path` | `wynntils:path:time-trials` |

The category picker supplies the starting category for you. For example, enter `fishing` when creating the waypoint subcategory above.

But categories are not just for organizing map features, they also allow you to set default values for the different map features in those categories. Perhaps you want all lootrun beacons to not include the label. Or you don't want blacksmiths to show on the map. Or maybe you want to turn all of the icons on the map into cats.

## Which settings take priority?

Wynntils checks each setting separately and uses the first value it finds in this order, from highest to lowest priority.

1. An override that applies to the feature, including one saved in the Category Manager.
2. A value set on the individual waypoint, area or path.
3. The default for the feature's own category.
4. A default inherited from a parent category, starting with the closest parent.
5. The Wynntils default.

For example, a blue waypoint keeps its color if its category defaults to green. If you override the category's icon color to red in the Category Manager, the waypoint turns red.

You can open the Category Manager from the Wynntils menu or the button at the bottom of the main map or guild map.
