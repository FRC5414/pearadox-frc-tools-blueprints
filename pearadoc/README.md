# The Pearadoc

The team's outreach and impact history in one searchable place: every outreach
event, every team helped, every robot built, going back years.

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
5. [previews/](previews/): mockups with invented data.

## If you only want the idea

Events, teams helped, robots, all searchable, with an edit log and a list of
what is incomplete. Import your spreadsheet once. The awards team will never
rebuild a tab again.
