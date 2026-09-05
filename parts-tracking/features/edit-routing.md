# Edit a part's routing

**Who uses it:** the part's own designers and submitter, anyone with the designer or fabricator role, and staff
**Part of:** Parts Tracker
**Builds on:** [run-operations.md](run-operations.md)

## Why it exists

A part's planned sequence of shop steps is a best guess made at submission
time: a part might turn out to need an extra machining pass, a coat of
finish nobody planned for, or a step added by mistake. Rather than canceling
and resubmitting a whole part to fix its plan, its routing can be edited
directly, by the same people already trusted to edit anything else about
that part.

## What it does

- Steps can be added to a part's routing (choosing the kind of step, and a
  color if it is a powder-coat step), removed, or reordered, from the
  part's own page.
- A step that has not been started, and is not the very last step remaining,
  can be removed; a step already worked is not deleted, it is skipped
  instead so the record of it stays.
- A powder-coat step's finish color can be changed after the fact, the same
  way any other detail about the part can be edited.
- Adding a new waiting step to an otherwise-completed part reopens it (moves
  it back to "in work"), since there is now something left to do.
- Every routing change is written to the part's history.

## How it flows

1. Someone allowed to edit the part opens it and expands its routing.
2. They add a step from a list (choosing a color too, if it is a coating
   step), reorder existing steps with up and down controls, or remove one
   that has not started.
3. The change saves immediately and the queue, the step strip, and the
   part's status reflect it right away.

## Rules and edge cases

- Editing a part's routing is treated as editing the part's SPECIFICATION,
  not as moving its status forward, so it follows the same "who can edit
  this part" rule as changing its material or its notes, which is a
  different, and wider, group of people than who can start or finish a
  step.
- The very last step of a routing can never be removed outright; a part
  always has to have somewhere left to go, or the routing loses meaning.
  Skip it instead.
- Reordering sends the whole new order at once, so a routing can never end
  up half-updated by a slow connection.
- A canceled part's routing cannot be edited; there is nothing left to plan.
- A reasonable cap exists on how many steps one part's routing can hold, to
  keep the step strip readable.

## What it needs to remember

Nothing beyond what already lives in each part's step list (see
[run-operations.md](run-operations.md)); this feature only changes that
list's contents and order.

## What the screen looks like

```
+--------------------------------------------------+
| Routing                                            |
|  1. CAM              [up][down][x]                 |
|  2. Router (current) [up][down]                    |
|  3. Deburr            [up][down][x]                |
|  Add step: [ CNC Router v ] [ Add ]                |
+--------------------------------------------------+
```

## How to check it works

- [ ] A designer who is not a fabricator can add, remove, and reorder steps.
- [ ] A fabricator who is not a designer, submitter, or staff can also add,
      remove, and reorder steps.
- [ ] A plain member with no special role and no connection to the part
      CANNOT edit its routing.
- [ ] Removing the last remaining step is refused; skipping it instead is
      allowed.
- [ ] A powder-coat step requires a color; a non-coating step rejects one.

## Related

- [run-operations.md](run-operations.md)
- [submit-a-part.md](submit-a-part.md)
- [../roles-and-access.md](../roles-and-access.md)
