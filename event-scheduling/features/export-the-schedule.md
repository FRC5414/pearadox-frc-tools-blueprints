# Export the schedule

**Who uses it:** schedule leads and mentors (the file download); anyone
signed in for the printed full schedule
**Part of:** Competition Scheduler
**Builds on:** [edit-the-grid-by-hand.md](edit-the-grid-by-hand.md),
[see-your-schedule-at-the-event.md](see-your-schedule-at-the-event.md)

## Why it exists

Not everything about running an event happens inside a browser: a lead may
want the schedule in a spreadsheet to share with a mentor who prefers email,
or a paper copy taped to the pit wall the way the team always had one. This
feature gives the schedule two portable forms without keeping a second copy
of the data anywhere: a downloadable spreadsheet file, and a print-ready
version of the same full schedule students already see.

## What it does

- A lead can download the whole event's schedule as a spreadsheet-friendly
  file, laid out the same way the team's old grids were: one section per
  day, jobs down the side (in the same sections by group as the grid), time
  slots across the top.
- The download uses everyone's full name, since it is only available to
  leads and mentors, unlike the phone view students use, which shortens
  names for space and privacy.
- The full-schedule tab on a published event's student-facing page has a
  print button that produces a clean, wall-ready printout of the current
  published schedule using the browser's own print dialog.
- Both the file download and the printed page always reflect whatever was
  most recently published; neither one is a separate, independently-edited
  copy.

## How it flows

1. A lead opens the grid editor for an event and chooses the download
   option to get the schedule as a spreadsheet file.
2. The file downloads immediately with the current schedule, whether the
   event is still a draft or already published.
3. Separately, once an event is published, anyone signed in can open the
   full-schedule tab on the event's page and use the print button to get a
   paper copy through their browser's normal print flow.

## Rules and edge cases

- The spreadsheet download is available to leads and mentors only, and
  shows full names; the printed page comes from the same view students use
  day to day, which shows shortened names.
- The download works on a draft event too, useful for a lead who wants a
  working copy to review away from the screen; the print button on the
  student-facing page only ever shows a published schedule, since that page
  does not exist for a draft event at all.
- Neither the download nor the printout can be edited and synced back; they
  are one-time snapshots, and the next download or print always reflects
  whatever the schedule looks like at that moment.
- The printed layout drops anything not needed on paper, like the
  find-a-person highlighter, and keeps only the grid itself and the day's
  agenda notes.

## What it needs to remember

Nothing new: both forms are built on demand from the same schedule data
everything else in the tool already keeps.

## What the screen looks like

```
+--------------------------------------------------+
| Rally 2026                        [Export] ...     |
+--------------------------------------------------+
                    (downloads a spreadsheet file)
```

```
+--------------------------------------------------+
| Full schedule       Highlight: [Everyone v] [Print]|
+--------------------------------------------------+
| Day 1     9:00   10:00   11:00                     |
| Pit Boss  Ada     Ada     Grace                     |
+--------------------------------------------------+
```

## How to check it works

- [ ] Download the spreadsheet file for an event and confirm every day, job,
      and assignment appears with full names.
- [ ] Publish an event, open the full schedule as a signed-in student, and
      use the print button to confirm a clean printable page appears with
      no leftover on-screen controls.
- [ ] Change an assignment, download again, and confirm the new file
      reflects the change.

## Related

- [edit-the-grid-by-hand.md](edit-the-grid-by-hand.md)
- [see-your-schedule-at-the-event.md](see-your-schedule-at-the-event.md)
