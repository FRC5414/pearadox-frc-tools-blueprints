# Application form builder

**Who uses it:** admins, mentors with form-editing access
**Part of:** Team Portal
**Builds on:** requirements-engine.md

## Why it exists

The team's membership application changes wording and questions most seasons, and a
hardcoded form means every tweak needs a code change. This feature is a small, reusable
form builder: staff design the questions once through a screen, publish the form, and it
becomes the live thing students fill out (see `applications-submission.md`). The same
engine also powers the standalone project proposal described in
`applications-mini-project.md`, so building it once pays for two different flows.

## What it does

- Staff add, remove, reorder, and edit questions: the prompt text, a help note, the answer
  type (short text, long text, single choice, multiple choice, a dropdown, or a required
  checkbox acknowledgment), whether it is required, and which group of students it applies
  to (everyone, first-years only, or returning members only).
- Any text question can carry a character limit that blocks submission past it, and a lower
  "getting long" nudge that just turns the counter a warning color without blocking anything.
- Each question chooses how it will be reviewed later: not reviewed at all, scored on a
  small numeric scale that counts toward an overall average, or a simple approve / needs-work
  toggle that does not count toward the average (used for a goal-setting style question that
  is either acceptable or it is not).
- The form has a draft, published, and archived state; only a published form is visible to
  students, and only one form is normally the "current" one students are sent to.
- The description, each question's help text, and each question's prompt can all use simple
  text formatting (bulleted lists, a small table), which renders the same way in the builder's
  preview as it will for a student filling it out.
- A live preview inside the builder shows exactly what a student will see, using the real
  student-facing screen rather than a separate mockup, so what staff see while editing always
  matches what gets published.
- The form defines its own pass criteria: a required average score and how many
  zero-scores are still acceptable, so the review tool (see `applications-review.md`) has a
  configurable bar rather than a hardcoded one.

## How it flows

1. A staff member with builder access opens the form and adds questions one at a time, writing each prompt and any help text, choosing its answer type, whether it is required, and which group of students should see it.
2. For a text question they can set a hard length limit and a softer "getting long" nudge, and choose how the question will later be reviewed: not at all, scored on a small scale, or judged simply acceptable or not.
3. At any point they open the live preview to see exactly what a student will see, using the same screen a student will use, so nothing is checked against a separate mockup.
4. Before publishing, they set the form's pass criteria: the average score a submission needs and how many zero scores are still allowed.
5. When the form is ready, they publish it, which is what makes it visible to students; a draft stays invisible to everyone but staff until that moment.
6. If the form changes in a small way later, staff edit it in place; if it changes in a bigger way, they build a fresh form instead, so a half finished student draft is never reinterpreted against a shape it was never written for.
7. Once published, the form becomes the live thing students open and fill out, and its pass criteria becomes the bar the review tool checks every submission against.

## Rules and edge cases

- **Answers are matched to their question by a stable identifier, never by position in the
  list.** If questions were matched by their order on the page, then reordering, adding, or
  removing a question later would silently misalign every answer already on file with the
  wrong question. Giving every question a fixed identifier that never changes once created is
  what keeps existing answers correctly aligned even as the form keeps evolving.
- **Changing an existing published form in place, versus building a whole new form, are
  different operations with different consequences.** Editing wording on a live form
  is fine; but if a season's form fundamentally changes (which questions exist at all), it is
  safer to publish a genuinely separate form pointed at the same requirement, so a
  half-finished student draft against the OLD shape never gets silently reinterpreted against
  the new one.
- **A field that pre-fills from something the student answered earlier (like the interest
  areas they picked when they first registered) should only auto-wire when its identifier and
  answer options exactly match what the earlier system expects.** If a builder-created
  question happens to share the right identifier but not the right answer choices, the
  interface should say so plainly (an amber warning, not a silent no-op) rather than pretend
  it is wired up.
- **A per-question review mode does not change how the question is asked, only how it is
  later reviewed.** A question that will not count toward the pass average can look
  identical, on the student's screen, to one that will.
- **The pass bar is form-level configuration, not a hardcoded number.** A different form (or
  a future season's revision of the same one) can set its own required average and tolerance
  for zero-scores without any code change.

## What it needs to remember

- **A form**: its title, description, an ordered list of questions (each with its own
  prompt, help text, answer type, required flag, applicability, character limits, and review
  mode), a draft/published/archived status, and its configured pass criteria.
- Each question keeps a stable identifier for its whole lifetime, independent of its
  position in the list.

## What the screen looks like

```
+----------------------------------------------------------+
| Edit form: Membership Application     [Preview] [Publish] |
+----------------------------------------------------------+
| 1. Passion prompt          [short text, 400/500] [x] req |
| 2. Effort prompt           [short text, 400/500] [x] req |
| 3. Role interest           [dropdown]            [ ]     |
| 4. Honor acknowledgment    [checkbox]            [x] req |
|                                          [+ Add question] |
+----------------------------------------------------------+
```

## How to check it works

- [ ] Add a question, set it required, and confirm an unpublished draft form is never
      visible to a student.
- [ ] Publish the form and confirm a student can now open and answer it.
- [ ] Set a character limit on a question and confirm submission is blocked past it, while
      the softer "getting long" nudge only changes color and never blocks anything.
- [ ] Confirm the builder's preview and the real student-facing form render identical
      formatting for a description that uses a bulleted list.
- [ ] Negative check: confirm a mentor without form-editing access cannot open the builder
      at all, even though they may still be able to review submitted answers.

## Related

- `applications-submission.md`: what a student sees for a published form.
- `applications-review.md`: how the review scale and pass bar are used.
- `applications-mini-project.md`: a second form built on the same engine.
- `../data-model.md`
