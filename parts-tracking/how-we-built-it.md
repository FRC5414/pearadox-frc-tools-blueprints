# Parts Tracker: how we built it

## The stack

- One web app (Next.js), on a free hosting plan (Vercel), served from the
  team's own subdomain rather than the hosting platform's default one. Some
  school networks block that default domain outright, so a real domain name
  is not optional.
- One shared Postgres database (hosted by Supabase), shared with the rest of
  the team's tools. This tool's data lives in its own set of tables; it
  reads the shared roster and account tables but never writes to them,
  except for the one narrow exception described below. See
  `../shared/one-shared-database.md` for the rules that make sharing one
  database across several tools safe.
- Sign-in through the team's own portal: a signed browser cookie, set for
  the whole team domain, that this tool only verifies. It never mints or
  deletes that cookie itself, except that it does clear it when someone
  signs out from here, since students share machines and need a way to sign
  out of every tool at once from wherever they happen to be. See
  `../shared/accounts-and-single-sign-on.md`.
- A private file storage bucket for drawing uploads, capped small per file.
  The much larger 3D-model files are never uploaded at all, only linked to
  an outside drive or the CAD software, which is what keeps the shared
  storage budget affordable on a free tier.
- Drawing file checking is a hand-written geometry parser and rule engine,
  not a call to any CAD software; it reads the flat drawing format directly.
- The CAD cross-check audit talks to the team's design software through a
  read-only key with a small request budget, so it is staff-triggered by a
  button press and cached, never run on a timer.

## Decisions worth copying

- **A part's status is computed, never typed in.** Instead of one manual
  status field a person updates by hand (which is exactly where the old
  workflow lost track of things), the status is always derived from the
  part's own list of shop steps, with an optional staff override layered on
  top for the rare case reality needs to say something the steps cannot
  capture. Compute status from underlying state whenever the underlying
  state already exists; do not duplicate it into a second field a person
  has to remember to update.
- **A submission form that reads a naming convention the team already has,
  rather than inventing its own identifiers.** If a design tool the team
  already uses to make the physical files can also generate the record's
  identity, parsing that identity out of a pasted name or a picked file's
  name saves nearly every field of manual entry. This only works because the
  naming convention already existed for other reasons; a team without one
  should not invent a convention just to enable this trick.
- **Advisory checks, never blocking ones, for anything judgment-based.** The
  drawing checks and the CAD audit both report problems without ever
  stopping a person from proceeding anyway. A shop is a place where the
  person standing at the machine has context the software cannot have, and
  a tool that hard-blocks on an automated guess trains people to work
  around it rather than trust it.
- **Small, editable content files for facts that change without a code
  change.** The team's stock material list, the shop's known tool and hole
  sizes, and the printing-guidance text all live as small, clearly labeled
  data files a non-programmer mentor can edit, separate from the logic that
  uses them. This keeps "the shop just started stocking a new material" or
  "we bought a new drill bit" from ever requiring a developer.
- **Every shared-machine and outside-visitor identity records both WHO it
  is attributed to and WHICH channel it came through**, rather than
  collapsing the two into one field. A part's history can then say "by Ada
  L. via Design lab 3" instead of losing one fact to keep the other. See
  `features/shared-computer-sessions.md` and `features/guest-links.md`.
- **An outside visitor gets a link with no cookie and no account, when a
  cookie and account would add nothing.** The guest feature has no session
  because the link itself, checked on every request, already IS the
  credential; adding a second one to manage (a cookie, a login) would only
  be more to revoke and more to get out of sync. Reach for the simplest
  credential that is genuinely revocable, not the one a login-shaped
  feature usually gets by default.
- **A shared-use free hosting plan is a real constraint, shared across every
  tool the team runs, not just this one.** Background compute (auto-
  refreshing pages, frequent polling) draws from one small monthly budget
  for the whole set of tools; this tool avoids fast polling loops and pauses
  any auto-refresh while its tab is not visible.

## Lessons

- **Gate on a list of roles you admit, not a list you refuse.** The first
  version of the sign-in gate turned away parents and let everyone else in.
  When the team added a teacher account type, that quietly meant teachers
  could do everything a student could, including submitting parts. The fix
  was to flip the gate: the tool names the account types it admits, and any
  type it does not know is refused until someone adds it on purpose.
- **A viewer role needs several lines of defense, not one.** Making teachers
  read only worked best as three layers: refuse every data-changing request
  at the front door, refuse again inside each action, and make the
  permission checks themselves answer "no" for that role. Any one layer can
  be forgotten when a feature is added later; three rarely are.
- **Split a page's keys off from the whole staff key ring.** Students who
  lead the design area wanted to maintain subsystems and run the audit, but
  not delete parts or hand out roles. A narrow sub-role that opens exactly
  one page was cheaper and safer than loosening any existing power.
- **Spending a shared allowance deserves a speed bump, not a wall.** Once
  more people could run the CAD audit, a hard block on repeat runs would
  have stopped legitimate reruns after a fix. A visible note plus a confirm
  pop-up keeps the allowance from being burned by accident without taking
  the choice away.

## What this tool depends on from the portal

A rebuilder who wants only this one tool, with no sibling apps, needs to
replace all of the following:

- **Sign-in and session recognition.** This tool never has its own login
  form for a personal account; it trusts a cookie set by a separate central
  sign-in system. A standalone build needs its own login, or its own
  adoption of the vendor database's built-in sign-in.
- **The shared roster and directory.** Every picker (designers, receivers,
  the shared-computer submitter picker, the roster page itself) reads a
  list of team members maintained elsewhere. A standalone build needs its
  own member list.
- **The shared permission list.** Whether someone counts as "staff" for the
  purposes of this tool is read from a permission list a separate system
  owns. A standalone build needs its own notion of staff.
- **Membership standing.** Whether a student is currently blocked for
  missing a deadline is read from a separate season-tracking system. A
  standalone build can skip this check entirely if it has no such concept
  of standing, or build its own simpler one.
- **Nothing about the shared event registry.** Unlike some sibling tools,
  this one does not read or depend on a shared calendar of team events, so
  there is nothing to replace there.

See `../shared/accounts-and-single-sign-on.md` and
`../shared/one-shared-database.md` for how those shared pieces work in this
team's own setup, and `../shared/README.md` for the standalone path if this
is the only tool being built.

## Related

- [data-model.md](data-model.md)
- [roles-and-access.md](roles-and-access.md)
- [limitations-and-backlog.md](limitations-and-backlog.md)
