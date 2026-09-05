# Enter availability

**Who uses it:** students / mentors / parents / volunteers on an event's
roster; schedule leads and mentors editing on anyone's behalf
**Part of:** Competition Scheduler
**Builds on:** [set-up-an-event.md](set-up-an-event.md)

## Why it exists

The old spreadsheets had a single "Unavailable" row people penciled
themselves into, easy to miss and impossible for the sheet to check against.
This tool makes availability real data: a block of time a person marks as
unavailable, checked by both the schedule generator and the live warnings in
the grid editor, so nobody gets scheduled over a class conflict, a ride
leaving early, or a shift they already told a lead about.

## What it does

- Anyone on an event's roster can mark their own unavailable time blocks
  while the event is still a draft: pick a day, a start time, an end time,
  and an optional reason.
- Schedule leads and mentors can enter or edit availability for anyone on
  the roster, at any time, including after the event is published.
- Once an event is published, only leads and mentors can change
  availability; the people it is written for can no longer edit their own.
- A person can also be given a part-time hour budget for the event: a
  number of hours per day they are able to help, separate from marking
  specific time blocks. This is set by a lead alongside that person's role
  choices, not on this page.
- Availability blocks that came from the team's portal event sign-up (see
  the roster sync feature) are labeled so it is clear they are managed by
  that sync rather than typed in by hand.
- Leads see a "not heard from yet" list: roster members with no
  availability entered and no part-time budget set, which may simply mean
  they are free the whole time, but is worth a nudge before generating the
  schedule. A button copies the list of names to paste into a group chat.

## How it flows

1. A roster member opens the event's availability page and sees their own
   entries (leads and mentors see everyone's).
2. They pick a day, a start and end time, and optionally a reason, and add
   the block.
3. The generator and the grid editor immediately treat that block as off
   limits, whether it existed before or after the schedule was last built.
4. Before generating, a lead checks the "not heard from yet" list and nudges
   anyone on it, since an empty list is the closest thing to a confirmation
   that everyone has weighed in.
5. Once the event is published, entries lock for everyone except leads and
   mentors, who can still adjust availability if a person's plans change.

## Rules and edge cases

- Availability only blocks scheduling; it never removes a person from the
  roster or their role choices.
- A part-time hour budget is a daily total, not a window of the day: someone
  with a four-hour budget could be scheduled any four hours that day, spread
  out or together, as long as no single block overlaps a marked
  unavailable time.
- While an event is a draft, self-service editing only works for people
  whose portal account is linked to their roster entry; a free-text roster
  entry (a parent or volunteer with no portal account) can only be edited by
  a lead.
- Someone not on the event's roster at all sees a message asking a lead to
  add them, rather than an empty availability form.
- The "not heard from yet" list is a nudge, not a rule: a blank entry and a
  set part-time budget both count as "heard from" and drop off the list,
  since a budget is itself a form of availability information.
- Deleting an availability block that came from the sign-up sync is allowed,
  but the next sync run rewrites every sync-managed block from scratch, so a
  manually deleted sync block can reappear.

## What it needs to remember

For each unavailable block: which person, which day, its start and end
time, an optional reason, and whether it was typed by hand or written by the
sign-up sync. Separately, for each person on an event: an optional daily
hour budget.

## What the screen looks like

```
+--------------------------------------------------+
| Availability                    [Back to grid]    |
+--------------------------------------------------+
| Not heard from yet (4)              [Copy names]  |
|  Ada, Grace, Rosalind, Chien-Shiung                |
+--------------------------------------------------+
| For: (person if lead) Day  From   Until   [Add]   |
+--------------------------------------------------+
| Ada Lovelace   Day 1  9:00-10:00   class            [Delete] |
| Grace Hopper   Day 2  full day     driving home early [Delete] |
+--------------------------------------------------+
```

## How to check it works

- [ ] As a student on the roster of a draft event, add an unavailable block
      for part of one day and confirm it appears in the list.
- [ ] As the same student, try to edit availability after a lead publishes
      the event, and confirm the page explains that only a lead can change
      it now.
- [ ] As a lead, add an unavailable block for someone else on the roster.
- [ ] Confirm a person who has entered nothing and has no part-time budget
      shows up on the "not heard from yet" list, and that entering one block
      removes them from it.

## Related

- [set-role-preferences.md](set-role-preferences.md)
- [generate-a-schedule.md](generate-a-schedule.md)
- [sync-the-roster-from-a-sign-up-drive.md](sync-the-roster-from-a-sign-up-drive.md)
