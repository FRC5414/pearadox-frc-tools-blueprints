# Application review

**Who uses it:** mentors with review access, admins
**Part of:** Team Portal
**Builds on:** applications-form-builder.md, applications-submission.md

## Why it exists

One mentor reading dozens of full essays, forming a subjective overall impression
of each, is exhausting and inconsistent from applicant to applicant. This feature replaces
that with a fast, one-click scoring rubric per answer, a table that can be filtered down to
exactly the applications still needing attention, and a way to send a submission back for
changes without losing the fact that the student met the original deadline.

## What it does

- Every scored answer gets a quick, one-click rating (roughly: generic, specific but thin,
  or specific and personal), rather than free-written review notes.
- A running total and an automatic pass/fail against the form's configured bar (see
  `applications-form-builder.md`) update live as scores are entered.
- A reviewer can flag an application as a standout or as a concern, leave written feedback
  meant for the student, leave a private note meant only for staff, and record an
  accept or reject decision.
- Every student has exactly one **stage** on the grid: resubmitted and awaiting review,
  awaiting review, sent back and waiting on the student, accepted, rejected, drafting (admins
  only) or not started. Stages show as colored chips with counts at the top; pressing one or
  several filters the list, and one "where it stands" badge column replaces separate status and
  decision columns. The grid opens sorted by stage so what needs a reviewer is on top.
- A resubmission the reviewer has not looked at again outranks the old decision, so an
  application that was rejected, reopened and resubmitted shows as resubmitted (marked new until
  the viewer saves a review after the resubmission), because it needs a fresh look.
- The list can also be filtered by how much of the reviewer's own scoring is finished, whether
  the application currently meets the pass bar, the applicant's year group, and by name, and
  every column can be sorted, including each individual scored question.
- A "needs my review" view narrows the list to submitted, undecided applications the current
  reviewer has not finished scoring, which is the queue a reviewer works from day to day.
- Previous and next buttons in the open application walk the current filtered, sorted list, and
  closing with unsaved edits asks first. The feedback box and Save sit pinned at the bottom of
  the panel so a reviewer can read and score while typing.
- A mentor-only quick read can order the grid (see [applications-first-pass.md](applications-first-pass.md)),
  and results are released to families on one deliberate day (see
  [applications-decision-release.md](applications-decision-release.md)).
- A reviewer can reopen a submitted application, which sends it back to the student as an
  editable draft with the reviewer's feedback attached, while keeping the "submitted on time"
  credit intact.
- When a student resubmits after a reopen, the reviewer sees which specific answers changed,
  with the exact wording difference shown inline, so a mentor does not have to re-read
  every answer from scratch to see what was actually revised.
- A submission that came in after the deadline still shows up for review normally, but is
  clearly marked as a late submission.
- Drafts in progress are visible to admins only (useful for seeing who has started but not
  finished, ahead of a deadline); a regular reviewer only ever sees fully submitted
  applications, never an in-progress draft.

## How it flows

1. A mentor opens the review screen and can jump straight to a shortcut that shows only submitted, undecided applications they have not finished scoring yet.
2. For each answer meant to be scored, they give a quick, one click rating rather than writing a paragraph of notes.
3. As scores come in, a running total and an automatic pass or fail against the form's bar update right away, with no page reload.
4. The mentor can flag an application as a standout or a concern, write feedback meant for the student, leave a private note for staff only, and record an accept or reject decision.
5. If something needs fixing, the mentor reopens the submission, which sends it back to the student as an editable draft with their feedback attached, while the "submitted on time" credit stays in place.
6. When the student resubmits, the mentor sees exactly which answers changed, with the old and new wording shown side by side, so they do not have to reread everything from scratch.
7. Admins can also see applications still in progress that have not been submitted yet, which mentors never see, useful for checking who has started ahead of a deadline.
8. Once a decision is recorded, the student sees only whether they were accepted or rejected on their own side, never the score or the private note behind it.

## Rules and edge cases

