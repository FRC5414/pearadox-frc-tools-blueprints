# Cancel, override, and hard delete

**Who uses it:** cancel: the part's designers, its submitter, the designer or fabricator role, and staff. Override and delete: staff only
**Part of:** Parts Tracker
**Builds on:** [run-operations.md](run-operations.md)

## Why it exists

Not every part that gets submitted should get made, and not every status a
part's steps compute is the status that is actually true in the shop. Three
separate, deliberately different actions cover those cases: canceling a
part that is not going to happen, overriding what a part's status displays
when reality needs to say something different, and completely deleting a
part that never should have existed in the first place, such as a
duplicate, a test, or a typo.

## What it does

- Canceling requires a short note explaining why, and can be done by the
  part's designers, its submitter, anyone with the fabricator or designer
  role, or staff; a canceled part always displays as canceled everywhere,
  no matter what its steps say.
- Staff can override a part's displayed status directly, for cases the
  step-derived status cannot capture; the override is visible as a marker
  on the part and can be cleared later to let the computed status take over
  again.
- Staff can permanently delete a part: this removes the part, its whole
  history, and its uploaded files entirely, as if it never existed.
- Deleting requires typing the part's exact identifying name to confirm,
  since a single tap is too easy to hit by accident on a page with several
  destructive-looking buttons nearby.

## How it flows

1. Cancel: someone allowed to edit the part opens it, chooses Cancel, and
   types a short reason; the part immediately shows as canceled everywhere.
2. Override: a staff member sets a specific status directly; a marker shows
   it is an override until it is cleared.
3. Delete: a staff member opens the part, chooses Delete, types the part's
   exact name to confirm, and the part disappears entirely; there is no
   page left to return to afterward.

## Rules and edge cases

- **Cancel and delete answer two different questions and should not be
  confused when building this: cancel means "we decided not to make this"
  and keeps the whole record, while delete means "this should never have
  existed" and removes the record along with the part.** A team that only
  builds one of the two will eventually need the other.
- Canceled always overrides everything else a part's steps might say, even
  a part whose every step shows done.
- Deleting removes the part's uploaded files from storage too, not just its
  record, since an orphaned file with nothing pointing to it would
  otherwise sit around forever using up shared storage space.
- A deletion has no separate durable log by design in this build, beyond a
  private, developer-facing log line; a team that wants a permanent "who
  deleted what and why" record, kept apart from the part itself, should
  build one, since deleting removes everything else about the part,
  including its own history.
- Delete is a much bigger permission than cancel: it is staff-only, with no
  exception for a part's own designer or submitter, unlike almost
  everything else in this tool.

## What it needs to remember

A canceled part keeps its full record with a cancellation reason attached.
An overridden part keeps its computed status intact but hidden underneath,
plus whichever value staff most recently forced it to show, and who set it.
A deleted part is gone: nothing about it is kept anywhere.

## What the screen looks like

```
+--------------------------------------------------+
| Part: D-GBX03_0250_6061AL_2_2026                  |
+--------------------------------------------------+
| [ Cancel ]  [ Override status v ]  [ Delete ]      |
+--------------------------------------------------+
| Delete requires typing: D-GBX03_0250_6061AL_2_2026 |
+--------------------------------------------------+
```

## How to check it works

- [ ] Canceling a part shows it as canceled even if every one of its steps
      is already marked done.
- [ ] Setting an override shows a clear "overridden" marker distinct from
      the normal computed status.
- [ ] Typing anything other than the exact part name into the delete
      confirmation refuses to delete it.
- [ ] A team member who is not staff, and not that part's designer or
      submitter, cannot cancel it, and can never delete or override any
      part.

## Related

- [run-operations.md](run-operations.md)
- [part-history.md](part-history.md)
- [../roles-and-access.md](../roles-and-access.md)
