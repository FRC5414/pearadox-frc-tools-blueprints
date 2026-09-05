# Operations checklist and derived status

**Who uses it:** the fabricator role and staff act on it; every member can view it
**Part of:** Parts Tracker
**Builds on:** [shop-queue.md](shop-queue.md)

## Why it exists

The old workflow tracked one manual status per request (submitted, in work,
deburring, done), which broke down the moment a part needed more than one
machine: "deburring" was really just one special-cased step bolted onto the
status field. This feature replaces a single manual status with a real,
ordered list of steps, and calculates the part's overall status FROM those
steps automatically, so the status is never something a person has to
remember to update by hand.

## What it does

- Each part has an ordered list of steps (its "routing"): things like CAM
  programming, router, mill, lathe, 3D print, deburr, powder coat, or a
  hand-finishing step.
- Each step carries its own small state: waiting, in progress, done, or
  skipped.
- A step can be started, finished, skipped, or reopened (undoing an
  accidental start) by anyone with the fabricator role, or by staff.
- The part's overall status is always computed from its steps: no steps
  started yet reads as "submitted," any step in progress (or a mix of done
  and waiting) reads as "in work" and names which step, and every step done
  or skipped reads as "completed."
- A canceled part always shows canceled, no matter what its steps say.
- Staff can manually override a part's status when reality needs to say
  something the steps cannot capture; the override is visible and can be
  cleared later to let the computed status take over again.
- Every start, finish, skip, reopen, or override is written to that part's
  history.

## How it flows

1. A fabricator opens a part, or works from the queue directly, and taps
   Start on its next waiting step.
2. The part's status becomes "in work," naming that step.
3. When the step is done, they tap Finish; if another step follows, the part
   stays "in work" on the new step; if that was the last step, the part
   becomes "completed" automatically.
4. If a step needs to be skipped (not needed for this particular part) or
   reopened (started by mistake), that is available too.
5. If a mentor needs the part to show something different from what its
   steps say, they set a manual override; a small marker shows the status
   is overridden until it is cleared.

## Rules and edge cases

- The rule for who may move a step forward is deliberately narrower than who
  may submit a part: submitting stays open to any member, so nobody is
  blocked from asking for something, but advancing a step requires the
  fabricator role (or staff), so "in work" and "done" stay trustworthy
  labels.
- Canceled always wins: even if every step is marked done, a canceled part
  still reads as canceled.
- An override is a statement layered on top, not a change to the underlying
  data: the steps themselves are untouched, so clearing the override later
  reveals whatever the steps say by then.
- A step change that would flip the derived status automatically clears any
  existing override, since a stale override hiding a genuinely new computed
  status would be confusing.
- Steps normally finish in order, but finishing or starting one out of order
  is allowed with a required short note, since shop floors do not always
  work in the planned sequence.

## What it needs to remember

For each part, its list of steps in order, and for each step: its type, its
current state, who worked it (a person or a shared machine, see
[shared-computer-sessions.md](shared-computer-sessions.md)), when it started
and finished, and any note. Separately, the part keeps whatever manual
override a staff member most recently set, and who set it.

## What the screen looks like

```
+--------------------------------------------------+
| Part: D-GBX03_0250_6061AL_2_2026                  |
+--------------------------------------------------+
| Status: In work (Router)                          |
| [CAM]->[Router*]->[Deburr]->[Powder coat]          |
|         [Start] [Finish] [Skip] [Reopen]           |
+--------------------------------------------------+
```

## How to check it works

- [ ] Finishing the last step on a part's routing automatically flips its
      status to completed, with no manual step.
- [ ] A member without the fabricator role and without staff permission
      cannot start, finish, skip, or reopen a step, even if the request is
      forced through outside the normal screen.
- [ ] Setting a status override shows a visible "overridden" marker;
      clearing it returns to whatever the steps currently say.
- [ ] Canceling a part with every step marked done still shows the part as
      canceled.
- [ ] Finishing a step out of order without a note is rejected.

## Related

- [shop-queue.md](shop-queue.md)
- [edit-routing.md](edit-routing.md)
- [part-history.md](part-history.md)
- [cancel-override-and-delete.md](cancel-override-and-delete.md)
