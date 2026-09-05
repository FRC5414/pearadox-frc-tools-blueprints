# Fall training days: kit group sign-ups

**Who uses it:** students, mentors, admins
**Part of:** Team Portal
**Builds on:** requirements-engine.md

## Why it exists

The team runs two special training Saturdays each fall, split across two different
programs it mentors younger teams in (in this team's case, FLL and FTC, two of the other
FIRST robotics programs for younger age groups). Roughly half the team trains on one
program each day, then swaps, and each small group works from one shared physical practice
kit, so the number of groups is really a count of how many kits are available. Coordinating
this by hand (who needs which training, who is already checked off from a prior season, who
is grouped with whom, which kit) was exactly the kind of shared spreadsheet chaos this whole
system replaces. This feature makes each student's obligation clear and turns group sign-up
into a self-serve pick from their own to-do list.

## What it does

- A student only needs to join a group for a program whose training a mentor has not
  already checked off for them from a prior season; some students need two groups (one
  program per day), some need one, and some need none.
- A student picks an available group for each day they still owe, seeing who else is
  already in each group and how many spots remain.
- Once a student's need for a program is satisfied (by joining a group, or by a mentor
  backfilling an earlier check), the other training day automatically only offers them
  groups for whatever they still owe, with no extra step.
- A student who owes nothing on a given day is instead asked a simple plan question: are
  they helping run the day, coming without needing a group, or not coming at all.
- Each group shows a gentle notice if it currently has nobody experienced (a returning
  member) or nobody new (a first-year member) in it, so students can self-balance without
  anything being forced.
- A group has a fixed number of seats; once full, joining is blocked with a plain message
  rather than allowing a group to silently overflow.
- Mentors can create the training days and groups, decide how many seats each kit-based
  group has, move a student between groups directly, and freeze sign-ups the evening before
  so the physical kits can be laid out without more last-minute changes.
- Mentors can mark a whole group's training complete in one action once the day is over,
  which checks off the linked requirement for every member of that group at once, while
  still being able to uncheck one individual student separately if needed.
- A student already placed on a deadline-miss hold (see `requirements-deadline-holds.md`)
  cannot join a new group, since a kit seat is a limited fall-participation resource, but can
  always leave a group they are already in, and a mentor can still place a held student into
  a group directly.

## How it flows

1. A student opens their to do list and sees which of the two fall training programs they still owe, based on what a mentor has already checked off for them from a prior season.
2. For each day they still owe a program, they pick an open group, seeing who else has already joined and how many spots are left.
3. Once they join a group for one program, the other training day automatically only offers them groups for whatever they still owe, with no extra step.
4. A student who owes nothing on a given day is instead asked a simple question about their plan: helping run the day, coming without needing a group, or not coming at all.
5. If a group is already full, the student sees a plain message saying so rather than being allowed to squeeze in.
6. Mentors set up the training days and groups ahead of time, decide how many seats each group has, and can move a student between groups directly.
7. The evening before, a mentor can freeze sign ups so the physical kits can be laid out without more last minute changes; they can still make changes on a student's behalf after that.
8. Once a training day happens, a mentor marks a whole group's training complete in one action, which checks the linked requirement for every member of that group at once.
9. A student whose program is now fully checked off keeps their group spot unless they choose to leave, since a group may have already formed around them.

## Rules and edge cases

- **Which programs a student still needs is computed fresh every time, never stored.** It
  comes from checking whether the specific requirements a program's training satisfies are
  already complete for that student, so a mentor backfilling an old check from a previous
  season immediately and correctly removes the ask, with no separate step to "undo" a sign-up
  request.
- **A program with nothing linked to it should ask nobody for a group, never everybody.**
  Failing toward "ask nobody" means a setup mistake shows up as a suspiciously empty program,
  not as every single student, including ones who were already checked off, suddenly being
  told they owe a training.
- **Never link what a program's group satisfies by matching on a display label or a
  requirement's name.** Requirements get renamed, and a display grouping used elsewhere for
  an unrelated purpose could accidentally sweep in a requirement that has nothing to do with
  this particular training day. Linking to a requirement's own stable identity, chosen
  explicitly by a mentor when setting the program up, avoids both failure modes.
- **A student can never end up in two groups of the same program, and never in two groups on
  the same physical day.** Both are hard limits enforced on the server, not just hidden in
  the interface, so even a rushed mentor move cannot accidentally create an impossible
  double-booking.
- **Seat limits are enforced by checking again right after joining, not only before.** If two
  students try to claim the last seat at the exact same moment, checking capacity only
  before letting someone try to join leaves a gap where both can succeed; re-verifying
  immediately after the join and undoing it if the group is now over capacity closes that
  gap without needing a more complicated locking system.
- **Joining a group never, by itself, checks off any requirement.** Whether the training
  actually happened is a mentor's call to make afterward, for the whole group at once; a
  student cannot obtain a requirement completion just by tapping a join button.
- **A student who is now fully checked off after joining a group keeps their spot rather
  than being silently dropped.** Mentors sometimes backfill an old check for a student
  after a group has already started forming around them; removing that student automatically
  would shrink an existing group and confuse everyone else already counting on it. The
  student is told they can stay and help or leave, and their choice is respected either way.
- **Held students follow the same "can give up a seat, cannot take one" rule used everywhere
  else a limited resource is at stake**: they can always leave a group (freeing the seat for
  someone else), but cannot join a new one, unless a mentor places them directly.
- **A day can be locked to freeze sign-ups**, typically the evening before, so a mentor
  laying out kits by group size is not racing against last-minute phone changes. A locked
  day still allows a mentor to make changes on a student's behalf.

## What it needs to remember

- **A training day**: its date, a label, and whether it is currently locked.
- **A program-to-requirement link, per season**: which membership requirements a given
  program's group training satisfies.
- **A group**: which day and program it belongs to, a number or label, its seat capacity, and
  an optional note on which physical kit it uses.
- **A membership**: which student is in which group, when they joined, and whether a mentor
  placed them there directly rather than the student joining themselves.
- **A plan answer**: for a student who owes nothing on a given day, their simple stated plan
  (helping, coming without a group, or not coming).

## What the screen looks like

```
+----------------------------------------------------------+
| Fall training days                                         |
+----------------------------------------------------------+
| Saturday, training day 1 - Pick your group                 |
|   [ FLL ]  [ FTC ]                                          |
|   Group 1   3 of 4     Needs a veteran        [Join]        |
|   Group 2   4 of 4     Full                                 |
+----------------------------------------------------------+
| Saturday, training day 2 - You don't need a group.          |
|   What's your plan?  [Helping] [Coming, no group] [Not coming]
+----------------------------------------------------------+
```

## How to check it works

- [ ] As a student who owes both programs, join a group for one program and confirm the
      other training day now only offers groups for the other program.
- [ ] As a student who already had one program checked off from a prior season, confirm you
      are only ever asked to join a group for the program you still owe.
- [ ] Fill a group to its seat limit and confirm the next student to try joining sees a
      plain "that group is full" message rather than being allowed to overfill it.
- [ ] As a mentor, mark a whole group's training complete and confirm every member of that
      group now shows the linked requirement as done.
- [ ] Negative check: place a deadline-miss hold on a student and confirm they cannot join a
      new group, while still being able to leave a group they were already in.

## Related

- `requirements-engine.md`: how a program's training satisfies a membership requirement.
- `requirements-deadline-holds.md`: why a held student cannot claim a new group seat.
