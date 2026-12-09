# TIGER events

**Who uses it:** any signed-in team member views; editors fix and merge rows; mentors and admins approve fixes
**Part of:** The Pearadoc
**Builds on:** [event-series.md](event-series.md), [editing-and-maintenance.md](editing-and-maintenance.md); reads outreach hours logged and approved in the team's central tools

## Why it exists

Students log their outreach hours in a central tool, and each entry names the
event in free text. FIRST's Impact Award paperwork wants a plain list: the
event, the date, and about how many people it reached. Building that list by
hand meant reading hundreds of entries and guessing which ones were the same
event. This page builds the list for you from approved entries, and lets
editors clean up the rows where the students' spellings or dates disagree.

## What it does

- Shows one row per event and date, grouped by year, newest first. Each row
  has the date, the event name, its kind (for example we helped, we ran it,
  we hosted it), how many outreach entries were logged for it, and a people
  estimate.
- The people estimate is the middle value of the guesses students gave, with
  the lowest and highest shown underneath when they differ. A small line says
  what it means, such as "middle of 4 guesses: 200 to 270". If nobody gave a
  number it says so.
- Only approved entries count. Anyone who can open the app can see the page.
- Year and Kind chip rows filter the list, with the same rules as the Events
  page (any of these within a row, all of these across rows).
- A row expands to show each entry behind it: the student's name, their
  guess, the date as they typed it, the kind, the location, any links, and
  their note on why the event helps the team.
- A button downloads exactly the rows on screen as a spreadsheet file. The
  download never includes student names.
- Editors can tick several rows and merge them into one, or fix a single
  row: pick a recurring series, type a name, correct the date, or set a
  people number. These fixes show immediately but carry an amber flag, "fixed,
  not checked by a mentor yet", until a mentor approves them.
- A series page links each of its years to this list filtered to that series
  and year, so one year of a parade reads apart from another.

## How it flows

1. A member opens the page and scans the years, or filters by kind.
2. An editor notices the same open house listed under four spellings, ticks
   those rows, and chooses Merge. A dialog asks for one series or one name,
   and one date.
3. The merged row appears at once with the amber flag.
4. A mentor opens the row, reads the fix history, and presses "Looks right",
   or Undo. If the fix changes a date in a way that moves entries into or out
   of the current year's hour counts, the mentor first gets a plain sentence
   explaining that and must confirm.
5. On approval, the corrected date and the series link are written back to the
   central hour entries. The name and the people number stay only in this app.

## Rules and edge cases

- **There is deliberately no people total.** The first version summed the
  estimates and was removed: one parade appears as several rows (different
  spellings, setup work logged on its own), each carrying the whole crowd, so
  a sum counts one crowd many times. A number that gets quoted in an award
  essay must not be inflated. The help text on the page says why.
- **Dates shown from typed text are display only.** Older entries came from an
  old form with a typed "when". The page reads it as a date where it can,
  and otherwise shows it as typed at the end of its year. Nothing is written
  back unless a fix is approved.
- **A typed month and year with no day** files under the year written, not
  the year it was submitted.
- **Future dates are refused**, whatever the browser allows. Typos like a
  year too far ahead are exactly what the fix tool exists to correct.
- **Only one unchecked fix per entry.** A new fix carries the earlier unchecked
  state forward and replaces it, so a mentor always approves exactly what the
  row shows.
- **Series stay locked.** A row already on one series keeps it, and two rows on
  different series cannot be merged here; regrouping across series is done in
  the central tool.
- **A merge must really merge.** If, after the fix, the entries would still
  not share one series or name and one date, the request is refused. If the
  page is out of date, the app asks the editor to reload.
- **Who may undo:** any editor can undo an unchecked fix; only staff can undo
  one a mentor has already approved. A staff member's own fix counts as
  checked.
- **Narrow write-back.** This app changes the central entries only on
  approval, only the date and the series link, and only on approved outreach
  entries. It never rewrites the event label students typed and never adds or
  deletes entries.
- **Graceful before setup.** If the place fixes are stored is not ready, the
  page still lists the entries and simply hides the fix controls.

## What it needs to remember

Each fix remembers who made it, when, a short summary, and its state
(waiting, approved, undone, or replaced by a newer fix), plus who reviewed or
undid it. Each fix lists the entries it touches, what each entry looked like
before (so undo works), and its state after: series, name, date and people
number. The entries themselves are not copied; they stay in the central tool.

## What the screen looks like

A year heading, then rows with a tick box and an expand arrow. A bottom bar
appears when rows are ticked.

```
+--------------------------------------------------+
| TIGER events          Year: 2025 | Kind: Assist   |
|                                  [Download CSV]   |
+--------------------------------------------------+
| 2025                                              |
| [ ] > Nov 18  Open House        Assist   4   150  |
|                  (middle of 4 guesses: 100-200)   |
| [ ] > Oct 4   Holiday Parade    Host     2   300  |
|        FIXED, NOT CHECKED BY A MENTOR YET         |
+--------------------------------------------------+
| 2 rows ticked    [Fix this row]  [Merge 2 rows]   |
+--------------------------------------------------+
```

## How to check it works

- [ ] The page lists only approved entries, and there is no people total.
- [ ] Expanding a row shows student names; the downloaded file has none.
- [ ] An editor can merge two rows and sees the amber flag right away.
- [ ] A mentor can approve the fix and the row loses the flag.
- [ ] A plain member and a teacher can look but see no fix controls.
- [ ] A future date is refused.
- [ ] Undoing an unchecked fix restores the original rows.

## Related

- [event-series.md](event-series.md)
- [outreach-events.md](outreach-events.md)
- [editor-roster.md](editor-roster.md)
- [../roles-and-access.md](../roles-and-access.md)
