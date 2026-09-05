# Batch assist logger

**Who uses it:** students granted the editor role, mentors, admins
**Part of:** The Pearadoc
**Builds on:** `teams-assisted.md`

## Why it exists

Some help happens in bursts: every team that used the shop during a world
championship, or a week where a dozen teams picked up loaned parts. Typing
each one into a one-at-a-time form was slow enough that editors sometimes
just did not bother, and "I cannot add a team" feedback eventually traced
back to that friction. This tool logs a whole list in one pass, or just as
easily a single line.

## What it does

- Takes one line per team: a team number or name, then one or more dates,
  typed or pasted straight from a spreadsheet.
- Understands several date formats in the same batch (month names, numeric
  dates, with or without a year).
- Applies one "how we helped," one location, one note, and one cost to
  every line in the batch, since a batch is usually all the same kind of
  help.
- Shows a full preview, line by line, of exactly what will be created
  before anything saves.
- Creates any team that does not already exist in the directory
  automatically, filling in its name where possible for a recognized
  competition program.
- Skips anything already logged for the same team, date, and kind of help,
  so pasting the same list twice is always safe.

## How it flows

1. An editor opens "Log assists" from the Teams Assisted page.
2. They pick how the teams were helped and a fallback date, then paste or
   type one line per team.
3. Pressing Preview shows exactly what will happen: which teams are new,
   which dates will be recorded, and which lines have a problem.
4. If a line is wrong, the editor fixes just that line and previews again;
   nothing saves until Save is pressed.
5. Pressing Save creates any new teams, records every assist, and confirms
   how many were saved and how many were skipped as duplicates.

## Rules and edge cases

- A line with no dates on it uses the shared fallback date typed at the
  top of the page.
- A bare four-digit number right after a date is read as that date's year,
  not as a separate new date.
- A batch is capped in size (both the number of lines and the number of
  resulting records), so a mistaken paste of an entire spreadsheet cannot
  silently create an unbounded number of records.
- A team that only ever produces duplicate lines in a batch is not created
  for nothing; a team is only added if it ends up with at least one new
  record.
- Preview and Save run the exact same logic, so whatever was previewed is
  always exactly what gets saved, never a surprise.

## What it needs to remember

Nothing new beyond an assist and, where needed, a new team (see
`teams-assisted.md`); this feature is simply a fast way to create many of
both at once.

## What the screen looks like

Shared fields at the top, a paste box, then a line-by-line preview.

```
+--------------------------------------------------+
| Log assists                                       |
+--------------------------------------------------+
| How helped [Facility use v]  Program [FRC v]      |
| Date [year-04-25]            Where [Shop      ]   |
+--------------------------------------------------+
| 99042  April 25, April 28                         |
| 99187  April 24, 25, 26                           |
| 99356  April 28                                   |
+--------------------------------------------------+
|                [Preview]         [Save 6 assists] |
+--------------------------------------------------+
| Line  Team              Dates                     |
|  1    99042 (existing)  Apr 25, Apr 28             |
|  2    99187 (new team)  Apr 24, 25, 26 will be added|
+--------------------------------------------------+
```

## How to check it works

- [ ] Paste a short list with one new team number and one existing one:
      Preview correctly labels which is new.
- [ ] Paste the same list again after saving: Preview shows every line as
      already logged, with nothing left to save.
- [ ] Include a line with an unreadable date: Preview points to that exact
      line instead of failing the whole batch.
- [ ] As a plain (non-editor) member, confirm this page cannot be reached
      (should NOT be possible).

## Related

- `teams-assisted.md`
- `editing-and-maintenance.md`
