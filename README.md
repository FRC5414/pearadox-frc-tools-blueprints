# Pearadox FRC Tools Blueprint

Plain-language descriptions of the team management tools FRC Team 5414
(Pearadox) built for itself, written so that another team can hand these files
to an AI coding assistant and build their own version.

This repository contains documentation only. There is no code here, and the
tools it describes are not open source. The private repositories hold years of
student and parent information, and they are wired to one team's accounts,
domain, and habits. What we can share is everything needed to rebuild the
ideas: what each tool does, who uses it, the rules that took thought to get
right, what the screens look like, how we check that it works, and where we cut
corners. With a modern AI coding tool, that is enough to build a working
equivalent for your team in a few evenings per tool.

**New here? Read [START-HERE.md](START-HERE.md).** It is written for a mentor or
student who has never built software and walks through using these files with
an AI, one feature at a time.

## The tools

Seven tools, one shared sign-in, one shared database. Each one replaced a
spreadsheet, a Slack channel, or a paper process that the team had outgrown.
Every tool has its own folder here with a concept README, a paste-in starter
prompt, and one file per feature. The image under each heading is a mockup
with invented data, not a screenshot; each tool's README has more of them.

### [The Portal](portal/) (the hub)

<p align="center"><a href="portal/"><img src="portal/previews/01-student-dashboard-todo.png" alt="The portal's student home page with the requirements to-do list" width="720"></a></p>

The portal is the account system and the front door for students, parents, and
mentors. A student registers, verifies an email, and sees a to-do list of the
requirements for being a team member this season: fees, waivers, training
quizzes, a mini project, an application. Each requirement has a deadline, and
missing one puts the student on hold everywhere until a mentor clears it.
Parents get their own accounts, linked to their student after a mentor approves
the link, and handle the travel forms and payments that are a parent's job.
Mentors get an admin side: reviewing applications with a rubric, verifying fees
and waivers, running training with quizzes and self-assessments, a season
calendar, events with travel rosters and hotel rooms, event sign-ups, interest
polls, food polls, outreach-hours approval, a reports hub where every report is
gated by its own permission, and a weekly Slack digest. It reads attendance from
the kiosk and shows every student their own hours. It also keeps the team's
single list of recurring events (the "event registry") that the other tools
share. Everything else in this repo assumes the portal exists, because it is
where accounts, roles, and permissions live. See
[shared/building-one-tool-standalone.md](shared/building-one-tool-standalone.md)
if you want one tool without it.

### [Attendance Kiosk](attendance-kiosk/)

<p align="center"><a href="attendance-kiosk/"><img src="attendance-kiosk/previews/01-sign-in-wall.png" alt="The kiosk wall showing who is signed in, next to the scan column" width="720"></a></p>

A sign-in screen on a tablet or laptop at the shop door. Students scan their
badge or type their ID number when they arrive and again when they leave, a
wall of tiles shows who is in, and that is how attendance and shop hours are
counted. It runs in the cloud on paired devices,
writes straight to the shared database, and refreshes cheaply enough to live on
a free hosting plan. It has an event mode for taking attendance at off-site
events, a test mode, roster photos, and a "participation hold" banner so a
student on hold finds out at the door rather than from a mentor later. It
replaced a local database on one shop computer that synced to the cloud on a
schedule and broke whenever that computer did.

### [Parts Tracker](parts-tracking/)

<p align="center"><a href="parts-tracking/"><img src="parts-tracking/previews/01-shop-queue.png" alt="The parts queue with parts grouped into machine runs" width="720"></a></p>

A fabrication queue for the machine shop. Designers submit a part with its
drawing files; fabricators pick parts up by machine (router, mill, lathe, 3D
printer), check off each operation, and keep the status current, so anyone can
see where a part is without asking in Slack. It parses part names from the
team's CAD naming convention, shows drawings inline, runs automated spot checks
on DXF drawings for common mistakes (tap-size holes, thin walls, doubled
lines), audits the CAD documents for drawings that were never released, and
groups the queue into machine runs by material and thickness. Shared shop
computers can run the queue with nobody signed in, and a team we are helping
can request parts through a guest link with no account at all.

