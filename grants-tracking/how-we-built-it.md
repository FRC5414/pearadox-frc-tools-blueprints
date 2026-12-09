# Grants Tracker: how we built it

## The stack

- **One web application**, built with Next.js, hosted on Vercel's free tier. Pages
  are rendered on the server for the initial load, with small interactive pieces
  (forms, live search, toggles) handled in the browser.
- **One shared database** (Postgres, hosted on Supabase) that this tool shares with
  the rest of the team's tools. This tool owns its own set of tables and never
  changes tables that belong to another tool; it only ever reads a few things from
  the shared team-roster tables (see "What this tool depends on from the portal").
- **Sign-in through the team's shared browser cookie.** This tool never has its own
  login form or its own password system. When a signed-in visitor arrives, it reads
  and verifies the same signed cookie the team's central sign-in system already
  set, the same way any of the team's other tools does. If there is no valid
  cookie, the visitor is sent to the central sign-in page and returned here
  afterward. This tool can check a session is valid; it cannot create one.
- **Full-text and fuzzy search runs directly in the database**, using the
  database's own built-in text search rather than a separate search service. This
  keeps the answer bank fast and free to run at this scale, and means the search
  logic itself could later be swapped for a more advanced (meaning-based) approach
  without touching anything in the user interface.
- **The AI-assisted extraction feature calls a hosted large language model API**
  (this team used Anthropic's Claude, but the pattern applies to any provider that
  offers a similar structured-output or "return this exact shape of data" API
  call). It is used for exactly one job: reading a pasted document and returning a
  clean list of question/limit/answer rows. It never runs automatically or on a
  schedule, only when a person explicitly clicks the extraction button, and every
  result is reviewed by a human before anything is saved.
- **Every meaningful change writes a permanent history entry**, appended to a
  simple running log per application. Nothing on that log can be edited or deleted
  afterward, even by an administrator; it exists purely as a record.
- **Passwords for shared logins are encrypted before they are stored**, using a
  single secret key configured for the whole application (not per user), and are
  only ever decrypted back to plain text for the specific person clicking
  "Reveal," never returned as part of an ordinary list or detail request.
- **File attachments were deliberately planned to live outside the database**, in
  Google Drive rather than the app's own storage, to avoid competing for a small
  shared storage quota used by another one of the team's tools. (At the time of
  writing, attachment upload itself was not yet built; see
  `limitations-and-backlog.md`.)
- A small "dark mode" toggle exists for personal preference and a "log out" button
  clears the shared sign-in cookie for anyone on a shared computer; neither is
  described further here since they carry no team-specific logic worth copying.

## Decisions worth copying

- **Split the permanent relationship from the yearly attempt.** Modeling "a funder"
  and "an application to that funder this year" as two separate things, linked
  together, is what makes multi-year features (season rollover, prior-year
  comparison, cross-year search) simple instead of requiring special-case logic
  every time a new year starts.
- **Let the answer bank be a side effect, not a feature to maintain.** Every
  question and answer entered anywhere automatically becomes part of the
  searchable bank; there is no separate step to "publish" something to it. This
  means the bank is never stale and never needs manual curation to stay useful.
- **Put a human review screen between any AI output and the database.** The
  AI-assisted extraction never writes anything by itself; it only ever proposes
  rows for a person to confirm, edit, or throw away. Treat this as non-negotiable
  for any AI feature that touches shared, permanent data.
- **Default write access wide, gate destructive actions narrow.** Any signed-in
  student, mentor, or admin can view everything, and creating things (new funders,
  new applications, new answers) is opened up to a specifically granted student
  role as well as staff. Only truly destructive or organization-wide actions
  (deleting, archiving, changing consent flags, granting access to others) require
  a separate, staff-only permission. This keeps day-to-day contribution frictionless
  while still having one narrow gate for actions that would be hard to undo.
- **Treat rate limiting and spend caps on an AI feature as part of the feature, not
  an afterthought.** Bound how much text can be sent, how much can come back, how
  many times it can retry (ideally zero automatic retries), and how long a single
  request is allowed to run, before ever wiring the button up to a real account.

- **Admit by list, not by exclusion.** The sign-in gate first turned away
  parents and let every other account type in. When the team added a teacher
  account, that silently gave teachers student-level write power. The gate now
  names the account types it admits and refuses the rest, so a new type has to
  be added on purpose, and a read-only type is blocked from writing at the
  front door and again inside each action.
- **Never show an ID number or email as a person's name.** A label that fell
  back to a student ID number or an email address when no name was on file
  leaked identifiers onto every screen. The rule now: show a real name, or
  show nothing (or a neutral "no name on file" in lists).

## What this tool depends on from the portal

This tool was built as one piece of a small family of tools that all share one
central sign-in system and one shared roster. A team building this tool standalone
would need to build or substitute equivalents for:

- **Sign-in and identity.** Some system that authenticates a person once and lets
  every tool in the family verify who they are, without each tool running its own
  separate login.
- **The shared roster / people directory.** A single source of truth for who is on
  the team, used here to show names, let staff pick assignees, and build the
  reveal-access list.
- **Permission labels stored centrally.** This tool's two special permissions
  ("member" and "management") are read from each person's shared account record
  rather than kept in a separate table of this tool's own; a standalone build could
  just as easily keep its own permission table instead.
- **The "good standing" rule.** A central definition of whether a student is
  currently allowed to use the team's tools at all (for example, tied to whether
  they have completed required team paperwork or deadlines). This tool checks that
  rule and defers to it entirely rather than defining its own version of "who
  counts as an active member." A standalone build can skip this rule entirely and
  simply let every signed-in account in.
- **Demographic fields collected once, elsewhere.** The anonymous demographics page
  reads gender, race/ethnicity, and an economic-status indicator that this tool
  never collects itself; it assumes some other part of the system (typically team
  registration) already gathered that information with its own consent and privacy
  handling. A standalone build would need its own place to collect that
  information, with its own care taken around who can see the underlying,
  non-aggregated answers.
