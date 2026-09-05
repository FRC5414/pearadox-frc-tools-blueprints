# Teams assisted

**Who uses it:** students, mentors, admins (any signed-in team member browses; editors and staff write)
**Part of:** The Pearadoc
**Builds on:** `bulk-assist-logger.md` for fast batch entry (not required to use this feature)

## Why it exists

Teams like this one regularly loan parts, help at kickoff, mentor newer
teams, and more. That history used to live in the same aging spreadsheet,
typed in by hand, with no easy way to see who had been helped the most or
how many countries the team's outreach had reached. This section is the
record of every team the team has helped, and every time it happened.

## What it does

- Lists every team in the directory (FRC, FTC, FLL, or another program),
  including teams that have not been helped yet.
- Filter chips for year, program, and "how we helped" narrow the list.
- Column headers are clickable to sort by number of times helped, team
  number, name, most recent help, or total cost given or loaned.
- A summary line above the table totals the teams shown, how many times
  they were helped, and, if any money or parts were given, roughly how
  much.
- Clicking a team opens its own page: every time the team has ever helped
  that team, in one place.
- From a team's page, an editor adds a new "assist" (one time it was
  helped) with a short, specific note of what happened.

## How it flows

1. A member opens Teams Assisted and sees the full directory, sorted by how
   many times each team has been helped by default.
2. They filter by year or by "how we helped" (item loan, mentorship,
   kickoff, and so on) to answer a specific question, like who was helped
   at kickoff this year.
3. Clicking a team's name opens its page with a chronological list of every
   assist.
4. An editor adds an assist from the team's page one at a time, or, for
   many teams at once, uses the batch tool.
5. What gets recorded becomes part of that team's permanent history, useful
   later for an outreach report or an award submission.

## Rules and edge cases

- With no year or "how we helped" filter active, EVERY team in the
  directory shows, including ones with zero assists on record; those sort
  to the bottom. Hiding zero-assist teams used to make "add a team" look
  broken, because adding a team that already existed with no assists just
  failed with a confusing error.
- Trying to add a team that is already in the directory fails on purpose
  (team numbers cannot repeat within a program), and the error message
  points to exactly where the existing team is and how to add the assist
  there instead.
- A program filter narrows both the team list and the "how we helped" chip
  options together; a "how we helped" option from a different program never
  mixes in.
- Assist cost is optional. A team with no dollar figure recorded simply
  shows no cost, never a zero.
- Only staff can delete a team or an assist outright; editors can add and
  edit.

## What it needs to remember

For a team: which program it competes in, its team number if it has one,
its name, its general location, and any freeform notes. For an assist:
which team it was for, the date, where it happened, which kind of help it
was, a specific free-text note of what was done, and an optional cost.

## What the screen looks like

Filter chips, a summary line, then a sortable table.

```
+--------------------------------------------------+
| Teams Assisted              [Log assists][Add team]|
+--------------------------------------------------+
| Year: All 2026 2025 ...  Program: All FRC FTC ... |
| How: All  Item loan  Kickoff  Mentoring  ...       |
+--------------------------------------------------+
| 80 teams, 210 assists recorded, about $1,200 given|
+--------------------------------------------------+
| Team          Program  Where     Assists Cost Recent|
| 99042 Example FRC      Example   4       $50   2026 |
+--------------------------------------------------+
```

## How to check it works

- [ ] Open Teams Assisted with no filters: teams with zero assists still
      appear, sorted last.
- [ ] Select a "how we helped" chip: only assists of that kind count toward
      the totals shown.
- [ ] Try adding a team number that already exists: the save fails and the
      message points to the existing team's page instead of a generic
      error.
- [ ] As a plain member, confirm there is no way to add an assist from a
      team's page (should NOT be possible).

## Related

- `bulk-assist-logger.md`
- `global-search.md`
- `editing-and-maintenance.md`
