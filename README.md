# CHUNITHM character icons

128x128 PNG portraits for every CHUNITHM character, named by character id, for
use as the Discord Rich Presence small image.

```
icons/{id}.png          e.g. icons/25410.png
icons/manifest.json     { "<id>": { "name": "...", "image": "<id>.png" } }
```

Source: extracted from `data/A000/ddsImage/ddsImage<id>/CHU_UI_Character_<id/10>_00_02.dds`
in CHUNITHM Mate (SDHD 2.50) and converted to PNG.

## Usage with ChuniRPC

```ini
chara_images_url=https://cdn.jsdelivr.net/gh/BlastoiseVeteran/chunithm-charas@main/icons/{id}.png
```

`{id}` is replaced with the character id read from the game. GitHub Pages works
too: `https://blastoiseveteran.github.io/chunithm-charas/icons/{id}.png`.

This repository only contains image assets extracted for personal use.