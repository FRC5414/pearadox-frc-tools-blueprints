# Event photo strip

**Who uses it:** students, mentors, admins (any signed-in team member views it)
**Part of:** The Pearadoc
**Builds on:** `event-series.md`; depends on the team also having a separate photo library tool

## Why it exists

A series page full of hour totals and text is useful but not persuasive. A
handful of real photos from that event, sitting right on the page, makes
the case at a glance and invites the reader to see more.

## What it does

- Shows a small grid of recent photos on a series page, pulled from the
  team's separate photo library tool.
- Matches photos by the event's name, the same name the shared event list
  uses everywhere.
- Clicking any photo, or a "view all" link, opens the full set for that
  event in the photo library tool.
- If there are no matching photos, or the photo tool cannot be reached, the
  whole section is simply left out. The series page never breaks or shows
  an error because of this.

## How it flows

1. A member opens a series page.
2. If any approved photos are tagged with that series' name in the photo
   library, a small grid appears near the bottom of the page.
3. Clicking a photo, or "view all," opens the photo library's own page for
   that event, where the full set lives.

## Rules and edge cases

- This app never uploads, edits, or removes a photo; it only asks the
  photo library for a short-lived link to a thumbnail, then discards that
  link.
- The match is by name, so renaming an event in the shared event list can
  silently break the match until someone retags the photos on the photo
  library's side.
- Only photos already approved for viewing in the photo library show up
  here; nothing still pending review appears.
- A short grid, not the whole album, shows on the series page itself;
  "view all" is how a reader sees everything.

## What it needs to remember

Nothing of its own. Every photo, its thumbnail, and its approval status
live entirely in the separate photo library tool.

## What the screen looks like

A small photo grid near the bottom of a series page.

```
+--------------------------------------------------+
| Photos                          View all in library|
+--------------------------------------------------+
| [img] [img] [img] [img] [img] [img]                |
+--------------------------------------------------+
```

## How to check it works

- [ ] Open a series with tagged photos in the photo library: a grid of
      thumbnails appears.
- [ ] Open a series with no tagged photos: the whole Photos section is
      simply absent, with no error shown.
- [ ] Click a thumbnail: it leads to the photo library's page for that
      event.
- [ ] Confirm a photo still pending review in the photo library never
      appears here (should NOT show up).

## Related

- `event-series.md`
- `../how-we-built-it.md`
