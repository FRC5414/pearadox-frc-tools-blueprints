# Publish a schedule

**Who uses it:** mentors and admins (publishing); everyone signed in
benefits from what publishing produces
**Part of:** Competition Scheduler
**Builds on:** [generate-a-schedule.md](generate-a-schedule.md),
[edit-the-grid-by-hand.md](edit-the-grid-by-hand.md)

## Why it exists

A schedule is only useful once the team can actually rely on it: students
checking their phones at the venue, a laptop showing it on a wall, a printed
copy taped up in the pit. Publishing is the moment a draft becomes that
trusted, shared version, and the moment the app locks setup down so it
cannot quietly drift out from under the copy everyone is now relying on.

## What it does

- A single action turns a draft event into a published one, visible to
  everyone signed in instead of only leads and mentors.
- Publishing is blocked while any hard rule is broken (someone double-booked,
  or a person on a never-scouts job scheduled to scout); the app names the
  count and will not let the lead through until they are fixed.
- Ordinary warnings (a coverage gap, someone missing a scouting shift, an
  overscheduled student) do not block publishing, but the lead is asked to
  confirm before going ahead if any remain.
- Publishing saves a compact, self-contained copy of the whole event for
  students' event page to read, so their phones can keep showing it even
  with no signal at the venue (see the companion feature).
- Once published, every setup screen (days, jobs, roster, role preferences)
  locks against editing until a lead unpublishes the event again.
- A lead can unpublish at any time to make further changes, then republish
  when ready; students' saved copies catch up automatically the next time
  their phone has a connection.

## How it flows

1. A lead reviews the findings list on the grid editor until only warnings
   they are comfortable with remain (or none at all).
2. The lead presses Publish. If any hard rule is still broken, the app
   refuses and says how many need fixing first.
3. If only warnings remain, the app asks the lead to confirm before
   continuing.
4. Publishing flips the event to published, saves the students' copy, and
   unlocks the event's page for everyone signed in.
5. If plans change, a lead unpublishes, edits, and republishes; the change
   reaches every phone the next time it has a connection.

## Rules and edge cases

- The two hard rules (double-booking, and a never-scouts person placed in a
  scouting job) are the only things that can block publishing outright;
  everything else is a judgment call left to the lead, since a lead at the
  venue at seven in the morning sometimes has to accept an imperfect
  schedule.
- Publishing does not change who is assigned anywhere; it only changes who
  can see and edit the schedule.
- Unpublishing does not erase the saved students' copy; it simply stops it
  from being served until the event is published again, so a lead can
  safely unpublish to fix something small without students losing what they
  already saved to their phones.
- The saved copy made at publish time only ever includes what students
  already see elsewhere in the app (short names, their shifts, the agenda);
  it never includes anything a lead would consider private, like a person's
  contact details or the notes on their availability.
- Republishing after a change replaces the saved copy entirely; there is no
  partial update.

## What it needs to remember

Whether an event is currently a draft or published, and, once published, a
saved snapshot of the whole schedule as it looked at that moment (used by
the companion event page and the venue-display link, described elsewhere).

## What the screen looks like

Publishing lives in the grid editor's toolbar (see
[edit-the-grid-by-hand.md](edit-the-grid-by-hand.md)); the confirmation is a
plain yes/no prompt:

```
Publish with 3 warning(s)?
  Grace has no scouting shift yet
  Media below capacity on Day 2 (2 slots)
  Mae has only 12% free time (overscheduled)
              [Cancel]   [Publish anyway]
```

## How to check it works

- [ ] Try to publish an event with a deliberate double-booking and confirm
      the app refuses and names the problem.
- [ ] Fix the double-booking, leave a coverage-gap warning in place, and
      confirm publishing asks for confirmation but succeeds once confirmed.
- [ ] After publishing, confirm a student who was not a lead can now see the
      schedule, and that the setup pages refuse further edits until the
      event is unpublished.
- [ ] Unpublish, change one assignment, republish, and confirm the change
      reaches a student's event page.

## Related

- [generate-a-schedule.md](generate-a-schedule.md)
- [see-your-schedule-at-the-event.md](see-your-schedule-at-the-event.md)
- [show-the-schedule-on-a-venue-screen.md](show-the-schedule-on-a-venue-screen.md)
