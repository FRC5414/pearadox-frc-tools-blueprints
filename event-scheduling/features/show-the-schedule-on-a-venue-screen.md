# Show the schedule on a venue screen

**Who uses it:** anyone standing near the venue laptop; the link is created
and shared by schedule leads and mentors
**Part of:** Competition Scheduler
**Builds on:** [publish-a-schedule.md](publish-a-schedule.md)

## Why it exists

A pit or team area often has a shared laptop nobody personally owns, showing
the schedule for anyone walking by, the way the old printed grids were taped
to a wall. That laptop should not need someone's personal account signed
into it all weekend (a shared login on a shared machine is exactly the kind
of thing that leads to someone's account staying logged in long after the
event ends). This feature gives leads a link that shows the same read-only
schedule with nobody signed in at all.

## What it does

- A lead copies a special link for the event straight from the schedule
  editor and opens it on the venue laptop; nobody needs to sign in on that
  machine.
- The link shows a wall-friendly version of the full schedule: larger text
  than the phone view, and the current time slot highlighted automatically
  based on the team's local time.
- The display refreshes itself automatically every so often, and pauses
  refreshing whenever the laptop's screen is off or the browser tab is not
  in front, so it does not sit there working when nobody can see it anyway.
- If the venue wifi drops, the screen keeps showing the last good grid
  (marked as out of date, with the time of the last successful check) instead
  of turning into the browser's offline error page. The current-time
  highlight keeps moving because it runs off the laptop's own clock, and the
  display refreshes as soon as the connection returns.
- The same optional **Show who is free** rows as the editor are available,
  off by default and remembered by the browser.
- The link shows exactly the same information every signed-in student
  already sees on their own phone: short names and their shifts, nothing
  more private than that.
- A lead can regenerate the link at any time, which immediately breaks
  every copy of the old one, useful if the link was shared more widely than
  intended or the event is over.

## How it flows

1. After publishing an event, a lead opens the schedule editor and copies
   the venue-screen link (the app creates one automatically the first time
   it is needed).
2. The lead opens that link on the shared venue laptop's browser; no sign-in
   prompt appears.
3. The laptop shows the full schedule in wall mode for the rest of the
   event, refreshing itself and tracking the current time slot without
   anyone touching it.
4. If the schedule changes, the display picks up the new version on its
   next automatic refresh.
5. When the event is over, or if a lead worries the link leaked further
   than intended, regenerating it turns off every copy still floating
   around.

## Rules and edge cases

- This is the only page in the whole tool that anyone can open without
  signing in at all; every other page, including the students' own event
  page, still requires a team portal sign-in.
- The link only ever works for an event that is currently published; an
  unpublished or not-yet-published event's link shows nothing.
- The link itself is the only thing protecting it: anyone holding the exact
  link can view the schedule, so leads should treat it like a shared
  password and only post or send it where they mean to. Requests to the
  link are limited automatically so it cannot be used to overwhelm the
  server, and search engines are told never to index it.
- A wrong or expired link always looks like a plain "page not found", on
  purpose, so nobody can tell the difference between a typo, an
  unpublished event, and a link that was deliberately turned off.
- The offline hold works by checking that the server answers before asking
  for a refresh. A failed refresh makes some browsers swap the page for their
  own offline screen, which is the opposite of what a wall display wants. A
  revoked link still clears the wall, because "page not found" counts as the
  server answering.
- Showing who is free needs the published copy to know who was away. It
  carries only the time ranges, never the reason someone typed. A schedule
  published before that was added shows the rows with a note asking a lead to
  publish again.
- The venue screen never shows anything beyond the read-only grid: no sign
  in, no editing controls, no other tabs. It is a dead end by design, not a
  shortcut into the rest of the tool.

## What it needs to remember

For each event, an optional long random link value, created the first time
it is needed (usually at publish time) and replaceable at any time by a
lead; replacing it invalidates every previously shared copy.

## What the screen looks like

```
+--------------------------------------------------+
| Rally 2026                    Published Sep 16    |
+--------------------------------------------------+
|            10:00        [11:00]        12:00      |
| Pit Boss    Ada          Ada            Grace      |
| Scout 1     Mae          Mae            Chien      |
| Scout 2     Rosa         Rosa           Rosa       |
+--------------------------------------------------+
                (bigger text, no sign-in, no tabs)
```

## How to check it works

- [ ] Open the venue-screen link in a private browser window with no
      account signed in, and confirm the schedule appears.
- [ ] Confirm the current time slot is visually highlighted and moves to
      the next slot automatically as time passes.
- [ ] Regenerate the link and confirm the old link now shows a not-found
      page instead of the schedule.
- [ ] Confirm the link for an unpublished event shows a not-found page
      rather than a preview of the draft.

## Related

- [see-your-schedule-at-the-event.md](see-your-schedule-at-the-event.md)
- [publish-a-schedule.md](publish-a-schedule.md)
- [../roles-and-access.md](../roles-and-access.md)
