# Competition Scheduler: how we built it

## The stack

One web app (Next.js), on a free hosting plan (Vercel), sharing one Postgres
database (Supabase) with the rest of the team's tools. Sign-in rides the
team portal's shared browser cookie rather than its own account system.
Offline reading for the student-facing page is a small installable web-app
definition plus a background script that caches pages and data, the
standard "progressive web app" pattern, needing no app-store install.

## Decisions worth copying

- **One app, two front doors.** The tool serves two different experiences
  from one codebase: a full-featured "build the schedule" experience for
  leads and mentors at one web address, and a stripped-down, offline-first
  "see my schedule" experience for everyone else at a second address. The
  same server code decides which one to draw based on which address a
  request came in on. This kept one shared database and one shared set of
  business rules while letting the two experiences be styled and sized very
  differently (the student one has to stay tiny to precache well).
- **The generator is a plain scoring function, not an external solver.**
  For every open seat, score every eligible person (excluding anyone
  already busy or unavailable) by how far below their target share they
  are, how few shifts they have overall, and whether they are already in a
  comfortable run in that seat, then place the best-scoring person. Run the
  same pass over every seat, then a final pass to patch up anyone missing
  a required scouting shift. The same input always produces the same
  output, which makes it realistic to unit test and to reason about when a
  schedule looks wrong.
- **The same rule-checking logic runs twice, once in the browser and once
  on the server.** The browser runs it instantly as a lead clicks around,
  for immediate feedback with no waiting on a network request; the server
  runs the identical logic again before actually saving anything, so a
  client cannot bypass a rule by skipping the browser check.
- **Offline reading works by baking a snapshot, not by caching live
  requests.** The moment a schedule is published, the whole event is
  flattened into one small file with only what a student needs to see
  (short names, their shifts, the agenda) and nothing a lead would consider
  private. The offline student page reads only that one file; once it is
  cached, the page never needs to ask the live database again until the
  next publish.
- **A public, no-login link for a shared machine, instead of a device
  login.** The venue-screen feature needed a shared laptop to show a
  schedule with nobody signed into it, but the page only ever shows
  information every signed-in member can already see and never writes
  anything. Rather than build a whole separate login system for shared
  devices, it is a single link holding a long random secret, checked on the
  server on every request; regenerating the link is the same as revoking
  every copy of it.
- **Measure the generator against a bound, not against a feeling.** The
  first real run looked unfair, but "unfair" was a hunch. Before changing
  anything we computed the best possible spread for that roster by handing
  out every shift one at a time to whoever was furthest below their share.
  That showed a fair schedule was reachable and the generator was far from
  it, which turned a vague complaint into a target.
- **Fix the score, then fix the result.** A forward-only greedy has a floor
  it cannot beat, because it cannot know the future. We improved the score
  (balance utilization instead of counts, fill the tightest day and job
  first, make preference rank a nudge) and then added a pass that rebalances
  the finished grid. A quota planner built up front was tried and dropped:
  it was a second allocator that did not know about the first one's
  preferences. Random noise was also tried and made things worse every time.
- **Repair passes need a janitor.** The step that rescues a student's
  scouting shift sometimes empties another seat, and for a while nothing
  offered that seat to anyone else, so it surfaced as a coverage gap with
  free people sitting there. A final backfill pass that only fills, never
  empties, closed that loop. The order of passes matters: the rebalancer
  runs last, because running the repair passes over a balanced grid just
  moved the gaps around.
- **Make "is this seat staffed right now?" a single question in a single
  place.** Sub-event jobs, match-only jobs, lunch seats, and playoff seats
  all started as special cases in separate screens. Moving them into one
  shared function that the generator, the rule checker, the grid, the export,
  and copy-an-event all call is what kept them in agreement.
- **Deleting and retyping is not the same as editing.** When agenda entries
  could only be added and deleted, a lead fixing a typo silently unlinked
  every job that followed that entry. If other things point at a record,
  give it a real edit action.
- **A refresh that can fail must not be allowed to fail loudly.** The venue
  screen refreshed itself with a method that, on a network error, made the
  browser show its offline page. The fix was to check that the server
  answers first, and to keep the last good grid up (marked out of date) when
  it does not. Anything meant to run unattended on bad wifi needs this.
- **Check the whole path when a role is added to the portal.** The tool let
  in "everyone except parents", which would have quietly admitted any new
  kind of account. An explicit allow list that fails closed is safer, and a
  read-only role is enforced in one place at the door rather than by hiding
  buttons.
- **Business-rule constants live as clearly labeled, easy-to-find numbers in
  the code**, not buried in a database table, because several of them
  (the comfortable shift length, the two free-time-warning thresholds) are
  explicitly best guesses the team expects to tune after running real
  events. Keeping them as named constants in one place makes that tuning a
  one-line change.

## What this tool depends on from the portal

- **Sign-in.** The tool trusts the team portal's own sign-in; a member
  signs into the portal once and this tool recognizes the same session
  through a shared browser cookie. Without the portal, this tool would need
  its own account system.
- **The shared list of team members.** Roster entries can link to a
  person's portal account, which is what lets a member see their own
  shifts. Without it, every roster entry would need to be free-text with no
  way to match a person to their own sign-in.
- **A shared list of permission labels.** Whether someone is a mentor or
  admin (and therefore can publish, copy events, and grant schedule-lead
  standing) comes from labels the portal keeps on every account, not from
  anything stored in this tool.
- **Team standing.** Whether a student currently has access at all follows
  the portal's record of whether they are in good standing with the team
  (see [roles-and-access.md](roles-and-access.md)); this tool does not
  track that itself.
- **The team's sign-up drives**, read (never written) to power the roster
  sync described in
  [features/sync-the-roster-from-a-sign-up-drive.md](features/sync-the-roster-from-a-sign-up-drive.md).
  Without it, every roster would be built by hand.
- **The team's interest polls**, read (never written) to power the role
  preference import described in
  [features/set-role-preferences.md](features/set-role-preferences.md).
  Without it, role preferences are entered by hand, one person at a time.
- **The team's master list of events**, optionally linked from one event to
  one entry in that list for shared reporting across the team's tools. This
  tool works completely without that link; it is a nice-to-have connection
  point, not a dependency.

A team building this tool standalone, without an existing "portal" of its
own, would need to replace all of the above with its own account and
permission system, and would simply skip the sign-up-drive and interest-poll
imports, entering rosters and role preferences by hand instead.

## Related

- [data-model.md](data-model.md)
- [roles-and-access.md](roles-and-access.md)
- [limitations-and-backlog.md](limitations-and-backlog.md)
