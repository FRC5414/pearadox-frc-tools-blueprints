# Publishing to the public gallery

**Who uses it:** reviewers and staff
**Part of:** Media Library
**Builds on:** `browse-and-search.md`, `tagging.md`

## Why it exists

The internal library holds everything, including material never meant for
public eyes. The public gallery (`public-gallery.md`) needed a deliberate,
reversible "make this one public" action, rather than exposing the whole
archive or relying on a second, hand-maintained public folder that could
drift out of sync.

## What it does

- From the full-size viewer, a reviewer can publish a single file to the
  public gallery, or unpublish one already there.
- From the library grid, a reviewer can switch into a selection mode (a
  toggle button, holding down on a tile, or shift-clicking to grab a range)
  to pick many files at once, then publish or unpublish the whole batch from
  a bar at the bottom of the screen.
- A reviewer can also publish everything in the currently filtered results
  in one action (for example, everything from one event) without hand-picking
  each tile.
- Publishing shows a plain reminder dialog first, asking the reviewer to use
  their own judgment about whether everyone in the photo is fine with it
  being public and whether it reflects well on the team. There is no
  automated check behind this; it is the same trust already placed in
  whoever posts to the team's other public accounts.
- Every file's public or internal state shows as a small badge in the
  internal library, and as its own filter row, so a reviewer can quickly see
  everything already public, or everything still internal-only.

## How it flows

1. A reviewer opens a photo, selects several, or filters down to a set they
   want to publish.
2. They tap Publish (or Unpublish); a confirmation dialog appears with the
   reminder above.
3. Confirming publishes each file: a public copy is made available,
   separate from the private original.
4. A progress indicator shows for a large batch, since each file is handled
   one at a time behind the scenes.
5. Published files show up on the public gallery, typically within its
   normal refresh window (see `public-gallery.md`).

## Rules and edge cases

- **There is no automatic content or media-release gate.** No release
  tracking exists in this tool at all; publishing is entirely a human
  decision behind the reminder dialog, exactly like posting to any other
  public team account. This was a deliberate choice: building and enforcing
  an automated release-tracking system was judged like far more machinery
  than the problem needed, given that a person always clicks Confirm.
- A public copy is a genuinely separate file, not just a flag on the
  original. This matters because a shared team drive has no simple
  "make this one link public" switch at the individual-file level that
  cannot also leak to everything around it; the only reliable way to expose
  one file without exposing its neighbors is a distinct, separately-shared
  copy in its own space. Unpublishing removes that copy; the private
  original never moves.
- If the original file is later removed by the background indexing job
  (`drive-indexing.md`), any of its public copies come down automatically
  with it, so nothing stays public after its source disappears.
- Public or internal is never stored as a tag someone sets by hand. It is
  worked out fresh, every time anyone looks, from whether a public copy
  currently exists. On purpose, there is exactly one place the true answer
  lives, so it can never drift out of sync the way a manually-set flag or a
  duplicated tag could.
- Publishing a large selection still processes in smaller batches behind the
  scenes, since each file is its own separate copy operation, so a very
  large selection takes a little time and shows its progress rather than
  appearing to hang.

## What it needs to remember

On each Asset: whether it is currently published, and if so, a reference to
its separate public copy (see `../data-model.md`).

## What the screen looks like

```
+--------------------------------------------------+
| [Select] Filter: activity=camp     3 selected  X  |
+--------------------------------------------------+
| [thumb*]| [thumb*]| [thumb] | [thumb*]            |
+--------------------------------------------------+
| 3 selected      [Publish]  [Unpublish]  [Tag]      |
+--------------------------------------------------+
```

The publish confirmation:

```
+--------------------------------------------------+
| Publish to the public gallery?                     |
| Anyone with the link will be able to view this.     |
| Confirm nobody identifiable lacks a media release,  |
| and that it reflects well on the team.              |
|                          [Cancel]   [Confirm]       |
+--------------------------------------------------+
```

## How to check it works

- [ ] Publish a file as a reviewer; it appears on the public gallery
      (allowing for the refresh delay) and shows a "public" badge
      internally.
- [ ] Unpublish it; it disappears from the public gallery and the badge
      changes back.
- [ ] Select several files and publish them together; all end up public.
- [ ] A plain member (not a reviewer) never sees a Publish button anywhere.
- [ ] The reminder dialog appears every time, before anything actually
      publishes.

## Related

- `public-gallery.md`
- `browse-and-search.md`
- `bulk-tagging.md`
- `drive-indexing.md`
- `../roles-and-access.md`
