# Food polls

**Who uses it:** students, mentors, parent volunteers
**Part of:** Team Portal
**Builds on:** nothing

## Why it exists

Feeding a team at a competition, a camp, or even a regular Saturday build
meeting means knowing headcounts and dietary needs ahead of time. This
feature lets a mentor put up a simple poll (a restaurant, a set of meal
choices, a deadline) and collects answers from everyone who might eat, whether
the meal belongs to a specific travel event or is just a regular meeting day.

## What it does

- A mentor creates a poll: a restaurant or meal description, a list of
  choices, and a deadline for answering.
- A poll can belong to a specific event (a competition trip) or stand on its
  own, tied only to a date on the season calendar (for a regular meeting).
- A standalone poll's audience is simply everyone active on the team that
  season; an event poll's audience is whoever is on that event's roster.
- Reusable templates let a mentor create a common poll (the same restaurant
  used every few weeks) in one click instead of retyping the options each
  time.
- Students answer from their own dashboard; mentors and parent volunteers
  answer from theirs.
- A poll can also collect answers from a small number of guests who are not in
  the portal at all, typed in by a mentor.
- Some polls allow ordering "extra" quantities of an item (for a surplus order
  beyond one per person).
- Once a poll's deadline passes, it becomes read-only: nobody can change their
  answer, but everyone can still see what they picked.
- A mentor can download every poll's answers as a spreadsheet, and see a list
  of who in the audience has not answered yet, for following up.
- Standalone weekly polls show a small heads-up strip on the team calendar for
  which upcoming meeting days still need a poll created.

## How it flows

1. A mentor picks a template or builds a new poll: restaurant, choices,
   deadline, and (for event polls) which event it belongs to.
2. Students and any other people in the poll's audience see it on their
   dashboard with a clear reminder if it is still open and unanswered.
3. Each person picks their choice (and any extra items, if the poll allows
   them) before the deadline.
4. After the deadline passes, the poll locks; a mentor reviews the full
   response list, sees who never answered, and downloads the final counts for
   ordering.

## Rules and edge cases

- **A standalone poll (not tied to a specific event) is open to everyone
  active on the team that season**, with no separate sign-up needed. There is
  no smaller-audience option for this kind: the common case (feeding everyone
  at a regular meeting) should not need a roster to be built first.
- **Renaming an answer choice after people have already answered leaves those
  old answers pointing at a choice that no longer exists.** The system flags
  this clearly rather than silently losing the response; reordering the list
  of choices, on the other hand, is always safe and never affects existing
  answers.
- **A closed poll stays visible but locked.** Nobody can change an answer
  after the deadline, but the response is never hidden from the person who
  gave it.
- **A poll answered by choosing "I don't need a meal" is treated differently
  from someone who simply never responded** wherever the portal compares poll
  answers against who actually showed up (see
  [events-poll-attendance-compare.md](events-poll-attendance-compare.md)):
  saying "no thanks" and then not showing up is expected, not a gap to chase.
- Guests typed in by a mentor are never matched against anyone's account; they
  exist only inside that one poll's answer list.
- Answering an event's food poll can automatically complete a checklist item
  on that student's travel checklist once every visible poll for that event is
  answered (see [events-travel-checklist.md](events-travel-checklist.md)).

## What it needs to remember

For each poll: what it is about, its list of choices, its deadline, whether it
belongs to a specific event or stands alone (and if standalone, which calendar
date it feeds), and whether some people are excluded from it. For each answer:
who gave it (a student, a staff or parent volunteer, or a typed-in guest), what
they picked, and any extra quantity they requested. A small separate list of
reusable templates (a restaurant name plus its usual choices) that any poll can
start from.

## What the screen looks like

```
+--------------------------------------------------+
| Food Poll: Pizza Night          Closes: Fri 9:30pm |
+--------------------------------------------------+
| Choose one:                                        |
| ( ) Cheese   ( ) Pepperoni   ( ) I don't need a meal|
| Extra slices needed? [  0  ]                        |
+--------------------------------------------------+
|                                    [ Save answer ]  |
+--------------------------------------------------+
```

## How to check it works

- [ ] Create a standalone poll and confirm every active student and staff
      member can see and answer it without being added to any list first.
- [ ] Answer a poll, wait past its deadline (or edit the deadline to the
      past), and confirm the answer can no longer be changed but is still
      visible.
- [ ] Rename an answer choice that already has responses and confirm the
      affected answers are flagged rather than silently disappearing.
- [ ] Download the response spreadsheet and confirm guest answers are
      included, clearly separate from student and staff answers.
- [ ] Confirm someone outside the poll's audience (for an event-tied poll,
      someone not on that event's roster) cannot see or answer it.

## Related

- [events-poll-attendance-compare.md](events-poll-attendance-compare.md)
- [events-travel-checklist.md](events-travel-checklist.md)
- [season-meeting-calendar.md](season-meeting-calendar.md)
