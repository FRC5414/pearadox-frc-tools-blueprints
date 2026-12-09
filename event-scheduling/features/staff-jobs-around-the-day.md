# Staff jobs around matches, lunch, and playoffs

**Who uses it:** schedule leads and mentors
**Part of:** Competition Scheduler
**Builds on:** [set-up-an-event.md](set-up-an-event.md),
[generate-a-schedule.md](generate-a-schedule.md)

## Why it exists

A competition day has a rhythm: a long stretch of matches, a lunch break,
sometimes a side program, and at the end the elimination rounds. Early
versions treated every job as "needed every slot of the day", so the
generator staffed scouting at 7 AM, scheduled a side-program volunteer for a
whole weekend when the program ran two hours, and filled the elimination
rounds from the same pool as everything else. Leads then spent their time
deleting shifts that should never have existed. Teaching the schedule the
rhythm of the day fixed that at the source.

## What it does

- A day's agenda can hold four kinds of entry: a plain note, a side program
  that needs its own staffed rows, a block of **match play**, and a **lunch**
  break. Elimination rounds are a fifth kind, **playoffs**, which counts as
  match play with a few differences described below.
- A job can follow a side program: it is staffed only during that entry, on
  that day, and not at all on other days. A job with no link keeps working
  the way it always did.
- A job can be marked "during matches": it is staffed only while that day's
  match-play or playoff blocks are running. A day with no match block simply
  leaves that job out, and the grid says so under the table instead of
  showing a wall of empty cells. Scouting and driving jobs are normally set
  this way.
- A job can say how many of its seats stay staffed during lunch. Seats above
  that number are quiet during the break and are never reported as coverage
  gaps.
- A job can say how many of its seats stay staffed during the playoffs. Blank
  means all of them. Zero means "leave this row empty on purpose" (a second
  robot's drive team is not known until the alliances are picked, so guessing
  it just creates clean-up work).
- A job can be marked as the **scout lead** job. In playoff blocks, its
  members are strongly preferred for scouting seats.
- A shift worked during the playoffs is worth nothing toward the "every
  student scouts at least once" rule. The grid's scouting column shows a
  small mark for a student whose only scouting was in the playoffs, so a lead
  can see why they are still short.
- Entries on the agenda can be edited in place (label, times, kind), not just
  added and deleted.

## How it flows

1. While setting up the days, a lead adds agenda entries and picks a kind for
   each: note, side program, matches, lunch, or playoffs. The time pickers
   list real clock times for that day, not slot numbers.
2. On each job, the lead chooses when it is active: all day, during a side
   program, during matches, or custom times. Lunch and playoff seat counts are
   optional extra fields.
3. Generating the schedule asks one question of every seat in every slot:
   "is this seat staffed right now?" The answer comes from the job's rules
   and that day's agenda. Seats that are not staffed are skipped, shown as
   quiet cells, and never counted as gaps.
4. After generating, a lead reviews the lunch warning (see below) and the
   playoff scouting marks and fixes anything by hand.

## Rules and edge cases

- **One question, answered in one place.** Every part of the tool (the
  generator, the rule checker, the editable grid, the spreadsheet export,
  the copy-an-event feature) must ask the same "is this seat staffed right
  now?" question through the same piece of code. Early on, each had its own
  version and they drifted apart: the grid showed a seat the generator never
  filled, and a copied event staffed a job all day that the original did not.
- **Editing an agenda entry must keep the jobs that follow it.** Deleting an
  entry and retyping it silently unlinks every job tied to it, and those jobs
  fall back to staffing all day. That is why entries are editable, and why
  saving an edit refreshes the working hours of every job that follows the
  entry.
- **Lunch is a rule, not just a label.** A person who is free during the
  break, or has a shift right beside it with nothing to eat in between, gets
  a gentle "no lunch" warning (an all-day assignment counts as free during
  lunch). The generator rotates people so the same students do not miss the
  break every day, and a final repair step can vacate a slot to give someone
  a meal and refill it from a person who already ate.
- **Playoffs are scouted by the leads, and do not count.** The fairness goal
  is that every student gets a scouting shift while they can learn from it.
  Elimination rounds are a high-stakes, specialist job, so they go to leads
  first and do not tick the box for anyone else.
- **Zero seats and "no seats needed" are different.** A job set to zero
  playoff seats is empty on purpose and is never flagged. A job with no
  staffing at all during a block would be flagged as a gap.
- **An old event keeps old settings.** Adding these capabilities to a tool
  that already has events does not retag their existing agenda entries or
  jobs. A lead changes them by hand, which is why editing entries matters.
- **Per-match rotation is still not modeled.** The schedule knows when
  matches run, not which match a given driver plays.

## What it needs to remember

Each agenda entry remembers its kind in addition to its label and times. Each
job remembers: which agenda entry it follows (if any), whether it works only
during matches, how many seats stay staffed at lunch, how many stay staffed in
the playoffs, and whether it is the scout lead job.

## What the screen looks like

```
Day 1 agenda
  8:00  Doors open               note
  9:00  Qualification matches    matches     [Edit] [Delete]
 12:00  Lunch                    lunch
  1:00  Qualification matches    matches
  4:00  Eliminations             playoffs

Job: Scout          Active: [ ] All day  [x] During matches  [ ] Custom
                    Seats at lunch: [ 1 ]   Seats in playoffs: [   ]
Job: Scout Lead     [x] Scout lead job
```

## How to check it works

- [ ] Mark a job "during matches", generate, and confirm nobody is placed
      outside the match blocks.
- [ ] Set a job to one seat at lunch and confirm the other seats are empty
      during the break with no gap warning.
- [ ] Give a student scouting shifts only during playoffs and confirm they are
      still reported as short of their scouting shift.
- [ ] Edit an agenda entry's time and confirm a job linked to it moves with it
      rather than becoming an all-day job.
- [ ] Should NOT happen: a job set to zero playoff seats appearing in the
      coverage warnings.

## Related

- [set-up-an-event.md](set-up-an-event.md)
- [generate-a-schedule.md](generate-a-schedule.md)
- [pit-scouting-pairs.md](pit-scouting-pairs.md)
