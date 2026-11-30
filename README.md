# CHUNITHM RPC asset DB

Image assets for ChuniRPC, the Discord Rich Presence client for CHUNITHM
(2.50, 2.47, ...).

```
chara/{id}.png         128x128 character portrait, named by character id
chara/manifest.json    { "<id>": { "name": "...", "image": "<id>.png" } }
jacket/{id}.jpg        256x256 song jacket, named by song id
jacket/manifest.json   { "<id>": "<id>.jpg" }
game/{version}.png     optional fallback/logo per version (2.50, ...)
```

Character icons: `data/A000/ddsImage/ddsImage<id>/CHU_UI_Character_<id/10>_00_02.dds`.
Song jackets: `music/music<id>/CHU_UI_Jacket_<id>.dds`, 256x256 JPEG.

## Usage with ChuniRPC

```ini
chara_images_url=https://cdn.jsdelivr.net/gh/BlastoiseVeteran/chunirpc-asset-db@main/chara/{id}.png
jacket_images_url=https://cdn.jsdelivr.net/gh/BlastoiseVeteran/chunirpc-asset-db@main/jacket/{id}.jpg
fallback_image_url=https://cdn.jsdelivr.net/gh/BlastoiseVeteran/chunirpc-asset-db@main/game/2.50.png
```

`{id}` is the character id / song id read from the game. If
`fallback_image_url` is left empty the client uses the `chunithm` Discord
application asset instead.

These are image assets extracted for personal use.