# Review queue

**Who uses it:** reviewers and staff
**Part of:** Media Library
**Builds on:** `uploading.md`, `tagging.md`

## Why it exists

Bulk uploads and open contribution both risk duplicates, blurry shots, or
accidental spam. A lightweight quality check before something joins the
shared library, without a heavy approval process, keeps quality reasonable
without slowing anyone down.

## What it does

- Shows every upload waiting for a decision as a grid of thumbnails with its
  proposed tags visible underneath.
- One tap approves or rejects a single item; a bulk "approve all" clears a
  whole batch at once when nothing needs a closer look.
- Rejecting an item hides it from the shared library and marks it rejected,
  without deleting the original file from storage.
- Reviewers can edit an item's tags right on its card while it is still
  pending, including proposing brand-new tag values (see `tagging.md`).
- A separate panel on the same page lists newly proposed tag values waiting
  for a decision, which is a different thing from files waiting for a
  decision: a reviewer approves a new value into the shared list, merges it
  into an existing similar value, or rejects it (see `tag-suggestions.md`).
- Uploads made through a shared lab computer show a small note naming the
  machine, since the credited uploader typed their own name at a shared
  computer rather than signing in personally (see `upload-station.md`).

- Each card names who sent it with a person's real name, never an ID number.
  Uploads that came through a guest address say "guest, not signed in" with
  the typed name, and a signed-in guest-address upload says so (see
  `guest-upload-links.md`). When any pending file came through a guest
  address, a line reminds the reviewer that rejected guest files also go to
  the trash.
- Anything from a shared lab computer or guest address waits here even if the
  credited person is staff.

## How it flows

1. A reviewer opens the review page.
2. Pending uploads show as cards; the reviewer approves, rejects, or edits
   tags on each.
3. New tag value proposals show separately; the reviewer approves, merges,
   or rejects each.
4. Approved items and approved tag values immediately become visible
   everywhere else in the tool.

## Rules and edge cases

- Files uploaded by staff directly never appear here at all. Staff uploads are
  approved automatically at the moment of upload, since staff already have
  full library access.
- Deciding a file (approve or reject) and deciding a proposed tag value are
  completely independent. An approved file carrying a still-pending tag
  simply shows without that one chip until the tag itself is separately
  approved, and approving a tag value never retroactively approves any file.
- Rejecting a file never deletes the original from storage. Cleaning that up,
  if wanted, is a manual step outside this tool.
- Merging a proposed tag value into an existing one moves every file that had
  the proposed value onto the existing one, and removes the proposed value
  from the shared list entirely, all in one step that either fully succeeds
  or changes nothing at all.

## What it needs to remember

Reuses the Asset (its review state) and Vocabulary entry (its awaiting or
approved state) from `data-model.md`.

## What the screen looks like

```
+--------------------------------------------------+
| New tags waiting for review (2)                   |
| electronics (subject), suggested by j.rivera       |
|  on 3 photos   Similar: electrical (subject)       |
|  [Approve] [Merge into...] [Reject]                |
+--------------------------------------------------+
| Pending uploads                     [Approve all]  |
| [thumb] camp.jpg     [camp] [suggested: new]        |
|         via Media lab              [Approve][Reject]|
| [thumb] clip.mp4      [outreach]   [Approve][Reject]|
+--------------------------------------------------+
```

## How to check it works

- [ ] Upload as a non-staff contributor; it shows in the review queue.
- [ ] Approve it; it now appears in the library.
- [ ] Reject a different upload; it never appears in the library or the
      public gallery.
- [ ] Propose a brand-new tag value; it does not show in any filter list
      until a reviewer approves it here.

## Related

- `uploading.md`
- `tagging.md`
- `tag-suggestions.md`
- `../roles-and-access.md`
