# Limitations and backlog

Honest gaps, written for a team deciding what to build differently. Nothing
here is about security; that is a separate concern this file skips
entirely.

## Functional gaps

- Duplicate logins aren't actually merged, just kept apart. Turning one off
  stops it being picked by accident, but two accounts' data still lives on
  two separate records; a genuine merge tool hasn't been built.
- Some families never finish linking a parent to a student, either because
  no parent has registered at all or because one registered but was never
  approved. This relies on a person noticing and following up by hand, with
  no automatic reminder.
- A person's name is looked up from a per-season record rather than the
  account, and most top-level labels now use one shared helper, but a few
  smaller screens and a few sibling tools still fall back to older ways of
  naming someone.
- A small number of specific requirements (registration, a safety test) are
  recognized internally by matching their exact name rather than a stable
  identity. Renaming one of these in the requirement editor can silently
  break the automatic behavior tied to it.
- Nothing automatically reverses a deadline hold when a student finishes
  their missed work late; someone has to notice and clear it by hand, and
  anything a hold implied outside the portal is a manual checklist, not an
  automatic action.
- A sign-up's training prerequisite only works once someone has linked the
  actual requirement it depends on. If that link is never made, no one can
  ever convert from interested to confirmed, which looks like a bug to a
  student rather than an unfinished setup step.
- Once outreach or mentoring hours are approved or rejected, there's no way
  to reopen and change that decision from inside the review screens; fixing
  a mistaken review means a new submission or a direct data fix.
- There's no automatic flag for a duplicate hours submission (the same
  event logged twice); a reviewer has to notice by checking a student's
  history before approving.
- Renaming a shared entry in the event registry can leave references to the
  old name stranded in another tool that stored it as plain text instead of
  a link, until someone updates them by hand.
- Reviewing applications has no saved view (filters and sorting reset on
  reload) and no bulk action; every accept or reject is one application at
  a time, and there's no way to tell whether any reviewer, not just the
  current one, has already looked at a given answer.
- Matching "already joined the team chat app" purely by email address means
  someone who joins under a different address stays stuck showing as "not
  joined" until a person fixes it by hand.
- Alumni tracking is early: no way yet for a graduate to update their own
  information, and nothing tracks what a graduate does after leaving.
- Teacher accounts are early. There is no button to turn a teacher back into
  a parent. A converted parent's open sign-in keeps its old role until they
  sign out. A teacher cannot yet answer meal polls at a regular meeting (a
  teacher present is typed in as a guest name). Teachers cannot be reminded by
  email or calendar invite about days they signed up for.
- A calendar competition is not linked to the travel event that holds its
  student roster and paperwork, so the two are entered separately.
- A competition has no cap on teachers per day and no admin confirmation before
  credit counts; only overnight nights are limited.
- The facilities request sheet guesses suggested times around competitions
  and its room rules are fixed constants, edited in code rather than on a
  settings screen.
- A student cannot yet be converted into a staff account in place; parent to
  staff and parent to teacher exist.
- The settings that decide when teacher counting starts and how a season is
  split can lose a change if two admins save at the same moment.
- When a role is added, every sibling tool's role list has to be updated by
  hand, tool by tool, which is safe (unknown roles are refused) but easy to
  forget.
- A season's date boundaries and its competition window can currently only
  be changed by someone comfortable editing the database directly; there's
  no settings screen for it yet.

## Operational constraints

- The hosted database service silently caps any single request at roughly
  a thousand rows. A read that could grow past that (a full season's
  attendance, a large roster, every submission) has to be fetched a page at
  a time on purpose, or it comes back quietly incomplete rather than with
  an error. Any team copying this pattern should build that paging in from
  the start.
- The free hosting plan has a shared, limited budget for actual server
  compute time across every tool the team runs. This discourages anything
  that polls or auto-refreshes frequently: a timer-based check should pause
  while its browser tab isn't visible and shouldn't run much faster than
  once every thirty seconds, and background jobs are kept to at most once a
  day or once a week.
