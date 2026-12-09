# Edit the grid by hand

**Who uses it:** schedule leads and mentors
**Part of:** Competition Scheduler
**Builds on:** [generate-a-schedule.md](generate-a-schedule.md)

## Why it exists

The old spreadsheets were entirely hand-built: every cell in a grid of days
by time slots by jobs, filled in one at a time, with conflicts spotted only
by eyeballing colored cells. This tool keeps that same familiar grid, but as
a touch-up layer over an automatically generated draft, with every rule
checked live as a lead clicks around instead of caught later by a human
scanning a spreadsheet.

## What it does

- The whole event's schedule is laid out as one grid per day: time slots
  across the top, jobs (and each seat within a job) down the side, with the
  day's agenda notes shown as a thin row above the jobs.
- Clicking any cell opens a dialog over the grid, titled with the cell being
  edited (the sidebar stays read-only). On a wide multi-day grid a panel in
  the sidebar was never near the cell that had just been clicked.
- Clicking an empty seat opens a list of people to assign there, with the
  job's own dedicated members shown first (best-fit member on top) and
  everyone else who is actually free for that slot below them, sorted by
  who has the fewest shifts so far.
- A single click assigns one time slot; before confirming, a lead can
  stretch that same assignment across several consecutive slots at once
  ("until" a chosen end time) instead of clicking every slot one at a time.
- Clicking a filled seat opens options to lock it in place (so a later
  regeneration cannot move it), remove it, or **replace** the person. Replace
  swaps someone in on the spot: the seat and its time range stay put, the
  shift is never briefly empty, and the new assignment is locked so
  regeneration leaves it alone.
- People who already hold a seat in that slot are listed too, marked with
  where they are working, and choosing one **moves** them. Only the
  overlapping part of their other shift moves: a 2 to 5 PM shift displaced by
  a 3 to 4 PM cell becomes 2 to 3 PM and 4 to 5 PM, and the freed hour is left
  empty on purpose for the lead to refill. A locked shift or an all-day job
  is greyed out with the reason instead of being taken.
- A **Show who is free** toggle adds rows under each day: a count per slot
  of people with nothing scheduled and no unavailability, then one row per
  free person, packed so the block is only as tall as the busiest slot
  needs. It is off by default because in a quiet hour it is most of the
  roster.
- Jobs are shown in sections by their group label (Pit, Scouting, Media, and
  so on), with a header row and some white space above each section. A job
  added after the template used to land at the bottom, far from its group.
- Anything placed by hand is locked automatically, the same as anything a
  lead explicitly locks: only unlocked, generator-placed seats are ever
  touched by a regeneration.
- A live findings list and a live shift counter sit beside the grid and
  recalculate instantly on every click, with no need to regenerate or
  reload to see the effect of a manual change.
- A double-booked cell is colored to stand out immediately, separately from
  the findings list.

## How it flows

1. A lead opens a draft event and sees the full grid, generated or blank.
2. Clicking an empty seat opens the assignment list for that exact time
   slot (or a stretch of slots, chosen before confirming).
3. Picking a person fills the seat, colors it, and locks it; the findings
   list and shift counter update immediately.
4. Clicking a filled seat instead opens lock and remove options for that
   assignment.
5. The lead repeats this until the findings list shows nothing left to fix,
   then moves on to publishing.

## Rules and edge cases

- Editing is only possible while the event is a draft and only for leads
  and mentors; everyone else sees a read-only grid once one is published.
- The list of who to assign only ever shows people who are actually free
  for every slot being filled: already busy elsewhere, marked unavailable,
  or (for a scouting job) on a job that never scouts, and they simply do
  not appear as an option.
- A generator-placed seat is shown in a different color from a hand-placed
  or locked one, so a lead can tell at a glance what survives the next
  regeneration and what does not.
- Stretching one click across several time slots only offers end times up
  to wherever the same seat is already filled next; it can never overwrite
  an existing assignment in the middle of the stretch.
- All-day jobs (a fixed drive team, the mascot) assign for the whole day in
  one click; there is no per-slot picker for them, since the job itself
  spans every slot.
- Locking and unlocking never itself moves anyone; it only changes whether
  the next regeneration is allowed to touch that seat.
- The arithmetic for moving someone (which part of their shift overlaps, what
  is left over) is one shared piece of code used by both the dialog and the
  server. If the dialog greys a row, the server refuses it for the same
  reason, and a refusal can never leave a person freed from one seat and
  not placed in the other.
- Free means no seat in that slot and no unavailability, so someone with an
  all-day job or a day off never appears in the free rows.
- The findings and shift-counter math run the exact same rules the
  generator itself follows (see generating a schedule), so a hand edit that
  would have been illegal for the generator to make shows up as the same
  kind of warning or error a generated draft would have raised.

## What it needs to remember

Nothing new: this feature reads and writes the same assignments,
role preferences, and availability recorded elsewhere. What it adds is
whether a given assignment was placed by the generator or by hand, and
whether it is currently locked against regeneration.

## What the screen looks like

```
+----------------------------------------------------+
| Rally 2026                      draft   [Generate]  |
|                                          [Publish]   |
+----------------------------------------------------+
| Day 1                                                |
|  Role        9:00  10:00  11:00  12:00  ...          |
|  Agenda            Lunch                             |
|  Pit Boss    Ada    Ada    Grace   Grace              |
|  Pit Crew 1  Rosa   +      +       Rosa                |
|  Scout 1     Mae    Mae    Chien   Chien               |
+----------------------------------------------------+
| Assign: Scout, 11:00        Findings (1 err, 3 warn) |
|  Chien (member)  3 shifts    Ada double-booked 10:00 |
|  Mae (member)    2 shifts    Media below capacity     |
|  Grace           4 shifts    Grace: no scouting shift |
+----------------------------------------------------+
```

## How to check it works

- [ ] Click an empty seat, assign someone, and confirm the seat colors as
      hand-placed and locked.
- [ ] Assign the same person to a second job in the same time slot and
      confirm the grid highlights the double-booking and the findings list
      shows it as an error.
- [ ] Stretch one assignment across three consecutive slots in one action
      and confirm all three slots show that person.
- [ ] Click a person already working elsewhere in that slot, move them, and
      confirm only the overlapping hour moved and the leftover hours are
      empty.
- [ ] Replace someone in a filled cell and confirm the cell never showed as
      empty and the new person is locked.
- [ ] Should NOT happen: moving a person whose other shift is locked.
- [ ] Unlock a hand-placed assignment, regenerate, and confirm it can now be
      replaced (locking it again first, it should not be).

## Related

- [generate-a-schedule.md](generate-a-schedule.md)
- [publish-a-schedule.md](publish-a-schedule.md)
- [export-the-schedule.md](export-the-schedule.md)
