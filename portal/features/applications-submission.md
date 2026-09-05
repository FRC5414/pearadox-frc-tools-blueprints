# Student application: filling it out

**Who uses it:** students
**Part of:** Team Portal
**Builds on:** applications-form-builder.md, requirements-engine.md

## Why it exists

Joining the team (or staying on as a returning member) means answering a short set of
reflective questions once a season, and mentors reading close to a hundred of these by hand
need answers that are honest and specific rather than padded. This is the student-facing
half of the application: a save-as-you-go form that becomes the "student application"
membership requirement the moment it is submitted.

## What it does

- A student opens the current published application and sees only the questions that apply
  to their year (a returning-member-only question never appears for a first-year student).
- Answers save as a draft at any point; nothing is final until the student explicitly
  submits.
- Every text question shows a live character counter, and turns a warning color once the
  answer passes the "getting long" suggestion, without ever blocking the student from using
  the full hard limit if they want to.
- Some answers (like which area of the team a student is most interested in) are pre-filled
  from what the student answered when they first registered, and the student can confirm or
  change it.
- Once submitted, the application locks: a student can view their answers read-only, but
  cannot edit them, unless a mentor specifically reopens it for changes.
- If a mentor sends back feedback or requests changes on a specific answer (see
  `applications-review.md`), the student sees that feedback right on the form, next to the
  relevant answer, and their form becomes editable again for a resubmission.
- Submitting the application marks the "student application" membership requirement
  complete for the season.

## How it flows

1. A student opens the current published application and sees only the questions that apply to them, so a question meant only for returning members never appears for a first year student.
2. They answer at their own pace; every text question shows a live counter that turns a warning color once they pass the suggested length, without ever blocking them from using the full limit.
3. Some answers are already filled in from what they said when they first registered, and they can confirm or change them.
4. They save their answers as a draft as often as they like; nothing is final until they choose to submit.
5. When ready, they submit, which locks the form and marks the membership requirement complete for the season.
6. After submitting, they can still view their answers, but cannot edit them, unless a mentor reopens the form for them.
7. If a mentor sends back feedback on a specific answer, the student sees that feedback right next to the answer it is about, and the form becomes editable again so they can revise and resubmit.
8. Resubmitting keeps their original on time credit, so a request for changes never costs them credit for meeting the deadline.

## Rules and edge cases

- **Submitting the application is what marks the membership requirement complete, and
  that completion is never taken away just because a mentor later reopens the form for
  edits.** A student who submitted on time keeps credit for having met the deadline even if
  a mentor asks for revisions afterward; only what they submitted changes, not whether they
  get credit for being on time.
- **A student never sees a mentor's internal scoring or their accept/reject decision.** They
  only ever see written feedback meant for them and, once decided, whether they were
  accepted, never a numeric score or a private note a mentor left about their answers.
- **A returning member's project proposal is a separate, standalone submission, not part of
  this form.** See `applications-mini-project.md`.
- **Every text field enforces its character limit on both sides**, the student's own screen
  and the server that finally accepts the submission, so a student cannot bypass the limit
  by editing around the interface.
- **A field is easy to write for a machine to fill in generically, and that is exactly the
  failure this form design is trying to prevent.** Every prompt is written to reward a
  personal, specific answer and make a generic, one-size-fits-all answer read as obviously
  thin, and the form itself carries an explicit statement that outside help (including AI)
  may be used to clean up grammar or trim to a limit, but must not generate the actual
  content of an answer.

## What it needs to remember

One submission per student per form: their answers (matched to each question by its stable
identifier, not its position on the page), whether it is a draft or fully submitted, and
when it was submitted. See `applications-form-builder.md` for the question shape this reads.

## What the screen looks like

```
+----------------------------------------------------------+
| Membership Application                    [Save draft]    |
+----------------------------------------------------------+
| What does passion mean to you?                             |
| [.................................................]        |
| 210 / 400 (aiming for concise)                              |
+----------------------------------------------------------+
| Mentor feedback: "Say more about what you'd actually do."   |
+----------------------------------------------------------+
|                                          [Submit]           |
+----------------------------------------------------------+
```

## How to check it works

- [ ] Save a partial draft, log out, and log back in; confirm the draft answers are still
      there.
- [ ] Submit the application and confirm it becomes read-only for the student immediately.
- [ ] Confirm a question meant only for returning members never appears for a first-year
      student's version of the form.
- [ ] Have a mentor request changes on one answer, then confirm the student sees that
      specific feedback and can edit and resubmit.
- [ ] Negative check: confirm a student cannot edit their answers again after submitting,
      unless a mentor has explicitly reopened the form.

## Related

- `applications-form-builder.md`: where the questions this screen renders come from.
- `applications-review.md`: what happens to a submission after it is turned in.
- `applications-mini-project.md`: the separate returning-member proposal flow.