### [Grants Tracker](grants-tracking/)

<p align="center"><a href="grants-tracking/"><img src="grants-tracking/previews/01-dashboard.png" alt="The grants dashboard with status tiles and deadline cards" width="720"></a></p>

Every grant and sponsorship the team applies to, what stage each one is in,
and, most usefully, what the team wrote last time. The answer bank keeps past
application answers, finds similar questions from previous years, and can pull
question-and-answer pairs out of a pasted application with an AI model and a
review step. It also carries a reference tab of the organization facts every
application asks for, an anonymized team demographics summary for the
applications that ask, and a season rollover that carries funders forward. It
replaced a pinned Slack post and a shared document nobody could find.

### [Competition Scheduler](event-scheduling/)

<p align="center"><a href="event-scheduling/"><img src="event-scheduling/previews/01-schedule-grid-editor.png" alt="The schedule grid editor with a cell picker open" width="720"></a></p>

Who is in the pit, who is scouting, who is on media, and who is on drive team,
for every time slot of a competition weekend. Members enter when they are and
are not available; schedule leads set up the event's days, slots, and roles;
and the app generates a fair draft schedule from rules (a scouting minimum for
every student, one-hour shift blocks, warnings when someone is overscheduled
or barely scheduled). Leads adjust it on a grid, then publish. Every member
opens a companion page for the event, adds it to their phone's home screen, and
sees their own shifts even when the venue has no signal. It replaced a
different spreadsheet grid for every event.

### [Media Library](media-library/)

<p align="center"><a href="media-library/"><img src="media-library/previews/01-library-grid.png" alt="The media library with album tiles above a grid of photos and videos" width="720"></a></p>

The team's photos and videos, searchable by season, event, and tag, over files
that stay in Google Drive. Contributors upload after an event, a reviewer
approves, and everyone browses by facets instead of folders. Publishing an
item copies it to a public gallery that needs no sign-in; the archive itself is
never shared broadly. It has tag suggestions, upload links that collect photos
for a specific event, bulk publishing and tagging, and an upload station for a
shared lab computer. It replaced a paid photo-hosting subscription and a pile
of phones.

### [The Pearadoc](pearadoc/)

<p align="center"><a href="pearadoc/"><img src="pearadoc/previews/01-impact-library.png" alt="The Impact Library home with status chips and document cards" width="720"></a></p>

The team's outreach and impact history in one searchable place: every outreach
event, every team helped, every robot built, going back years, with an edit log
and a "needs attention" queue for incomplete records. Students writing an awards
submission or planning outreach search it instead of digging through old
spreadsheets, and it shows photos from the media library for each event. It
replaced a formula-heavy spreadsheet only one student understood.

## How the tools fit together

The portal is the account system. Every other tool is its own small web app on
its own subdomain of the team's domain, and all of them share:

- **One sign-in.** Signing in to the portal sets a secure cookie for the whole
  team domain, and each tool verifies it. A student never creates a second
  account. This single sign-on is a defining part of this setup, and it is the
  first thing you have to decide about: build the portal's account core first,
  or give each tool its own sign-in. See
  [shared/accounts-and-single-sign-on.md](shared/accounts-and-single-sign-on.md).
- **One database.** One hosted Postgres database holds every tool's data. Each
  tool owns its own tables and never changes another tool's; all of them read
  the shared roster and permissions. See
  [shared/one-shared-database.md](shared/one-shared-database.md).
- **One event registry.** The portal keeps the single list of recurring events
  and every tool that needs event names reads it.
- **One quality bar and one set of habits**, described in
  [shared/quality-bar.md](shared/quality-bar.md) and
  [shared/how-we-work-with-ai.md](shared/how-we-work-with-ai.md).

