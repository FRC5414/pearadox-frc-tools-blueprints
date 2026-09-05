# Grant schedule leads

**Who uses it:** mentors and admins
**Part of:** Competition Scheduler
**Builds on:** nothing

## Why it exists

Building a schedule is real work that a mentor should not have to do alone
every single event, but handing every student full staff-level access to
the tool is more than most events need. This feature lets mentors deputize a
handful of students as schedule leads: students who can build and edit
draft schedules for every event, without being able to do anything a
student should not, like publishing on the team's behalf or changing who
else has this same power.

## What it does

- A dedicated page lists every student on the team with a button to grant
  or take away schedule-lead standing.
- A schedule lead can create and edit draft events, enter anyone's
  availability and role preferences, edit the grid by hand, and run the
  schedule generator, exactly like a mentor can.
- A schedule lead cannot publish or unpublish an event, cannot grant or
  revoke this same standing for anyone else, and cannot do anything the
  tool reserves for mentors and admins.
- This standing applies across every event; it is not granted per event.
- Mentors and admins already have every capability this grants, and so do
  not appear on this list at all; it exists purely to extend student
  access.

## How it flows

1. A mentor opens the schedule-leads page and searches the roster for a
   student.
2. Clicking "make lead" grants that student the ability to build and edit
   draft schedules from that point forward.
3. The student can now do everything a schedule lead can, across any event,
   starting immediately.
4. A mentor can revoke the standing the same way at any time, immediately
   removing that access.

## Rules and edge cases

- Only mentors and admins can grant or revoke schedule-lead standing;
  a schedule lead cannot promote another student, even one they trust.
- Revoking the standing does not undo anything that student already built;
  it only stops them from making further changes to draft schedules going
  forward.
- This is a team-wide standing granted from inside this tool, separate from
  the team portal's own staff permission system; a person is either a
  mentor or admin already (and does not need this at all), or a student who
  may or may not have been granted it here.
- A student who is not in good standing with the team (for example, missing
  a required team deadline) loses access to this entire tool automatically,
  the same as every other team tool, regardless of whether they hold
  schedule-lead standing.

## What it needs to remember

For each student: whether they currently hold schedule-lead standing.

## What the screen looks like

```
+--------------------------------------------------+
| Schedule leads                                    |
+--------------------------------------------------+
| Search students: [                    ]            |
+--------------------------------------------------+
| Ada Lovelace           [lead]          [Revoke]    |
| Grace Hopper                            [Make lead]|
| Katherine Johnson                       [Make lead]|
+--------------------------------------------------+
```

## How to check it works

- [ ] Grant schedule-lead standing to a student and confirm they can now
      create a draft event and run the generator.
- [ ] Confirm that same student still cannot publish an event or open this
      grant page themselves.
- [ ] Revoke the standing and confirm the student immediately loses editing
      access on draft events.

## Related

- [../roles-and-access.md](../roles-and-access.md)
- [generate-a-schedule.md](generate-a-schedule.md)
