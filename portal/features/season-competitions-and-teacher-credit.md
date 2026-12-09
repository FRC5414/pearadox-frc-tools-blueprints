# Competitions on the calendar, and teacher credit

**Who uses it:** admins (enter them), teachers (sign up), everyone (see them on the team calendar)
**Part of:** Portal
**Builds on:** [season-meeting-calendar.md](season-meeting-calendar.md), [season-teacher-meeting-signups.md](season-teacher-meeting-signups.md)

## Why it exists

The old spreadsheet handled a competition by pretending it was a meeting and
assigning two teachers to it with blank times so each was "credited the whole
day". That broke the moment a trip had a load-in day, a short practice day, an
overnight stay, or a teacher who could only go Friday. A competition is not a
meeting: it must never feed student hours, deadline countdowns, or the meal
poll strip, and a teacher's credit for it depends on how long they actually
supervised. So it became its own kind of calendar entry.

## What it does

- An admin adds a competition with a name, a first day, and a number of days.
  Each day gets a start time, an end time, and an optional label (such as
  "load-in").
- Each day shows what it counts for as it is typed, and the form shows what the
  full event is worth.
- **Credit comes from each day's length.** The day's length in hours, rounded
  to a tenth, counts as one meeting up to a first cutoff, two up to a second
  cutoff, and three beyond. A day with no usable times counts nothing and is
  flagged "needs times".
- A teacher goes for the **full event** (every day, including days added later)
  or for **single days**, never both.
- **Overnight trips:** an admin sets how many teachers must stay overnight each
  night (zero to three) and an extra credit for each night a teacher stays. A
  teacher can take a night without taking that day.
- Teachers see each competition as one timeline card: a day line per day with
  its times, credit, and who is on it, and a night line between consecutive
  days with the places left. An admin can set anyone to full event, chosen
  days, or not going, and name who stays each night.
- Competition days show on the team calendar and the print pages with their
  own mark and the name, with no meeting credit or student hours attached.

## How it flows

1. An admin enters a competition on the calendar admin's Competitions tab.
2. Teachers see it among the sign-up cards and choose full event, days, or
   nights.
3. Credit counts the moment someone signs up, appearing as "signed up" and
   moving to "so far" once each day is past.
4. Closing: the full event closes when the first day begins; a single day
   closes on its own day; a night closes when the day it follows begins. After
   that only an admin can change it.

## Rules and edge cases

- **A competition day is always an information-only entry.** Because of that,
  every exclusion already built for information-only entries (no hours, no
  countdown, no meal strip) applies with no extra code. The database refuses
  the "competition" and "information only" flags apart.
- **A competition day takes no teacher assignments the old way.** Who is going
  lives on the competition. The old convention (assign two teachers with blank
  times) is retired.
- **A naming trap:** "competition-eligible" on a meeting is about how a
  student's hours count toward their competition percentage. It has nothing to
  do with teacher credit or with a competition day. Never reuse one for the
  other.
- **Nights are computed, not stored.** A night exists after each day that is
  followed by another day of the same competition on the next date, with
  neither cancelled. A night is named for the day it follows ("Thursday
  night"). Sign-ups for a night that no longer exists simply stop showing.
- **The number needed per night is a hard limit for a teacher's own sign-up**
  and uses the same insert-then-verify race check as meeting slots, ordered by a
  timestamp the database stamps so every writer sees the same order. An admin
  is not limited, and the screens say when a night holds more than needed.
  Days have no limit, so signing up twice is harmless.
- **Never both full event and days.** Switching writes the new rows before
  removing the old, and a stray day row beside a full-event row reads as full
  event, so a teacher is never counted twice. Withdrawing from one day while on
  the full event is refused; withdraw from the full event first.
- **"Needs a teacher" is per day:** an upcoming day with no full-event teacher
  and nobody on it.
- **A competition on a date stops a repeating pattern from generating a
  meeting there**, because the team is away.
- **The credit cutoffs are named constants in one place.** The exact hour of a
  cutoff goes to the shorter count (exactly the first cutoff is one meeting)
  and the count is read from the rounded hours so the figure and the count
  always agree.
- **Competitions are not linked to the travel event** that holds the student
  roster and paperwork. The calendar entry is the plan and the credit; the
  travel event is the roster. Linking them is open work.
- **Fail soft before a migration.** Reads ask for the new columns first and
  retry without them, so the calendar, team schedule, and print pages never go
  blank while a database change is pending; only the new writes answer "not
  ready".

## What it needs to remember

A competition: name (unique within the season), how many overnight teachers
each night needs, and the extra credit per night. Its days are calendar entries
pointing to it. Three kinds of sign-up: full event (one per teacher), single day
(one per teacher per day), and night (one per teacher per night), each recording
who made it (the teacher or an admin) and when.

## What the screen looks like

```
+--------------------------------------------------+
| [Competition] [Overnight]  District Event  Mar 4-6 |
| Full event: counts 5 meetings   [Go to full event] |
|  Thu Mar 4  8-5   load-in   counts 2    Needs a teacher [Day]
|     Thu night   1 place left   +1 meeting  [Stay]  |
|  Fri Mar 5  8-6   counts 2   You (full event)      |
+--------------------------------------------------+
```

## How to check it works

- [ ] Enter a three-day competition and confirm each day shows its credit.
- [ ] Sign up as a teacher for one day, then try the full event: the day is
      replaced by every day.
- [ ] On an overnight competition, fill a night to its limit and confirm the next
      teacher is refused.
- [ ] **Should NOT work:** a competition day appearing in a student's attendance
      hours or in the meal poll strip; a teacher signing up after the closing
      moment.

## Related

- [season-meeting-calendar.md](season-meeting-calendar.md)
- [season-schedule-exports.md](season-schedule-exports.md)
- [events-roster-and-lodging.md](events-roster-and-lodging.md)
