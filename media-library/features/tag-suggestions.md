# Tag suggestions

**Who uses it:** any member with library access can propose; reviewers decide
**Part of:** Media Library
**Builds on:** `tagging.md`

## Why it exists

A fixed, staff-only vocabulary meant a member with a genuinely new and
useful tag had to track down a reviewer and ask them to add it first, before
they could use it at all. Letting anyone propose a value immediately, while
still keeping the shared filters clean, needed a small queue rather than
either a free-for-all or a bottleneck.

## What it does

- While tagging, if the value someone wants does not already exist, they can
  propose it as a brand-new value on the spot, from the tag editor on an
  existing file or from the upload form.
- The moment it is proposed, it goes on that file right away, but stays
  invisible to everyone else (hidden from filter rows and search) until a
  reviewer decides on it.
- A reviewer proposing a new value has it approved instantly, since they are
  already trusted to manage the shared list directly.
- Reviewers decide each proposal from the review queue: approve it into the
  shared list, merge it into an existing similar value (moving every file
  that had the new value onto the existing one), or reject it (removing it
  from every file that had it).
- While typing a new value, a "did you mean" hint compares it against the
  existing list and suggests a close match, so a simple misspelling resolves
  to picking the real value instead of creating a near-duplicate.
- Once some tags are already picked on a file, a small hint shows other
  values often used alongside them, to help fill in likely-missing tags.

## How it flows

1. A member typing a tag types something that does not match anything
   existing.
2. A "suggest new tag" option appears, along with any close-match hint.
3. Choosing to suggest attaches the new value to that file immediately,
   marked as waiting for review.
4. A reviewer later approves, merges, or rejects it from the review queue.
5. Once approved, the value appears normally everywhere for everyone,
   including on the file that first proposed it.

## Rules and edge cases

- The exact-event kind can never be suggested this way; it only ever comes
  from the team's single shared event list (see `tagging.md`).
- A second person proposing the exact same not-yet-approved value does not
  create a duplicate entry. It simply adds their file to the same pending
  proposal.
- Rejecting a proposal removes it from every file that carried it, not just
  the one that first suggested it.
- Merging is one all-or-nothing action: either every file carrying the
  proposed value moves cleanly onto the target value and the proposal
  disappears, or nothing changes at all.
- Suggesting new values is rate limited per person, so one enthusiastic (or
  careless) typist cannot flood the review queue with proposals.
- The "did you mean" and "often used together" matching runs entirely in the
  visitor's own browser, against the small list of existing values the page
  already loaded. It costs nothing extra from the server and works instantly
  while typing.

## What it needs to remember

Builds on the Vocabulary entry from `tagging.md`, which additionally
remembers whether it is still awaiting review or already approved, and once
decided, who decided it.

## What the screen looks like

The suggest option inside the shared tag picker:

```
+--------------------------------------------------+
| kind: [subject v]  value: [clean-wireing_______]  |
| Did you mean: clean-wiring?                        |
| + Suggest new tag "clean-wireing"                  |
|   A media reviewer will approve it before others   |
|   see it.                                          |
+--------------------------------------------------+
```

## How to check it works

- [ ] Propose a brand-new value on a photo as a plain member; it shows on
      that photo but nowhere in the filter rows or search results.
- [ ] Approve it as a reviewer; it now appears in the filter rows.
- [ ] Propose a misspelled value close to an existing one; a "did you mean"
      hint appears.
- [ ] Merge a proposal into an existing value; the file count on the target
      goes up and the proposal disappears.

## Related

- `tagging.md`
- `review-queue.md`
- `uploading.md`
