# Keeping attendance records clean

**Who uses it:** nobody directly; this runs itself in the background for
everyone who uses the kiosk
**Part of:** Attendance Kiosk
**Builds on:** [scan-in-and-out.md](scan-in-and-out.md)

## Why it exists

A previous system this replaced had a well-known failure mode: when the
room emptied out at the end of the day, anyone who forgot to sign out
stayed "signed in" forever. Their record was never closed, and because
every hours calculation only counted closed records, a forgotten sign-out
did not just look wrong, it silently vanished from that person's hours
entirely with nobody noticing. This feature is the set of small, automatic
rules that keep the data trustworthy without anyone having to babysit it:
one open visit per person at a time, an automatic overnight cleanup for
anyone who forgot to sign out, and a light flag (never a block) on
anything that looks unusual.

## What it does

- Never allows the same person to have two open (not-yet-signed-out)
  visits at once. If a second attempt to sign someone in happens while
  they are already signed in (a second device, a network hiccup), it is
  treated as a harmless success rather than an error.
- Every night, automatically closes and flags any visit still open from an
  earlier day, using the end of that day as the sign-out time. Nobody
  stays "signed in" for more than one day by accident.
- Flags (but does not delete or block) a visit that ran unusually long for
  its day of the week, so a mentor can glance at it later.
- Lets a staff member deliberately close a visit as "no credit" when
  someone's actual departure time is not known (see
  [staff-tools-on-the-wall.md](staff-tools-on-the-wall.md)), which is
  different from a flag: it is a clear decision that the visit should not
  count toward hours, not a request for someone to double check it.
- Runs this cleanup the same way every single night, so a missed night (a
  brief outage, for example) is caught up by the very next run instead of
  leaving a growing backlog.

## How it flows

1. During the day, every sign-in and sign-out goes through the ordinary
   scan flow. Nothing here changes what a member experiences at the wall.
2. Overnight, an automatic check looks for any visit that is still open
   from a previous day (someone who forgot to sign out, or whose device
   lost its connection mid-visit).
3. Each of those gets closed using the end of the day it started on as its
   sign-out time, and gets flagged for a mentor's attention, the same flag
   used for an unusually long visit.
4. The next morning, the wall is accurate again: nobody is shown as
   "currently here" from yesterday.
5. A mentor reviewing flagged visits can see both kinds (over-long same-day
   visits, and overnight auto-closed ones) in one place and correct them if
   needed.

## Rules and edge cases

- **"Flagged" and "no credit" mean two different things and should not be
  confused when building this.** Flagged means "a mentor should take a
  look," and the visit still counts as normal until someone changes that.
  No credit means a mentor has already decided the visit should not count,
  on purpose, and does not need anyone to look at it again.
- **The overnight cleanup uses the team's own local day boundary, not
  midnight UTC or the server's own time zone.** A team's meetings run on
  local time, so "yesterday" has to mean the same thing the room agrees on.
  This is also where daylight saving time changes need care: some days in
  the year are not exactly 24 hours long.
- **The one-open-visit-per-person rule is per kind of activity, not just
  per person overall**, if a team later adds other modes (see
  [practice-mode.md](practice-mode.md) and
  [event-attendance.md](event-attendance.md)): a person can hold one open
  regular visit and, separately, one open practice visit at the same time,
  without either one interfering with the other.
- **A very short visit is handled at sign-out time, not by this cleanup**:
  see [scan-in-and-out.md](scan-in-and-out.md) for the "signed out within a
  couple of minutes gets deleted, not flagged" rule. This feature only
  deals with visits that stayed open too long, never ones that closed too
  fast.
- A visit that the overnight cleanup could not get to (an outage that
  lasted more than one night, for example) is not lost: the next run
  simply finds it and closes it the same way, however many nights late.

## What it needs to remember

Nothing new beyond the visit record itself (arrival time, departure time,
and a flag). This feature is entirely about the RULES applied to that one
record, not a separate thing it tracks.

## What the screen looks like

This feature has no screen of its own: it runs unattended overnight. The
only visible trace is a flagged visit showing up wherever a mentor reviews
attendance, with a short reason attached (for example, "left open
overnight" or "unusually long visit").

```
+--------------------------------------------------+
| Today's Visits                                    |
+--------------------------------------------------+
| M. CURIE     in 4:02   out 9:47   ! long visit     |
| A. LOVELACE  in 4:10   out --:--  ! auto-closed    |
+--------------------------------------------------+
```

## How to check it works

- [ ] Sign someone in on one device, then try signing the same person in
      again on a second device before they sign out: the second attempt
      should succeed quietly rather than showing an error.
- [ ] Leave a test visit open and let the overnight cleanup run (or trigger
      it manually in a development copy): the visit should be closed with
      the end-of-day time and marked flagged, not left open and not
      deleted.
- [ ] Sign someone out after an unusually long visit for that day of the
      week: the sign-out should still succeed and show a normal "signed
      out" banner, with the flag appearing only in the mentor-facing review
      list, never blocking the person at the wall.
- [ ] Confirm a visit deliberately closed as "no credit" by a staff member
      does NOT also show up as "flagged": those two should stay visibly
      different to a reviewer.

## Related

- [scan-in-and-out.md](scan-in-and-out.md): the short-visit deletion rule,
  which is the other half of keeping the raw data honest
- [staff-tools-on-the-wall.md](staff-tools-on-the-wall.md): the deliberate
  "no credit" close, as opposed to this feature's automatic flag
- [counting-hours.md](counting-hours.md): why a clean, closed record
  matters for hours
