# Attendance Kiosk: the data, in plain language

This tool keeps track of a small number of things. None of it is a full
membership system: it deliberately leans on the team's existing one for
names, requirements, and standing, and only owns the raw facts of who
signed in and out and when.

## Kiosk device

A paired screen the team uses for attendance: the shop's main kiosk, a
second one at a satellite location, or a staff member's own phone or
laptop used temporarily. Each one remembers a short, friendly label (so a
mentor can tell devices apart on a list), whether it is currently in
practice mode, and which special event or mentoring session (if any) it is
currently pointed at. A device is either paired and usable, or not paired
at all; there is no in-between state.

## Visit (attendance record)

The core fact this whole tool exists to capture: one row per person per
time they were present. Remembers who it belongs to, when they arrived,
when they left (or that they have not left yet), what kind of visit it
was (a regular meeting, a practice scan, or a special event), whether a
mentor should take a look at it, and whether a staff member deliberately
decided it should not count toward hours. A person can hold more than one
open visit at once only if they belong to different kinds (a real visit
and a practice visit, for instance); never two open visits of the same
kind.

## Person identity

The mapping from a raw badge number to something meaningful: a display
name, what kind of person they are (student, mentor, alumnus, or outside
visitor), an optional link to their account in the team's other systems,
an optional approved photo, whether an admin still needs to give them
a name, and a short list of today-or-later mentoring sign-ups (date, session
name, and whether they are signed up, a helper, or interested) copied in from
the membership system for the wall's chips. This is deliberately its own thing, separate from the team's main
membership records, because mentors, alumni, and visitors often are not in
that system at all, and because the kiosk needs to work even for someone
whose membership record is incomplete.

## Special event

A named gathering set up ahead of time: a demo, a camp, a pipeline
meeting, or something else, with a chosen hours category (a mentoring
credit, a general outreach credit, or none) and a start time (and, once
it is over, an end time). Devices point at an event while it is running;
visits made on those devices during that time get tagged with the event
instead of counting as a plain meeting visit.

## Mentoring interval

For the lighter-weight "who is mentoring right now, during a normal
meeting" feature: one row per stretch of time a student was marked as
actively mentoring, tied to a mentoring session's own time window. This is
never a visit of its own; it is a marker layered on top of a student's
ordinary attendance, used only to work out how much of their normal visit
should count as mentoring time.

A visit never stores any of this: sign-up chips are display-only and are
discarded by date once a day passes.

## Things this tool reads but does not own

- **The team roster and accounts.** This tool does not decide who a
  person is; it reads that from the team's membership system and mirrors
  just enough (a name, a photo, whether someone is staff) into its own
  person identity records so the wall can display something useful.
- **Requirements and standing.** Whether a student owes a safety item or
  another requirement, and whether their overall standing with the team is
  on hold, are both decided entirely by the team's membership system and
  simply mirrored here for the warning rings on the wall (see
  [features/wall-alerts.md](features/wall-alerts.md)).

## How the pieces relate

```
  Person Identity  <---- linked to ---->  (team's own membership account)
        |
        | describes
        v
      Visit  <---- tagged with ----  Special Event
        |
        | happens on
        v
  Kiosk Device  <---- currently pointed at ----  Special Event

  Mentoring Interval  ---- overlaps with ---->  Visit
                      ---- bounded by ------->  Special Event's time window
```

A visit always belongs to exactly one person identity and one kiosk
device, and optionally to one special event. A mentoring interval never
replaces a visit; it only describes a slice of time layered on top of one.
