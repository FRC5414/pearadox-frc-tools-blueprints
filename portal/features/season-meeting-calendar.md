# Season meeting calendar

**Who uses it:** admins (build it), mentors, teachers, students and parents (read it)
**Part of:** Team Portal
**Builds on:** nothing

## Why it exists

Before this existed, the team's meeting schedule lived in one row per season in
the database: a single default pattern like "every Wednesday, 5 to 9 PM" plus a
short list of one-off exceptions. Editing it for a new season overwrote the old
one in place, and an update once wiped out most of a season's actual meeting
history by accident. There was no way to look back at how many hours a meeting
window was worth on a specific past date, which the hours-tracking feature
needs to work correctly.

This feature makes every season its own separate, permanent calendar. Starting
a new season never touches an old one, and every meeting date is a real,
individually editable record instead of a pattern plus exceptions.

## What it does

- A mentor lays down a recurring pattern ("every Saturday, 9 AM to 1 PM,
  starting this date") and generates real calendar entries from it over a date
  range.
- Generating never overwrites a date that already has something on it, so
  adjusting one date and re-generating the rest is always safe.
- A single date can hold more than one meeting (for example a morning session
  for one program and an afternoon session for another). Each is tracked and
  credited separately.
- A date can also hold an information-only entry: a school closure, an open
  house, a note that "there is no meeting today." These show on the calendar
  but never count toward anyone's hours.
- Mentors can mark specific dates as competition-eligible, which matters for
  how a student's percentage-of-attendance number is calculated later. (That
  is about student hours only; it is unrelated to a competition entry.)
- Meetings can be cancelled without being deleted. A cancelled meeting still
  shows (struck through) so nobody wonders where it went.
- A meeting can be **split** into two sign-up times (for example a long Saturday
  where one teacher takes the morning and another the afternoon). A recurring
  pattern can carry a split too, and one button applies a pattern's split to
  the upcoming matching meetings already on the calendar after confirming the
  count. The split only affects teacher sign-up slots, never student hours.
- A **competition** is its own kind of entry made of days, not a meeting; see
  [season-competitions-and-teacher-credit.md](season-competitions-and-teacher-credit.md).
- Each season keeps a list of supervising teachers (names, optionally linked to
  teacher accounts, and copyable from last season) who sign up themselves; see
  [season-teacher-meeting-signups.md](season-teacher-meeting-signups.md).
- A few per-season settings: the date teacher counting starts, each teacher's
  target share of the season, and the dates where the print page's "build"
  and "competition" portions begin.
- Admins can print by teacher and download spreadsheets of the schedule and the
  school's room request; see [season-schedule-exports.md](season-schedule-exports.md).
