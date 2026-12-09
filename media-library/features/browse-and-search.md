# Browse and search the internal library

**Who uses it:** team members with library access
**Part of:** Media Library
**Builds on:** `public-gallery.md` (the same grid and filters, opened up to
everything, not just published items)

## Why it exists

The old way of finding a photo was digging through a folder tree: by year,
then by event, then hoping you remembered which folder held it. That works
until you want "every mentoring photo, any year" or "everything from one
event, regardless of what folder it physically sits in." A folder tree can
only be sorted one way at a time. Tag filters solve both at once, because
they are just two different questions asked of the same pile of files.

## What it does

- The page opens with cover tiles for events, categories, and seasons (see
  `albums.md`), then photos in justified rows (each row fills the width, with
  photos keeping their shape).
- A segment switches between all, photos only, and videos only. Filters live
  in a collapsible panel beside search.
- The filters, the search, and the open photo are all carried in the page
  address, so any view can be shared as a link and Back works as expected.
- Reviewers can tick tiles to select many at once (long press on a phone,
  shift-click for a run).
- There is no folder browsing anywhere in the interface. Every photo, video,
  or file is found only through tag filters and search.
- One filter row per kind of tag: activity, year, exact event, subject,
  robot, and (for reviewers) whether something is already public.
- Each row shows the most common values with a count next to each, a way to
  see more values in that row, and a small box to jump straight to any tag
  by typing part of its name.
- Filters combine: picking two activities shows anything matching either one;
  picking an activity and a year narrows to both at once.
- A general search box matches file names and tag values.
- Scrolling down loads more results automatically, newest first.
- Hovering (or tapping, on a phone) a filter row's label shows a one-line
  explanation of what that kind of tag is for.

## How it flows

1. A signed-in member with library access opens the internal library.
2. Filter rows appear, built from every tag that exists across the whole
   library.
3. The member taps chips, types a search term, or both.
4. Results update; scrolling loads more.
5. Opening a result leads to the full-size viewer (`photo-viewer.md`),
   where tagging and (for reviewers) publishing happen.

## Rules and edge cases

- No folder view exists anywhere, even though the files are still organized
  into folders behind the scenes for the people producing the media. This is
  deliberate: once tags are the whole system, "everything from any year" and
  "everything from one event" are the same kind of question, and no single
  hierarchy has to win. A library that also holds non-photo files (documents,
  brand assets) makes this sharper, since a single file can honestly belong
  to two different groupings a tree could never represent at once.
- A brand-new tag value someone has only just proposed, and that no reviewer
  has approved yet, never shows in these filter rows and never affects a
  count. A stranger cannot browse to a value nobody has signed off on (see
  `tag-suggestions.md`).
- Only approved, non-removed files appear here. Anything waiting on review,
  or rejected, lives only in the review queue (`review-queue.md`).
- A filtered view can be shared as a link, so a member can send a teammate a
  link that opens the library already narrowed to one event or tag
  combination.
- A library with many thousands of files needs its "read everything" queries
  to page through results in batches rather than trusting one request to
  return the whole table; the shared database this pattern relies on
  silently cuts off very large single reads (see
  `../limitations-and-backlog.md`).

## What it needs to remember

Nothing beyond the shared Asset and Tag records in `data-model.md`. This
feature is entirely a way of asking questions of that data; it adds no new
memory of its own.

## What the screen looks like

```
+--------------------------------------------------+
| Media Library                 [Upload] [Sign out] |
+--------------------------------------------------+
| Activity: camp(12) outreach(4) [+more]  Year: 2026|
| Event: Winter Showcase(9)  Subject: electrical(6) |
| Find a tag...                                     |
| Search files or tags...                           |
+--------------------------------------------------+
| [thumb] | [thumb] | [thumb] | [thumb]              |
| [thumb] | [thumb] | [thumb] | [thumb]              |
| ... (loads more on scroll) ...                     |
+--------------------------------------------------+
```

## How to check it works

- [ ] Combine two filters from different rows; results match both.
- [ ] Search a partial file name; matching files appear.
- [ ] There is no way to browse by folder anywhere in this page.
- [ ] A pending, not-yet-approved upload never appears in these results.

## Related

- `public-gallery.md`
- `photo-viewer.md`
- `tagging.md`
- `drive-indexing.md`
