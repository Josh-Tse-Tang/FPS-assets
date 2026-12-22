# FPS-assets

Models, textures, sounds and level data for Neon Kowloon.

| Folder | What is in it |
|---|---|
| `audio` | Gunshots, footsteps, impacts, rain and street sounds |
| `voice` | Voice lines and their subtitles |
| `level` | The street, shops, signs, lights and collision data |
| `stage1` | Pistol, enemy, vehicles and street props |

The game loads these through jsDelivr from a fixed version tag:

    https://cdn.jsdelivr.net/gh/Josh-Tse-Tang/FPS-assets@1.0.0/audio/...

To change an asset, push it, make a new tag such as `v1.0.1`, and use that number in the game's link.
Files over 20 MB do not load through jsDelivr.

See [CREDITS.md](CREDITS.md) for authors and licences.
