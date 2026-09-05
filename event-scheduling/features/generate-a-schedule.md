# Generate a schedule

**Who uses it:** schedule leads and mentors
**Part of:** Competition Scheduler
**Builds on:** [set-up-an-event.md](set-up-an-event.md),
[set-role-preferences.md](set-role-preferences.md),
[enter-availability.md](enter-availability.md)

## Why it exists

The old spreadsheets left building the grid entirely to a human, cell by
cell, with fairness checked afterward by formulas that regularly broke. This
tool flips that: leads describe the event (days, jobs, roster, preferences,
availability) and the app proposes a complete, legal first draft on its own.
A lead's job becomes reviewing and touching up a draft instead of placing
every seat by hand. "A fair draft" means one where nobody is double-booked,
the team's hard rules are never broken, and time in each job is spread
across the people who want it rather than landing on whoever a human thought
of first.

## What it does

- One button fills every empty seat in the schedule for the whole event,
  respecting everything already locked in place by hand.
- It never breaks the team's two hard rules: nobody is placed in two jobs at
  the same time, and nobody who is on a job marked "never scouts" (the
  drive team) is placed in a scouting job.
- It tries to give every job's dedicated members close to their target
  share of that job's shifts, and otherwise spreads shifts toward whoever
  has fewer so far.
- It tries to keep a person in the same job for a comfortable stretch rather
  than swapping them out every single time slot, but stops rewarding that
  once a shift has run about an hour, so people rotate through instead of
  camping one seat all day.
- It makes sure every student who is expected to scout gets at least one
  scouting shift somewhere in the event, even if that means slightly
  reworking a slot it already filled.
- Jobs marked "all day" (a fixed drive team, the team mascot) are assigned
  once per day, before anything else, since those people's whole day is
  already spoken for.
- A seat with genuinely nobody free to fill it is left empty rather than
  force-filled, and shows up as a coverage warning instead.
- Running it again after making changes is safe: anything locked in place
  (see the grid editor) stays exactly where it is, and only the rest is
  redone. A separate button clears everything the generator placed, leaving
  only what was set by hand.
- Every check the generator itself respects also runs live as findings
  while a lead edits by hand, so a manual change that breaks a rule shows up
  immediately.

## How it flows

1. A lead finishes entering days, jobs, roster, role preferences, and
   availability for a draft event.
2. The lead presses Generate. The app fills all-day jobs first, then works
   through the rest of the schedule slot by slot, then makes a final pass to
   fix anyone missing their one required scouting shift.
3. The result appears on the grid immediately: filled seats, any coverage
   gaps left empty, and a findings list of everything worth a second look.
4. The lead reviews the findings, makes manual touch-ups, and can regenerate
   as many times as needed; anything the lead has locked in place survives
   every regeneration.
5. Once the findings show no blocking problems, the lead publishes (see
   publishing).

## Rules and edge cases

- **Scouting is required for students only.** Mentors, parents, teachers,
  and adult volunteers are on the roster to cover jobs, not to hit a
  fairness target, so the "everyone scouts at least once" check skips them
  entirely.
- **The impact-day exemption is narrow.** A person on an impact-focused job
  is not required to scout on the day marked as the event's impact day, and
  the app only gently flags it (not a hard stop) if they end up scouting
  there anyway. They still owe their one scouting shift somewhere else in
  the event, unless every day of the event is the impact day, in which case
  they are excused entirely.
- **A part-time hour budget is a daily total.** It is treated as a cap on
  hours per day, not a specific window of the day, matching how the team
  always recorded it.
- **Target shares are a soft goal, never a hard wall.** They are shown as
  actual-versus-target percentages next to the fairness counters, and the
  generator leans toward them, but a lead's manual edits or a thin roster
  can always miss a target without blocking anything.
- **The comfortable-shift-length preference is a guess.** By default the app
  rewards keeping someone in the same seat for about an hour before it
  starts preferring to rotate someone else in; this number came from one
  maintainer's read of past events and is expected to be adjusted after
  running a real one.
- **The two free-time warnings only apply to students, and their
  thresholds are guesses too.** By default, a student whose free time at
  the event drops under about a fifth of the time they said they were
  available is flagged as possibly overscheduled, and one whose free time
  is over about three-quarters of their available time is flagged as
  barely scheduled at all. Both numbers are starting points the team plans
  to tune once real events give feedback, not fixed rules.
- **The scouting-minimum repair can reshuffle other seats.** If the only way
  to get someone their required scouting shift is to bump one of their
  other already-placed shifts, the generator does exactly that and lets the
  now-empty seat show up as a coverage-gap warning. A missed scouting
  requirement is treated as worse than a visible coverage gap.
- **Two robots at one event means duplicated jobs, not shared seats.** The
  two-robot starting template gives each robot its own pit and drive-team
  rows rather than trying to model which robot is on the field at any given
  match, because match-by-match schedules are not known far enough ahead of
  time to plan around. A rotating second robot's crew is deliberately
  scheduled as "on" for the whole day, and who actually drives which match
  is worked out informally at the field.
- **Running the generator is always safe to repeat.** It never touches
  anything locked in place, and a "clear generated" action can undo
  everything it placed without touching manual work.

## What it needs to remember

Nothing new beyond what setup, role preferences, and availability already
recorded: the generator and its live checks are a calculation over that
data, not a separate record of their own. Each generated seat is tagged as
generator-placed (versus placed by hand) and as locked or not, so a repeat
run knows what it is and is not allowed to touch.

## What the screen looks like

The generator and its findings live inside the grid editor's toolbar and
sidebar; see [edit-the-grid-by-hand.md](edit-the-grid-by-hand.md) for the
full screen. In short:

```
[Generate]  [Clear generated]  ...  [Publish]
--------------------------------------------
Findings (1 error, 6 warnings)
  Ada is in Pit Boss + Scout at once (Day 1, 10:00)
  Media below capacity on Day 2 (3 slots) [best effort]
  Grace has no scouting shift yet
  ...
```

## How to check it works

- [ ] Generate a draft for a small event and confirm every student ends up
      with at least one scouting shift.
- [ ] Confirm nobody appears twice in the same time slot after generating;
      deliberately double-book someone by hand afterward and confirm the
      findings list flags it as an error, not a warning.
- [ ] Lock one generated seat in place, regenerate, and confirm that seat is
      unchanged while the rest of the schedule is rebuilt.
- [ ] Mark a job's coverage as "best effort", make it impossible to fully
      staff, and confirm the gap shows as a warning rather than blocking
      generation.

## Related

- [edit-the-grid-by-hand.md](edit-the-grid-by-hand.md)
- [publish-a-schedule.md](publish-a-schedule.md)
- [../data-model.md](../data-model.md)
