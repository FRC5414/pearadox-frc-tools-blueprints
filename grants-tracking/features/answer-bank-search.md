# Answer bank and similarity search

**Who uses it:** students, mentors, admins (everyone can search; adding, editing, or
removing a question needs write access)
**Part of:** Grants Tracker
**Builds on:** `application-detail.md`

## Why it exists

This is the headline reason the tool exists at all. Grant and sponsorship
applications ask overlapping questions year after year and across different
funders ("describe your team's community outreach," "how will you sustain the
program after funding ends"), but a chat-based list has no memory of what was
written last time, so every application started from a blank page. This feature
turns every question and answer ever entered into a searchable bank: type a new
question anywhere in the tool, and it surfaces the closest matching questions
already answered, with the answer that was actually used and where.

## What it does

- Every question and its final answer, entered on any application in any season,
  becomes one searchable entry in the bank. There is no separate "add to the bank"
  step; entering a question anywhere adds it.
- On an application, typing a new question live-searches the bank as you type and
  shows matching past answers beside the box, with a one-click "copy into answer."
- Any existing question that has no answer yet shows a "past answers" panel it can
  open on demand, searching the bank for that same question text.
- Whenever an unanswered question is the same funder's own earlier question from a
  prior season, its best past match appears automatically as a "use as starting
  draft" suggestion, no searching required.
- A standalone search page lets anyone look up a topic on its own (drafting from
  scratch, or just curious what the team has said before), with an option to
  include unanswered questions in the results.
- Every match shown includes which season and which funder the answer was
  originally written for, so it is never mistaken for the current application's own
  words.
- Adding, editing, or removing a question and its answer is a simple form; nothing
  requires the AI-assisted extraction feature to use the bank.

## How it flows

1. On an application page, someone with write access clicks "Add question," types
   the question text, and (after a brief pause) a "similar past answers" panel
   appears below the form, pulled live from every other question in the bank.
2. Clicking "copy into answer" on a match fills the answer box with that past
   answer as a starting point; it can still be edited freely before saving.
3. If the question is saved without an answer, and it happens to match the SAME
   funder's own earlier season closely, the page shows that match automatically
   next to the question, no search needed, with the same "use as starting draft"
   action.
4. Anyone can also open "Past answers" on any existing unanswered question to
   search on demand.
5. A separate search page works the same way but on its own, outside any one
   application: type a topic, get matches from across every season and funder.
6. What happens next: using a past answer as a starting draft does not "link" the
   two questions together; it copies text once, and the new answer becomes its own
   independent bank entry once saved.

## Rules and edge cases

- The bank has no separate storage: it IS every question and answer entered
  anywhere, indexed for text search. There is nothing to "publish" or "sync."
- Matching is keyword- and phrase-based (it understands word variations like
  mentor, mentoring, and mentored as related, and tolerates typos and short
  phrases), not full paraphrase understanding. A question worded completely
  differently from anything on file, with no shared words, may not be found even if
  the underlying answer would fit. A future upgrade to true meaning-based matching
  is planned; the search box and results panel would not need to change for it.
- Search results only include answered questions by default (an unanswered
  question by itself is not useful as a "past answer"); the standalone search page
  has a checkbox to include unanswered ones too, mainly to see what has been asked
  before even without an answer yet.
- The automatic "same funder, prior season" suggestion only ever looks at that ONE
  funder's own history. A similar question asked by a DIFFERENT funder only turns
  up through an active search, never automatically, so a search is still worth
  doing even when the automatic suggestion comes up empty.
- Removing a question removes its answer from the bank permanently; there is no
  undo and no separate archive of removed answers.
- Questions do not have a manual reordering control; they stay in the order they
  were added. Reordering after a bulk import is a manual delete-and-re-add if it
  matters.
- If the search feature itself is temporarily unavailable (for example, right after
  the tool is first set up and its search index has not been created yet), it
  degrades to showing no matches rather than breaking the page; questions and
  answers can still be added and edited normally.

## What it needs to remember

For each question: the application it belongs to, its position within that
application, the question text itself, an optional length or format limit noted
alongside it (like "500 words"), and the answer written for it (which can be blank
until drafted). Nothing else about a question is tracked separately; the "bank" is
simply this same data, searchable across every application at once.

## What the screen looks like

The add-question form and each existing question both carry an optional matches
panel; the standalone search page is just a search box and a result list.

```
+--------------------------------------------------+
| Add question                                       |
| [ Describe your team's community outreach...     ] |
| Limit note: [ 500 words ]                          |
| Answer:     [                                    ] |
|                                    [ Add question ] |
+--------------------------------------------------+
| Similar past answers                                |
| Season 2026 - Example Fund: "...outreach efforts..."|
|                                    [ Copy into answer]|
+--------------------------------------------------+
```

```
+--------------------------------------------------+
| Answer Bank Search                                 |
| [ community outreach, sustainability plan...      ] |
| [ ] Include questions without answers               |
+--------------------------------------------------+
| Q: Describe your outreach     2026 - Example Fund   |
|    "Our outreach program..."          [ Use ]       |
+--------------------------------------------------+
```

## How to check it works

- [ ] Adding a question whose wording closely matches an already-answered question
      shows that past answer in the live search panel before saving.
- [ ] Saving a question with no answer, on an application for a funder that
      answered a near-identical question in a past season, shows that specific
      answer automatically without any search action.
- [ ] The standalone search page returns matches from a DIFFERENT funder's
      applications, not just the current one, confirming the bank is shared
      across every funder and season.
- [ ] Searching for something nobody has ever been asked returns an empty,
      clearly-labeled "nothing found" state rather than an error.
- [ ] A plain viewer (no write access) can search and read every match, but has no
      "Add question," "Copy into answer," or "Use as starting draft" button.

## Related

- `application-detail.md`: where questions and answers live on each application.
- `ai-paste-and-extract.md`: a faster way to fill the bank from a whole document at
  once instead of typing questions in one at a time.
- `import-past-grants.md`: backfilling years of old drafts into this same bank.
- `data-model.md`.
