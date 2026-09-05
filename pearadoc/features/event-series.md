# Event series

**Who uses it:** students, mentors, admins (any signed-in team member browses; editors attach records)
**Part of:** The Pearadoc
**Builds on:** `outreach-events.md`; reads a list shared with the rest of the team's tools (see `../how-we-built-it.md`)

## Why it exists

The team runs the same events every year: a holiday parade, an open house.
But students logging their outreach and mentoring hours elsewhere in the
team's tools never spelled an event's name the same way twice, so hours
from the same event scattered across dozens of near-duplicate labels.
Answering "how much has the team volunteered at the holiday parade, across
every year" meant hand-counting. A series groups all of that under one
name.

## What it does

- Lists every recurring event series, each gathering years of logged hours,
  no matter how they were spelled at the time.
- A series page shows total verified volunteer hours by year, split into
  two kinds: hands-on outreach hours and mentoring hours.
- A series can surface short written notes students left about why an
  event mattered, useful as a starting point for an award-submission essay.
- A series page lists this app's own event records that have been attached
  to it, so a write-up of the parade and its hours line up under the same
  name.
- Editors attach one of this app's own outreach events to a series from
  that series' page.
- The list of series itself, and the work of grouping many spellings into
  one series, is shared with the rest of the team's tools rather than owned
  by this app alone.

## How it flows

1. A member opens Event Series and picks one, such as the team's annual
   parade.
2. The series page shows a table of volunteer hours by year and, if any
   exist, short quotes students wrote about the event's impact.
3. If any of this app's own events have been attached, they show below,
   with their categories and retrospectives.
4. An editor who notices an unattached event opens the matching series and
   attaches it, so future visitors see the write-up and the hours together.

## Rules and edge cases

- Only verified (reviewed and approved) hours count toward a series'
  totals; a pending or rejected submission never appears in the numbers.
- A series page only ever shows hour kinds that count as outreach, never a
  competition-season hours category; that separation is enforced centrally
  so this app never has to know every possible category by name.
- The list of series, and any renaming or merging of spellings, happens in
  the team's central tools, not in this app; this app can only read the
  list and attach its own events to a series.
- Renaming a series centrally can orphan anything elsewhere that was tagged
  with the old name (see `media-photo-strip.md`); a rename should be
  followed by fixing those tags.
- Keeping one shared, authoritative list of series matters because several
  different tools read it (this one, a photo library, and a
  competition-weekend scheduling tool): adding a new kind of event, or
  merging two, becomes a change in one place instead of three.

## What it needs to remember

A series' name and notes (owned centrally, shared with other tools); which
of this app's own events are attached to it; and, read from elsewhere, the
volunteer hours and student write-ups logged against it.

## What the screen looks like

A by-year hours table, attached events, and student narratives.

```
+--------------------------------------------------+
| < Event Series                                    |
| Winter Parade                                     |
+--------------------------------------------------+
| Year  Outreach hours  Mentoring hours              |
| 2026  12              4                            |
| 2025  9               2                            |
+--------------------------------------------------+
| Pearadoc events in this series                     |
|  Winter Parade 2026   [Parade]                     |
+--------------------------------------------------+
| Why this helps our team, in students' words        |
|  "..." - 2026                                      |
+--------------------------------------------------+
```

## How to check it works

- [ ] Open a series with hours logged: the by-year table only totals
      verified hours.
- [ ] As an editor, attach an unattached event to a series: it appears on
      the series page immediately.
- [ ] Confirm a pending (not yet verified) hours submission never changes
      the totals shown (should NOT count).
- [ ] Confirm a competition-season hours entry never appears on any series
      page here (should NOT show up).

## Related

- `outreach-events.md`
- `media-photo-strip.md`
- `../how-we-built-it.md`
