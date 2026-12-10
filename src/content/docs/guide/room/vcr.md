---
title: VCR and tapes
description: Your video files become VHS tapes you push into a deck.
sidebar:
  order: 2
---

The VCR takes your own video files and plays them onto a television, the same way a
console does. It runs on libVLC, so it handles a wide range of formats including
x265/HEVC.

:::caution[Not on macOS]
The libVLC backend ships with the Quest and Windows builds; the Linux build uses your
system's libVLC (`vlc-libs`). The macOS build has no libVLC, so it has no VCR and no DVD
player.
:::

## Getting a tape

Put video files into the `videos/` folder:

- **Windows**: `%USERPROFILE%\retroxr\videos`
- **Linux / macOS**: `~/retroxr/videos`
- **Quest**: `/sdcard/Android/data/com.xenu.retroxr/files/videos`

Recognized: `.mp4`, `.mkv`, `.avi`, `.webm` and `.mov`, plus a playlist (`.m3u` or `.m3u8`)
of several, which becomes one tape that plays them one after another.

### Label art

A tape wears a label if there is a picture beside its file: `Home Movies.mp4` is labeled
by `Home Movies.png` (or `.jpg`, `.jpeg`, `.webp`) in the same folder, and
`Home Movies spine.png` dresses the spine. A label downloaded from elsewhere drops in as it
is.

## Watching something

1. Open **Spawn** → **Media** → **Videos** and click a file. A **VHS tape** spawns carrying it, the
   same way a cartridge carries a ROM.
2. From **Spawn** → **Room**, spawn a **VCR** from **Electronics** and a **TV** from **TVs**.
3. Run the VCR's A/V lead into the TV. See [plugging things
   in](/guide/playing/plugging-in/).
4. Push the tape into the slot.
5. Press **PLAY**.

![The RETRO XR VCR: a black deck with a tape door, a display window and a row of transport buttons, with a power button in the corner.](../../../../assets/screenshots/obj_vcr.png)

## The buttons

| Button | Does |
| --- | --- |
| `PLAY` `PAUSE` | Transport |
| `STOP` | Stops, and ejects to a blank deck |
| `<<` `>>` | Rewind and fast-forward |

The deck has a glowing counter display, because of course it does.

You can also drive it from across the room with the [TV remote](/guide/room/tv-remote/).

## Sound and picture

The video renders onto whichever TV the VCR is plugged into, and the **television's** own
volume and power buttons control it, exactly as they do for a console. Picture but no
sound is usually the set's volume, not the deck's.
