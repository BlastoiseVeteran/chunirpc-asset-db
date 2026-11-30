# CHUNITHM RPC assets

Image assets for ChuniRPC, the Discord Rich Presence client for CHUNITHM Mate
(SDHD 2.50) and CHUNITHM X-VERSE-X (SDHD 2.47).

```
icons/{id}.png         128x128 character portrait, named by character id
icons/manifest.json    { "<id>": { "name": "...", "image": "<id>.png" } }
game/mate.png          fallback large image (CHUNITHM Mate)
game/xversex.png       fallback large image (CHUNITHM X-VERSE-X), when available
```

Character icons were extracted from
`data/A000/ddsImage/ddsImage<id>/CHU_UI_Character_<id/10>_00_02.dds` in the
game data and converted to PNG.

## Usage with ChuniRPC

```ini
chara_images_url=https://cdn.jsdelivr.net/gh/BlastoiseVeteran/chunithm-rpc-assets@main/icons/{id}.png
fallback_image_url=https://cdn.jsdelivr.net/gh/BlastoiseVeteran/chunithm-rpc-assets@main/game/mate.png
```

`{id}` is replaced with the character id read from the game. GitHub Pages works
too: `https://blastoiseveteran.github.io/chunithm-rpc-assets/icons/{id}.png`.

These are image assets extracted for personal use.