- **Scoring uses a small, fixed scale with no free-form writing, deliberately.** A three-level
  click (roughly "generic," "specific," "specific and personal") is fast enough to get
  through a full roster and consistent enough that two reviewers land close to the same
  place, which a wall of freeform prose review notes cannot guarantee.
- **"My scoring is incomplete" must include half-finished applications, not just untouched
  ones.** If it only matched fully untouched submissions, a reviewer could enter one score,
  get interrupted, and the application would quietly vanish from their queue even though it
  is nowhere near finished.
- **"My scoring" means the current reviewer's own progress, not "has anyone reviewed this at
  all."** Each reviewer's scores are their own; a screen showing every reviewer's combined
  progress would need to be built separately.
- **The stage counts and the filters must always agree**, because both are driven
  by the exact same underlying rule. A counter that could disagree with what clicking it
  actually shows is worse than no counter at all.
- **"Sent back, waiting on the student" is a stage of its own.** A reopened application used to look like an ordinary draft to admins and like "not started" to everyone else, so nobody could tell a student who was asked to fix something from a student who never applied. The grid marks any draft that carries a reopen snapshot as sent back, for every reviewer, while still never showing draft answers to non-admins.
- **Reopening for changes never revokes the original on-time credit.** The maintainer's
  reasoning: deadlines matter, and a student must be able to trust that submitting by the
  deadline locks in credit for being on time, even if a mentor later reopens the same
  submission for revisions.
- **A resubmission diff only exists for versions submitted after this feature existed; there
  is no way to reconstruct history from before it.** If a submission is reopened and a
  reviewer's snapshot of the "before" version fails to save for any reason, the reopen itself
  should be blocked rather than proceeding and silently losing that history.
- **A diff is reviewer-facing only.** A student already sees a mentor's written feedback
  right on their own form; showing them a formal word-by-word diff of their own answers adds
  nothing they do not already have another way to see.
- **Whether a submission was late is judged against the ORIGINAL submission time, not a
  later resubmission.** Reopening and resubmitting after feedback should never retroactively
  make an on-time submission look late, or a late one look on time.
- **Structured answers (like a required acknowledgment checkbox) are never scored on this
  scale.** They are shown as already-confirmed facts, since a submission could not exist at
  all without them being checked.

## What it needs to remember

- **A revision snapshot**: whenever a submission is reopened, a copy of the answers exactly
  as they were at that moment, so a later resubmission can be compared against it. See
  `applications-form-builder.md` and `applications-submission.md` for the submission itself.
- **A review**: per reviewer, per submission, the score given to each scored question, any
  approve/needs-work calls, per-question comments, an overall note meant for the student, a
  separate private note meant only for staff, optional standout/concern flags, and an
  accept/reject/undecided decision.

## What the screen looks like

```
+------------------------------------------------------------+
| Review  [Needs my review] [Filters v]        Showing 14/62  |
+------------------------------------------------------------+
| Name         Total  Bar     Decision    Status              |
| A. Lovelace     8      Meets   Undecided   Submitted           |
| G. Hopper       5      Below   Accepted    Resubmission        |
+------------------------------------------------------------+
| Detail: G. Hopper                                              |
| Passion: "..." [0][1][2]   <- Changed since last submission  |
|   Previous: "..." (word-level diff shown here)               |
+------------------------------------------------------------+
```

## How to check it works

- [ ] Score every question on one submission and confirm the running total and the pass/fail
      indicator update without a page reload.
- [ ] Apply the "needs my review" shortcut and confirm it only shows submitted, undecided
      applications the current reviewer has not finished scoring.
- [ ] Reopen a submitted application, have the student change one answer, and confirm the
      review screen highlights that specific answer as changed with the old and new wording
      visible.
- [ ] Confirm a submission's completion credit is not removed just because it was reopened
      for a resubmission.
- [ ] Negative check: confirm a mentor reviewer (not an admin) never sees an in-progress
      draft application, only ones that have actually been submitted.

## Related

- `applications-form-builder.md`: where the pass bar and scoring modes are configured.
- `applications-submission.md`: the student-facing side of a reopened submission.
- `applications-mini-project.md`: the same reopen and diff pattern applied to a different
  form.
