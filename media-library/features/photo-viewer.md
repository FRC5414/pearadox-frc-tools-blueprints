# Photo and video viewer

**Who uses it:** anyone browsing either gallery
**Part of:** Media Library
**Builds on:** `browse-and-search.md`, `public-gallery.md`

## Why it exists

Photos and video need a full-size view without downloading the file, and
without sending large video through the app's own small web server. The first
version simply embedded Google Drive's own preview frame. That worked, but
the frame signs the visitor in with their own Google account, so a team
member who was not a member of the storage drive saw thumbnails everywhere
and an access-denied page the moment they opened one. The viewer now shows a
larger stored copy of each photo itself and keeps Drive's frame only as a
fallback and for video.

## What it does

- Opens full screen over the grid, always on a dark background so the photo
  is the brightest thing on the screen.
- A photo shows its small thumbnail at once, then swaps in a larger preview
  (about 1600 pixels on the long side) that the app stored ahead of time. No
  Drive access is needed to see it.
- Video, other file types, and any photo with no stored preview use Drive's
  own player frame, so seeking and quality controls work as on Drive itself.
- Moves through the current results with arrow keys, round buttons, a swipe,
  or a strip of small thumbnails along the bottom. Near the end of what has
  loaded it asks for the next page by itself.
- A slideshow button steps through photos on a timer and stops at the end.
- A details panel (a column beside the photo on wide screens, a bottom sheet
  on phones) shows name, date and time, pixel size, file size, video length,
  and tags grouped by kind. Clicking a tag shows everything with that tag.
- Members see the tag editor there, and reviewers see publish, unpublish,
  remove, and "use as cover" (see `tagging.md`, `publishing.md`,
  `albums.md`, `trash-and-exact-copies.md`).
- Share copies a link that opens that one photo. The public page also offers
  Download. Full screen is a button.

## How it flows

1. A visitor taps a tile. The viewer opens and the page address changes to
   point at that photo.
2. The visitor moves through neighbors, opens details, or starts the
   slideshow.
3. Back, escape, or the close button leaves the viewer and returns to the
   same place in the grid.

## Rules and edge cases

- Every screen must work when a photo has no stored preview. A preview may be
  missing because the photo is new, a video, or over the storage budget, so
  the fallback frame is a normal path, not an error.
- The stored previews are derived data with a hard storage budget. They share
  a small free storage allowance with other tools, so the app stops making new
  ones when the budget is reached and says so in its scan summary.
- Opening a photo adds one browser history entry and stepping between photos
  replaces it, so Back closes the viewer instead of walking back through every
  photo.
- The public viewer only ever points at published copies, never at private
  originals, and never shows a tag editor or a publish button, even to a
  signed-in reviewer.
- A link to one photo must work even when that photo is not on the loaded
  page, so there is a separate single-item lookup that follows the same
  visibility rules as the list.
- Previews are made only for approved photos, so a queue full of unreviewed
  guest uploads cannot use up the storage budget.

## What it needs to remember

Each asset remembers whether it has a stored preview and how big it is. Nothing
else is new.

## What the screen looks like

```
+------------------------------------------+--------------+
| IMG_0412.jpg      [Slideshow][Share][Full]| Details      |
|                                           | date, size   |
| <   [ photo, large preview ]   >          | Event: ...   |
|                                           | [Add a tag]  |
| [thumb][thumb][thumb][*thumb*][thumb]     | [Publish]    |
+------------------------------------------+--------------+
```

## How to check it works

- [ ] Open a photo as a member who is not in the storage drive's access
      group; it shows full size.
- [ ] Open a video; Drive's player appears and plays.
- [ ] Step with arrow keys and swipe; Back closes the viewer in one press.
- [ ] Open a copied photo link in a private window on the public page; only
      published photos open, and no editing controls appear.

## Related

- `browse-and-search.md`
- `albums.md`
- `drive-access-group.md`
- `drive-indexing.md`
