# Trash and exact copies

**Who uses it:** reviewers and staff (purge is staff only)
**Part of:** Media Library
**Builds on:** `organize-workspace.md`, `publishing.md`, `drive-indexing.md`

## Why it exists

Cameras and phones produce duplicates, and after an event a lot of photos are
simply not worth keeping. There was no way to remove anything. The team wanted
removal to be safe: a mistaken click must never lose a file, and the app
should never be the thing that deletes team footage for good.

## What it does

- A reviewer removes a photo or video from the Organize toolbar or the
  viewer's details. It moves to the storage drive's own trash, where Google
  keeps it for 30 days.
- A Trash page lists what was removed, who removed it (by display name only),
  and how many days are left. Each item has Restore.
- Staff can purge an item: it disappears from the app at once and its stored
  thumbnail and preview are deleted, and Google deletes the file when its days
  run out. The app itself never deletes a file.
- An Exact copies page finds files with identical bytes (by the checksum and
  size Drive already keeps). It suggests which to keep, moves the other
  copies' hand-added tags onto the keeper, and trashes the rest.
- A published item is unpublished first, then trashed.
- The daily scan posts at most one Slack line when something new is in the
  trash. It carries a count and no names.

## How it flows

1. A reviewer selects items and chooses Remove, with a confirmation.
2. Each is unpublished if needed, trashed in Drive, then marked removed in
   the index. Failures are listed and do not stop the rest.
3. Later, on the Trash page, a reviewer restores one, or staff purge it.
4. For copies, a reviewer opens the page, accepts or changes the suggested
   keeper for each group, and confirms.

## Rules and edge cases

- Drive first, then the index. If Drive refuses, the index is left alone and
  the answer says so.
- Restoring never republishes and never changes review status.
- The daily scan must never move a removal time. Without that rule it would
  restart every 30 day clock each night.
- Never trust a copy group sent from the page. The server reads the files
  again, requires one checksum and one size, and never removes the last live
  copy.
- The suggested keeper is the published one, then an approved one, then the
  one with the most hand-added tags, then the oldest.
- "Removed by" is a display name. A student's login is an ID number and is
  never shown. When no name resolves, it says "someone".
- The Slack message never carries names and its web address is never logged.
- New features that touch the database must not break the app before the
  database change has run. These pages answer "not set up yet" until then.

## What it needs to remember

Each asset remembers when it was removed, by whom, when (if ever) it was
purged, and its file checksum. A small marker remembers which removals the
Slack notice already covered.

## What the screen looks like

```
+--------------------------------------------------+
| Trash                                             |
| [thumb] IMG_0412.jpg  removed by A. Curie  27 days [Restore] |
| [thumb] clip.mp4      removed by someone   3 days  [Restore] |
+--------------------------------------------------+
```

## How to check it works

- [ ] Remove a published photo; it leaves the public page and appears in Trash.
- [ ] Restore it; it returns unpublished.
- [ ] Purge as staff; it disappears from Trash and the library. A non-staff
      reviewer sees no Purge button.
- [ ] Resolve a copy group; one file stays with all hand-added tags.

## Related

- `organize-workspace.md`
- `publishing.md`
- `review-queue.md`
