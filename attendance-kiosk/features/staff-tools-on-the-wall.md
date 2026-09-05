# Staff tools on the shared wall

**Who uses it:** mentors and other staff, briefly unlocked
**Part of:** Attendance Kiosk
**Builds on:** [roster-wall.md](roster-wall.md)

## Why it exists

Every meeting ends the same way: a room full of people who need to sign
out, and usually a few who will forget or leave before they get to the
kiosk. Making everyone individually scan out at the end of a long build
session is friction nobody needs, and a mentor needs a fast way to close
out someone whose actual departure time is genuinely unknown, without
guessing. This feature adds a small set of actions a staff member can take
directly from the wall of who is present, protected by a brief unlock (see
[roles-and-access.md](../roles-and-access.md)) so a student walking by
cannot casually sign the whole room out as a prank.

## What it does

- Tapping a tile once opens a small menu for that person: sign them out
  now, or close their visit with no credit (used when nobody actually
  knows when they left).
- Tapping a tile twice quickly signs that person out immediately, with no
  menu, mirroring how someone might tap their own photo to sign out fast
  at the end of a meeting. A short "undo" option appears right after, in
  case the double-tap was accidental.
- A header button opens an "end meeting" menu with two bulk choices: sign
  everyone currently present out (crediting their time up to now), or clear
  everyone with no credit at once.
- Both of the bulk actions, and the single-person "no credit" close,
  require the brief staff unlock described in
  [roles-and-access.md](../roles-and-access.md). A plain sign-out by
  tapping or double-tapping does not, since anyone at the kiosk could
  already sign that same person out by scanning their badge; the tap just
  saves a step.
- Shows a "no credit" label instead of an hours count for a visit closed
  that way, everywhere the day's visits are listed.

## How it flows

1. A staff member notices someone still on the wall who has clearly left,
   or wants to close out the whole room at the end of a meeting.
2. For one person: a single tap opens a small menu; a double tap skips the
   menu and signs them out right away with an undo window.
3. For the whole room: the "end meeting" button opens a choice between
   signing everyone out (with credit) or clearing everyone (no credit).
4. Anything beyond a plain sign-out (clearing a person, or either bulk
   action) first asks for the shared staff unlock if it has not been
   entered recently.
5. Once confirmed, the wall updates immediately to reflect who is still
   present (usually nobody, after an end-of-meeting bulk action).

## Rules and edge cases

- **A tap-triggered sign-out is treated exactly like the person scanning
  out themselves**, including the short-visit deletion rule from
  [scan-in-and-out.md](scan-in-and-out.md) and the over-long-visit flag
  from [keeping-records-clean.md](keeping-records-clean.md).
- **"No credit" is a distinct, deliberate outcome, not a flag.** It means a
  staff member has decided this visit should not count toward hours,
  because the real departure time is not known. It is different from the
  automatic "flagged for review" outcome elsewhere in the tool: no credit
  needs no further review, it is already decided.
- **The undo window after a quick double-tap sign-out is short.** It exists
  to catch an accidental tap on a touch screen, not to let someone change
  their mind minutes later.
- **A staff unlock, once entered, stays active for a short while**, so
  clearing several people in a row does not mean re-entering it every
  single time. See [roles-and-access.md](../roles-and-access.md) for the
  pattern (this file intentionally does not describe how the unlock
  itself works).
- Bulk actions only ever affect people currently signed in at the moment
  the action runs; anyone who signs in a second later is unaffected.

## What it needs to remember

Nothing new: these actions write to the same visit records described in
[scan-in-and-out.md](scan-in-and-out.md), just triggered from a tap on the
wall instead of a scan, and with an extra "no credit" outcome available
that a plain scan cannot produce.

## What the screen looks like

Two sentences: tapping a tile opens a small modal with two clear choices,
and a header button opens a similar modal scoped to everyone on the wall
at once.

```
+--------------------------------------------------+
|  M. CURIE                                          |
|  Signed in at 4:32                                 |
|                                                     |
|  [   Sign Out   ]   [ Clear (no credit) ]          |
+--------------------------------------------------+
```

## How to check it works

- [ ] Double-tap a signed-in person's tile: they are signed out
      immediately and an undo option appears briefly afterward.
- [ ] Tap the undo option before it disappears: that person is signed back
      in as if nothing happened.
- [ ] Tap (not double-tap) a signed-in person's tile: a small menu opens
      with sign-out and no-credit options, rather than acting immediately.
- [ ] Try the "clear everyone" bulk action without completing the staff
      unlock: it should refuse to run.
- [ ] Use "sign everyone out" at the end of a test meeting: everyone
      currently on the wall should disappear and show a normal, credited
      visit in the day's list.

## Related

- [roster-wall.md](roster-wall.md): where these actions are triggered from
- [roles-and-access.md](../roles-and-access.md): the staff unlock pattern
  that gates the stronger actions here
- [keeping-records-clean.md](keeping-records-clean.md): the automatic flag
  this feature's deliberate "no credit" close is different from
