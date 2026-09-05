# Application detail page

**Who uses it:** students, mentors, admins (everyone can view; editing needs write
access; deleting needs management access)
**Part of:** Grants Tracker
**Builds on:** `application-pipeline.md`, `funders-directory.md`

## Why it exists

One application touches a lot of loosely related facts: dates, dollar amounts,
links, who is working it, and a running story of what changed and why. Cramming all
of that into a list row does not scale, and a spreadsheet has no memory of who
changed what or when. This page is the single place all of that lives, plus two
things a spreadsheet genuinely cannot do: showing this same funder's earlier
attempts side by side, and keeping a permanent, human-readable log of everything
that happened to this one application.

## What it does

- Shows every field for one application: stage, dates, requested and awarded
  amounts, links, notes, and assignees, with an Edit form for anyone with write
  access.
- Lets write-access users move the application to a different funder entirely, for
  the rare case where it was started under the wrong one; its questions and answers
  move with it.
- Lets write-access users change which season (year) an application is filed under,
  for the same kind of correction.
- Shows every prior season this same funder was applied to, with its outcome and
  amount, linked so you can jump straight to last year's version.
- Shows a running timeline of everything that happened to this application: created,
  stage changes (old stage to new stage), submitted, awarded, and any edit, each
  with who did it and when.
- Hosts the question-and-answer section for this application (see
  `answer-bank-search.md` and `ai-paste-and-extract.md`).
- Lets management-access users delete the application entirely, with a warning that
  its history goes with it.

## How it flows

1. Clicking an application anywhere in the tool opens this page.
2. A summary section shows dates, amounts, links, notes, and assignees; write-access
   users click Edit to change any of them, including the funder and the season.
3. Below that, a "prior seasons at this funder" section lists every earlier season's
   application for the same funder, so you can see what was asked and awarded before
   without leaving the page.
4. The question-and-answer section sits below that (see the answer bank feature).
5. At the bottom, a timeline lists every event on this application, oldest at the
   bottom, newest at the top, each with who made the change and when.
6. What happens next: any edit here immediately affects the applications list,
   dashboard totals, and (for a funder change) the answer bank's records of which
   funder and season each question came from.

## Rules and edge cases

- Changing an application's funder was added specifically because there was
  otherwise no way to fix an application started under the wrong funder once it had
  questions and answers attached; recreating it from scratch would have meant
  retyping or losing that work. The fix threads through the same edit path as every
  other field, so it carries the same write-access gate and the same audit trail.
- If the target funder already has an application in that season, the move is
  rejected rather than silently merging two applications together; the message
  tells the user the collision exists so they can resolve it by hand.
- The prior-season list only ever shows OTHER seasons for the SAME funder; a
  different funder's history, however similar, does not appear here (that
  cross-funder case is what the answer bank's search covers instead).
- Deleting an application is permanent and takes its entire timeline and its
  questions and answers with it; the confirmation message says so.
- The timeline is append-only: nothing on it can be edited or removed after the
  fact, even by someone with management access. It is a record of what happened,
  not an editable field.
- A student with write access sees the exact same Edit form as staff; only delete
  is held back for management access.

## What it needs to remember

Everything the application-pipeline feature already remembers about this one
application (stage, dates, amounts, links, notes, assignees), plus, for this page
specifically: the ordered list of history entries (what happened, any old-to-new
stage or funder change, who did it, and when), and which of the funder's other
seasons to show for comparison.

## What the screen looks like

One page, top to bottom: summary, prior seasons, questions and answers, timeline.

```
+--------------------------------------------------+
| Example Foundation                    [Submitted] |
| Season 2027 - funder page                          |
+--------------------------------------------------+
| Opens: Sep 1        Due: Nov 1                     |
| Requested: $5,000    Awarded: not set              |
| Assignees: A. Lovelace, G. Hopper                  |
| [ Draft ] [ Application ] [ Funder site ]  [Edit]  |
+--------------------------------------------------+
| Prior seasons at Example Foundation                |
| Season 2026    $3,000 awarded          [Awarded]   |
+--------------------------------------------------+
| Questions & answers                 [+][Import]    |
| ...                                                |
+--------------------------------------------------+
| Timeline                                           |
| Submitted            A. Lovelace - Nov 1            |
| Edited (funder: Old to New)  G. Hopper - Oct 20     |
| Created              A. Lovelace - Sep 3            |
+--------------------------------------------------+
```

## How to check it works

- [ ] Editing any field and saving immediately shows the new values and adds a
      timeline entry.
- [ ] Changing the funder on an application moves its existing questions and
      answers along with it, and the timeline records the old and new funder names.
- [ ] Trying to move an application to a funder that already has one in the same
      season is rejected with a clear message instead of silently overwriting one.
- [ ] A plain viewer (no write access) can read the whole page, including the
      timeline and the prior-season comparison, but sees no Edit or Delete button.
- [ ] Once a second season exists for the same funder, the prior-season comparison
      section shows it; on the very first season for a funder, it says so instead
      of appearing empty.

## Related

- `application-pipeline.md`: the list and season-rollover half of this data.
- `answer-bank-search.md`: the question-and-answer section on this page.
- `funders-directory.md`, `data-model.md`, `roles-and-access.md`.
