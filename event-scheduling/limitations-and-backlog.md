# Competition Scheduler: limitations and backlog

Honest gaps and open wishes, in plain language. Nothing here is a promise of
when, only what is missing or rough today.

## Functional gaps

- **The generator's best-guess numbers have not been tuned against a real
  event yet.** The comfortable shift-length preference and the two
  free-time-warning thresholds (see
  [features/generate-a-schedule.md](features/generate-a-schedule.md)) were
  set from a read of past spreadsheets, not from running this tool at an
  actual competition. Expect them to need adjusting once real feedback
  comes in.
- **No per-person target utilization yet.** The generator aims everyone at
  the same share of their available time. Leads want a default target with
  a higher one for a few core students in key jobs. It is a small change in
  the scoring, but it needs a place to store the number, a roster field, and
  a few decisions about who may set it.
- **Day-off blocks from a sign-up drive can go stale.** A student who skipped
  a day gets a full-day block. If the day is later made longer, the block
  still ends where the day used to, so the student looks available for the
  new slots until someone re-runs the sync.
- **Match play is a time window, not a match list.** The tool cannot assign
  a specific driver to a specific match.
- **Student help text is not yet reviewed**, and the availability page has
  none.
- **One poll answer can only feed into one job.** An event that splits a
  job into two versions (two pit crews for a two-robot event, for example)
  needs a lead to hand-copy people onto the second version after importing
  role preferences from a poll, since the poll's generic answer option can
  currently only be pointed at one job at a time.
- **Mentors and other adults are never asked their role preference through
  a poll.** Only students answer the team's interest polls, so an adult's
  role list is always entered by hand, every event.
- **Nothing yet reads or writes an event's optional link to the team's
  master events list.** The connection point exists in the data, but there
  is no screen yet to actually pick which master-list entry an event
  corresponds to.
- **No one-click "start an event from a sign-up drive."** Today a lead
  creates the event by hand first (name, season, template), then goes to
  the roster page to sync from a sign-up drive. Prefilling the event's name
  and season straight from the drive would save a step.

## Operational constraints

- **Every database read is capped at a fixed page size and has to page
  through results past that.** A very large, multi-day championship-style
  event's full list of shift assignments can approach that ceiling, so any
  screen reading "every assignment for this event" needs to be built to
  fetch in pages rather than assuming one request returns everything.
- **The tool needs its own real domain name to work everywhere.** Some
  school and venue networks block the generic web addresses free hosting
  plans hand out by default, so the tool should be reachable at a proper
  subdomain of the team's own domain rather than a default hosting address,
  or students may not be able to reach it from school wifi.
- **Refresh rates are deliberately slow, not real-time.** Both the
  offline student page and the venue-screen link check for a new published
  version only occasionally rather than constantly, and pause entirely when
  not visible, to stay within a shared, limited hosting compute budget the
  team's other tools also draw from. A schedule change during an event
  reaches a phone or the venue screen with a short delay, not instantly.

## User-experience rough edges

- **The offline, no-signal experience has never been checked on a real
  phone at a real venue.** Everything about it has been tested in
  development, but the actual "open once on wifi, then survive airplane
  mode all weekend" experience has not yet been walked through end to end
  in the field.
- **The venue-screen link has never been opened on a real venue laptop.**
  The larger wall-friendly text size is a guess at what reads well from a
  few feet away; nobody has stood back from an actual screen and checked.
- **The role-preference poll import has only been tested with made-up
  data.** The matching logic and the review screen work in testing, but the
  import has not yet been run against a real poll with real answers.

## Planned, not built yet

A set of "while the event is happening" features for the offline student
page are designed but not built: proposing a shift trade with another
student, marking yourself as busy helping a team from outside your own
schedule, logging help given to visiting teams in real time, and tracking
tools loaned out and returned. All of these would need to work with no
signal and quietly catch up once a connection returns, the same pattern the
read-only schedule already uses, plus a small on-device queue for things
typed while offline so nothing is lost before it can sync. A live "who is
working right now" board for leads is planned alongside these.

## Related

- [features/README.md](features/README.md)
- [how-we-built-it.md](how-we-built-it.md)
