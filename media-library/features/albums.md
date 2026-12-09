# Albums over tags

**Who uses it:** anyone browsing; reviewers pick covers
**Part of:** Media Library
**Builds on:** `browse-and-search.md`, `tagging.md`

## Why it exists

The old photo hosting site was a shelf of albums, and people missed that:
filters are powerful but they do not invite browsing. Real folders were ruled
out (see `how-we-built-it.md`). So an album is simply one tag value shown as a
cover tile. Opening it applies that filter and shows a hero for it.

## What it does

- The home view shows rows of cover tiles above the photos: events (newest
  first, the first handful with a "show all"), categories, and seasons.
- A category or season album shows the events inside it when there are two or
  more. An event album shows no sub-tiles. A search or other filter set shows
  none.
- A tile has a cover photo, a name, and a count. A tile with no cover shows a
  plain brand-colored fill.
- Opening a tile is one history entry, so Back returns to where the person
  was. The tile is a real link, so it opens in a new tab too.
- An album page has its own hero using the cover photo.
- A reviewer picks an album's cover from a photo's details panel, and can
  remove the pick.

## How it flows

1. A visitor sees tiles for events, categories, and seasons.
2. Clicking one narrows the whole page to that tag value and changes the hero.
3. A reviewer inside an album opens a photo and chooses "use as cover".
4. The tile and hero change right away.

## Rules and edge cases

- An album is never stored as a thing. The only thing remembered per album is
  the optional picked cover. Delete the tag value and the album is gone.
- The cover is the picked photo only while that photo still carries the
  album's tag, is visible to the viewer, and has a thumbnail. Otherwise it is
  the newest photo in the album that has a thumbnail.
- On the public page every cover is chosen from published photos only. A
  reviewer's pick of an unpublished photo applies inside the library, and the
  public page keeps choosing its own until that photo is published.
- Tiles are drawn only from counts loaded for the view on screen, never from
  the view just left, or a tile would flash wrong numbers during a change.
- The three album kinds are named in more than one place (the app, the
  database rules, and the list queries). Change them together.

## What it needs to remember

For each album that has a picked cover: which kind and value it is for, and
which photo was picked. Facet counts also carry the newest date in each album
so tiles can be ordered.

## What the screen looks like

```
+--------------------------------------------------+
| EVENTS                                            |
| [cover]        [cover]        [cover]   [cover]   |
| Event A  24    Event B  11    Event C 9  Event D  |
| SEASONS                                           |
| [cover] 2026   [cover] 2025   [cover] 2024        |
| PHOTOS AND VIDEOS ... (justified rows)            |
+--------------------------------------------------+
```

## How to check it works

- [ ] Click an event tile; the grid shows only that event and Back returns.
- [ ] As a reviewer, pick a cover; the tile and hero change at once.
- [ ] On the public page, an album whose picked cover is unpublished shows a
      published photo instead.
- [ ] A student without review rights sees no cover controls.

## Related

- `photo-viewer.md`
- `organize-workspace.md`
- `public-gallery.md`
