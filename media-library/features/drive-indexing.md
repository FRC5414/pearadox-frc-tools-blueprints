# Indexing the shared drive

**Who uses it:** runs automatically; mentors trigger it by hand and manage
its rules
**Part of:** Media Library
**Builds on:** nothing (this is the foundation everything else reads from)

## Why it exists

Members already drop large batches of files (a memory card's worth of video,
an exported folder of edited photos) straight into shared cloud storage.
Requiring everyone to also use a web form to "officially" add each file would
make bulk work painful and would make the app a bottleneck on the media
team's actual workflow. So the app is built as something that watches and
reads storage, rather than the only door in.

## What it does

- On a daily schedule, and on demand from an admin "rescan" button, the app
  scans the shared storage folder tree: fully the first time, then only
  what changed since the previous scan.
- New files get an entry in the tag index automatically. Moved, renamed, or
  removed files are updated to match. A file that reappears after being
  removed comes back too.
- Tags are worked out automatically for every file from its folder location,
  using two layers: first, any admin-defined rule that says "anything under
  this folder path gets these tags," then a set of simple defaults (the top
  folder name becomes a rough activity tag, a folder that looks like a year
  becomes that year).
- If nothing set a "what year is this from" tag, it falls back to the file's
  own built-in capture date, corrected for photos using the date baked into
  the image itself.
- A small preview image is fetched once, already sized correctly, straight
  from the storage provider at index time. The app never generates or
  resizes images itself.
- Freshly uploaded video sometimes has no preview image ready yet; the next
  scan retries until one exists.
- Manually added tags are never touched by a rescan. Only the automatically
  derived ones get refreshed.
- The rule editor guides what you type rather than trusting free text: the
  folder-path part of a rule suggests real folder names that exist in
  storage today, and warns when what you typed matches nothing at all, so a
  rule that quietly tags zero files gets caught immediately.

## How it flows

1. A scheduled job runs once a day automatically, catching anything added
   directly to shared storage since the last run.
2. A mentor can also trigger an immediate scan from an admin screen.
3. The scan lists new or changed files and matches each one against the
   tagging rules and defaults described above.
4. New or changed entries are saved; anything no longer present is marked
   removed (the original file in storage is untouched).
5. Missing preview images are fetched where one is now available.
6. Every browsing page reflects the refreshed index right away.

## Rules and edge cases

- Files uploaded through the app's own upload form live in a folder the app
  manages itself, and that folder is deliberately excluded from the
  folder-name tagging rules above. Only a file's own capture date, or an
  explicit admin rule, can tag it. Without this exclusion, the app's own
  filing scheme (a folder per year, per link, per person) would turn into
  permanent, wrong tags on every single upload. That is exactly what
  happened once, and this rule is the fix.
- A rule that assigns the "exact event" kind of tag must point at an entry
  from the team's single shared list of events (see the portal dependency in
  `../how-we-built-it.md`), never a made-up name, so one folder-wide rule can
  never mass-tag hundreds of files with an event that does not really exist.
- A file that a bulk migration copies into shared storage must never let the
  copy's brand-new timestamp overwrite an already-known capture date or an
  already-known uploader on the file it replaces. Cloud storage reports a
  copy as freshly created by whoever ran the copy, and trusting that would
  silently move a file's whole era, and erase who actually contributed it,
  every time a background migration ran. This is why "when did this happen"
  can only move forward from a file's own embedded date, never backward, and
  "who added this" is set once, the first time a file is ever seen, and
  never changed again after that.
- The design allows more than one storage location (each is tracked and
  reconciled on its own, and one can be paused while its files are being
  moved). The team now runs a single shared drive: older personal folders
  were copied into it by the server, keeping each file's identity so every
  tag and thumbnail survived, and the copy was checked file by file before the
  index pointed at the new place.
- The scan also stores a larger preview for each approved photo (see
  `photo-viewer.md`), at most a few per scan, and notices files that went to
  Drive's trash. It never changes the removal time the app already recorded.
- A new file found under the app's own upload area that nobody recorded is
  filed as waiting for review, never approved, and the scan never changes the
  review status of a file it already knows.
- Reads across "every file in the library" page through results in batches,
  because a single request to the shared database can be silently cut off
  well before it reaches the true end of a large table.

## What it needs to remember

- **A source**: a storage location the library watches, and how far the
  last scan got.
- **An asset**: see `../data-model.md`.
- **A tag rule**: a folder-path pattern and the tags it should apply to
  anything under it.

## What the screen looks like

The admin rule editor: a simple list of path-to-tags rules.

```
+--------------------------------------------------+
| Automatic tagging rules            [+ Add rule]   |
+--------------------------------------------------+
| Path: Winter_Camp/...   -> activity: camp,        |
|                            event: Winter Showcase |
|                                          [Delete]  |
| Path: Outreach/...      -> activity: outreach     |
|                                          [Delete]  |
+--------------------------------------------------+
| [Re-derive all tags]                              |
+--------------------------------------------------+
```

## How to check it works

- [ ] Drop a new file directly into shared storage; it appears in the
      library after the next scan (or pressing rescan).
- [ ] Rename a folder many files live in; those files' automatic tags update
      to match.
- [ ] Add a manual tag to a file, then run a rescan; the manual tag survives.
- [ ] A file uploaded through the app's own upload form never picks up an
      activity tag named after the app's own filing folder.
- [ ] Run a migration or copy of an existing file; its capture date and
      credited uploader do not change.

## Related

- `uploading.md`
- `tagging.md`
- `browse-and-search.md`
