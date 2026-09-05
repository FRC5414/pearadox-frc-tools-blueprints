# Backfilling past grants

**Who uses it:** students with write access, mentors, admins
**Part of:** Grants Tracker
**Builds on:** `ai-paste-and-extract.md`, `funders-directory.md`, `application-pipeline.md`

## Why it exists

The answer bank (`answer-bank-search.md`) is only valuable once it has years of
past answers in it, but the tool starts out empty: the old chat-based list never
recorded questions and answers at all, only outcomes. Loading in a decade of old
drafts one application at a time (create the funder, create the season, open it,
paste, save, go back, repeat) is tedious enough that it would never actually get
done. This is a dedicated one-time-use screen that keeps someone in that same loop
without ever leaving the page, so backfilling years of history is click, paste,
skim, confirm, next.

## What it does

- Provides one page that walks through creating an application shell (pick or
  create a funder, set the season, outcome, and any amount awarded) and then
  immediately offers the same paste-and-extract review dialog used everywhere else
  in the tool.
- After saving (or explicitly skipping) one entry's questions and answers, resets
  the form for the next one with the season automatically stepped back by one year
  and the same funder still selected, so working backward through one funder's
  history across many years takes no repeated picking.
- Keeps a running list, visible on the same page, of everything created in the
  current session, each with a link straight to the application it created.
- Reuses the exact same "create a funder," "create an application," and "save
  extracted questions" actions as the rest of the tool; nothing about how the data
  is stored is different once it lands.

## How it flows

1. Someone with write access opens the backfill page, picks an existing funder or
   creates a new one, sets the season, the outcome, and (if known) the amount
   awarded, and optionally a link to the old draft document.
2. Saving that shell immediately shows the same paste-and-extract dialog used on a
   normal application page.
3. Pasting that year's draft text and confirming the reviewed rows saves them to
   the newly created application.
4. The page then resets: the season field drops by one year, the same funder stays
   selected, and the "imported this session" list grows by one entry.
5. The person repeats steps 1 to 4 for as many past years and funders as they have
   drafts for, skipping the paste step for any year where no draft text is handy.
6. What happens next: every entry created here behaves exactly like any other
   application from that point on, showing up in the applications list, the
   funder's history, and the answer bank.

## Rules and edge cases

- This is explicitly a one-time, hands-on tool, not a recurring workflow: it does
  not reach into any outside document storage on its own, and it does not accept a
  batch of files at once. Each past document still needs a human to paste it in and
  review the extracted rows, at the same quality bar as any other import.
- Skipping the paste step for an entry still creates the application shell (funder,
  season, outcome, and amount if entered); only the questions and answers are left
  out, and they can be added later from that application's own page.
- Creating a brand-new funder from inside this flow follows the exact same
  write-access rule as everywhere else: any signed-in person with write access may
  create one, not just staff.
- The tool does not check for a possible duplicate beyond the normal one-per-
  funder-per-season rule; typing the same funder and year twice in one session
  creates two separate attempts to save, and the second will be rejected the same
  way any duplicate application would be.
- Because it reuses the AI-assisted extraction dialog exactly as-is, every rule and
  limit described in `ai-paste-and-extract.md` (review before saving, cost and
  length limits, what happens when the AI service is unavailable) applies here
  unchanged.

## What it needs to remember

Nothing beyond what an ordinary application and its questions already remember
(see `application-pipeline.md` and `answer-bank-search.md`). This screen has no
data of its own; it is a guided sequence through the same creation actions used
elsewhere, plus a temporary "imported this session" list that exists only in the
browser while the page is open.

## What the screen looks like

A single form that flips into the paste-and-extract dialog after each shell is
created, with a running list building up below it.

```
+--------------------------------------------------+
| Import Historical Grants                          |
+--------------------------------------------------+
| Funder: [ Example Foundation v ]  Season: [ 2024 ] |
| Outcome: [ Awarded v ]   Awarded: [ $3,000 ]       |
| Draft link (optional): [                        ]  |
|              [ Create & paste this year's draft ]  |
+--------------------------------------------------+
| Imported this session (3)                          |
| Example Foundation - 2026 - Awarded  [view]        |
| Example Foundation - 2025 - Awarded  [view]        |
| Example Foundation - 2024 - No response    [view]  |
+--------------------------------------------------+
```

## How to check it works

- [ ] Creating a shell for a funder and season, pasting sample draft text, and
      confirming the review adds that entry to the "imported this session" list
      with a working link to the new application.
- [ ] After saving one entry, the season field automatically shows one year
      earlier and the same funder is still selected, ready for the next entry.
- [ ] Clicking "skip" instead of pasting anything still creates the application
      shell (visible afterward on the applications list) with no questions on it.
- [ ] Attempting to create a shell for a funder and season that already has an
      application is rejected with a clear message, the same as anywhere else in
      the tool.
- [ ] A plain viewer (no write access) cannot open this page at all.

## Related

- `ai-paste-and-extract.md`: the extraction dialog this screen reuses.
- `answer-bank-search.md`: what every imported entry ultimately feeds.
- `funders-directory.md`, `application-pipeline.md`.
