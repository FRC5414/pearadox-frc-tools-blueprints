# Attendance Kiosk

A sign-in screen on a tablet or laptop at the shop door. Students scan their
badge or type their ID number when they arrive and again when they leave, a
wall of tiles shows who is in, and that is how attendance and shop hours are
counted.

[![The sign-in wall with tiles for who is in and the scan column](previews/01-sign-in-wall.png)](previews/01-sign-in-wall.png)

*The kiosk wall: signed-in people as tiles on the left, several flagged for a
missed item, a safety item, or a participation hold, and the scan column with
the result banner and today's sign-in list on the right. Mockup with invented
data; [more screens](#what-it-looks-like) below.*

## The problem it solved

Attendance used to run on a local database on one shop computer, with a
sign-in page served on the shop network and a script that synced records to
the cloud on a schedule. When that computer was off, rebooted, or replaced,
attendance stopped or the sync silently fell behind, and the portal showed
stale hours. Only one person understood the setup. The rewrite moved the kiosk
to the cloud: a small web app on the team's domain, running on a few paired
devices, writing straight into the shared database that the portal already
reads. There is no sync because there is nothing to sync.

## Who uses it

- **Students**: scan a badge or type an ID number to sign in on arrival and
  out on leaving. Their hours appear on their portal attendance page.
- **Mentors**: pair a device once, unlock staff actions briefly when needed
  (fixing a missed sign-out, running event mode), and review roster photos in
  the portal before they show on the kiosk.
- **Nobody from home.** The kiosk works only on the team's paired devices; the
  portal is where you look at your record.

## What it does

- **Scan in and out**: one always-focused box takes a badge scan or a typed
  ID number and works out on its own whether that person is arriving or
  leaving. A big colored banner announces the result across the room.
- **The wall**: a grid of everyone on the roster with photos and shortened
  display names, search, and sort, showing who is currently in. Staff tap a
  tile to sign someone out or fix a stranded visit.
- **Identity mapping**: the kiosk's list of people is the portal's roster, with
  rules for blank names, duplicate open records, and people not on the roster
  (blocked, so a stray tap never creates an unknown record).
- **Test mode**: a mentor can put a device in test mode; records made there are
  marked as tests and kept apart from real attendance.
- **Event mode**: take attendance at an off-site event or outreach, with a
  staff unlock to switch modes and the records tagged with the event.
- **Mentoring overlay**: mentors mark time spent mentoring so it lands in the
  right bucket for their own hours. Every kiosk device rings
  whoever is mentoring, taps are saved at once while the wall waits to
  re-sort, and a "Mentoring first" switch groups them at the top.
- **Sign-up chips**: on the mentoring device, tiles show who signed up, who
  is there as a helper, and who is only interested.
- **Participation hold banner**: a student on a deadline hold sees it at the
  door, from the same standing rule every tool uses.
- **Cheap to run**: the wall refreshes on a slow interval, pauses when the
  screen is hidden, and asks for everything in one request, so a screen that
  is on all day fits inside a free hosting plan's compute budget.
- **Read by the portal**: the portal's attendance pages, hours classifier, and
  the mentor digest read the kiosk's records directly.

The `features/README.md` file lists every feature file, marked core or nice to
have.

## What it looks like

These are illustrative mockups built with invented data, not screenshots of the
live tool. [previews/](previews/) holds every image and the HTML page each one
was rendered from, which you can open in a browser.

| [![Event mode](previews/02-event-mode.png)](previews/02-event-mode.png) | [![Staff tools panel](previews/03-staff-tools-panel.png)](previews/03-staff-tools-panel.png) |
|---|---|
| **Event mode.** The same wall during an event session, with a persistent event banner and the header showing the active session. | **Staff tools panel.** The end-of-meeting panel over the wall, with bulk sign-out and clear-with-no-credit actions. |
| [![Person actions](previews/04-person-actions.png)](previews/04-person-actions.png) | |
| **Person actions.** Tapping one tile opens what they still owe and the sign-out or clear choices. | |

## A meeting in the life

A student walks in at 6:02 pm, scans their badge at the box, and their tile
on the wall lights up. At 9:15 pm they scan again on the way out, the banner
says how long they stayed, and the tile goes dark. If they forget, the visit
is closed automatically overnight and flagged, and a mentor can tidy it up
later from the portal. On Saturday the team runs a booth at a
library; a mentor switches the tablet to event mode, students sign in and out
there, and Monday the portal shows those hours under outreach instead of shop
time.

## Design decisions that matter

- **Cloud-first, one database.** The shared database is the single source of
  truth. The kiosk writes to it directly through server code; there is no
  local store and no sync job. The cost is that the kiosk needs internet,
  which we verified the shop network provides before building anything.
- **The kiosk is a device, not a person.** A mentor pairs a device once and
  can revoke it from the portal. The device can sign people in and out and
  nothing else; every state-changing staff control needs a brief staff unlock
  that re-locks on its own. See
  [shared/shared-computers-pattern.md](../shared/shared-computers-pattern.md).
- **Unrecognized names never create records.** Better a student asks a mentor
  than attendance fills with typos.
- **Test records are kept, not purged**, so a test never deletes something
  real by accident.
- **Timestamps are seconds, days are the team's time zone.** A sign-in at
  11:50 pm and a sign-out at 12:20 am belong to the same session and the
  right day.
- **Budget is a feature.** Refresh interval, hidden-tab pausing, and one
  batched request per refresh were designed, not tuned later, because a
  screen that runs all day on a free plan is the one thing that can pause
  every other tool.

## How it fits with the other tools

The kiosk reads the portal's roster, roster photos (approved by a mentor in
the portal), and standing. The portal reads the kiosk's records for attendance
pages and hours, and administers the kiosk's events, photo review, and device
revocation from its admin side. Without the portal, the kiosk needs its own
roster and admin page; see
[shared/building-one-tool-standalone.md](../shared/building-one-tool-standalone.md).

## What is in this folder

1. This file, then [START-PROMPT.md](START-PROMPT.md).
2. [roles-and-access.md](roles-and-access.md) and [data-model.md](data-model.md).
3. [features/README.md](features/README.md), then one feature at a time: the
   wall first.
4. [how-we-built-it.md](how-we-built-it.md) and
   [limitations-and-backlog.md](limitations-and-backlog.md).
5. [previews/](previews/): every mockup as an HTML page you can open in a
   browser, plus its PNG render, all invented data.

## If you only want the idea

A tablet at the door, a badge scan in and out, a grid of faces showing who is
here, records straight to the same database your other tools read. Everything else here is what happens
when 60 teenagers use it for a season: forgotten sign-outs, off-site events,
test taps, and the free plan's compute budget.
