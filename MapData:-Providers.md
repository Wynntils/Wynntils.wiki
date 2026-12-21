# Providers

Wynntils supports four types of providers.

## Built-in

These providers are ones that are used by Wynntils, they range from the custom waypoints you create to the guild attack locations. Some of these can be disabled via the provider manager, others not.

## Bundled

Bundled providers are JSON files included with Wynntils. Wynntils doesn't currently ship any bundled providers.

## Local

These are providers that are user created and live locally in `wynntils/localProviders` as JSON files. Migrated lootrun paths will be found here.

Local providers could be created by you or shared by other players, once placed in the folder they will become available in-game by pressing the Refresh Local Providers button on the provider manager or by restarting the game.

## Remote

Remote providers are JSON files hosted online. When the game starts, Wynntils downloads only the remote providers you have enabled. If you enable a disabled remote provider in the Provider Manager, Wynntils downloads it then.

## Enabling and disabling providers

Open the Provider Manager from the Wynntils menu or run `/map provider browse`. Click the switch beside a provider to show or hide its contents. Some built-in providers are required and have no switch.

Remove Provider deletes a local provider's JSON file, including any saved paths in it. Use the switch if you only want to hide it.

## What do providers contain?

Providers can contain map locations, areas, paths, categories and even custom icons.

## What is the format of providers?

The following is an example of a provider file containing a category, location, area, path and icon. Save it as `Example.json` in `wynntils/localProviders` and click **Refresh Local Providers** in the Provider Manager.

```json
{
  "version": 1,
  "description": "Example",
  "categories": [
    {
      "id": "example",
      "name": "Example"
    }
  ],
  "features": {
    "locations": [
      {
        "featureId": "example:location",
        "categoryId": "example",
        "attributes": {
          "label": "Example",
          "icon": "example:icon"
        },
        "location": { "x": 100, "y": 70, "z": -100 }
      }
    ],
    "areas": [
      {
        "featureId": "example:area",
        "categoryId": "example",
        "attributes": {
          "label": "Example",
          "fillColor": "#55AAFF44",
          "borderColor": "#55AAFF",
          "borderWidth": 2
        },
        "polygonArea": [
          { "x": 80, "y": 70, "z": -120 },
          { "x": 120, "y": 70, "z": -120 },
          { "x": 120, "y": 70, "z": -80 },
          { "x": 80, "y": 70, "z": -80 }
        ]
      }
    ],
    "paths": [
      {
        "featureId": "example:path",
        "categoryId": "example",
        "attributes": {
          "label": "Example",
          "pathFillColor": "#55FFFF",
          "pathWidth": 4
        },
        "path": [
          { "x": 50, "y": 70, "z": -70 },
          { "x": 80, "y": 70, "z": -100 },
          { "x": 100, "y": 70, "z": -100 }
        ],
        "highlights": [],
        "notes": []
      }
    ]
  },
  "icons": [
    {
      "id": "example:icon",
      "texture": "iVBORw0KGgoAAAANSUhEUgAAAA4AAAASCAYAAABrXO8xAAABhGlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw0AcxV9bpVUqDnaQ4pChOlmQKuKoVShChVArtOpgcukXNGlIUlwcBdeCgx+LVQcXZ10dXAVB8APE0clJ0UVK/F9SaBHjwXE/3t173L0D/M0qU82eCUDVLCOTSgq5/KoQfEUfogghgbDETH1OFNPwHF/38PH1Ls6zvM/9OQaUgskAn0A8y3TDIt4gnt60dM77xBFWlhTic+Jxgy5I/Mh12eU3ziWH/TwzYmQz88QRYqHUxXIXs7KhEk8RxxRVo3x/zmWF8xZntVpn7XvyF4YL2soy12mOIIVFLEGEABl1VFCFhTitGikmMrSf9PBHHb9ILplcFTByLKAGFZLjB/+D392axcmEmxROAr0vtv0xCgR3gVbDtr+Pbbt1AgSegSut4681gZlP0hsdLXYEDG4DF9cdTd4DLneA4SddMiRHCtD0F4vA+xl9Ux4YugX619ze2vs4fQCy1FX6Bjg4BMZKlL3u8e5Qd2//nmn39wN12nKowfR7BwAAAAZiS0dEAP8A/wD/oL2nkwAAAAlwSFlzAAALEwAACxMBAJqcGAAAAAd0SU1FB+YJGgg2HK1zGzcAAADrSURBVDjLnVK7EYMwDH3y5Y4mSyQNDJJLQcMarMEGlFmCBWjocowADTQeIY0bKw12bGM+F3XWvZ8kEyLFzOy+iYhCDMUIIc7ouAIXl2T6uq4BAH3X4TOOVmjBkHU0JF3XFhzWpBTKeQYzg4iItkiTUgCAe5J4As9hADNDuE2XVEmJSkor4IoB+BH7rvNIiRBIhEAlJa5puoouQrezZYmPsrQzNXkOpTWU1mjyPCrqbfVdFBZk4rlze1sN79hm2eEpvKixze3V6svFXM3t3ITiSPlsAvPRuc0yft1uvLR48xx/O8Vct9wOyXukLwUbuxQXFgiOAAAAAElFTkSuQmCC"
    }
  ]
}
```

The path ends at the location in the center of the square area. All three use the same category, and the location uses the custom icon. To use your own icon, replace `texture` with the Base64 text of your PNG.
