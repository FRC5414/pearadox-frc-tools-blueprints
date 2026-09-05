# Dashboard

**Who uses it:** students, mentors, admins (everyone can view; the "new application"
shortcut only appears for people with write access)
**Part of:** Grants Tracker
**Builds on:** `application-pipeline.md`

## Why it exists

A shared chat list has no sense of "what needs attention right now": everyone had
to scroll the whole thing and mentally sort it by date every time. The dashboard is
the tool's home page, answering "what's due soon, what's just opened, what's
actively being worked, and what's mine" in one glance, using the current season's
data only, so it stays useful without anyone maintaining it by hand.

## What it does

- Shows quick totals for the current season: how many applications are still
  active (not yet finished one way or another), how many have been submitted, how
  many were awarded, and the total dollar amount awarded so far this season.
- Lists upcoming deadlines: applications with a due date coming up soon, soonest
  first.
- Lists applications that are opening soon: ones not yet open, ordered by their
  opening date.
- Lists everything currently marked "in progress."
- Lists everything assigned to the person currently looking at the page.
- Each of the four lists shows a plain, friendly message instead of an empty box
  when there is nothing to show.
- Offers a "New application" shortcut for anyone with write access.
- Clicking any of the top summary numbers jumps straight to the full applications
  list, pre-filtered to match.

## How it flows

1. Signing in and landing on the tool's home page shows the dashboard by default.
2. The four summary numbers and four lists all reflect the most recent season that
   has any applications logged; there is no season picker here, since this page is
   meant to answer "what's happening right now."
3. Clicking a summary number (Active, Submitted, Awarded) jumps to the full
   applications list filtered to match.
4. Clicking any application card in any of the four lists opens that application's
   detail page.
5. What happens next: nothing on this page is edited directly; every action leads
   to the applications list or a specific application's own page.

## Rules and edge cases

- The dashboard always shows the MOST RECENT season with any data in it, not
  necessarily the current calendar year; if nobody has started this year's season
  yet, last year's numbers keep showing until the new season exists.
- "Upcoming deadlines" and "opening soon" both include anything within roughly the
  last day and going forward, so a deadline that passed very recently does not
  vanish from the list the instant it ticks past midnight; it simply stops being
  shown once it is meaningfully in the past.
- An application with no due date at all ("rolling" deadline) never appears in the
  deadlines list, since there is nothing to sort it by; it still shows up normally
  everywhere else.
- "My assignments" is based on who is signed in; a plain viewer with nothing
  assigned to them sees an empty, clearly worded section rather than everyone
  else's work.
- If the season's data cannot be loaded at all (for example, right after first
  setting up the tool, before any data exists), the page shows a plain explanation
  instead of a broken or blank screen.
- The "New application" shortcut is hidden entirely for a viewer without write
  access, not just disabled.

## What it needs to remember

Nothing of its own: every number and list here is computed live from the current
season's applications (see `application-pipeline.md`). There is no separate
dashboard data to keep in sync.

## What the screen looks like

Four summary tiles up top, four scannable lists below.

```
+--------------------------------------------------+
| Grants Dashboard (season 2027)   [+ New application]|
+--------------------------------------------------+
| Active: 6 | Submitted: 3 | Awarded: 2 | $8,000     |
+--------------------------------------------------+
| Upcoming deadlines                                 |
|  Example Foundation      due Nov 1                 |
+--------------------------------------------------+
| Opens soon                                         |
|  Example Robotics Fund   opens Oct 15              |
+--------------------------------------------------+
| In progress                                        |
|  Example Aerospace                                 |
+--------------------------------------------------+
| My assignments                                     |
|  Example Foundation                                |
+--------------------------------------------------+
```

## How to check it works

- [ ] Marking an application's due date as coming up soon makes it appear in
      "upcoming deadlines" on this page without any manual refresh trigger needed
      beyond reloading the page.
- [ ] The "Active" tile's number matches exactly the count shown when filtering the
      full applications list to the same set of stages.
- [ ] A person with nothing assigned to them sees an empty, friendly "my
      assignments" section, not an error.
- [ ] A plain viewer (no write access) sees every number and list normally, but no
      "New application" button.
- [ ] Before any application exists at all, the page explains that clearly instead
      of showing four confusing empty sections.

## Related

- `application-pipeline.md`: the data every part of this page is built from.
- `application-detail.md`: where each card on this page leads.
