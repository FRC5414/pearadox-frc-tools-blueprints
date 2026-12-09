# Parts Tracker

A fabrication queue for the machine shop: designers submit parts with their
drawings, fabricators run them through each machine and operation, and anyone
can see where a part is without asking.

[![The fabrication queue with one machine tab selected and parts grouped into runs](previews/01-shop-queue.png)](previews/01-shop-queue.png)

*The fabrication queue: one machine tab selected, parts grouped into runs that
share material, thickness, and tool, and each part's routing shown as a strip
of steps. Mockup with invented data; [more screens](#what-it-looks-like) below.*

## The problem it solved

Parts requests lived in a Slack channel. A designer posted a drawing and a
message; a fabricator replied when they picked it up, or did not; the thread
scrolled away; a week later someone asked "did anyone cut the gearbox
plate?" and three people said "I thought you did." There was no list of what
was waiting for the router versus the mill, no record of which operations
were done, and no way to tell a designer their drawing had a hole too small to
tap. The tracker replaced the channel with a queue.

## Who uses it

- **Designers** (students on design): submit parts with drawing files, watch
  their status, fix and resubmit.
- **Fabricators** (students on fabrication): pick parts up by machine, start
  and finish each operation, flag problems.
- **Design leads** (students): manage the subsystem and robot-build lists,
  link design documents, and run the CAD audit, nothing else.
- **Teachers**: can look at everything a student can see but change nothing.
- **Any team member**: view the queue and submit a part.
- **Mentors**: everything, including deleting parts, overriding status,
  setting up shared shop computers, and granting the
  designer and fabricator roles from the roster page.
- **Teams we help**: a guest link lets a team with no accounts request parts
  and follow their status.

## What it does

- **Submit a part**: paste the part's name from CAD and the form fills itself
  (subsystem, material, thickness, quantity) from the team's naming
  convention; upload a DXF or PDF drawing and see it rendered inline before
  submitting; sheet-metal and 3D-print variants; stock material validated
  against what the shop actually has.
- **The queue by machine**: tabs per machine (router, mill, lathe, 3D
  printer, and so on), a compact table or cards, each part's routing shown as
  a strip of steps with start and finish buttons, and parts grouped into
  "runs" that share material, thickness, and tool so a fabricator can cut
  them together.
- **Operations and derived status**: each part has a routing of operations
  (cut, deburr, tap, powder coat, and so on); the part's status is derived
  from which are done, never set by hand, with cancel and mentor override as
  the exceptions.
- **Drawing checks**: automated spot checks on DXF files for the mistakes
  the shop sees most (tap-size holes highlighted, walls too thin, doubled or
  zero-length lines, holes too close to an edge), run on upload and on
  demand.
- **CAD audit**: a report of which parts in the CAD documents have drawings
  released and which do not.
- **Subsystems and robot builds**: parts belong to a subsystem and a build
  (competition robot, practice robot, field element).
- **Part page**: files, viewer, routing, timeline of every change, and
  actions by role.
- **Shared shop computers**: the shop PC runs the queue and the design lab
  laptops submit parts with nobody signed in, each machine limited to its job.
- **Guest links**: a mentor mints a link for a team the shop is helping; that
  team requests parts and follows them with no account.

The `features/README.md` file lists every feature file, marked core or nice to
have.

## What it looks like

These are illustrative mockups built with invented data, not screenshots of the
live tool. [previews/](previews/) holds every image and the HTML page each one
was rendered from, which you can open in a browser.

| [![Submit a part](previews/02-submit-a-part.png)](previews/02-submit-a-part.png) | [![A part's page](previews/03-part-detail.png)](previews/03-part-detail.png) |
|---|---|
| **Submit a part.** The sheet-metal versus 3D-print toggle, a DXF picker with the drawing rendered inline (tap-size holes ringed in amber), the tooling readout, and the paste-to-parse box. | **A part's page.** Identifying details, file actions, the tooling card, the full routing with per-step controls, the cancel, override, and delete row, and the start of its timeline. |
| [![The roster page](previews/04-roster.png)](previews/04-roster.png) | |
| **Roster.** Staff grant the Designer and Fabricator sub-roles to students, with a standing filter and search. | |

<p align="center"><a href="previews/05-shop-queue-phone.png"><img src="previews/05-shop-queue-phone.png" alt="The fabrication queue on a phone" width="200"></a><br><em>On a phone, the queue becomes cards instead of a table.</em></p>

## A part in the life

A designer finishes a plate in CAD, exports the DXF, and opens the tracker.
They paste the part name; the form fills in subsystem and material. They
upload the DXF; the viewer renders it with two holes ringed in amber: tap-size,
check them. They submit. The part appears in the router tab, grouped with two
other quarter-inch aluminum parts. A fabricator loads the sheet, taps "start"
on all three, cuts, taps "finish," and moves them to deburr. The next day the
designer sees "powder coat" as the last open step and knows the plate is a
day away. A mentor never had to ask anyone anything.

## Design decisions that matter

- **Status is derived from operations.** Nobody sets "in progress" by hand;
  finishing a step moves the part. Overrides exist for mentors and are logged.
- **Parse the name, do not add fields.** The team already encodes subsystem,
  material, and thickness in CAD part names; the form reads the convention
  instead of making designers type it twice. Two-digit years and the
  convention's quirks are handled in one place.
- **Show the drawing before you accept it.** Inline viewers and the DXF
  checks on file pick catch mistakes before a fabricator loads stock.
- **Thresholds are labelled.** Some check thresholds (minimum wall thickness)
  are guesses awaiting shop numbers, and the docs say so.
- **Runs are a view, not a record.** Grouping by material, thickness, and tool
  is computed on the fly, so nothing needs maintaining.
- **Shared machines follow the shared-computers pattern.** The shop PC can
  move parts but cannot submit or delete; the team laptop can submit with a
  required submitter name but cannot touch the queue. See
  [shared/shared-computers-pattern.md](../shared/shared-computers-pattern.md).
- **Guests are a capability, not accounts.** A guest link scopes what an
  outside team can see to their own parts and expires.

## How it fits with the other tools

Sign-in and roster come from the portal; a mentor gets the "manage parts"
permission in the portal and the fabricator and designer sub-roles are granted
on this tool's roster page. Files live in this tool's own storage bucket.
Optional integration with the CAD vendor's API powers the drawings audit.
Standalone notes:
[shared/building-one-tool-standalone.md](../shared/building-one-tool-standalone.md).

## What is in this folder

1. This file, then [START-PROMPT.md](START-PROMPT.md).
2. [roles-and-access.md](roles-and-access.md) and [data-model.md](data-model.md).
3. [features/README.md](features/README.md), then one feature at a time:
   submit, queue, operations first.
4. [how-we-built-it.md](how-we-built-it.md) and
   [limitations-and-backlog.md](limitations-and-backlog.md).
5. [previews/](previews/): every mockup as an HTML page you can open in a
   browser, plus its PNG render, all invented data.

## If you only want the idea

A queue per machine, a routing of operations per part, status derived from
what is done, and the drawing visible on the part. Build that and the shop
stops asking. Everything else here (name parsing, DXF checks, shared
computers, guest links) is what a season of use asked for.
