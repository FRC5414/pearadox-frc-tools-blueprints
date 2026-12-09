# Uploading

**Who uses it:** members with upload access
**Part of:** Media Library
**Builds on:** `drive-indexing.md`, `tagging.md`

## Why it exists

Video files are large, and a small web server cannot reliably receive them
in one request. Uploading also needed at least a little organization
enforced right at the moment of upload, unlike a bare drop into storage,
because the details that matter most (which event, what happened) are
freshest in the uploader's head at that exact moment.

## What it does

- A member with upload access picks one or more files (photos, video, or
  documents) from their device and sends them straight into shared cloud
  storage. The files never pass through the app's own server, so even large
  video uploads reliably.
- At least one tag is required before an upload can start, so nothing lands
  completely unsorted. An upload link (`upload-links.md`) can supply that
  requirement automatically.
- Because video carries no built-in capture date, uploaders can set the year
  the footage is actually from. Leaving it blank lets photos sort themselves
  out later from their own embedded date.
- After a batch finishes, an optional second step shows a quick preview of
  exactly what was just uploaded and lets the uploader add specific tags to
  individual files right there, using the files still sitting in the
  browser's own memory, so nothing needs to be re-downloaded to preview it.
- Staff uploads are approved automatically. Anyone else's uploads wait for a
  quick look from a reviewer before joining the shared library (see
  `review-queue.md`).
- One sitting holds hundreds of files. They are sent in small groups, each
  group saved as it finishes, so a closed tab or dropped connection loses at
  most one group, and pressing Upload again carries on without sending any
  file twice.
- On a computer, files or a whole folder can be dragged anywhere onto the
  page. The tap picker stays for phones.
- Files the server would refuse, duplicates, and anything past the limit are
  skipped and the page says which.
- Camera formats a browser reports no type for (360 camera files, action
  camera clips, raw photos) are accepted by recognizing their extension.
- A progress indicator shows per-file status.

## How it flows

1. A member with upload access opens the upload page, sometimes through a
   shared upload link (`upload-links.md`).
2. They pick files, add the required tag or tags (skipped if a link already
   supplies them), and optionally set a year override for older material.
3. Files upload directly to shared storage; progress shows per file.
4. A summary screen shows what was added, with an optional prompt to tag
   individual files right away.
5. Depending on who uploaded, the files either appear in the shared library
   right away or sit in the review queue first.

## Rules and edge cases

- The required-tag rule is satisfied automatically by an upload link's fixed
  tags, so someone sharing that link never has to explain tagging to whoever
  they send it to.
- A year override, once set, is recorded as a manual fact that automatic
  detection never later overwrites, even if the file's own embedded date
  eventually disagrees.
- Tagging during the optional second step follows the exact same rules as
  tagging anywhere else in the tool (see `tagging.md` and
  `tag-suggestions.md`). Nothing about a file being freshly uploaded changes
  those rules.
- A file that already reached storage is never uploaded again, only recorded.
  That one rule is what makes stopping and resuming safe.
- New uploads are filed under a fixed folder name for the group, never under
  the uploader's login, because a student's login is an ID number.
- Large files being unable to pass through a small serverless function is
  exactly why uploads go straight from the uploader's own device to storage.
  The app only ever learns a finished file's details afterward; it never
  receives the bytes themselves.
- Uploading is rate limited, so one account cannot accidentally, or
  deliberately, flood the review queue.

## What it needs to remember

Reuses the Asset record from `data-model.md` (with its review state: waiting,
approved, or rejected) and Tag.

## What the screen looks like

```
+--------------------------------------------------+
| Upload photos and videos                          |
+--------------------------------------------------+
| [Choose files]                                    |
| Tags: [camp] [+ add]      Year: (this year) v      |
+--------------------------------------------------+
| photo1.jpg   ############   Done                  |
| clip2.mp4    #####.......   Uploading...           |
+--------------------------------------------------+
|                                    [Upload]        |
+--------------------------------------------------+
```

## How to check it works

- [ ] Upload as a contributor (not staff); it lands in the review queue, not
      the public or internal library yet.
- [ ] Upload as staff; it appears immediately, with no review step.
- [ ] Try uploading with no tags picked and no upload link; the form blocks
      it with a clear message.
- [ ] Set a year override on an old video; that year, not today's date,
      shows afterward.
- [ ] Someone without upload access sees no way to reach this page at all.

## Related

- `upload-links.md`
- `review-queue.md`
- `tagging.md`
- `drive-indexing.md`
- `upload-station.md`
- `guest-upload-links.md`
