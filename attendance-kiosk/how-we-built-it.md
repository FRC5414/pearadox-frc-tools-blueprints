# Attendance Kiosk: how we built it

## The stack, in one paragraph

One web app (Next.js) running on a low-cost hosting plan (Vercel), reading
and writing one shared Postgres database (Supabase), the same database the
team's main membership portal uses. There is no separate database for this
tool: it is additive tables in the shared one. Photos live in a private
file storage bucket on the same platform, with the app only ever asking
for short-lived, temporary links to view one, never a permanent public
link. The kiosk device itself proves nothing about a person; it carries
its own small, revocable device session, completely separate from any
personal account login.

## Decisions worth copying

- **Cloud-first, with the shared database as the single source of truth.**
  The system this replaced ran the opposite way: a local database on one
  computer in the shop, periodically copied up to the cloud on a schedule.
  That meant the team's remote-access views (a student checking their
  hours from home) were always somewhat stale, and a same-day correction
  made on the kiosk did not show up remotely until the next sync. Writing
  directly to the same cloud database the rest of the team's tools already
  use removed the sync step, and with it the staleness, entirely. The
  tradeoff is that a kiosk with no internet connection cannot function at
  all; a team more worried about spotty connectivity than about sync lag
  should weigh that tradeoff deliberately rather than assuming cloud-first
  is automatically correct for them.
- **The kiosk records raw facts; a separate part of the system decides
  what they mean.** Every sign-in and sign-out is stored exactly as it
  happened, tagged only with what kind of visit it was. Turning that into
  hours, eligibility, or a percentage happens fresh, every time, by
  reading those raw facts and applying the team's current rules. This
  means changing a counting rule later never requires touching old
  records: every past visit is recalculated correctly the next time
  anyone looks.
- **A shared device session, not a personal login, for the shop-floor
  screen.** The screen used for actual sign-ins does not ask anyone to log
  in as themselves; it only needs to know it is a paired, trusted kiosk.
  Administrative actions (mapping names, approving photos, reviewing
  hours) live in a separate system that does require a personal staff
  login. Keeping those two worlds apart meant the shared screen could stay
  simple and low-risk to leave running unattended, while the sensitive
  work happens somewhere staff actually log in individually.
- **Design for a screen that refreshes on its own, cheaply.** The wall of
  who is present checks for updates automatically rather than requiring a
  manual refresh, on a schedule that adapts to how busy things are: often
  while people are actively arriving or leaving, much less often when the
  room has been quiet for a while or it is overnight, and not at all while
  the browser tab is not even visible. This mattered specifically because
  the hosting plan's free tier caps how much server time is available
  across every tool the team runs; an always-on screen checking every few
  seconds around the clock, on every device left open, would burn through
  that budget fast. A team on a paid hosting plan with more headroom could
  reasonably poll more aggressively and skip this complexity.
- **A private storage bucket with short-lived links for photos, never a
  public folder.** Faces of minors on a roster deserve real access
  control, not just an unguessable file name. Every photo request mints a
  temporary link that expires, rather than handing out a permanent public
  URL.
- **When a screen rearranges itself under a finger, delay the redraw, not
  the save.** The first mentoring toggle redrew and re-sorted the whole wall
  after every tap, so the next person's tile moved as the mentor reached for
  it, and a second tap during a save was dropped. The tempting fix is to
  queue the writes, but the start and end of each toggle are what earn
  credit, so queuing would distort hours and lose work if the tab closed. We
  kept every write immediate, flipped the tapped tile locally, and refreshed
  the wall once after a quiet pause, replacing the guess with the server's
  answer and undoing it on error.
- **Mirror status, do not mirror controls.** Students wanted to confirm they
  were clocked in to mentoring from the screen they actually pass. We
  showed rings and a quiet label on every device but left taps there meaning
  attendance. A mentoring toggle on a second screen would have made one tap
  ambiguous.
- **Push finished answers onto the wall instead of letting it ask.** Sign-up
  chips, warning rings and names all arrive as small precomputed fields on
  the person's record, written by the membership system when something
  changes and refreshed nightly. The wall then needs no extra reads, and
  entries tagged with a date silence themselves when the day passes, so no
  clean-up job is needed. Adding a new kind later only needed one extra
  field, and treating a missing one as the old default meant either side
  could ship first.
- **A first draft of a status marker blurred two meanings.** One gold chip
  once covered both "needs hours" and "already has hours", so mentors could
  not tell who was there to earn. Splitting it into three kinds that match
  the membership system's own lists fixed it. Keep one visual shape per
  meaning.
- **A screen left on for weeks has to update itself.** The wall reloads when
  a new release is detected, but never mid-scan.
- **A school or venue network may filter or block things unexpectedly.**
  Testing on the actual network the kiosk would run on, before committing
  to an architecture, surfaced that the hosting provider's default shared
  web address was blocked outright by the venue's firewall, while a
  address the team owned directly was not. Any team planning to run this
  kind of tool on a school or shared network should test connectivity on
  that actual network early, rather than assuming a cloud service will be
  reachable.

## What this tool depends on from the portal

This tool is unusually independent for one in this collection: the actual
sign-in screen needs nothing from the portal at all, since it authenticates
a device, not a person. What it does depend on:

- **Names and photos**, pushed into this tool's own small mapping table by
  the portal whenever a member's profile changes, rather than this tool
  reading the portal's member records directly.
- **Requirement and standing information** (what a student owes, whether
  their standing is on hold), also pushed in the same way, purely for the
  warning rings on the wall.
- **All of the administrative screens**: mapping a badge number to a name,
  approving a photo, creating a special event, reviewing and crediting
  hours, and managing the list of paired devices. None of that lives in
  this tool itself; it all lives in the portal.
- **The final hours math.** This tool tags a visit with what kind it was;
  the portal (or whatever plays that role in a standalone build) is where
  those tags become an actual hours total a student can see.

A team building this tool completely standalone, with no separate
membership portal, would need to build a lightweight version of all four
of those directly into the kiosk app itself: a simple admin screen for
name mapping and photo approval, an events screen, and its own hours
calculation reading the same raw visit records.
