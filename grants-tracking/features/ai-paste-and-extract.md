# AI-assisted paste and extract

**Who uses it:** students with write access, mentors, admins
**Part of:** Grants Tracker
**Builds on:** `answer-bank-search.md`

## Why it exists

Typing questions and answers into the tool one at a time works, but a grant draft
that already exists as a finished document (a Google Doc, a copy-pasted email, a
PDF's text) is faster to load in bulk than to retype by hand. Splitting a document
into "question, limit, answer" rows with plain text-matching rules (looking for
question marks, numbered lists, and so on) is too fragile: real drafts bury
questions inside paragraphs, split answers across sections, and mix in unrelated
boilerplate. This feature hands the whole pasted document to a large language model
and asks it to return clean, structured rows, then puts a human in charge of every
row before anything is saved.

## What it does

- Offers an "Import from draft" option next to the normal add-question form on any
  application.
- Accepts a large block of pasted text (an entire application or draft document).
- Sends that text to an AI service with instructions to pull out every question, any
  stated length or format limit next to it, and the answer that was written for it,
  and to return that as a clean, structured list rather than freeform prose.
- Shows the result as an editable review list before anything is saved: every row
  can be corrected, cleared, or removed entirely.
- Only writes to the answer bank when someone explicitly confirms the reviewed
  rows; nothing from the AI response is saved automatically.
- Shows a simple elapsed-time indicator while waiting, since a long document can
  take up to a minute to process.
- Fails safely with a plain message ("add questions manually instead") if the AI
  service is not configured, is unreachable, or returns nothing usable.

## How it flows

1. From an application page, someone with write access clicks "Import from draft"
   and pastes the full text of a draft or application document into a text box.
2. Clicking "Extract questions" sends that text to the AI service and shows a
   waiting state with an elapsed-time counter.
3. When it finishes, every extracted question/limit/answer becomes one editable row
   on screen; nothing has been saved yet.
4. The reviewer edits any row that is wrong, clears a field that got misread, or
   removes a row entirely (extra boilerplate the AI mistakenly treated as a
   question, for example).
5. Clicking "Save" writes only the rows still present, appended after any existing
   questions on that application, as one bulk addition.
6. What happens next: every saved row immediately joins the shared answer bank
   (`answer-bank-search.md`) and is searchable everywhere else in the tool from that
   point on.

## Rules and edge cases

- Nothing from the AI is trusted or stored until a human confirms it. The review
  screen exists specifically so mis-read questions, garbled answers, or hallucinated
  rows never reach the shared bank silently.
- The pasted text is data being analyzed, not an instruction to the AI; a fixed set
  of instructions defines exactly what shape of answer comes back, so text pasted
  into the box cannot make the assistant do anything other than extract rows.
- This feature is entirely optional at the infrastructure level: without an AI
  service configured, the rest of the tool (manual entry, search, everything else)
  keeps working normally; only this one button is unavailable, with a message
  saying so.
- **Cost and timeout rules, not incidents (adapt these to whichever AI provider you
  use):**
  - Cap how much text one request can send, and cap how much the model is allowed
    to generate back. An unbounded document turns into an unbounded bill and an
    unbounded wait.
  - Never let the calling code automatically retry a failed AI call on the
    server. If the underlying request already finished (even if your own server
    gave up waiting on it), a "retry" is a second bill for the same document, not a
    free do-over. Let the human press the button again instead; that is a
    deliberate, visible retry rather than an invisible, doubled one.
  - Prefer a streamed response over an all-at-once one for anything that can take
    more than a few seconds, so the connection to the user does not need one long
    fixed timeout window that can be shorter than the model actually needs.
  - Whatever hosting timeout wraps the whole request needs enough headroom for a
    genuinely large document, or large documents will fail every time no matter how
    the AI call itself is tuned. Match the two numbers on purpose; do not let the
    platform's default silently be the shorter one.
  - Use a plain, fast model for this kind of mechanical extraction rather than the
    provider's most powerful (and most expensive and slowest) option; extraction
    is a formatting task, not a reasoning task.
  - Gate the endpoint the same way as any other write action (write access
    required) and rate limit it, since every call to it costs real money.
- If the extraction finds nothing at all in the pasted text, the tool says so
  plainly rather than showing an empty, confusing review screen.
- A bare gateway-level failure (the hosting platform dropping the request before
  the app's own code can respond) is shown as "try again, or split the document in
  half" rather than a raw technical error.

## What it needs to remember

Nothing extra beyond the questions and answers themselves once saved (see
`answer-bank-search.md`); this feature has no data of its own between one paste and
the next. The only setup it depends on is a working connection to an AI provider,
configured once for the whole tool.

## What the screen looks like

A two-step dialog: paste first, then review a list of proposed rows.

```
+--------------------------------------------------+
| Import from draft                                  |
| Paste the whole grant draft below. An assistant    |
| pulls out questions, answers, and word limits; you |
| review every row before anything is saved.         |
+--------------------------------------------------+
| [                                                 ] |
| [   (large paste box)                             ] |
| 4,210 / 60,000 characters      [ Extract questions ]|
+--------------------------------------------------+
```

```
+--------------------------------------------------+
| Review 6 extracted rows                            |
+--------------------------------------------------+
| Q: Describe your outreach...        [Remove row]   |
|    Limit: 500 words                                |
|    A: Our outreach program...                       |
+--------------------------------------------------+
| [ Save 6 questions ]           [ Back to paste ]   |
+--------------------------------------------------+
```

## How to check it works

- [ ] Pasting a short sample draft and extracting produces editable rows, and
      nothing appears in the application's questions until "Save" is clicked.
- [ ] Removing a row on the review screen, then saving, results in that row NOT
      being added.
- [ ] With the AI service deliberately unconfigured, the "Import from draft" option
      shows a plain "add questions manually" message instead of failing silently.
- [ ] A plain viewer (no write access) does not see the "Import from draft" option
      at all.
- [ ] Pasting text with no recognizable questions in it shows a clear "nothing
      found" message rather than an empty or broken review screen.

## Related

- `answer-bank-search.md`: where every saved row ends up.
- `import-past-grants.md`: the backfill workflow that reuses this same dialog.
- `how-we-built-it.md`: the AI provider dependency at the tool level.
