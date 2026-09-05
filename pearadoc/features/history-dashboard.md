# Team history dashboard

**Who uses it:** students, mentors, admins (any signed-in team member)
**Part of:** The Pearadoc
**Builds on:** `editing-and-maintenance.md` for the needs-attention and activity panels

## Why it exists

Many FRC teams pursue the Impact Award (long known as the Chairman's
Award), FIRST's top honor, judged heavily on a team's outreach and
community impact, often reaching back across many seasons. A team that
cannot quickly answer "how many teams have we helped, and where" is at a
real disadvantage writing that submission, and a stale, hard-to-search
spreadsheet does not help anyone answer it. The dashboard is a one-page
digest of the whole team history, and a gentle nudge toward keeping it
current.

## What it does

- Shows a row of stat tiles: teams helped, number of times a team was
  helped, countries reached, outreach events recorded, impact documents,
  and robots built. Each tile links straight into that section.
- Two simple bar charts show help given by year and by kind of help, so
  trends are visible at a glance.
- A "needs attention" panel lists specific, clickable gaps: documents stuck
  as planned, events with no retrospective, robots missing a photo, and
  similar.
- A "recent activity" panel shows the last several edits anyone made, in
  plain language.

## How it flows

1. Anyone signed in opens the home page and sees the current totals right
   away.
2. They click a stat tile to jump straight into that section, already
   showing everything the tile counted.
3. An editor scans "needs attention" and clicks directly into a specific
   gap to fix it.
4. Anyone can see "recent activity" and know the record is actually being
   kept up, not just imported once and abandoned.

## Rules and edge cases

- "Countries reached" only counts countries of teams the team has actually
  logged an assist for, not every team sitting in the directory.
- The needs-attention panel says "nothing right now" when there is nothing
  to flag, rather than showing an empty box that looks broken.
- An empty recent-activity list explains that everything currently shown
  came from the original import, not from anyone editing yet.
- The dashboard itself never offers an edit; every link on it leads to the
  section where the actual change happens.

## What it needs to remember

Nothing of its own. Every number and chart is computed live from the other
sections each time the page loads.

## What the screen looks like

Stat tiles, two small bar charts, then two panels side by side.

```
+--------------------------------------------------+
| Team history at a glance                    [?]  |
+--------------------------------------------------+
| [80 teams] [210 assists] [12 countries]           |
| [90 events] [42 documents] [15 robots]            |
+--------------------------------------------------+
| Assists by year        | How we help              |
| 2024 ###               | Item loan  #####          |
| 2025 #####              | Mentoring  ###            |
+--------------------------------------------------+
| Needs attention         | Recent activity          |
|  5 docs need an update  |  Ada added event "..."   |
+--------------------------------------------------+
```

## How to check it works

- [ ] Open the home page as a plain member: tiles, charts, and both panels
      show, and nothing on the page offers an edit.
- [ ] Click a stat tile: it lands on the matching section already showing
      the full set it counted.
- [ ] With nothing needing attention, confirm the panel reads "nothing
      right now" instead of appearing blank or broken.

## Related

- `editing-and-maintenance.md`
- `impact-library.md`
- `outreach-events.md`
- `teams-assisted.md`
- `robot-museum.md`
