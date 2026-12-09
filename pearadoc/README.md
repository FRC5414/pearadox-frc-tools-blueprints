# The Pearadoc

The team's outreach and impact history in one searchable place: every outreach
event, every team helped, every robot built, going back years.

[![The Impact Library home with status chips and document cards](previews/01-impact-library.png)](previews/01-impact-library.png)

*The Impact Library home: a status chip row (All, Evergreen, Current, Needs
update, Planned, Archived) with a count on each chip, above a card list of
documents, each with a status pill and an Edit button. Mockup with invented
data; [more screens](#what-it-looks-like) below.*

## The problem it solved

FIRST's Impact Award is judged on years of documented outreach, and a team's
history lived in a spreadsheet with formulas only one student understood,
copied forward each year and a little more broken each time. Writing an awards
submission meant reconstructing "how many students did we reach in 2023" from
six tabs. Planning outreach meant not knowing what the team had done before.
When that student graduated, so did the knowledge. The Pearadoc replaced the
spreadsheet with a site the impact team keeps current, that anyone on the team
can search, and that shows its own gaps.

## Who uses it

- **Any team member**: browse and search; the awards and business teams live
  here during submission season.
- **Teachers**: can browse and search, but change nothing.
- **Editors** (impact team students): add and edit records, log assists in
  bulk, keep contacts.
- **Mentors**: everything, plus deletes, category administration, contact
  administration, and granting the editor role from the roster page.

## What it does

- **The Impact Library**: sections for outreach events, teams the team has
  assisted (with what kind of help and when), and the robot museum (every
  robot the team has built, by season, with photos and results).
- **Global search**: one search box across every section.
- **Events**: each outreach occurrence with date, category, people reached,
  student hours, and notes; category chips filter the list; each event links
  to the portal's shared event registry so "Christmas Parade" is one thing
  across the team's tools.
- **TIGER events**: a list of outreach events built from approved hour entries,
  with a middle people estimate, expandable rows, editor fixes and merges, and
  mentor approval; ready for Impact Award paperwork.
- **Editing with an edit log**: every change is recorded with who and when,
  so the history of the history is kept.
- **Needs attention**: a queue of records missing dates, counts, or
  categories, so the impact team works from a list instead of hunting.
- **Contacts**: partner organizations and the people the team works with
  there, visible to editors only.
- **Bulk assist logger**: after a competition, log "we helped these twelve
  teams with these things" in one form instead of twelve.
- **One-time import**: the old spreadsheet came in once through an importer
  that refuses to run again once anyone has edited a record on the site,
  because the site is now the truth.
- **Photo strip**: thumbnails from the media library for each event.

The `features/README.md` file lists every feature file, marked core or nice to
have.

## What it looks like

These are illustrative mockups built with invented data, not screenshots of the
live tool. [previews/](previews/) holds every image and the HTML page each one
was rendered from, which you can open in a browser.

| [![Outreach events](previews/02-outreach-events.png)](previews/02-outreach-events.png) | [![Teams assisted](previews/03-teams-assisted.png)](previews/03-teams-assisted.png) |
|---|---|
| **Outreach events.** Three scrollable category chip rows with counts, a summary line of how many events are shown and hidden, events grouped by year, and an open retrospective on one event. | **Teams assisted.** Three filter chip rows for year, program, and how each team was helped, a summary line, and a sortable table of every team, including one with zero assists. |
| [![Event detail](previews/04-event-detail.png)](previews/04-event-detail.png) | |
| **Event detail.** A single event's header and category chips, an open retrospective, a photo strip of placeholder thumbnails, and an edit log of recent changes. | |

<p align="center"><a href="previews/01-impact-library-phone.png"><img src="previews/01-impact-library-phone.png" alt="The Impact Library home on a phone" width="200"></a> <a href="previews/03-teams-assisted-phone.png"><img src="previews/03-teams-assisted-phone.png" alt="The teams-assisted table on a phone" width="200"></a><br><em>On a phone, left to right: the Impact Library with its chips wrapped onto their own rows and cards stacked full width, and the teams-assisted table scrolling sideways inside its own frame with a swipe hint.</em></p>

## A submission season in the life

In November the awards team opens the Pearadoc and searches "library." Four
events across three seasons appear, with people reached and hours. They filter
events by "demonstration" and export the counts. The needs-attention queue
shows two events from last spring missing attendance numbers; an editor asks
the mentor who was there and fills them in. Meanwhile the team gets back from
a district event and an editor logs assists for nine teams in one form. In
January the essay says "over five seasons we have assisted 140 teams," and the
number is a search, not a guess.

## Design decisions that matter

- **Impact is the grain.** Every record answers a judge's question: how many,
  how often, how long, for whom.
- **Series versus occurrence.** "Christmas Parade" is a series in the portal's
  shared registry; "Christmas Parade 2025" is an occurrence here. The registry
  moved out of this app when two other tools needed it; a list three apps read
  is infrastructure.
- **Only outreach counts here.** The registry marks which series count for
  outreach hours, and The Pearadoc shows only those, so a competition never
  shows up as an outreach event with zeros.
- **Show the gaps.** The needs-attention queue turns "the data is incomplete"
  from a complaint into a to-do list.
- **Import once, then the site is the truth.** The importer's refusal to
  overwrite hand edits is a feature.
- **Contacts are editor-only** and named in the app, never in these docs.

## How it fits with the other tools

Sign-in and roster come from the portal; a mentor gets "manage Pearadoc" in the
portal and grants the editor sub-role on this tool's roster page. Events link
to the portal's event registry (read-only), and the photo strip reads the
media library's index and thumbnails through read-only signed links. Standalone
notes:
[shared/building-one-tool-standalone.md](../shared/building-one-tool-standalone.md).

## What is in this folder

1. This file, then [START-PROMPT.md](START-PROMPT.md).
2. [roles-and-access.md](roles-and-access.md) and [data-model.md](data-model.md).
3. [features/README.md](features/README.md), then one feature at a time:
   events, teams assisted, search, editing.
4. [how-we-built-it.md](how-we-built-it.md) and
   [limitations-and-backlog.md](limitations-and-backlog.md).
5. [previews/](previews/): every mockup as an HTML page you can open in a
   browser, plus its PNG render, all invented data.

## If you only want the idea

Events, teams helped, robots, all searchable, with an edit log and a list of
what is incomplete. Import your spreadsheet once. The awards team will never
rebuild a tab again.
