# Hours classifier (turning check-ins into credited hours)

**Who uses it:** everyone indirectly (it powers the numbers shown to students,
parents, and mentors)
**Part of:** Team Portal
**Builds on:** [season-meeting-calendar.md](season-meeting-calendar.md)

## Why it exists

Raw check-in and check-out times are not the same thing as "hours that count."
A student who arrives early and leaves late did not necessarily earn credit
for all of that time: credit should generally be measured against when a
meeting was actually scheduled. A team also cares about more than one kind of
number: total time at the workspace, time during the pre-competition season
that specifically counts toward a participation requirement, and time during
the competition season used to calculate an attendance percentage. This
feature is the single set of rules that turns raw visits into all of those
numbers, computed fresh every time rather than saved once and left to go
stale.

## What it does

- Turns every check-in/check-out visit into one or more of these totals for a
  person: overall time at the workspace, time that counts toward general
  participation, time that counts toward the competition-season percentage,
  and time logged specifically at recognized mentoring or outreach activities.
- Clamps credited time to the meeting window that was actually scheduled that
  day (see [season-meeting-calendar.md](season-meeting-calendar.md)), so
  arriving very early or leaving very late does not inflate the numbers past
  what was scheduled.
- Gives a short grace period at both the start and the end of a scheduled
  window: checking in a little after the start still credits from the
  official start time, and checking out a little after the official end still
  credits through the official end. This can only help a student reach the
  scheduled total; it can never push them over it.
- Computes a competition-season attendance percentage by comparing time
  credited during marked competition-eligible days against the total possible
  time on those days.
- Recomputes everything fresh every time it is displayed, using the current
  rules and the current calendar, rather than saving a single frozen number.
  This means correcting a rule or a calendar mistake automatically fixes every
  past display of these numbers too.
- Excludes certain kinds of records entirely from every total: test scans made
  while checking the equipment, records flagged for a mentor to review, and
  records where someone left without properly checking out.

## How it flows

1. Someone checks in and out at the kiosk; a raw visit record is created.
2. Whenever anyone views hours (a student's own page, a parent's view, a
   mentor's team-wide report), the classifier reads that day's scheduled
   meeting window from the season calendar and the raw visit records for the
   relevant time range.
3. It clamps each visit to its scheduled window (with the small grace period
   at each edge), sorts the credited time into the right buckets, and computes
   any percentage or category totals.
4. The result is shown; nothing about the computed totals themselves is saved
   anywhere, so changing a rule or fixing a calendar mistake shows up
   immediately everywhere the numbers are displayed.

## Rules and edge cases

- **A visit is clamped to the scheduled meeting window for that day, not to
  the visit's own start and end time.** If there is no scheduled meeting at
  all that day, the visit earns zero credit toward the schedule-based totals,
  even though the raw check-in and check-out are still recorded and shown.
- **Two separate meeting windows on the same day (a morning session and an
  afternoon session, say) are credited separately.** A person present for the
  whole stretch, including the gap between them, earns nothing extra for that
  gap.
- **The grace period only ever helps, never hurts.** It cannot push a credited
  total above the scheduled window's own length; the denominator used for a
  percentage always uses the true scheduled length, never the extended one.
- **The four kinds of totals (overall, general participation, competition
  percentage, and recognized mentoring/outreach) are counted separately from
  each other**, so a hard number does not accidentally get counted twice
  toward two different requirements.
- **All day boundaries and comparisons use one fixed time zone for the whole
  team**, and the underlying stored value is always a plain count of seconds
  since a fixed reference point, never a value tied to any particular time
  zone. Any date math that adds "one day" must account for the days each
  year when daylight saving time makes that day longer or shorter than usual.
- **Certain records never count toward anything:** an equipment test scan, a
  record a mentor has flagged for review, a record where the person left
  without confirming their departure, and any visit still open (no checkout
  yet) or with a nonsensical (zero or negative) duration.
- The classifier can also credit time logged at a specific recognized
  activity (a scheduled outreach event or mentoring session) even outside a
  regular meeting window, using that activity's own defined time window
  instead of the general schedule.

## What it needs to remember

Nothing of its own: it reads the season calendar's meeting windows (see
[season-meeting-calendar.md](season-meeting-calendar.md)) and the raw
check-in/check-out visit records, and produces its totals by calculation only,
every time they are requested.

## What the screen looks like

The classifier has no screen of its own; its output is what
[attendance-records-and-views.md](attendance-records-and-views.md) displays.
A simple example of the rule it applies:

```
Scheduled window: 5:00pm - 9:00pm
Checked in: 5:07pm (within grace)  -> credited from 5:00pm
Checked out: 9:03pm (within grace) -> credited through 9:00pm
Credited: 4.0 hours (the full scheduled window)
```

## How to check it works

- [ ] Check in slightly after a scheduled window starts and confirm the
      credited time still starts from the scheduled start, not the actual
      check-in time.
- [ ] Check in on a day with no scheduled meeting at all and confirm zero
      schedule-based credit, even though the raw visit still shows.
- [ ] Simulate two separate windows on one day with a gap between them and
      confirm the gap earns no credit for someone present the whole time.
- [ ] Change a past calendar entry's scheduled time and confirm every already
      displayed total for that date updates automatically, with nothing to
      manually recalculate.
- [ ] Confirm a test scan or a flagged record contributes to no total at all.

## Related

- [season-meeting-calendar.md](season-meeting-calendar.md)
- [attendance-records-and-views.md](attendance-records-and-views.md)
- [hours-tigers-and-mentoring.md](hours-tigers-and-mentoring.md)
