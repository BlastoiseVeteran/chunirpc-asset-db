# CHUNITHM RPC assets

Generic image assets for ChuniRPC, the Discord Rich Presence client for
CHUNITHM (2.50, 2.47, ...).

```
icons/{id}.png         128x128 character portrait, named by character id
icons/manifest.json    { "<id>": { "name": "...", "image": "<id>.png" } }
game/{version}.png     optional fallback/large image per game version
```

Character icons were extracted from
`data/A000/ddsImage/ddsImage<id>/CHU_UI_Character_<id/10>_00_02.dds` in the
game data and converted to PNG.

## Usage with ChuniRPC

```ini
chara_images_url=https://cdn.jsdelivr.net/gh/BlastoiseVeteran/chunithm-rpc-assets@main/icons/{id}.png
fallback_image_url=https://cdn.jsdelivr.net/gh/BlastoiseVeteran/chunithm-rpc-assets@main/game/2.50.png
```

`{id}` is replaced with the character id read from the game. Add
`game/<version>.png` for another version and point `fallback_image_url` at it.
GitHub Pages works too:
`https://blastoiseveteran.github.io/chunithm-rpc-assets/icons/{id}.png`.

These are image assets extracted for personal use.