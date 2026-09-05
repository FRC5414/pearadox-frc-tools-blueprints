# Bulk tagging a selection

**Who uses it:** any member with library access, using the same selection
tool reviewers use for publishing
**Part of:** Media Library
**Builds on:** `publishing.md` (the selection tool), `tagging.md`

## Why it exists

Once a selection tool existed for bulk publishing, tagging the same
selection was the obvious next step. Opening fifty photos from one event one
at a time, just to add the same event tag to each, is exactly the kind of
tedious, error-prone busywork tags were supposed to eliminate.

## What it does

- While a selection is active (see `publishing.md` for how selection works),
  a Tag button opens the same tag picker used everywhere else.
- Picking a tag value applies it to every currently selected file at once,
  in a single action.
- Unlike publishing, the selection is not cleared afterward, since adding
  more than one tag to the same batch (an event, then an activity) is the
  normal case.
- A brand-new tag value cannot be proposed this way by a plain member.
  Bulk-applying an unproven value to many files at once was judged too easy
  to do by mistake, so only a reviewer (whose proposals are approved
  instantly anyway) can do it in bulk.

## How it flows

1. A member turns on selection mode and picks several files.
2. They tap Tag, choose or search for a value, and confirm.
3. Every selected file gets that value; the selection stays active for
   another action.
4. They can repeat with a different tag, or switch straight to publishing or
   unpublishing without re-selecting anything.

## Rules and edge cases

- Checking whether a tag value is valid happens once for the whole batch,
  not once per file, so tagging fifty files costs about the same effort as
  tagging one.
- If the value turns out to be invalid, nothing in the batch is tagged at
  all. A half-tagged batch would be worse than an obvious failure, since
  there would be no easy way to tell which files got it and which did not.
- This action is rate limited on the total number of files touched per
  minute, not on how many times someone taps Tag, so one very large batch is
  treated the same as several small ones.

## What it needs to remember

Nothing new. Reuses the Tag record and the selection concept already
described in `publishing.md`.

## What the screen looks like

The same selection bar as `publishing.md`, with a Tag button that opens the
shared tag picker above it:

```
+--------------------------------------------------+
| 12 selected   [Publish] [Unpublish] [Tag]     X   |
+--------------------------------------------------+
| kind: [event v]  value: [Winter Showcase______]  |
+--------------------------------------------------+
```

## How to check it works

- [ ] Select several files, apply a tag, and confirm all of them now carry
      it.
- [ ] The selection is still active immediately afterward, ready for a
      second tag or a publish action.
- [ ] As a plain member (not a reviewer), bulk-proposing a brand-new value
      is refused, while picking an existing value still works.

## Related

- `publishing.md`
- `tagging.md`
- `browse-and-search.md`
