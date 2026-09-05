# The part page timeline

**Who uses it:** everyone who can view a part
**Part of:** Parts Tracker
**Builds on:** [run-operations.md](run-operations.md), [edit-routing.md](edit-routing.md), [cancel-override-and-delete.md](cancel-override-and-delete.md)

## Why it exists

When something about a part changes, especially days or weeks later, "who
did this and when" is the first question anyone asks. Rather than trusting
memory or scrolling back through a chat, every meaningful change to a part
writes one line to that part's own permanent record, shown as a simple
timeline on its page.

## What it does

- Shows every event in a part's life in order: created, each step started,
  finished, skipped, or reopened, a routing edit, a status override (and
  its later clearing), a cancellation, and, for a request from an outside
  team, its acceptance or decline.
- Each entry names who, or which shared machine, did it, and when.
- The timeline is read-only: nothing on it can be edited or removed
  directly; it only grows by things actually happening to the part.

## How it flows

1. Anyone with view access to the part opens its page and scrolls to the
   timeline section.
2. Every entry is already there, in order, as a result of everything that
   has happened to the part so far.

## Rules and edge cases

- The timeline is a side effect of every other feature that changes a part,
  not something a person fills in directly; if a feature changes a part and
  does not write an entry, that is a bug in that feature, not a missing
  step for the user.
- A part submitted from a shared team computer shows the real person who
  was picked as the submitter as the actor, with the shared machine's name
  appended (for example, "submitted by Ada L. via Design lab 3"), never the
  machine alone, because the machine only names WHO said it was them, and
  the person is who the record is actually about.
- Deleting a part removes its timeline along with it, since a full delete
  means "this never should have existed." Canceling, by contrast, keeps the
  full timeline intact, since that is the "we decided not to make this"
  outcome, and the history of trying is worth keeping.
- An outside team's request shows a distinct pair of entries for its
  acceptance or decline, separate from the ordinary step-by-step events,
  since those are staff decisions about whether the request becomes real
  shop work at all.

## What it needs to remember

For each part, an ordered list of everything that happened to it: what kind
of event, who or what machine did it, when, and any short detail text (an
out-of-order note, a decline reason, the machine name).

## What the screen looks like

```
+--------------------------------------------------+
| History                                            |
+--------------------------------------------------+
| Sep 3, 3:12pm  Router started         Ada L.       |
| Sep 3, 2:45pm  CAM finished           N. Tesla       |
| Sep 2, 9:00am  Created                Ada L.       |
+--------------------------------------------------+
```

## How to check it works

- [ ] Starting and finishing a step both add their own visible entry.
- [ ] Canceling a part keeps its full existing history visible.
- [ ] Deleting a part removes the part and its history together; there is
      nothing left to view afterward.
- [ ] A submission from a shared team computer shows the chosen person's
      name, not just the machine's name, as the actor.

## Related

- [run-operations.md](run-operations.md)
- [edit-routing.md](edit-routing.md)
- [cancel-override-and-delete.md](cancel-override-and-delete.md)
- [shared-computer-sessions.md](shared-computer-sessions.md)
