# Camp events (a lighter event type)

**Who uses it:** students (attend), mentors (manage)
**Part of:** Team Portal
**Builds on:** [events-roster-and-lodging.md](events-roster-and-lodging.md),
[events-food-polls.md](events-food-polls.md)

## Why it exists

Not every gathering is a full travel competition. A team-run camp (a multi-day
skills camp for younger students, for example) still needs a roster and needs
to know what everyone wants for lunch, but it has none of the permission-form
or travel-fee paperwork a real competition trip needs. Reusing the full travel
event for this made every camp drag in an empty, confusing permission-form
checklist that nobody was ever going to fill out. This feature is a second,
lighter event type that keeps the roster and meal-planning pieces and drops
everything else.

## What it does

- A mentor creates an event and marks its type as a camp instead of a regular
  travel event.
- The admin view for a camp only shows a simple attendee list and the food
  poll tools; the travel-form, fee, and hotel-room tabs do not appear at all.
- A camp still uses food polls exactly like a travel event does, so lunch
  headcounts and dietary notes work the same way.
- A student's dashboard shows the camp with only the food poll items, no
  permission form and no fee.
- Camps do not appear on the parent dashboard, since there is no paperwork or
  payment for a parent to act on. A parent who is separately signed up as a
  chaperone still sees the camp's food polls on their own volunteer list.

## How it flows

1. A mentor creates the event and selects the camp type instead of the normal
   travel type.
2. A mentor adds the attending students, the same way as any other event
   roster.
3. A mentor sets up any food polls for the camp's meals.
4. Students see the camp on their dashboard with just the food poll items to
   answer.
5. A mentor checks the simplified attendee list to see who has answered every
   poll.

## Rules and edge cases

- **A camp never generates a permission-form or fee checklist item**, even
  though the underlying roster mechanism is shared with regular travel events.
  This is decided once, in one place, so nothing downstream needs to remember
  "camps are different" on its own.
- **Camps are excluded from the parent dashboard's per-student event cards.**
  A parent chaperoning a camp as a volunteer still sees its food polls on their
  own volunteer-facing list, since they may need to plan around meal service.
- A camp has no hotel rooming, no date-range or cost fields, and no external
  sign-up link in this version. If a team wants those later, they can be added
  without disturbing what already exists.

## What it needs to remember

Nothing beyond what a normal event already remembers (see
[events-roster-and-lodging.md](events-roster-and-lodging.md) and
[events-food-polls.md](events-food-polls.md)): the event is simply tagged as a
camp, which is what tells every screen to hide the travel-specific pieces.

## What the screen looks like

```
+--------------------------------------------------+
| Camp: Summer Skills Camp                          |
+--------------------------------------------------+
| Attendees                    Food polls answered   |
|  Name                        3 of 3                |
|  Name                        1 of 3                |
+--------------------------------------------------+
| [Attendees] [Add Members] [Food Polls]             |
+--------------------------------------------------+
```

## How to check it works

- [ ] Create a camp event and confirm no permission-form, fee, or
      hotel-rooming tab appears anywhere in the admin view.
- [ ] As a student attending a camp, confirm the dashboard shows only food
      poll items for it.
- [ ] Confirm a camp does not appear anywhere on a parent's dashboard for
      their student, but does appear on a chaperoning parent's own volunteer
      list.

## Related

- [events-roster-and-lodging.md](events-roster-and-lodging.md)
- [events-food-polls.md](events-food-polls.md)
- [events-travel-checklist.md](events-travel-checklist.md)
