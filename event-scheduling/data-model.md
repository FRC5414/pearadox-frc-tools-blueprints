# Competition Scheduler: data model

Plain-language entities, no table or column names. See each feature file for
how these get used day to day.

## The entities

**Event.** One competition weekend (or a single-day offseason event). Holds
its name, season, kind (a small offseason event, a qualifying event, a
championship-scale event, or something else), whether it is still a draft
or has been published, an optional venue note, the short word used in its
students' web address, and, once published, a saved copy of the whole
schedule for the offline student page and the venue-screen link to read. It
can optionally point at one entry in the team's master list of events kept
elsewhere in the team's tools, for shared reporting; nothing in this tool
requires that link.

**Day.** One calendar day of an event, with a start time, an end time, how
long each time slot is (typically one hour, sometimes thirty minutes for
tight pit-scouting shifts), and whether it is the day the team's
impact-focused activities happen. An event has one or more days.

**Agenda entry.** A note shown across the top of a day's grid: either a
plain label like "lunch" or "awards" with no staffing attached, a
concurrent side program (an inclusion event running alongside the normal
schedule) that needs its own staffed rows underneath it, a block of match
play, a lunch break, or the elimination rounds.

**Job.** A role that needs covering during an event (Pit Crew, Scout,
Media, Drive Team, and so on). Holds a name, which group it is shown under,
how many people it needs at once, and a set of switches: whether time in it
counts toward a person's scouting requirement, whether its members are
excluded from scouting entirely, whether its members are excused from
scouting only on the impact day, whether it is filled once for the whole
day instead of once per time slot, whether it is a mentor-only row, whether
it pairs an experienced person with a learner, and whether a gap in its
coverage is acceptable or something to flag. A job can also be tied to a side program (staffed only during it),
limited to match play, given a smaller number of seats for lunch and for the
playoffs, or marked as the scout lead job whose members are preferred for
playoff scouting. An event has many jobs.

**Person.** Someone on an event's roster: a student, mentor, parent,
teacher, or other volunteer. Linked to their team portal account when they
have one (which is what lets them see their own shifts on their phone), or
just a name when they do not. Optionally carries a daily hour budget for
someone who can only help part of the day. A person belongs to exactly one
event's roster; the same real person shows up as a separate roster entry on
every event they help with.

**Role preference.** Which job a person is willing to work, whether it is
their first choice or a backup, and roughly what share of that job's shifts
they would like. This is the list the schedule generator draws candidates
from for each job.

**Unavailability.** A block of time on a specific day that a person cannot
work, with an optional reason, and a note on whether it was typed in by
hand or written automatically from the team's sign-up list.

**Assignment.** One person filling one seat of one job for a block of time
on one day. Remembers whether it was placed by the automatic generator or
by a person's own click, and whether it is locked against being moved by a
future run of the generator.

**Scout group.** (Pit scouting only) A named group and the list of team
numbers it is responsible for visiting during pit scouting.

## How they relate

```
Event
 |-- Day (one or more)
 |     `-- Agenda entry (zero or more, per day)
 |-- Job (one or more)
 |     `-- Role preference (zero or more, one per person interested)
 |-- Person (zero or more, the roster)
 |     |-- Role preference (links a person to a job)
 |     `-- Unavailability (zero or more, per day)
 |-- Assignment (links one Person + one Job + one Day + a time range)
 `-- Scout group (zero or more)
```

A job's seats are filled by assignments; a person's role preferences steer
which assignments the generator is willing to create for them; a person's
unavailability blocks assignments from ever landing there in the first
place. Everything hangs off one event: copying an event (see
[features/copy-an-event.md](features/copy-an-event.md)) duplicates the days,
agenda, and jobs into a brand-new event, but never the roster's
availability, role preferences, assignments, or scout groups, since those
describe one specific weekend rather than the event's general shape.

## Related

- [roles-and-access.md](roles-and-access.md)
- [features/README.md](features/README.md)
