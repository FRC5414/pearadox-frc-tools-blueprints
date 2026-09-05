# Attendance page (what each role sees)

**Who uses it:** students, parents, mentors
**Part of:** Team Portal
**Builds on:** [attendance-hours-classifier.md](attendance-hours-classifier.md)

## Why it exists

A separate check-in kiosk (a tablet or computer at the team's workspace door)
records when someone arrives and leaves. Those raw check-in and check-out
times, by themselves, are not very useful to look at: what a student, a
parent, and a mentor each actually want to see is a summary. A student and
their parent want to know "how many hours have I put in, and am I on track."
A mentor wants to see the same thing for the whole team, plus the underlying
day-by-day detail when something needs investigating.

## What it does

- A student sees their own running hour totals, broken into categories (see
  [attendance-hours-classifier.md](attendance-hours-classifier.md) for what
  the categories mean), plus a day-by-day table of when they checked in and
  out.
- A parent sees the same totals for their linked student, without needing the
  student to share anything separately.
- A mentor can look up any student's totals and day-by-day detail, plus see
  team-wide numbers across every student at once.
- Numbers can be viewed per season, so a student or mentor can look back at a
  prior year's totals without them being overwritten by the current one.
- A day with an unusually long, still-open, or flagged check-in is called out
  visually so a mentor can spot something that needs a second look (like
  someone who forgot to check out).

## How it flows

1. The check-in kiosk (a separate system) records raw arrival and departure
   times as someone badges or signs in at the workspace.
2. Those raw records feed into the classifier (see
   [attendance-hours-classifier.md](attendance-hours-classifier.md)), which
   turns them into hour totals by category.
3. A student opens their own attendance page and sees their totals and
   day-by-day history.
4. A parent opens their linked student's same view.
5. A mentor opens either a single student's page or a team-wide view, using
   the day-by-day detail to investigate anything unusual (a forgotten
   check-out, for example).

## Rules and edge cases

- **A parent's view matches the student's totals exactly.** The same
  underlying numbers feed both; there is never a separate, out-of-sync parent
  calculation.
- **A still-open check-in (someone who has not checked out yet) is shown
  clearly as still open**, not silently dropped or guessed at.
- **A visit with no matching scheduled meeting window earns zero credit for
  the time-window-based totals**, even if the check-in and check-out times
  themselves are perfectly normal. This is expected, not a bug: those totals
  measure time against the team's actual schedule.
- **Every day boundary uses the team's local time zone for everyone**, no
  matter what time zone the viewer's own device thinks it is in, so a student
  checking their phone from a different time zone never sees a day's totals
  shifted by mistake.
- A season's history stays visible after that season ends; starting a new
  season never erases or overwrites a prior one.

## What it needs to remember

Nothing new beyond the raw check-in and check-out records themselves (see
[attendance-hours-classifier.md](attendance-hours-classifier.md) for how those
turn into totals): a record of who, when they arrived, and when they left,
for each visit.

## What the screen looks like

```
+--------------------------------------------------+
| My Attendance                  Season: 2026-27    |
+--------------------------------------------------+
| Total: 42.5h   Comp Eligible: 18.0h   Comp: 92%   |
+--------------------------------------------------+
| Date        In      Out      Credited              |
| Sat 9/6     9:02am  1:05pm   4.0h                   |
| Wed 9/3     5:15pm  9:00pm   3.75h                  |
+--------------------------------------------------+
```

## How to check it works

- [ ] As a student, confirm the totals shown match a parent's view of the same
      student exactly.
- [ ] Check in without checking out (or simulate an open record) and confirm
      it displays as still open rather than being silently ignored.
- [ ] Switch the season selector to a prior season and confirm the numbers
      change to that season's history without altering the current season's
      totals.
- [ ] As a student, confirm no other student's day-by-day detail is reachable
      from your own attendance page.

## Related

- [attendance-hours-classifier.md](attendance-hours-classifier.md)
- [hours-admin-student-view.md](hours-admin-student-view.md)
