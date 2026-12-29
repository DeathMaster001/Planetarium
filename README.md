# Planetarium 🪐

Let's you view levels, animations and textures for **Scooby-Doo! Unmasked** and **Scaler**.

Named after the Planetarium level in Scooby-Doo! Unmasked.

**Live page:** https://deathmaster001.github.io/Planetarium/

![Planetarium level view](docs/planetarium.gif)

## How it works

Open the game's folder, or just open individual `.ghr` and `.htd` files. You must extract the files from the game first (for example with Dolphin: right-click the game → Properties → Filesystem → extract).

Files never leave your device — it's all decoded in your browser. No uploads, no server, works offline if you download `index.html` and open it locally.

## Features

- **Animations** — Select **3D**, then pick a model from the dropdown beside it. Its animations are listed with play/pause, a scrubber, loop, and speed controls. Toggle animations off to see the bind pose.
- **Levels** — View the full level geometry in 3D, with placed objects (characters, enemies, props) sitting where they belong in the level. Can enable wireframe, lighting, vertex colors, and placements. Search the placed-objects list and click one to focus on it. Fly around with WASD/QE, orbit/pan/zoom with the mouse, double-click to focus.
- **Collectibles** — Scooby Snacks, snack boxes, mubber, crystal gems, eggs and more, shown in the level where they actually sit. Toggle them on/off or filter the placed-objects list by type.
- **Level animations** — Flip it on and the level comes alive like you're standing in it: animated textures, scrolling UVs, characters and props idling, Scooby Snacks spinning and bobbing.
- **Textures** — Browse and search every texture, click for a big preview, and download textures as PNGs. Textures are flipped upright for you (A2M stores them upside down) — you can also unflip them vertically if you like.
- **Level records** — Browse every record inside a level's `.ghr` file by class, with strings, hex preview, and payload download.

## Supported games

- Scooby-Doo! Unmasked (GameCube)
- Scaler (GameCube)

Both games use the same generation of A2M's engine, so one tool covers both. Other A2M games (Mystery Mayhem, Carmen Sandiego, and the later Havok-era titles) and other platforms may come later.

## Notes

- Viewer for now — level editing/saving is planned but not in yet.
- You need your own copy of the games; no game data is included.

## License

MIT — see [LICENSE](LICENSE). Use it freely, credit appreciated.
