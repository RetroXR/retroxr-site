---
title: Books and magazines
description: PDFs and comics as physical books you hold and page through by hand.
sidebar:
  order: 4
---

Books in RetroXR are not a reader UI. They are objects you pick up, hold, and turn the
pages of.

## Getting books in

Put files into the `books/` folder:

- **Windows**: `%USERPROFILE%\retroxr\books`
- **Linux / macOS**: `~/retroxr/books`
- **Quest**: `/sdcard/Android/data/com.xenu.retroxr/files/books`

Supported: **`.pdf`**, **`.epub`** and **`.cbz`** (a ZIP of `.jpg`, `.png` or `.webp` page
images). CBR and loose image files are not listed.

If you run a [Kavita](/guide/connecting/connectors/kavita/) or
[Komga](/guide/connecting/connectors/komga/) server, connect it and its libraries appear on
the same tab, with no copying.

## Reading one

Open **Spawn** → **Media** → **Books** and click a title. It drops straight into the hand that
clicked.

![The Media tab's Books page, with chips to switch between the books on this device and a connected Kavita server.](../../../../assets/screenshots/menu_spawn_books.png)

Pages are rendered from the file on demand and cached to disk, so the first open of a big
scan takes a moment and every open after that is instant.

## Turning pages

<video src="/video/book_flip.mp4" autoplay loop muted playsinline
	aria-label="A hand grabs the outer edge of a comic page and drags it across; the page folds over to reveal the next spread."
	style="width:100%;border-radius:0.75rem;border:1px solid var(--sl-color-hairline-shade);margin-block:1.25rem"></video>

**In VR**, hover a controller over the outer edge of a page, hold the **trigger**, and
drag the page across. Release past halfway and the turn completes; release short of it and
the page springs back.

Holding the book one-handed, you can also poke the far edge with your other hand and
squeeze **grip** to flip.

**On desktop**, with the book held, `E` is the next page and `Q` the previous one. The
page turns over with the same animation as one dragged by hand, and tapping either key
quickly **riffles** several pages over at once, which is the fastest way to the middle of a long
manual.

A soft-cover book is not a rigid board, either: it hangs, swings and fans in your hand as
you move it, the way a magazine does.

## Book settings

Point at the book and **click the left thumbstick** for a small panel with two controls:

- **Size**: 0.1× to 2.5×, for everything from a pocket manual to a broadsheet. The row
  shows the page's real size in centimeters beside the factor, and the spine scales with
  the book.
- **Half pages**: splits a scanned two-page spread down the middle, so a magazine scanned
  as spreads reads one page at a time.

## Game manuals

If a game has been scraped, its row in **Spawn** → **Games** has a 📖 button that spawns
the manual as a book. Leave it open on the desk next to the TV while you play, which is
what manuals were for.

See [box art and manuals](/guide/connecting/box-art/).

## Putting one down

Set a book on any shelf or desk and it stays there, open at the page you left it. Pick it
back up with **grip**, or with the pointer ray from across the room.