- Mentors can select many days at once (a whole month's Saturdays, for example)
  and apply the same change to all of them: assign a supervising adult, mark
  them competition-eligible, cancel them, or add a short note.
- Students and parents see a read-only version: upcoming meeting times, notes,
  and how many meetings remain before an important deadline.
- The calendar can be printed or saved as a PDF for sharing outside the portal.

## How it flows

1. At the start of a season, a mentor opens the calendar admin screen and
   enters the recurring pattern (which weekdays, what times).
2. The mentor clicks Generate over a date range. The system creates one entry
   per matching date, skipping any date that already has something on it.
3. The mentor reviews a two-month calendar grid, adjusting individual dates as
   needed: changing times, adding a supervising adult, adding a note, or
   marking the date as competition-eligible.
4. For a date that needs a second meeting the same day, or an information-only
   note instead of a real meeting, the mentor adds that entry directly; it does
   not come from the recurring pattern.
5. Students and parents check the read-only calendar page any time to see
   upcoming meetings, notes, and countdown counts to key deadlines.
6. Later, the hours-tracking feature reads this same calendar to know which
   windows of time count and which competition-eligible days apply.

## Rules and edge cases

- **Every date lives in exactly one season**, and old seasons are never
  touched when a new one starts. This is the whole point: the tool that came
  before this one destroyed a season's data by editing it in place.
- **A date can have more than one real meeting**, but two meetings on the same
  date cannot start at the exact same time (that would be a genuine duplicate).
- **Information-only entries never count toward hours.** They are excluded
  from meeting-time calculations, competition-eligible day counts, deadline
  countdowns, and total scheduled hours. If a mentor wants a calendar entry
  that shows a time but should not earn anyone credit, this is the tool: mark
  it information-only rather than inventing a separate flag.
- **Two meetings on the same day do not merge into one long window.** If there
  is a morning session and an afternoon session with a gap between them, a
  student who is present the whole time (including the gap) only earns credit
  for the two real windows, not the gap between them.
- **All day boundaries and times use one time zone for the whole team**, and
  the underlying clock always stores plain seconds since a fixed reference
  point, never a date-and-time value tied to a particular time zone. Convert
  to and from the team's time zone only for display and for defining meeting
  windows.
- **Generating from a pattern is always safe to re-run.** It only fills in
  blank dates; it never overwrites something that is already there.
- **Cancelling keeps the record.** Deleting a meeting is possible but
  discouraged, because a cancelled meeting that used to be scheduled is useful
  history (it explains a gap in attendance).
- **A rule's split is not retroactive on its own.** Changing a pattern never
  silently rewrites meetings already generated; an explicit Apply button does,
  with a confirm that gives the count, the time, how many already have a
  split, and how many the time does not fit. It targets real meetings on that
  weekday from today forward (not cancelled, not information-only, not a
  competition day, both times set), and it counts a hand-made meeting too,
  because no meeting records which rule made it. Existing teacher sign-ups
  are left alone and flagged if their times no longer match a slot.
- A split must lie strictly inside the meeting's times; saving a meeting as
  information-only clears its split.
- A repeating pattern will not generate a meeting on a date that holds a
  competition.
- A supervising adult can be assigned to a whole meeting window or to just part
  of it (a "split day," where one adult covers the morning and another covers
  the afternoon). Assigning two adults to the same window with no split gives
  both of them credit for the whole day, matching how the team's old paper
  scheduling worked. (Competition days no longer use this convention.)

## What it needs to remember

For each season: its date range and a label like "this year." For each
recurring pattern: which weekday, what time window, and which season it
belongs to. For each real calendar date: the season it belongs to, its date,
its start and end time (if any), whether it is cancelled, whether it is an
information-only note, whether it counts as competition-eligible, an optional
short note, and which supervising adults are present (and for how much of the
window, if split). Separately, a short list of upcoming deadlines (a date and a
label), a checklist of recurring reminders a mentor wants to watch for each
season, a list of supervising teachers, and a handful of per-season settings
(see above).

## What the screen looks like

The default admin view is a two-month calendar grid. Each day cell shows a
small chip for every meeting, note, or deadline on it. Clicking a day selects
it; clicking a weekday header selects that whole column for a bulk action.

```
+--------------------------------------------------+
| Season: 2026-27          [< Prev] [Today] [Next >]|
+--------------------------------------------------+
| Sun   Mon   Tue   Wed   Thu   Fri   Sat           |
| .     [mtg] .     [mtg] .     .     [mtg][mtg]    |
| .     [mtg] .     [mtg] .     .     [info]        |
+--------------------------------------------------+
| Selected: 3 days   [Assign adult] [Mark comp]     |
| [Cancel] [Set times] [Add note] [Convert to info] |
+--------------------------------------------------+
```

## How to check it works

- [ ] Enter a recurring pattern, generate over a date range, and confirm one
      entry appears on each matching date.
- [ ] Add a second meeting on a date that already has one, and confirm both
      show separately rather than one overwriting the other.
- [ ] Mark a date information-only and confirm it does not appear in any hours
      or deadline-countdown total.
- [ ] Re-run generation over the same range and confirm no existing date was
      changed or duplicated.
- [ ] As a student, confirm the calendar page shows meetings and notes but
      never shows supervising-adult names or the internal reminder checklist.

## Related

- [accounts-teacher-accounts.md](accounts-teacher-accounts.md)
- [season-competitions-and-teacher-credit.md](season-competitions-and-teacher-credit.md)
- [season-teacher-meeting-signups.md](season-teacher-meeting-signups.md)
- [season-schedule-exports.md](season-schedule-exports.md)
- [attendance-hours-classifier.md](attendance-hours-classifier.md): reads this
  calendar to decide which time windows count.
- [../data-model.md](../data-model.md)
