# Haunting Ground - Jefri HD

HD textures for **Haunting Ground** (PS2) on the PCSX2 emulator: 4,540 texture files covering rooms, characters, items, maps, letters, menus and subtitles, plus a 60 fps patch.

**[Download it from the Releases page](../../releases/latest)**

| | |
|---|---|
| Game version | American only: **SLUS-21075**, CRC **901AAC09** |
| Emulator | Made and tested with PCSX2 2.8.2 |
| Disk space | About 14 GB after unpacking, 6.5 GB to download |
| Memory | See [Precache](#2-settings-needed) below |

You need your own copy of the game. No game, BIOS or saves are included. The European version and Demento (Japan) are not supported.

## Before and after

![Ruined garden, original and Jefri HD](pictures/ruined-garden.jpg)
![Terrace, original and Jefri HD](pictures/terrace.jpg)
![Stair hall, original and Jefri HD](pictures/stair-hall.jpg)
![Hewie, original and Jefri HD](pictures/hewie.jpg)
![Item menu, original and Jefri HD](pictures/menu.jpg)
![Fountain garden, original and Jefri HD](pictures/fountain-garden.jpg)

Pictures from the running game during testing of version 1.0, at 8x resolution. An extra lighting patch, which is not part of this download, is on in **both** halves, so the difference you see comes from the textures.

## Install

Coming from version 1.0? Delete `Documents\PCSX2\textures\SLUS-21075` first, and untick and delete the old lighting patch. It clashes with the new Jefri HD patch.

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

### 3. Jefri HD patch (needed for the HD items)

It gives 60 fps, steady clothes and hair at 60 fps, and the HD item pictures. **It has to be switched on.** Without it, many item pictures stay in PS2 quality.

1. Download `Jefri-HD-patch-and-settings-1.1.zip` and copy the `.pnach` file from its `cheats` folder into `Documents\PCSX2\cheats`.
2. In the game's **Properties**, open **Cheats**, turn on *Enable Cheats* and tick **Jefri HD patch**. Don't tick another 60 fps patch beside it.
3. Start the game fresh and load a memory card save.

To remove it, untick it and restart the game. RetroAchievements hardcore mode blocks cheats.

The same zip has a ready-made settings file for `Documents\PCSX2\gamesettings` that switches on everything from steps 2 and 3. Use it only if you have no settings of your own for this game yet, because it would replace them.

## Remove

Delete `textures\SLUS-21075`, untick the patch and turn the settings back.

## Credits

The 60 fps part of the patch is [Haunting Ground - 60 FPS Patch](https://github.com/MetehanDemirel/Haunting-Ground-PS2) v1.1 by MetehanDemirel, used under the MIT licence. The full licence text is inside the patch file.

## About

Unofficial fan work, not connected to Capcom. The textures were made from the game's own art with AI upscaling and AI redrawing (UltraSharp, FLUX.2 klein and others). Haunting Ground belongs to Capcom. Please share this for free only.