## What we run it on

Everything runs on free tiers except the domain. Tell your AI up front if you
want something different; the feature descriptions do not depend on these
choices.

| Piece | Our choice | Why |
|---|---|---|
| Web framework | Next.js (React, TypeScript) | One framework for pages and server logic; the AI tools know it well |
| Database and file storage | Supabase (hosted Postgres) free tier | One shared database for every tool, generous free limits |
| Hosting | Vercel Hobby plan | Deploys on every push; free for a nonprofit team's traffic |
| Domain | The team's own domain, one subdomain per tool | The school network blocks generic hosting domains |
| Photos and videos | Google Drive on Google Workspace for Nonprofits | Free storage at the scale a team shoots video |
| Chat | Slack (free) | Where the team already was |
| Email | A transactional email service, free tier | Verification codes and reminders |
| Tests | Vitest, with git hooks that run tests before every commit and push | The AI cannot skip the checks by forgetting |
| One AI feature | An LLM API, pay per use | Pulling questions and answers out of pasted grant applications |

Details, free-tier gotchas, and the compute budget that can pause every site at
once: [shared/hosting-and-costs.md](shared/hosting-and-costs.md).

## Honest limitations

- **One maintainer, one team.** Everything here is built for a single team's
  accounts and season. There is no multi-team mode, and the code is not written
  to be configured for another team, which is why this repo shares descriptions
  rather than code.
- **Young software.** Most tools are weeks to months old at the time of
  writing. Each tool's `limitations-and-backlog.md` lists what is rough, what is
  planned, and what we decided not to build.
- **Free-tier ceilings.** The hosting plan has a monthly compute budget shared
  by every tool, and running out pauses all of them. The database API returns at
  most 1000 rows per query and silently drops the rest unless you page through
  results. We hit both. The shared docs explain the rules we now follow.
- **Shared database, shared blast radius.** One database for every tool makes
  single sign-on easy and makes a careless change dangerous. Ownership rules
  enforced by tests are our mitigation, not a guarantee.
- **No continuous integration server.** Tests and builds run in git hooks on
  the maintainer's machine. That is cheap and has worked, and it depends on
  one person's discipline.
- **Mobile first, but unevenly.** Student and parent pages are built for a
  phone; some admin pages are usable on a phone rather than pleasant.
- **No accessibility audit, English only.**
- **Attendance history migration is unfinished.** The kiosk rewrite is live
  for new records; older records still live in the legacy system's copy.

## How we built it with AI

One mentor and AI coding agents built all of this over one summer and fall. The
practices that made the output trustworthy, and the ones that cost us, are in
[shared/how-we-work-with-ai.md](shared/how-we-work-with-ai.md): a context file
in every repo, "never" rules written where the AI reads them every session,
expensive models for design and cheaper ones for building to a spec, small
feature-sized docs so an agent never has to explore the whole codebase, tests
and git hooks as the guardrails, and probing the school network before building
anything that would run on it.

## Using this repo

- Start with [START-HERE.md](START-HERE.md).
- Every tool folder has the same shape: `README.md` (the concept),
  `START-PROMPT.md` (paste this into your AI), `features/` (one file per
  feature), `data-model.md`, `roles-and-access.md`, `how-we-built-it.md`,
  `limitations-and-backlog.md`, and `previews/` (mockups with invented data,
  not screenshots; each README opens with one and carries a gallery of the
  rest).
- You do not have to build any of it the way we did. The concept READMEs are
  written so that a team can take just the idea and let their AI design the
  rest.
- The `templates/` folder holds the file shapes we used, if you want to
  document your own tools the same way.

## License and attribution

Documentation in this repository is licensed under
[Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0). Use it,
adapt it, build from it; credit FRC Team 5414 Pearadox. Corrections and
questions are welcome as GitHub issues.
