# See your schedule at the event

**Who uses it:** students, mentors, and other people on a published event's
roster
**Part of:** Competition Scheduler
**Builds on:** [publish-a-schedule.md](publish-a-schedule.md)

## Why it exists

Competition venues have unreliable or nonexistent internet, so a normal web
page that has to ask a server for the schedule fails at exactly the moment
it matters most. Every event gets its own small, installable page built to
keep working with no signal at all, once it has been opened one time on
wifi. This is the tool's answer to "where do I need to be right now", which
used to mean squinting at a printed grid taped to a wall or asking a lead.

## What it does

- Every event gets its own short web address that a member opens and adds
  to their phone's home screen, so it opens like a regular app from then on.
- The page shows the signed-in member's own shifts, grouped by day, with
  the job, the time, and who else is working the same shift with them.
- The current shift and the next one are highlighted so a glance tells a
  student "you are here now" and "you are needed here next".
- A second tab shows the entire published schedule, not just one person's
  shifts, with a way to highlight one name across the whole grid to find a
  friend or a mentor.
- The full schedule can be printed for a wall copy, the same way the old
  spreadsheets were.
- As long as the page was opened at least once while connected, it keeps
  showing the last published schedule with no connection at all: no
  internet needed to open the app, flip between days, or find a shift.
- Reconnecting to the internet (wifi in the stands, a hallway signal
  pocket) quietly refreshes to the latest published version if a lead has
  changed anything.
- A visible "schedule published" timestamp on the page always shows how
  fresh the copy on the phone actually is.

## How it flows

1. Before leaving for an event, a member opens their event's page while
   still on home or school wifi and signs in once.
2. Their phone offers to add it to the home screen; doing so makes it open
   full-screen like any other app icon.
3. At the venue, opening the icon shows their current and next shifts
   immediately, with no need for a live connection.
4. If they want to see the whole schedule or find someone else, they switch
   to the full-schedule tab, which works offline the same way.
5. If a lead republishes a change and the phone later finds a connection
   (even briefly), the page catches up automatically the next time it is
   opened.

## Rules and edge cases

- The page only works offline after being opened at least once while
  connected; a member who never opens it ahead of time will need at least a
  brief connection at the venue to see anything the first time.
- A member whose team portal account is not linked to anyone on the
  event's roster sees a message explaining that, pointing them to the full
  schedule tab or a lead instead of an empty "my schedule" page.
- Time and day labels always use the team's local time, computed from the
  device's own clock, so "now" and "next" stay correct even if the device's
  clock is in a different time zone from where the event physically is.
- What the page shows is intentionally light: short names and shift details
  only, nothing a lead would consider private, since the whole point is
  that this copy sits on a phone with no further protection once it is
  cached.
- Parents have no access to any part of this tool at all, on this page or
  any other; a student can screenshot their own shift to share with a
  parent if needed.
- Nobody needs to be signed in at all to see the read-only, wall-sized
  version of the full schedule; that is a separate feature (see the venue
  screen link) built for a laptop nobody is logged into.

## What it needs to remember

Nothing new: this page reads the saved snapshot made when the event was
last published (see publishing a schedule), plus a record on the member's
own device of the last version it saved for offline use.

## What the screen looks like

```
+--------------------------------------------------+
| Rally 2026            [My schedule] [Full] [Scout]|
| Schedule published Sep 16, 2:14 PM                |
+--------------------------------------------------+
| Day 1                                              |
|  Doors 8:00 / Quals 9:00 / Lunch 12:00             |
|                                                     |
|  [NOW]  Pit Boss        9:00-10:00                 |
|          With: Grace, Mae                          |
|                                                     |
|  [UP NEXT] Scout        10:00-11:00                |
|          With: Chien                               |
+--------------------------------------------------+
```

## How to check it works

- [ ] Open a published event's page on wifi as a roster member, add it to
      the home screen, then turn on airplane mode and confirm both tabs
      still load and show the correct shifts.
- [ ] While still offline, confirm switching between days and tabs keeps
      working with no error.
- [ ] Reconnect after a lead republishes a change and confirm the page
      picks up the new version.
- [ ] Sign in as someone not on the event's roster and confirm the page
      explains that clearly instead of showing an empty schedule.

## Related

- [publish-a-schedule.md](publish-a-schedule.md)
- [show-the-schedule-on-a-venue-screen.md](show-the-schedule-on-a-venue-screen.md)
- [pit-scouting-pairs.md](pit-scouting-pairs.md)
