# Set up an event

**Who uses it:** schedule leads / mentors and admins
**Part of:** Competition Scheduler
**Builds on:** nothing

## Why it exists

Before this tool, every competition weekend started from a copied Google
Sheets grid: days across the top, jobs down the side, one big table of who is
where. Copying the old file forward brought along last event's names, missed
a role the new venue needed, and broke the fairness math the sheet tried to
compute with formulas. Setting up an event here means describing the weekend
once (days, jobs, how many people each job needs) and letting the app build
and check the grid from that description, instead of hand-editing a
spreadsheet copy.

## What it does

- A lead creates an event with a name, a season, a short web address word
  (used for the students' event page later), and a kind: a small offseason
  event, a qualifying event, or a championship-scale event.
- Creating an event offers a starting set of jobs (a "template") sized to
  match: a small set for a simple offseason weekend, a two-robot version of
  that same set when the team is running two robots at once, and larger sets
  that add jobs like an impact-award team, extra scouts, and logistics roles
  for bigger events. The lead can also start from nothing.
- A lead adds each day of the event with its start and end time and how long
  each time slot is (normally one hour; pit-scouting days often use
  30-minute slots). One day can be marked as the event's impact-focused day.
- A lead adds agenda notes across the top of the grid (doors open, lunch,
  awards) and can mark a side program that runs alongside the normal
  schedule (an inclusion event, a mentor meetup) as its own staffed block.
  Entries can also be marked as match play, lunch, or playoffs, and a lead
  can edit an entry later instead of deleting and retyping it. See
  [staff-jobs-around-the-day.md](staff-jobs-around-the-day.md).
- A lead adds, edits, or removes jobs at any time while the event is still a
  draft: a name, which group it belongs to (Pit, Scouting, Media, ...), how
  many people that job needs at once, and a handful of switches described
  below.
- Each job carries switches that change how the schedule gets built: does
  time in this job count toward a person's scouting requirement, do members
  of this job never scout at all (the drive team), are members excused from
  scouting only on the impact day, does this job get one assignment for the
  whole day instead of one per time slot (a fixed drive team, the team
  mascot), is this a mentor-only row, does it pair up an experienced person
  with someone learning, and is a gap in this job's coverage acceptable or
  something that should be flagged. A job can
  also be limited to a side program, to match play, or to custom hours, with
  its own lunch and playoff seat counts.
- A lead can spin up a demo event filled with made-up names and a made-up
  roster, just to try the schedule generator before trusting it with a real
  event.

## How it flows

1. A lead opens the event list and starts a new event, picking a name, a
   season, a kind, and a starting template (or none).
2. The app creates the event as a draft and takes the lead straight to its
   day-and-role setup screen.
3. The lead adds each day of the weekend with its times and slot length, and
   reviews or edits the template's starting jobs: renaming one, changing how
   many seats it needs, flipping a switch.
4. The lead adds any agenda notes or side-program blocks for the weekend.
5. From here the lead moves on to building the roster and role preferences,
   then availability, then generating the draft schedule.

## Rules and edge cases

- An event can only have its days, jobs, and setup changed while it is a
  draft. Once published, setup is locked until a lead unpublishes it again.
- Time slots are half-hour or one-hour blocks measured from the day's own
  start time, in the team's local time zone; a weekend that spans midnight
  is still two separate days, each with its own start and end time.
- A job's "all day" switch and its "one time slot at a time" behavior are
  mutually exclusive by design: all-day jobs get exactly one assignment
  spanning the whole day per seat, everything else gets one assignment per
  time slot (which can later be stretched across several slots by hand).
- A job that pairs an experienced person with a learner expects an even
  number of seats (one pair per two seats); the app warns but does not
  block saving an odd number, since a lead may intentionally leave one seat
  open.
- The time pickers on the agenda form list real clock times for the chosen
  day, so a lead never types a slot number.
- Renaming a job does not affect anyone already assigned to it, but it does
  change what a portal poll import (see role preferences) will match against
  going forward.
- Deleting a day or a job also removes every assignment tied to it; the app
  asks for confirmation first.
- The starting templates are a convenience, not a constraint: every job they
  add can be renamed, resized, or deleted afterward, and new jobs can be
  added freely.

## What it needs to remember

For each event: its name, season, kind, current status (draft or
published), an optional venue note, and the web-address word students will
use to reach their event page. For each day: its date, start and end time,
slot length, and whether it is the impact day. For each job: its name, the
group it is shown under, how many seats it needs per time slot, and its
switches (counts toward scouting, never scouts, impact-exempt, all-day,
mentor row, pairing, coverage strictness). For each agenda note or side
program: which day, which time range, its label, and whether it is a plain
note or a staffed block.

## What the screen looks like

Two screens: an event list with a "New event" button and a per-event setup
page with three stacked sections.

```
+--------------------------------------------------+
| Days & setup                    [Back to grid]    |
+--------------------------------------------------+
| Event: name, season, kind, venue        [Save]    |
+--------------------------------------------------+
| Days                                              |
|  Day 1  9:00-17:00  60min  8 slots  [impact day]  |
|  Day 2  8:00-18:00  60min  10 slots               |
|  [+ add day: date, label, start, end, slot len]   |
+--------------------------------------------------+
| Agenda & side programs                            |
|  Lunch     Day 1 12:00           [Delete]         |
|  [+ add: day, label, start slot, end slot]        |
+--------------------------------------------------+
```

## How to check it works

- [ ] Create an event from the two-robot offseason template and confirm it
      arrives with two pit crews and two drive-team rows already named.
- [ ] Add a day, mark it as the impact day, and confirm the grid page shows
      an "impact day" label on it.
- [ ] Add a job with a small number of seats, then increase the seat count
      and confirm the grid grows a new row for the added seat.
- [ ] Try to edit a job on a published event and confirm the page explains
      that setup is locked until the event is unpublished.

## Related

- [set-role-preferences.md](set-role-preferences.md)
- [enter-availability.md](enter-availability.md)
- [generate-a-schedule.md](generate-a-schedule.md)
- [../data-model.md](../data-model.md)
