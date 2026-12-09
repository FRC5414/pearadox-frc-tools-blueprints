# Grants Tracker

Every grant and sponsorship the team applies to, what stage each is in, and,
most usefully, what the team wrote last time.

[![The season dashboard with status tiles and deadline cards](previews/01-dashboard.png)](previews/01-dashboard.png)

*The season dashboard: status tiles for active, submitted, awarded, and
dollars awarded, plus card lists for upcoming deadlines, opens soon, in
progress, and the viewer's own assignments. Mockup with invented data;
[more screens](#what-it-looks-like) below.*

## The problem it solved

Grant status lived in a pinned Slack post that one student updated, and past
applications lived in a shared folder of documents with names like "Final
FINAL v3." Every fall the business team rewrote the same answers to the same
questions ("Describe your team's impact on your community in 500 words")
because nobody could find last year's, and nobody knew whether the application
to a given sponsor had been submitted, was waiting, or had been declined. The
tracker replaced the post and the folder with a pipeline and an answer bank.

## Who uses it

- **Business team students**: add funders and applications, move them through
  stages, write and reuse answers.
- **Any team member**: read everything (it is how students learn where the
  money comes from).
- **Teachers**: can read everything a student can, and change nothing.
- **Mentors**: everything, plus deleting, archiving funders, editing the
  reference facts, and granting the member role from the roster page.

## What it does

- **Funders**: every organization the team has ever applied to, with contact
  notes, typical timing, and history across seasons.
- **Applications pipeline**: one record per funder per season with a stage
  (researching, drafting, submitted, awarded, declined, and so on), amounts
  asked and received, due dates, and a change history. A dashboard shows the
  season at a glance.
- **Season rollover**: at the start of a season, carry last year's funders
  forward as this year's to-do list.
- **The answer bank**: every question a grant asked and the answer the team
  gave, tagged by funder and season. Writing a new application, students
  search it and see similar past questions with the answers side by side.
- **Pull answers from a pasted application**: paste a finished application
  and an AI model splits it into question-and-answer pairs for a review screen
  where a student accepts, edits, or discards each before it enters the bank.
- **Prior-year panel**: on an application's page, last year's answers to the
  same funder appear automatically.
- **Historical import**: a loop for typing in years of past applications once.
- **Reference tab**: the facts every application asks for (nonprofit status,
  addresses, officer names, budget figures) in one place, plus shared
  submission-site logins stored encrypted and revealed one at a time to
  people who have been given access.
- **Demographics summary**: anonymized counts from the portal's roster
  (grade levels, categories funders ask about) for the applications that
  require them, with no individual data.

The `features/README.md` file lists every feature file, marked core or nice to
have.

## What it looks like

These are illustrative mockups built with invented data, not screenshots of the
live tool. [previews/](previews/) holds every image and the HTML page each one
was rendered from, which you can open in a browser.

| [![Applications list](previews/02-application-list.png)](previews/02-application-list.png) | [![Application detail](previews/03-application-detail.png)](previews/03-application-detail.png) |
|---|---|
| **Applications list.** A season picker, free-text search, a mine toggle, and status filter chips above a card grid. | **Application detail.** One application's summary, the questions and answers panel with matched past answers, and prior-season and timeline sections. |
| [![Bank search](previews/04-bank-search.png)](previews/04-bank-search.png) | |
| **Bank search.** A single search box over every answered question across all funders and seasons. | |

<p align="center"><a href="previews/01-dashboard-phone.png"><img src="previews/01-dashboard-phone.png" alt="Season dashboard on a phone" width="200"></a> <a href="previews/02-application-list-phone.png"><img src="previews/02-application-list-phone.png" alt="Applications list on a phone" width="200"></a> <a href="previews/04-bank-search-phone.png"><img src="previews/04-bank-search-phone.png" alt="Bank search on a phone" width="200"></a><br><em>On a phone, left to right: the season dashboard, the applications list, and bank search.</em></p>

## An application in the life

In September a student opens the dashboard and sees twelve funders carried
over from last year, all at "not started." They open one, and the prior-year
panel shows last year's six answers. The new application has five of the same
questions and one new one; they copy, update the numbers from the reference
tab, and search the bank for "community impact" to draft the new one from three
past answers. They move the stage to "submitted." In December a mentor marks it
"awarded" with the amount. In January the student pastes the final submitted
application, the AI splits it into pairs, they review and accept, and next
year's student starts with seven answers instead of six.

## Design decisions that matter

- **An application is a funder plus a season.** Funders persist; applications
  are the per-year record. Rollover creates applications, never funders.
- **The bank is the product.** Stages are useful; not rewriting the same 500
  words is what got students to use it.
- **AI extraction is assisted, never automatic.** The model proposes pairs; a
  human accepts each one. The call streams, has a hard time ceiling, and does
  not retry on its own, because a timed-out call that is billed and returns
  nothing is the failure mode to design against.
- **Search by meaning and by words.** Similar questions are found with the
  database's text search and fuzzy matching, which is enough at a team's
  scale; no separate search service.
- **Shared logins are a vault, not a document.** Encrypted at rest, revealed
  one at a time to a signed-in person who has been granted access, and rate
  limited. (Recording each reveal is on the wish list.)
- **Demographics are counts, never rows.** The page shows totals derived from
  the portal's records and nothing that could identify a student.

## How it fits with the other tools

Sign-in and roster come from the portal; a mentor gets the "manage grants"
permission in the portal and grants the member sub-role on this tool's roster
page. The demographics summary reads the portal's roster records. It calls one
outside service: an LLM API for extraction. Standalone notes:
[shared/building-one-tool-standalone.md](../shared/building-one-tool-standalone.md).

## What is in this folder

1. This file, then [START-PROMPT.md](START-PROMPT.md).
2. [roles-and-access.md](roles-and-access.md) and [data-model.md](data-model.md).
3. [features/README.md](features/README.md), then one feature at a time:
   funders, applications, the bank.
4. [how-we-built-it.md](how-we-built-it.md) and
   [limitations-and-backlog.md](limitations-and-backlog.md).
5. [previews/](previews/): every mockup as an HTML page you can open in a
   browser, plus its PNG render, all invented data.

## If you only want the idea

Funders, one application per funder per season with a stage, and a searchable
bank of every question and answer ever submitted. That is a weekend of work
and it pays for itself the first application season.
