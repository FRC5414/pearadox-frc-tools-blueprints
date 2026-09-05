# Full-size viewer (the "lightbox")

**Who uses it:** anyone browsing either gallery
**Part of:** Media Library
**Builds on:** `browse-and-search.md`, `public-gallery.md`

## Why it exists

Photos and video needed a full-size view without downloading the file, and
without routing large video through the app's own small web server, which
would be slow and expensive. Embedding the cloud storage provider's own
player solves both: the provider streams the video directly to the visitor,
and the app never touches those bytes at all.

## What it does

- Tapping any tile opens an overlay on top of the grid.
- Images show full size; video plays right there using the storage
  provider's own player, so seeking, quality, and playback controls work
  exactly like they do on that provider's own site.
- Shows the file's name, date, and its tag chips.
- A link to open the original file directly on the storage provider's site.
- Arrow keys or swipe gestures move to the next or previous item in the
  current filtered results, without closing the viewer.
- For members with library access, the same overlay includes the tag editor
  (see `tagging.md`). For reviewers, it also includes publish or unpublish
  controls (see `publishing.md`).
- Tapping outside the media, or pressing escape, closes the viewer.

## How it flows

1. A visitor taps a tile in either gallery.
2. The overlay opens showing that file full size or playing it.
3. The visitor can navigate to neighboring results, view its tags, or close
   it.
4. A member with the right access can also edit tags or publish from here,
   without leaving the overlay.

## Rules and edge cases

- Whether video and full-size images actually load for a signed-in member
  (rather than just the small preview image shown in the grid) can depend on
  whether that member's own account has access to the underlying storage.
  The small preview always works for everyone, because it is copied into the
  app's own storage ahead of time, but full playback embeds the storage
  provider's own viewer, which checks its own separate permission on the
  original file. A team rebuilding this should plan for that gap from the
  start (see `../limitations-and-backlog.md` and the viewer note in
  `../roles-and-access.md`).
- The public gallery's viewer only ever points at published copies of files,
  never at the private originals, so an internal viewing restriction never
  affects what a public visitor can watch.
- File types that cannot be previewed (documents, archives) show a plain
  icon and an "open" link instead of trying to display a preview.

## What it needs to remember

Nothing new. This feature only displays the Asset and Tag records already
described in `data-model.md`.

## What the screen looks like

```
+--------------------------------------------------+
| <               [ media plays here ]            X |
|                                                    |
| file-name.mp4        March 2026                   |
| [camp] [Winter Showcase] [electrical]      Publish |
+--------------------------------------------------+
```

## How to check it works

- [ ] Open a photo and a video from the grid; both display or play inline.
- [ ] Use the next/previous controls; the viewer moves through the current
      filtered results, not the whole library.
- [ ] Open the public gallery's viewer and confirm it never shows a tag
      editor or a publish button, even while signed in as a reviewer.

## Related

- `browse-and-search.md`
- `public-gallery.md`
- `publishing.md`
- `tagging.md`
