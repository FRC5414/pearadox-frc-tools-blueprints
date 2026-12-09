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
- It aims to give everyone the same SHARE of their own available time, not
  the same number of shifts. A student who is there for one day of two is
  not asked to work as many shifts as a student who is there for both.
- It also tries to give every job's dedicated members close to their target
  share of that job's shifts.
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
- A final pass walks the finished schedule and moves single shifts from
  whoever is working the largest share of their available time to whoever is
  working the least, so the spread ends up narrow instead of lopsided.
- Seats emptied by the repair steps are offered to somebody else afterward,
  so a gap only remains when filling it would cost someone their lunch or
  break a hard rule.
- A seat with genuinely nobody free to fill it is left empty rather than
  force-filled, and shows up as a coverage warning instead.
- It respects the rhythm of the day: jobs tied to match play, a side
  program, lunch, or playoffs are only staffed when they should be (see
  [staff-jobs-around-the-day.md](staff-jobs-around-the-day.md)).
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
   through the rest of the schedule slot by slot (the most squeezed day
   first, and within each slot the most squeezed job first), then repairs
   missing scouting shifts and missing lunches, re-offers any seat those
   repairs emptied, and finally rebalances shifts between people.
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
- **Fairness is a share of available time, never a shift count.** The first
  version balanced raw shift counts, which is only fair when everyone is
  there equally long. On a real two-day event a student who came for one day
  ended at about nine tenths of their available time while a both-days
  student sat near two fifths. The score now uses each person's utilization,
  the same percentage the grid editor shows beside their name, and the
  generator and the editor share one calculation so the two cannot drift.
  People who hold an all-day job are exempt from the overscheduled warning:
  the drive team is in that seat by design.
- **Fill the tightest day and the tightest job first.** A greedy generator
  that fills days in calendar order spends the roomy day's flexibility before
  it sees the cramped one. Ordering by how constrained a day or a job is
  (empty seats compared with people who could legally sit in them) fixes
  most of this.
- **A greedy generator alone is not enough, so the finished grid is
  rebalanced.** A greedy only goes forward, so it cannot know that the
  student it is spending Saturday on will also be there Sunday. Rather than
  build a second allocator that plans quotas up front (tried, and it fought
  every other preference), the last step moves single shifts from the most
  used people to the least used. A move is made only if it leaves the two
  people closer together (otherwise it overshoots and never stops), never
  empties a seat, never takes someone's only qualifying scouting shift,
  never hands a break slot to someone already working the break, and leaves
  alone any job where a lead typed an explicit share. On a real roster this
  narrowed the spread from about 47 points to about 16, against about 15
  that was mathematically reachable.
- **Do not add randomness.** It is tempting to think a deterministic
  generator is stuck in a rut. Adding random noise to the score and sweeping
  it made the spread steadily worse, because the score IS the fairness
  signal and noise just picks someone who is not the least used.
- **Soft targets only push away, they do not pull in.** A person with no
  typed share target is only discouraged from a job they have already
  worked more than their part of, never pulled toward one, because a target
  that pulls acts like a quota and drags people into jobs they did not ask
  for. A typed share still pulls both ways, since a lead asked for it.
- **Preference rank is a nudge, not a trump card.** When the penalty for
  choosing a backup member over a first choice was large, a backup member
  lost to a first choice who had already worked far more, slot after slot.
  The gap between ranks is now small compared with the fairness weight. The
  general student pool, by contrast, stays expensive on purpose: it is the
  overflow that guarantees everyone scouts once, and making it cheap filled
  specialist rows with people who never signed up for them.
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
- [ ] Generate for an event where one student attends one day and another
      attends both, and confirm their percentages in the shift counter end
      up close together.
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
- [staff-jobs-around-the-day.md](staff-jobs-around-the-day.md)
- [publish-a-schedule.md](publish-a-schedule.md)
- [../data-model.md](../data-model.md)
