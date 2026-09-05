# Grants Tracker: limitations and backlog

Honest gaps in the tool as it stands, and features that were planned but not yet
built. Nothing here is a criticism of the design, just an accurate account of where
the edges are.

## Functional gaps

- **No way to log money that did not come through a formal application.**
  Sponsorship checks that arrive through a personal connection, or an in-kind gift
  from a company the team already knows, have no honest home in the tool today.
  Every dollar amount lives on an "application," so recording a connection-based
  gift means either faking an application record or leaving it out of the totals
  entirely. A proper fix needs a separate kind of money record; it has not been
  built yet.
- **No file attachments.** Grant applications often need supporting documents
  (photos, budgets, letters, tax filings), but there is currently nowhere in the
  tool to upload or attach one. The plan is to store these in Google Drive rather
  than the tool's own storage, with one-click viewing and, eventually, a one-click
  import of a whole draft document's text straight from that same drive link. None
  of that exists yet; drafts and applications are linked to by URL only.
- **No public-facing page.** Every page in this tool requires signing in. A future
  unauthenticated landing page showing an aggregate "how the team is funded" story
  (counts only, names shown only for funders who have consented) was planned but
  never built.
- **No expense tracking.** The tool tracks money coming in (requested and awarded
  amounts) but has no way to record money going out, so there is no "fundraising
  versus spending" view for a season yet.
- **No automated reminder digest.** Upcoming deadlines only show up when someone
  opens the dashboard; there is no weekly summary or "due soon" notification sent
  anywhere on its own.
- **Search only matches shared words and phrasing, not full paraphrases.** A
  question worded completely differently from anything on file, with no shared
  vocabulary, may not surface a genuinely relevant past answer. A meaning-based
  search upgrade is planned as a later improvement, triggered by the first time
  this limitation is actually noticed in practice rather than on a fixed schedule.
- **No way to reorder questions on an application.** They stay in whatever order
  they were entered or extracted; fixing a wrong order today means deleting and
  re-adding.
- **No undo for a deleted question or a deleted application.** Both are permanent;
  a deleted application takes its full history and every question and answer with
  it.
- **Moving an application to the correct funder is not automatic when that funder
  already has an application for the same season.** The tool blocks the move and
  explains why, but there is no built-in "merge the two" action; resolving that
  case today takes a manual workaround outside the tool.
- **A funder can only have one application per season by design.** This is
  intentional for the normal case, but it means a funder that gives twice in one
  year (through two separate gifts, for instance) cannot have both logged as
  separate application records; see the "money without an application" gap above.
- **No record of who revealed a shared login's password, or when.** The access
  list controls who is allowed to reveal a password, but nothing logs each
  individual reveal afterward. A team that needs that history should add a small
  audit record alongside the reveal action.
- **No dedicated help affordance on student-facing pages yet.** Students get
  little to no training before using this tool; a lightweight in-app help button
  explaining each page in plain language was planned but not built for every page.

## Operational constraints

- **Free-tier hosting limits.** The web application and the shared database both
  run on free service tiers, which cap things like total compute time and total
  storage. This is comfortably sufficient at the scale of one FRC team's grant
  activity, but is worth knowing about before assuming unlimited headroom.
- **The underlying database technology silently caps any single read at 1,000
  rows.** A read that could grow past that (for example, listing every season that
  has ever existed) has to explicitly page through the results in batches rather
  than trusting a single request to return everything; skipping that step would
  cause older data to silently and invisibly disappear from a list once the count
  passed the cap.
- **A school or venue network firewall can block the hosting platform's default
  domain.** This tool is served from the team's own web address for that reason,
  rather than the hosting platform's default one, so it is reachable from networks
  that block the platform's shared domain outright.
- **Nobody has done a full walkthrough on an actual phone screen for every page.**
  The design targets small screens throughout, but a dedicated pass clicking
  through every feature on a real phone, rather than a desktop browser resized
  down, had not been completed as of this writing.

## UX rough edges

- The "past answers" panel on an unanswered question has to be opened by hand; it
  is not shown automatically the way the same-funder, prior-season suggestion is.
- The season rollover screen shows a plain checklist with no preview of exactly
  what dates or amounts the new applications will start with beyond "one year
  later, editable afterward."
- A funder cannot be deleted while it has any application on file, which is by
  design (see the funders directory feature), but the message explaining why could
  be clearer about what to do instead (archive it) for a first-time user.
