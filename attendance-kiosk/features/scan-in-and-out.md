# Sign in and out at the wall

**Who uses it:** students / mentors / anyone the team tracks attendance for
**Part of:** Attendance Kiosk
**Builds on:** nothing

## Why it exists

Before this tool, a robotics team's on-site sign-in usually runs on a single
computer in the shop, with no way to check a meeting's attendance from home
and no copy of the data anywhere else until someone runs a manual export.
This feature is the actual sign-in moment: a shared screen (a "kiosk") where
everyone in the room signs themselves in when they arrive and out when they
leave, using a badge or ID number. It is the one screen every member touches
every meeting, so it has to be fast, forgiving of typos and double-taps, and
usable by someone who has never been shown how it works.

## What it does

- A big, always-focused text box accepts a scanned barcode badge or a typed
  ID number. Either way works from the same box.
- Typing or scanning an ID and pressing Enter (or a Sign In / Sign Out
  button) submits it. The system figures out on its own whether that person
  is arriving or leaving: if they have no open visit, it signs them in; if
  they already have one, it signs them out.
- A large banner announces what happened ("NAME signed in", "NAME signed
  out, 2.5 hours") in a color that matches the action, so it is readable
  across the room.
- Signing out again within a few minutes of signing in deletes the visit
  instead of recording it, since that pattern almost always means someone
  fat-fingered the scanner or scanned twice by accident, not a real visit.
- An ID number the system does not recognize cannot sign in. A clear popup
  explains that the number was not found and nothing was recorded, and
  suggests asking a mentor for help. Any key press or a tap outside the
  popup dismisses it and feeds straight into the next scan.
- A visit that runs unusually long for that day of the week (much longer
  than a typical meeting, weekends allowed to run longer than weekdays)
  still closes normally when the person signs out, but is marked for a
  mentor to glance at later. It never blocks the sign-out itself.
- The screen keeps working exactly this way for anyone: students, mentors,
  alumni, and visitors the team has given a number to.

## How it flows

1. A member walks up to the kiosk and scans their badge, or types their ID
   number into the box and presses Enter.
2. If they have no open visit today, the system signs them in: it records
   the current time, shows the "signed in" banner, and adds them to the
   wall of people currently present (a separate feature).
3. If they already have an open visit, the same scan signs them out: it
   records the time they left, shows the "signed out" banner with how long
   they stayed, and removes them from the wall.
4. If the number is not recognized at all, nothing is saved. The member
   sees a popup telling them so, and knows to find a mentor to get added.
5. The box clears itself and refocuses immediately, so the next person can
   scan right away without touching anything.

## Rules and edge cases

- **A visit under a few minutes long is treated as a mistake, not a
  record.** Scanning out that fast deletes the row entirely rather than
  saving a near-zero visit. This was a deliberate choice: it makes fixing a
  double-scan as simple as scanning again.
- **Unrecognized numbers are blocked from signing IN, but not from signing
  OUT.** If someone's information was somehow removed from the system while
  they still had an open visit, they can still scan out normally, so nobody
  gets stuck showing as "still here" forever.
- **The system defends against two devices creating two open visits for the
  same person at once.** Only one open (not-yet-signed-out) visit per person
  is ever allowed to exist. If a second device tries to sign the same
  person in again while they are already signed in, it is treated as
  harmless and reported back as a normal success, never as an error the
  member has to puzzle over.
- **What counts as "too long" depends on the day of the week**, since
  weekend work sessions and away events legitimately run much longer than a
  normal weeknight meeting. The system uses different, and more generous,
  thresholds for weekend days.
- **The clock and calendar used for all of this is always the team's own
  local time zone**, not whatever time zone the server happens to run in.
  A team building this fresh should pick one time zone up front and use it
  everywhere, including for "what day did this visit start on."
- A visit that is still open when the day changes (someone forgot to sign
  out) does not just vanish or stay open forever: see
  [keeping-records-clean.md](keeping-records-clean.md) for how that gets
  cleaned up automatically overnight.

## What it needs to remember

Each visit records who it belongs to, when they arrived, when they left (or
that they have not left yet), what kind of visit it was (a regular meeting,
a practice scan that should not count, or a special event, covered in other
feature files), and whether a mentor has flagged or specially closed it.
Nothing about the visit is guessed after the fact: the sign-in and sign-out
times are the two facts this screen is responsible for getting right.

## What the screen looks like

The scan side is the right-hand column of the kiosk screen (the left side,
the wall of who is currently present, is its own feature). Two sentences: a
giant auto-focused box takes the badge scan or typed number, two big buttons
below it exist mostly for people who prefer clicking, and a colored banner
under those announces the result of the last scan.

```
+--------------------------------------------------+
|                 [ Scan or type ID ]               |
+--------------------------------------------------+
|      [   Sign In   ]      [   Sign Out   ]        |
+--------------------------------------------------+
|            "M. CURIE signed in at 4:32"           |
+--------------------------------------------------+
| Today  |  Leaderboard (coming soon)     N here now|
+--------------------------------------------------+
```

## How to check it works

- [ ] Scan or type a known ID with no open visit: a "signed in" banner
      appears and the person shows up on the wall.
- [ ] Scan the same ID again: a "signed out" banner appears with a duration,
      and the person disappears from the wall.
- [ ] Scan an ID, then immediately scan it again within a couple of
      minutes: the person disappears from the wall and no visit shows up in
      the day's list at all (it was deleted, not recorded).
- [ ] Type a made-up ID that has never been added to the system and press
      Enter: a popup explains the number was not recognized, and the day's
      list does not gain a new row for it.
- [ ] Tap anywhere outside the popup, or press any key: the popup closes and
      the box is ready for the next scan.

## Related

- [roster-wall.md](roster-wall.md): where signed-in people show up while
  they are present
- [matching-people-to-badges.md](matching-people-to-badges.md): how an ID
  number becomes a name
- [keeping-records-clean.md](keeping-records-clean.md): what happens to a
  visit nobody closed out
