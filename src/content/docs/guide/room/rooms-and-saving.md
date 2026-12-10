---
title: Rooms and saving your layout
description: The rooms you can play in, and how to keep an arrangement you have built.
sidebar:
  order: 6
---

## The rooms

RetroXR gives you somewhere to put all this. Switch rooms from **Room** → **Rooms**.

![The Room page's Rooms tab, showing each room as a picture: the 90s Bedroom, the Starlight Arcade and a living room with a desk by the window.](../../../../assets/screenshots/menu_scene.png)

- **Arcade room**: the default space. It does not come with a table; spawn
  one from **Spawn** → **Room** → **Furniture** and put it where you want it.
- **Cozy den**: a lounge, with a corner TV stand and somewhere to sit.
- **Bedroom**: a bedroom with a desk, a bed, bookcases and a wardrobe. Outside the window
  is a 90s street, with swaying trees, the neighbors' lit windows and porch lamps. Its vinyl
  blinds tilt with a working wand, and a three-gang wall switch runs the lights and the
  ceiling fan. On a headset the room's lighting follows the time-of-day lever and the
  blinds.
- **Test hallway**: a long hall of pre-cabled stations, one per generation. Useful for
  trying a lot of systems quickly without wiring each one.
- **Passthrough**: your actual room, in AR, with the hardware placed into it. On Quest it
  can use Meta's room data, so objects know where your furniture is: **furniture mode** by
  default, or the full **room mesh** on a Quest 3. Quest asks for permission the first time
  you enter passthrough, and the options are on **Options** → **General**.

The **Room** page's room and slot cards show pictures of each room.

Rooms have working props: light switches, a pull-cord lamp, a ceiling fan, blinds, string
lights, and a bin for things you are finished with.

:::note[Every room is a placeholder]
All of these are stand-ins. They are somewhere to put your hardware, not finished
environments, and the room you actually want to play in has not been built yet.

**If you model, this is where help would go furthest.** Rooms are a bigger, more visible
win than any single console shell, and there is no existing art to match. The one rule is
that everything must be free of trademarked text and images, and licensed so the project
can ship it.

Say hello on [Discord](https://discord.gg/pgUkRhafca) or open an issue on
[GitHub](https://github.com/RetroXR/RetroXR/issues).
:::

## Saving a layout

Wiring a console to a TV, plugging in a controller and setting it all out takes a few
minutes, and you should only have to do it once.

The **Room** page saves the whole arrangement into a slot and restores it later. That
covers every object, where it is, and what is plugged into what.

Save slots are **per room**, so a layout saved in the den does not appear in the bedroom's
list.

:::note
When a saved layout is restored, everything is placed before physics is allowed to act on
it, so the room assembles itself rather than raining onto the floor. Cables re-lay
themselves to follow their plugs.
:::

A restored layout also brings back **which input each TV was showing**, so a set you left
on the console's input comes back on it rather than on a blank channel.

:::note[A loading screen]
A room change shows a loading screen while the new space is built, rather than the app
appearing to hang.
:::

## Posters

Anything you drop into your `posters/` folder becomes a **poster you can stick to things**,
such as walls, the side of a console or the front of the TV stand. Pick one up, hold it against a
surface and let go, and it stays; peel it off to move it. Posters are saved with the room.

Posters are deliberately basic. See [adding your games](/guide/adding-games/)
for where the folder lives.

## Autosave

Layouts can be kept automatically, so quitting and coming back puts you where you left
off rather than in an empty room.

:::caution[Needs an in-headset pass]
The room list and the save/restore model are read from the code. The exact controls on the
**Room** page (slot naming, how many slots, and the autosave toggle's location) have not
been checked against a running build.
:::
