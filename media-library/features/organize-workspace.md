# Organize workspace

**Who uses it:** reviewers and staff, on a laptop
**Part of:** Media Library
**Builds on:** `tagging.md`, `bulk-tagging.md`, `albums.md`

## Why it exists

Reviewers sort hundreds of photos after an event. The library grid is built
for finding and looking, so every action there took several taps. A student
prototyped a drag-and-drop screen for sorting, and the team built it as a
separate workspace so the browsing pages could stay simple.

## What it does

- A sidebar lists events, categories, and seasons with counts. Clicking a row
  scopes the grid to that one album.
- The grid is square tiles where selecting is the default: click, Ctrl click
  for several, Shift click for a run, or tick the circle.
- Dragging the selection onto an event or category row tags every selected
  photo with it.
- One Tags dialog adds and removes tags for the whole selection.
- Publish and Unpublish run behind the same judgment dialog as everywhere
  else. Make cover sets the album's cover.
- A Remove button sends the selection to the trash (see
  `trash-and-exact-copies.md`).
- A search box and two menus (photos or videos, public or internal) narrow
  the scope.
- A Clean up block in the sidebar links to the Trash and Exact copies pages
  with counts.

## How it flows

1. A reviewer opens the workspace and picks an event in the sidebar.
2. They select the photos that belong elsewhere or are missing a tag.
3. They drag them onto another row or open the Tags dialog.
4. The grid updates in place and a toast reports what was changed and what
   was skipped.

## Rules and edge cases

- The workspace shares its paging, request loops, and tag vocabulary with the
  library. Fixing paging or a batch loop is done once, not twice.
- Taking a tag off removes only tags a person added by hand. The gallery data
  cannot tell a hand-added tag from an automatic one, so the page changes only
  the photos the server confirms and reports the ones it kept.
- The scope is at most one album plus the menus and search, so changing scope
  is always one request.
- The workspace is always dark and a page theme must not restyle it.
- It is for reviewers only. Someone without the review role gets a plain
  refusal, and shared upload computers are refused.
- It is a desktop tool. It should not break on a phone, but it is not
  designed for one.

## What it needs to remember

Nothing new. It writes the same tags, publish state, and cover picks as the
other screens.

## What the screen looks like

```
+------------+-------------------------------------+
| EVENTS     | 3 selected  [Tags][Publish][Cover][Remove] |
| Event A 24 | [ ][x][x][ ][x][ ]                   |
| Event B 11 | [ ][ ][ ][ ][ ][ ]   (squares)       |
| SEASONS    |                                      |
| CLEAN UP   |                                      |
+------------+-------------------------------------+
```

## How to check it works

- [ ] Select three photos and drag them onto an event row; each now carries
      that tag.
- [ ] Remove a hand-added tag from a selection; automatic tags stay.
- [ ] A student with no review role cannot open the workspace.

## Related

- `bulk-tagging.md`
- `albums.md`
- `publishing.md`
