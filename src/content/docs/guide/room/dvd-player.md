---
title: DVD player
description: Play your own DVD images with real disc menus and chapters, on a TV you wired up yourself.
sidebar:
  order: 1
---

The DVD player is a deck you plug into a television, exactly like a console. It plays
**your own** disc images, with the disc's real menus, chapters, audio tracks and
subtitles, driven by libVLC and its `libdvdnav` / `libdvdread` plugins.

:::caution[Not on macOS]
The libVLC backend ships with the Quest and Windows builds; the Linux build uses your
system's libVLC (`vlc-libs`). The macOS build has no libVLC, so it has no DVD player and
no VCR.
:::

## Getting a disc in

Put your image into the `dvd/` folder:

- **Windows**: `%USERPROFILE%\retroxr\dvd`
- **Linux / macOS**: `~/retroxr/dvd`
- **Quest**: `/sdcard/Android/data/com.xenu.retroxr/files/dvd`

Two things are recognized: a folder containing a `VIDEO_TS/` directory, or a standalone
`.iso` or `.img` file.

## Playing one

1. Open the menu, go to **Spawn** → **Media** → **DVDs**, and click a title. A **disc** spawns
   carrying that image, the same way a cartridge carries a ROM.
2. From **Spawn** → **Room**, spawn a **DVD Player** from **Electronics** and a **TV** from
   **TVs**.
3. Run the player's A/V lead into the TV, the same cable the consoles use. See
   [plugging things in](/guide/playing/plugging-in/).
4. Put the disc into the player's slot.
5. Press **PLAY**.

Inserting a disc never starts playback on its own. You press play, like you would have.

## The case

A row in **Spawn** → **Media** → **DVDs** also has a **case button** just left of the name. It
spawns the DVD in a black keep case with the disc on the hub. The paper is your own
pictures, found by name:

| DVD | Front | Back | Spine |
| --- | --- | --- | --- |
| A folder | `cover`, `folder`, `front` or `album` inside it | `back` inside it | `spine` inside it |
| An `.iso` or `.img` file | `Name.png` beside it | `Name back.png` beside it | `Name spine.png` beside it |

`.png`, `.jpg`, `.jpeg` and `.webp` all work. **A front picture wider than it is tall is
the whole sleeve**, laid out back, spine, front, which is how DVD covers are usually
scanned, so one image covers the entire case.

Whatever is missing gets RetroXR's own paper with the title on the front and spine. The
pictures are read when the case appears, so one you add later shows on the next case. The
disc itself still has a plain face.

The case opens, latches and saves like a game's. See [game cases](/guide/playing/game-cases/).

![The RETRO XR DVD player: a black deck with a disc tray, a display window, transport buttons and a menu navigation cluster on its front panel.](../../../../assets/screenshots/obj_dvd.png)

## The buttons on the deck

| Button | Does |
| --- | --- |
| `PLAY` `PAUSE` `STOP` | Transport |
| `EJECT` | Takes the disc back out |
| `<<` `>>` | Rewind and fast-forward scan |
| `\|<<` `>>\|` | Previous and next chapter |
| `MENU` | Back to the disc's root menu |
| `UP` `DOWN` `LEFT` `RIGHT` `SEL` | Navigate the disc's own menus |
| `LANG` `SUB` | Cycle audio and subtitle tracks |

Point at the player and **click the left thumbstick** to open a floating panel that picks
audio and subtitle tracks by name, rather than cycling blindly through them.

## From across the room

You do not have to walk over to the deck. Spawn a **TV Remote** from **Spawn** → **Room** → **Electronics**,
point it at the player, and the same controls appear above it, including the disc-menu
cluster. See [the TV remote](/guide/room/tv-remote/).

## Sound and picture

The video renders onto whichever TV the player is plugged into. The **television's** own
volume and power controls drive the player's audio and screen, just as they do for a
console. If you have picture and no sound, check the set's volume before the deck's.