- Some school networks block generic hosting-provider web addresses
  outright. Anything meant to be reachable from a school computer needs to
  live on the team's own domain name rather than a default address, wired
  up before students try to reach it from school.
- Outgoing account email (verification codes, password resets, welcome
  links) shares one daily sending budget across every kind of message the
  system sends. A very large burst, like right after a mass registration
  event, can use up a day's budget; further requests are told plainly to
  try again the next day rather than failing silently.
- A scheduled background job can't sign in like a person, so each one needs
  its own way to prove it's allowed to run and its own short history of
  past runs, since the hosting platform doesn't keep detailed logs around
  long enough to check after the fact.

- Volunteering has no "message everyone" blast by design; adding one would be
  a policy decision, not a missing feature.

## UX rough edges

- Mobile support is uneven by design: student- and parent-facing screens
  are built phone-first, while some denser staff-only screens (a progress
  grid, a review table, a pattern-analysis report) work on a phone but are
  genuinely easier to use on a laptop.
- A brand-new activity-tracking feature necessarily starts with everyone
  looking like they've "never" done the thing being tracked, since history
  from before the feature existed can't be recovered.
- A standalone meal poll only shows a small calendar marker when it happens
  to land on a day that already has a real meeting scheduled; it still
  works fine on any other day, it just has no visual marker there.
- Meeting categories on the calendar are told apart partly by color, always
  paired with a text label so color is never the only signal, but a fuller
  color-blind-friendly palette hasn't been built yet.
- A very small number of older parent accounts have no email address on
  file. For that rare case the portal can only say "ask a mentor for help"
  rather than naming the account directly, since there's nothing usable to
  show.
- A rejected item's stated reason (a photo, a review comment) is shown to
  the person word for word, so writing a good one takes care; there's no
  separate internal-only note field.
- Dismissing a reminder card is remembered per browser, not per account, so
  switching devices or clearing browser storage brings the reminder back.
- Sign-in activity counts can look misleadingly low to someone who doesn't
  know a single sign-in stays valid for several days; it's an easy number
  to misread at a glance even with a hover explanation.

## Planned but not built

- A real merge tool for duplicate logins, instead of just deactivating one.
- A personalized "you already have access" indicator on each sibling
  tool's card, instead of a plain sentence the reader has to reason about.
- A dedicated settings screen for a season's dates and its competition
  window, removing the last step that needs direct database access.
- Suggestions from the shared event registry as someone types an event name
  on the hours submission form; today it only remembers recently typed
  names.
- Automatic cleanup of old proof photos once they're no longer needed,
  while keeping the underlying approved record.
- Extending the "view as" preview beyond admins, and a dedicated review
  pass on in-app help wording, which today leans student-facing over
  parent-facing.
- Letting a graduated member update their own information, and hand-picking
  a vocabulary game term's wrong-answer choices instead of generating them
  automatically.
- Letting parents play the signed-in version of the team vocabulary game;
  today it's staff and students only, plus a public no-login demo.
- A per-student drill-down on the pattern-analysis report for training
  questions; it deliberately shows only totals and patterns today to
  protect student privacy, so it can't yet help a mentor spot one specific
  student needing follow-up.

- Pods: a check that one as-built phase does not start before the phase it
  waits on finished, quick-tap buttons on the chart for phones, starter phases
  seeded from last season's real lengths, and a robot lead who records
  robot-level milestones.
- A score board for the Driver Trainer's cycles drill.
- The application first pass relies on a hand-run offline kit, not a tool
  inside the portal.
- The readiness tab's family email names no student; whether to add the name
  is undecided.
- The Slack activity report keeps only the latest upload, with no
  week-over-week history.
- Standard Slack display names are set once and not updated when a person
  changes their name, and Slack invites are still sent by hand.
