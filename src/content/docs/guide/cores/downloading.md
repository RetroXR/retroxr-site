---
title: Downloading & managing cores
description: Install a core, choose which one each system uses by default, and change its options.
sidebar:
  order: 2
---

Everything here lives on the menu's **Cores** page, which has three tabs.

## Download

A scrollable grid of every system RetroXR knows about, each showing how many cores are
available for it.

![The core downloader, on the Cores page's Download tab: Download All Recommended and Update All Cores buttons above systems grouped by maker, each tile showing how many cores it has.](../../../../assets/screenshots/cores_scrolled.png)

Pick a system, pick a core, and it downloads in the headset. No PC, no unzipping, no
copying files.

Where a system has an obvious best choice it is marked **recommended**.

## Manager

Once you have more than one core for a system, this is where you say which one it launches
with. Systems are shown as a grid, each labeled with its current default.

![The core Manager: systems grouped by maker, each tile labeled with the core it launches with.](../../../../assets/screenshots/cores_manager.png)

This is also where **core options** live. Every core exposes its own settings, such as region,
video filters, accuracy trade-offs and controller emulation, and you can change them here,
or reset them back to the core's defaults if you have made a mess.

## BIOS / Extras

Which systems need firmware, which files exactly, and whether each is required or
optional. It has [its own page](/guide/cores/bios/).

## Where all of this actually lives

Everything the **Cores** page touches is written into one folder, `libretro/`:

| Platform | Path |
| --- | --- |
| Windows | `%USERPROFILE%\retroxr\libretro` |
| Linux / macOS | `~/retroxr/libretro` |
| Quest | `/data/user/0/com.xenu.retroxr/files/libretro`, the app's **internal** storage, browsable as `libretro/` in the [web file manager](/guide/adding-games/) |

On Quest this is worth reading twice: `libretro/` is **not** next to your games on
`/sdcard`. It is inside the app's private storage, which is why `adb push` and SideQuest's
file browser cannot see it. The web file manager is the way in.

### What each folder is for

| Folder | What it holds | Do you touch it? |
| --- | --- | --- |
| `cores/` | The emulator cores themselves, one file each. | **No.** Download them here. A core dropped in by hand is never registered in the manifest, so nothing will use it. |
| `system/` | BIOS and firmware, **in a subfolder per core**. | Sometimes. This is the one folder you may legitimately need to open. See [BIOS files](/guide/cores/bios/). |
| `core_assets/` | Asset packs some cores need, also per core. | No. The downloader fills these. |
| `core_options/` | Your settings for each core, written when you change something in Manager. | Prefer resetting from the Manager over editing the file. |
| `save/` | Battery saves and memory cards. See [game saves](/guide/connecting/saves/). | Back it up; don't hand-edit it. |
| `temp/` | Scratch. A core is copied here before it runs, so two machines can run the same core without treading on each other. | Nothing here is worth keeping. |

And three files at the top level:

| File | What it is |
| --- | --- |
| `cores_manifest.json` | What is available to download, and what you already have. |
| `core_defaults.json` | Which core each system launches with, as written by the Manager. |
| `firmware_state.json` | A hash cache for BIOS checking. Presence is always re-read from disk, so deleting this changes nothing except that files get re-hashed. |

### The per-core rule

`system/` and `core_assets/` are keyed **by core name**, not by system:

```
libretro/system/mednafen_psx_hw/scph5500.bin
libretro/core_assets/ppsspp/...
```

So installing a second core for a machine gives you a second, empty firmware folder. That
is the usual reason a game that ran fine yesterday boots to a black screen after you
switched cores.

Saves are the exception. Cartridge saves and memory cards are filed **by
system**, so they follow the game to a different core. The exception is the Nintendo 64, 64DD
and Famicom Disk System, whose cores cannot read each other's files. See
[the libretro folder](/guide/cores/libretro-folder/#save).

## Updating and removing

Cores can be re-downloaded to pick up a newer build, and removed when you no longer want
them. A system with no core installed simply cannot be spawned, and that is the constraint
you are managing.

You can **delete cores and BIOS files from inside the headset**, from the
same screens you installed them on, rather than going back to a PC to reclaim the space.
The storage screen will also clear out **orphaned metadata**, meaning box art and scraped details
left behind by games that are no longer there.

:::note
Changing the default core for a system keeps your cartridge saves and memory cards, because they
belong to the system, not the core. **Savestates** do not move: a savestate is a dump of
one core's internal state, and another core cannot read it. Nintendo 64, 64DD and Famicom
Disk System saves are also still per core.
:::
