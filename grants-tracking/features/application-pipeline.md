# Application pipeline

**Who uses it:** students, mentors, admins (everyone can view; creating or editing an
application needs write access; deleting one and running a season rollover need
management access)
**Part of:** Grants Tracker
**Builds on:** `funders-directory.md`

## Why it exists

The old system was one flat list per year: when the year ended, the list was
effectively thrown away and next year started from nothing. This tool tracks each
funder's attempt as its own record tied to a specific year (a "season"), while the
funder relationship itself persists (see `funders-directory.md`). That split is what
makes "start next year from what we did this year" possible with one click instead
of a fresh spreadsheet.

## What it does

- Shows every application for the current season on a dashboard-style list, grouped
  and filterable by stage, and searchable by funder name.
- Every application moves through a small set of stages: not open yet, open, in
  progress, submitted, awarded, declined, no response, or skipped.
- Tracks optional open and due dates, the amount requested and the amount awarded,
  a link to the shared draft, a link to the live application, notes, and who on the
  team is assigned to it.
- Filters by season, so past years stay visible and comparable, not deleted.
- A "my assignments" filter shows only applications a signed-in person is assigned
  to.
- A one-click "start next season" action clones every funder's application forward
  into a new season shell, with suggested dates and a pick-list of which funders to
  include.
- Every stage change and edit is recorded permanently (see `application-detail.md`
  for the full history view).

## How it flows

1. Someone with write access clicks "New application," picks an existing funder or
   creates one on the spot, sets the season and starting stage, and saves.
2. The application appears on the applications list and, if it is due soon or
   recently opened, on the dashboard.
3. As work happens, whoever is working the application updates its stage (for
   example, open to in progress to submitted) from the application's own page.
4. When a season ends and a new one begins, someone with management access opens
   "Season rollover," picks the funders to carry forward, and the tool creates a
   fresh application per funder with suggested dates one year later, blank amounts,
   and no assignees, ready to update as the new season starts.
5. What happens next: every stage change writes a permanent history entry, dashboard
   totals update immediately, and the new season's applications show up automatically
   in next year's rollover once that year is also underway.

## Rules and edge cases

- A funder can have at most one application per season. Trying to roll over into a
  season that already has an application for that funder is skipped automatically
  rather than erroring, so re-running a rollover is always safe.
- Rollover dates are a suggestion, not a guess to trust blindly: it shifts the prior
  year's open and due dates forward exactly one year and leaves them fully editable.
  A funder with no prior dates ("rolling" deadlines) gets no suggested dates either.
- Rollover intentionally leaves amounts and assignees blank on the new applications;
  only the funder relationship and rough timing carry forward.
- An application with no due date is treated as a rolling deadline, not a missing
  one, and is displayed as such rather than looking broken.
- Deleting an application removes its entire history with it; the confirmation
  message says so before it happens.
- Deleting is management-only; creating and editing an application (including
  changing its stage) is open to anyone with write access, including a student
  granted that role, matching the funders directory's split.
- A student who can view but not write sees the same list and stage badges as
  everyone else, with no create/edit/delete controls anywhere on the page.
- If a student loses good standing with the team partway through a season (for
  example, missing a required deadline elsewhere in the team's systems), their
  access to this whole tool is suspended automatically until that is resolved; it
  is not specific to grants and needs no separate action here.

## What it needs to remember

For each application: which funder it belongs to, which season (year) it is for,
its current stage, an optional date it opens and an optional date it is due, the
amount requested and the amount actually awarded, a link to the shared draft
document, a link to the live application if different, free-text notes, and the
list of people assigned to work it. Every change to an application also writes a
permanent, timestamped history entry (see `application-detail.md`).

## What the screen looks like

The main list groups cards by season and lets the viewer filter by stage; a
separate rollover screen is a simple checklist.

```
+--------------------------------------------------+
| Applications                       [+ New application]|
+--------------------------------------------------+
| Season: [2027 v]  Status: [All v]  Search...  [Mine]|
+--------------------------------------------------+
| Example Foundation      Due Nov 1        [In progress]|
| Example Aerospace       Due Dec 15       [Open]       |
| Example Robotics Fund   rolling          [Not open]   |
+--------------------------------------------------+
```

```
+--------------------------------------------------+
| Season Rollover                                   |
| Clones 2027 into fresh 2028 applications.          |
+--------------------------------------------------+
| New season: [2028]                                 |
| [x] Example Foundation      was due Nov 1          |
| [x] Example Aerospace       was due Dec 15         |
| [ ] Example Robotics Fund   rolling                |
+--------------------------------------------------+
|              [ Start season 2028 ]                 |
+--------------------------------------------------+
```

## How to check it works

- [ ] Creating a new application for a funder that already has one in that season
      is rejected with a clear message instead of silently duplicating.
- [ ] Changing an application's stage from the list or its detail page updates the
      dashboard counts right away.
- [ ] Running the season rollover with one funder unchecked creates applications
      for every OTHER checked funder, skipping the unchecked one.
- [ ] Running the same rollover a second time creates nothing new (every funder
      already has a target-season application) and reports that plainly.
- [ ] A plain viewer (no write access) sees the applications list and stage badges
      but no "New application" button and no rollover screen.

## Related

- `funders-directory.md`: the permanent organization record each application
  belongs to.
- `application-detail.md`: the full detail page, prior-year comparison, and history.
- `dashboard.md`: the at-a-glance view built from this same data.
- `data-model.md`, `roles-and-access.md`.
