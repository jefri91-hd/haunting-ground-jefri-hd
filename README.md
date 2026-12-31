# Haunting Ground - Jefri HD

HD textures for **Haunting Ground** (PS2) on the PCSX2 emulator: 4,441 texture files covering rooms, characters, items, maps, letters, menus and subtitles.

**[Download it from the Releases page](../../releases/latest)**

| | |
|---|---|
| Game version | American only: **SLUS-21075**, CRC **901AAC09** |
| Emulator | Made and tested with PCSX2 2.8.2 |
| Disk space | About 14 GB after unpacking, 6.2 GB to download |
| Memory | See [Precache](#2-settings-needed) below |

You need your own copy of the game. No game, BIOS or saves are included. The European version and Demento (Japan) are not supported.

## Before and after

![Ruined garden, original and Jefri HD](pictures/ruined-garden.jpg)
![Terrace, original and Jefri HD](pictures/terrace.jpg)
![Stair hall, original and Jefri HD](pictures/stair-hall.jpg)
![Hewie, original and Jefri HD](pictures/hewie.jpg)
![Item menu, original and Jefri HD](pictures/menu.jpg)
![Fountain garden, original and Jefri HD](pictures/fountain-garden.jpg)

Pictures from the running game during testing, at 8x resolution. The optional lighting patch is on in **both** halves, so the difference you see comes from the textures.

## Install

### 1. Textures (needed)

1. Download all four zips from the [Releases page](../../releases/latest). Each one is a normal zip that opens on its own.
2. Close PCSX2.
3. Unpack all four into the `textures` folder of PCSX2. In a normal installation that is `Documents\PCSX2\textures`. They share the same folders, so say yes if Windows asks to merge.

It should end up like this:

```
Documents\PCSX2\textures\SLUS-21075\replacements\rooms\...
Documents\PCSX2\textures\SLUS-21075\replacements\Hewie\...
```

If there is an extra folder with the name of the zip in between, move `SLUS-21075` out of it. If you already have other textures for this game, move them away first.

### 2. Settings (needed)

Right-click the game in PCSX2, choose **Properties**, then **Graphics**:

- **Texture Replacement:** turn on *Load Textures*.
- **Rendering:** set *Trilinear Filtering* to *Trilinear (Forced)*. Without it, hair and other fine lines break up into dots.

*Precache Textures* is optional:

- **Off** starts much lower on memory and grows with the rooms you visit. This is the safer choice for most PCs.
- **On** loads everything at the start and takes about 17 GB of memory. Only for PCs with 32 GB or more.

The small zip "Settings-and-optional-lighting-patch" has a ready-made settings file for `Documents\PCSX2\gamesettings`. Use it only if you have no settings of your own for this game yet, because it would replace them.

### 3. Lighting patch (optional)

Deeper shadows, clearer light and thinner haze. The textures work without it. It ran in test photos of a number of rooms, **not in a full playthrough**, so keep a normal memory card save.

1. Copy the `.pnach` file from the small zip into `Documents\PCSX2\cheats`.
2. In the game's **Properties**, open **Cheats**, turn on *Enable Cheats* and tick all five options.

To remove it, untick them and restart the game. RetroAchievements hardcore mode blocks cheats.

## Remove

Delete `textures\SLUS-21075` and turn the settings back.

## About

Unofficial fan work, not connected to Capcom. The textures were made from the game's own art with AI upscaling and AI redrawing (UltraSharp, FLUX.2 klein and others). Haunting Ground belongs to Capcom. Please share this for free only.
