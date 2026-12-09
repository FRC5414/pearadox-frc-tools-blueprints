# Teacher meeting sign-ups and support totals

**Who uses it:** teachers (sign up and read), admins (assign, adjust, read)
**Part of:** Portal
**Builds on:** [accounts-teacher-accounts.md](accounts-teacher-accounts.md), [season-meeting-calendar.md](season-meeting-calendar.md)

## Why it exists

The team asks each supervising teacher to cover about a third of the season's
meeting time, split fairly. An admin used to collect promises by text and type
them into a grid. Now teachers claim their own slots on the calendar and can
see, at any moment, how much they and everyone else has covered.

## What it does

- The sign-up page lists every upcoming meeting with its date, times, notes,
  and who holds it. A "Needs a teacher" filter and a weekday filter narrow it.
- A meeting is one slot, or two slots when it is **split** (a long Saturday
  where one teacher covers the morning and another the afternoon). A teacher
  signs up for the whole meeting or one half.
- **One teacher per slot.** A taken slot says who has it.
- A teacher can withdraw from their own slot, including one an admin assigned.
- **Sign up by weekday** is a one-time fill: pick a weekday, see how many
  upcoming meetings are open and how many you already hold, and take every
  open one (or one half on split days) in one confirm. The same panel
  withdraws by weekday, and has a quieter "withdraw from everything".
- Everyone sees everyone's totals: meetings and hours covered so far, signed up
  for, the target, and the percent of it. Evenness is the point.
- **Print my days** gives the teacher a printable list of their own days,
  optionally from today or for a date range.
- Admins see the same totals on their Teachers tab, plus a Coverage card of
  upcoming meetings with an open slot and assignments that match no slot.

## How it flows

1. A teacher opens the sign-up page and finds a meeting that needs coverage.
2. They tap Sign up (whole, first half, or second half). It appears at once on
   their home page and in their totals.
3. Before the meeting starts they may withdraw. After it starts, the row is
   read only to them; an admin can still change anything.
4. After the meeting date passes, its hours move from "signed up" to "so far".

## Rules and edge cases

- **The teacher's identity always comes from their linked entry on the season's
  teacher list, never from anything the browser sends.** An account that is not
  on the list (an admin included) is told to ask an admin to add them and sees
  no buttons.
- **Two teachers tapping the last open slot at once cannot both win.** The
  write plans from what it read, inserts its own row, reads the meeting's rows
  again, and undoes its own insert if an earlier row overlaps the same slot,
  answering "Another teacher took that time just before you." The same
  insert-then-verify pattern guards the training day sign-ups.
- **A slot an admin filled with free-form times blocks self sign-up on every
  slot it touches**, and the Coverage card flags it. Only a teacher's own
  sign-ups are held to exact slots; admins can still double up.
- **Sign-up closes when the meeting starts**, in the team's time zone, for
  either half. Withdrawing closes the same moment.
- **A start-counting date** is a per-season setting: nothing dated before it
  counts toward totals, the pool, or the target (it exists because teachers
  join mid-season). A future meeting before that date is still open for
  sign-up and tagged "Not counted toward totals".
- **Weekday fill takes only OPEN slots.** A slot another teacher holds is
  skipped, never an error; a meeting you already hold is left alone; one lost
  race does not stop the others. A meeting added to the calendar later is
  not taken. The preview shown before confirming is computed with the same
  functions the server uses, so the count promised is the count delivered.
  When nothing can be taken the panel says why (you have them, another teacher
  has them, or they are not split into halves).
- **Counting:** a meeting counts once per slot covered, so both halves of a
  split meeting count as two. Hours use each assignment's own times, in the
  team's time zone through daylight saving. The pool is the scheduled hours of
  every countable meeting; the target is the pool times a share (default one
  third, adjustable per season).
- **One module owns every number.** The teacher's page, the sign-up page, the
  admin tab, the print page, and the spreadsheet export all call it. Never
  compute a total in a screen.
- **Admins' views of a teacher are read only** (see the view-as feature).

## What it needs to remember

For each season: a list of teachers, a start-counting date, and a target share.
For each meeting: an optional split time. For each teacher on a meeting: which
slot or exact times, whether they signed themselves up or an admin did, and
when. Totals are never stored; they are computed from these every time.

## What the screen looks like

```
+--------------------------------------------------+
| My totals: 8 of 24 hours target   Counting from January |
| [Needs a teacher] [All days v] [Sign up by weekday]|
+--------------------------------------------------+
| Sat Feb 6   9:00-6:00 (split 1:30)                 |
|   First half: Ada      Second half: open [Sign up] |
| Tue Feb 9   5:00-9:00   Needs a teacher  [Sign up] |
+--------------------------------------------------+
```

## How to check it works

- [ ] Sign up for one half of a split meeting and confirm the other half stays
      open and your totals rise.
- [ ] With two browsers, take the same open slot at once; exactly one wins.
- [ ] Use Sign up by weekday and confirm the confirm text's count matches what
      changed afterward.
- [ ] **Should NOT work:** signing up for or withdrawing from a meeting that has
      started; a teacher not on the season list signing up at all.

## Related

- [season-competitions-and-teacher-credit.md](season-competitions-and-teacher-credit.md)
- [season-schedule-exports.md](season-schedule-exports.md)
- [training-fall-training-days.md](training-fall-training-days.md)
