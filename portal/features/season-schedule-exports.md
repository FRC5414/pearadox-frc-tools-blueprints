# Schedule spreadsheets and print pages

**Who uses it:** admins, and anyone granted the facilities permission
**Part of:** Portal
**Builds on:** [season-meeting-calendar.md](season-meeting-calendar.md), [season-teacher-meeting-signups.md](season-teacher-meeting-signups.md)

## Why it exists

The school and the supervising teachers still want paper and spreadsheets: a
sheet each teacher can hand to their principal, a workbook the admin can sort,
and a room request in the exact shape the school's facilities office is used
to. These used to be rebuilt by hand each season from the calendar.

## What it does

- **Print by teacher** gives one printed page per teacher on the season list,
  each exactly the page that teacher would print themselves. A teacher with no
  days in the range shows a note on screen but takes no paper; those names
  print together in one short list at the end.
- **Download spreadsheet** gives a workbook with three tabs. *Schedule* has one
  row per calendar entry with its date, times, description, type, teachers,
  each teacher's hours, the entry's length, and a running total. *Summary* has
  every teacher's hours and meetings so far and signed up, with the pool,
  target, and start-counting date. *By teacher* has one row per teacher per day.
- **Facilities request** gives a workbook shaped like the team's hand-made
  room request: a row per meeting from today to the season's end, a TRUE or
  FALSE column for each room, and a how-to-use tab.
- Rooms are ticked by rule: a base set of rooms on every row, extra rooms
  added by words in the description (a kickoff takes everything, a banquet
  takes the kitchen, a dinner takes the cafeteria), and the cafeteria added to
  a long Friday or any very long day.
- Around each competition the sheet adds suggested rows with guessed times:
  load-in the evening before, the group leaving each morning, and unloading
  after the last day. They are marked as suggestions so they can be edited.

## How it flows

1. An admin opens the season calendar and picks a date range (the whole season
   or from today).
2. They press Print by teacher, Download spreadsheet, or Facilities request.
3. For the facilities sheet, they check the suggested rows and adjust, then
   send the file to the school.

## Rules and edge cases

- **No figure is computed twice.** The workbook's Schedule, Summary, and By
  teacher tabs read the same module that feeds the Teachers tab and the
  teacher's own print page, so a total can never disagree between a screen and
  a file. The Summary always covers the whole season, with a note when a range
  is set.
- **A failed read is an error, never an empty workbook.** Nobody should send a
  blank file to the school thinking it was complete.
- **Meetings on a competition date still appear** on the facilities sheet;
  cancelled, information-only, and competition days do not (competition days get
  the suggested rows instead).
- **The row number is a formula**, so rows an admin inserts renumber on their
  own. Dates are real dates and the room columns are real checkboxes of
  TRUE or FALSE, so the office can filter them.
- **The rule tables are plain constants** (the school's name, the list of
  rooms, which words add which rooms, descriptive blurbs the office asked to
  see for kickoff-type events). They were checked against a previous season's
  hand-made request and agreed on nearly every row; the differences were rooms
  last year's sheet had left off. Change the constants when the school or its
  rooms change.
- **The facilities sheet has its own permission**, because a mentor who handles
  room requests should not need full admin. Admins have it always. A holder finds
  a download link on the team's own calendar page, since the calendar admin
  stays admin only.
- **Spreadsheets are generated with a library, not hand-built**, so the header
  styling (rotated room names, banded rows) and the formulas survive opening in
  a spreadsheet app.
- **No server-made PDF.** Printing uses the browser's print dialog and
  "save as PDF"; a PDF library was judged more weight than it earned.

## What it needs to remember

Nothing of its own. Everything is derived from the calendar, the teacher list,
and the sign-ups at the moment of download.

## What the screen looks like

```
+--------------------------------------------------+
| Back to calendar  Whole season  From today        |
| [Print by teacher] [Download spreadsheet]          |
|                    [Facilities request]            |
+--------------------------------------------------+
| Ada Lovelace: 2026-27 days                         |
|  Sat Feb 6   9:00-1:30   Build       4.5 hrs  yes   |
|  Total in this range: 4.5 hours                    |
+--------------------------------------------------+
```

## How to check it works

- [ ] Download the spreadsheet and confirm each teacher's total on Summary equals
      the Teachers tab.
- [ ] Print by teacher: each teacher after the first starts a new page.
- [ ] Download the facilities request and confirm a competition has suggested
      rows and a kickoff row ticks every room.
- [ ] **Should NOT work:** a mentor with no facilities permission, or a teacher,
      downloading either spreadsheet.

## Related

- [season-competitions-and-teacher-credit.md](season-competitions-and-teacher-credit.md)
- [staff-reports-hub.md](staff-reports-hub.md)
