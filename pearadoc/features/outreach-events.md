# Outreach events

**Who uses it:** students, mentors, admins (any signed-in team member browses; editors and staff write)
**Part of:** The Pearadoc
**Builds on:** nothing (connects to `event-series.md`)

## Why it exists

The team runs and attends many outreach events every year: parades, demo
days, school visits, off-season events, and more. A spreadsheet could list
them, but it never captured what worked, what did not, or a good story
worth remembering, and finding "everything we have done with a school or
program" meant scrolling years of rows by hand. This section is the
browsable, filterable, story-keeping record of every event.

## What it does

- Lists every event, grouped by year, newest first.
- Each event can carry a general category (the broad kind of event) and a
  more specific category (the program or theme), shown as small labels.
- Chip rows above the list filter by general category, specific category,
  or by the recurring series an event belongs to.
- Picking more than one chip in the SAME row means "any of these"; picking
  chips from different rows means "all of these must match."
- A line under the chips always states how many events are hidden by the
  current filter, with a one-click way to clear it.
- Each event can hold a short retrospective (what went well, what went
  poorly, stories worth keeping) tucked into an expandable section so the
  list stays scannable.
- Very old events from before the current system carry a visible "Legacy"
  label and may have less detail recorded.
- Editors add and edit events inline; category choices come from a small
  fixed list so spelling stays consistent across years.

## How it flows

1. A member opens Events and sees this year's events at the top, older
   years below.
2. They select one or more chips to narrow the list, for example "Specific:
   robot demos." The page's address updates so the filtered view can be
   shared or bookmarked.
3. The hidden-count line explains how many events are not shown; Clear
   resets every chip at once.
4. Opening "Retrospective" on an event reveals what went well, what went
   poorly, and any stories, if anyone wrote them.
5. An editor adds a new event with "Add event," filling in a name, date,
   and categories; once it has happened, they add the retrospective. If it
   repeats every year, it can later be attached to a series.

## Rules and edge cases

- An event with no category at all matches no chip, so it disappears the
  moment ANY chip is selected. The hidden-count line exists specifically to
  explain that.
- Chip rows only ever show categories that at least one event actually
  uses, so a retired category with nothing left in it does not clutter the
  row.
- A chip you have selected always stays visible, even at a count of zero,
  or there would be no way to turn it back off.
- A hand-edited link with an unreasonable number of repeated filter values
  is capped, so editing the page address by hand cannot make the page do
  unbounded work.
- Deleting an event outright (not editing it) is limited to staff.

## What it needs to remember

For each event: its name, when it started and how many days it ran, its
general and specific categories, where it happened, how many outside
attendees came plus how many of the team's own members and VIP guests, a
link to any external sign-in data, the retrospective notes, whether it is a
legacy record, and which recurring series it belongs to, if any.

## What the screen looks like

Chip rows, a hidden-count line, then events grouped by year with an
expandable retrospective.

```
+--------------------------------------------------+
| Events                                [Add event] |
+--------------------------------------------------+
| General  [Parade] [Demo Day] [School Visit] ...   |
| Specific [Robotics 101] [STEM Night] ...          |
| Series   [Winter Parade] [Open House] ...         |
+--------------------------------------------------+
| 42 events shown, 15 hidden by this filter.  Clear |
+--------------------------------------------------+
| 2026                                              |
|  Winter Parade   [Parade][Robotics 101]    [Edit] |
|   Dec 2026 - Downtown           > Retrospective   |
+--------------------------------------------------+
```

## How to check it works

- [ ] Open Events with no filters: every event shows, grouped by year.
- [ ] Select one chip: the number of hidden events matches what
      disappeared, and Clear brings them all back.
- [ ] Select two chips in the same row: events matching either one show,
      not only events matching both.
- [ ] As a plain member, confirm there is no Add or Edit button anywhere on
      the page (should NOT be possible).

## Related

- `event-series.md`
- `global-search.md`
- `editing-and-maintenance.md`
- `../roles-and-access.md`
