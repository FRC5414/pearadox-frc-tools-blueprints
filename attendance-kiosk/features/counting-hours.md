# From a sign-in to counted hours

**Who uses it:** students (seeing their own totals), mentors (reviewing
them)
**Part of:** Attendance Kiosk (the totals themselves live in the team's
membership system; this describes what the kiosk contributes)
**Builds on:** [scan-in-and-out.md](scan-in-and-out.md),
[keeping-records-clean.md](keeping-records-clean.md)

## Why it exists

Attendance tracking only matters if it turns into something a student can
see and be judged fairly by: hours toward a participation requirement,
competition eligibility, or credit for a special activity. The kiosk's job
is deliberately narrow: record exactly what happened (who, when they
arrived, when they left, what kind of visit it was) and nothing more. A
separate part of the team's system does the actual math, so that if the
counting RULES change later (a new eligibility policy, a corrected
schedule), every past visit can be recalculated correctly without anyone
having to re-enter or re-scan anything.

## What it does

- Tags every visit with what kind of activity it was: a regular meeting, a
  practice scan that should never count (see
  [practice-mode.md](practice-mode.md)), or a special event with its own
  hours category (see [event-attendance.md](event-attendance.md)).
- Leaves the actual hours math (how many hours count, what percentage of
  a season someone attended, who is on track for eligibility) to the
  team's membership system, which reads these tagged visits and totals
  them up for each student's own page.
- Keeps a small number of visits out of every hours total automatically:
  practice scans, visits a staff member deliberately closed with no
  credit, visits still flagged for review, and any visit that never got a
  departure time.
- Recomputes nothing itself. Because the raw visit record is the only
  thing ever saved, a change to the counting rules later can be applied to
  every past visit at once, rather than needing the visits to be re-done.

## How it flows

1. A member signs in and out normally at the kiosk (a separate feature).
2. That visit is saved with a tag describing what kind of activity it was.
3. The team's membership system periodically (in practice, whenever a
   student or mentor looks at an hours page) reads the tagged visits and
   works out the totals using the team's current rules.
4. A student sees their own up-to-date hours on their own page in that
   system, not on the kiosk itself: the kiosk is where a visit is recorded,
   not where it is reviewed.
5. If a mentor changes a counting rule later (for example, adjusting which
   days count toward eligibility), every student's totals update the next
   time they are viewed, without anyone touching old visits by hand.

## Rules and edge cases

- **A handful of tags are excluded from every hours total, always.**
  Practice-mode visits, visits closed with no credit, visits still flagged
  for review, and any visit with no departure time never count, no matter
  which rule set is in effect. A team building this should treat these
  exclusions as a single shared rule applied everywhere hours are added
  up, not something each screen re-implements slightly differently.
- **A visit at a special event does not automatically count toward the
  same totals as a regular meeting.** Its category (for example, whether
  it earns general participation credit, a separate "helping other teams"
  credit, or no credit at all) is chosen when the event is set up. See
  [event-attendance.md](event-attendance.md).
- **The kiosk never guesses at eligibility or a percentage.** It hands over
  facts (who, when, what kind); the team's membership system is the only
  place that turns facts into a judgment like "on track" or "behind."
  Keeping that boundary clean is what makes it safe to change the rules
  later.
- A visit that gets flagged by the automatic overnight cleanup (see
  [keeping-records-clean.md](keeping-records-clean.md)) is excluded from
  hours until a mentor reviews it, not counted by default and corrected
  later.

## What it needs to remember

Nothing beyond what the sign-in feature already records: each visit's
category tag. The actual hours totals are not stored anywhere as a fixed
number; they are worked out fresh each time from the underlying visits, so
they are never out of date and never need a separate "recalculate" step.

## What the screen looks like

There is no dedicated screen for this in the kiosk itself. The result
shows up on the student's own hours page in the team's membership system:
two sentences describing it, since the actual design of that page belongs
to that system, not this tool.

```
+--------------------------------------------------+
| Your Attendance                                    |
+--------------------------------------------------+
| Total hours this season:        42.5              |
| Counted toward eligibility:     38.0               |
| On track for competition:       Yes                |
+--------------------------------------------------+
```

## How to check it works

- [ ] Sign someone in and out for a normal meeting: their hours page total
      should increase by the length of that visit once the rules
      recalculate.
- [ ] Put the kiosk into practice mode (see [practice-mode.md](practice-mode.md)),
      sign a made-up ID in and out, and confirm the student hours pages are
      completely unaffected.
- [ ] Have a staff member close a visit with no credit: confirm that visit
      does not add to anyone's total, even though it is a normal-looking,
      fully closed record.
- [ ] Leave a visit open overnight so the automatic cleanup flags it (see
      [keeping-records-clean.md](keeping-records-clean.md)): confirm it
      does not count toward hours until a mentor reviews it.

## Related

- [scan-in-and-out.md](scan-in-and-out.md): where the raw visit comes from
- [keeping-records-clean.md](keeping-records-clean.md): why a clean record
  matters before it is ever counted
- [event-attendance.md](event-attendance.md): how a special event earns a
  different kind of credit
