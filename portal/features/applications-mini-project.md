# Returning-member project as a standalone requirement

**Who uses it:** returning-member students, mentors, admins
**Part of:** Team Portal
**Builds on:** applications-form-builder.md, applications-submission.md,
applications-review.md, requirements-engine.md

## Why it exists

Returning members are asked to plan and complete a small independent project each season,
to grow a specific skill. This used to be a few extra questions buried inside the main
membership application, so a mentor could not approve a project until the student's entire
application was finished, and a strong project idea sat waiting on unrelated essay
questions. Pulling the project out into its own three-step flow lets mentors approve
projects early and separately, and lets the whole thing follow the exact same
submit-review-approve pattern the team already built for the main application.

## What it does

- A returning member submits a short proposal (which skill area, what they plan to build or
  improve, a rough plan or timeline, one or more concrete ways to tell if it worked, and their
  current skill level going in) using the same form engine as the main application.
- A returning member who already submitted this season's main application before this
  standalone flow existed has their proposal automatically pre-filled from those same
  answers, so they do not have to retype anything.
- Submitting the proposal is its own membership requirement, separate from being approved.
- A mentor reviews proposals from a dedicated queue (not buried inside the general
  application review table), and either approves the project or sends it back with a note
  asking for changes.
- Approval is its own, second requirement: submitting a proposal and having it approved are
  two different checkmarks, so "submitted, awaiting approval" is a visible, honest state
  rather than looking either fully done or fully undone.
- Once a project is underway, a third and final step asks the student to submit a link to
  where their finished work lives (a shared drive, a code repository, a slideshow, anything
  a mentor can open) plus an optional note, which is the project's final "documentation"
  requirement.
- Sending a proposal or the final documentation back for changes reverts it to an editable
  draft with the mentor's note attached, exactly like the main application's reopen flow, and
  keeps the underlying submission credit intact.
- A mentor can **accept** a submitted write-up as a review mark, so the queue shows what has been looked at, with an undo.
- A third choice, **needs more work**, is for a write-up whose project is unfinished. It needs a note and a per-student date, and it makes the final requirement count as not done until a mentor accepts more work. The student's page lists the team meetings left before the date. It never changes whether the first submission was on time.
- A write-up that first came in after the requirement's due date shows a red **late** chip on the queue (mentors only). A student sent back after being on time is never late.
- Two rows of count chips (documentation states, proposal states) filter the queue, narrowing each other, and a sort menu orders by status, name or submission day.
- When a student pastes a documentation link that looks locked (a private repository, a design document not shared, a link to a home page instead of a document), the form says so under the box and asks for one confirm. It is a soft guard, never a block, and some sites are never judged because their sharing cannot be read from outside.
- Veterans get a read-only page showing the whole flow: proposal, approval and documentation steps with dates, any mentor notes and a status card, using the same status words as the mentor queue.
- Reviewers can see a mentor-only first read of the work behind each link (see [applications-first-pass.md](applications-first-pass.md)), including on a sent-back row beside a read-only copy of what the student last turned in.

## How it flows

1. A returning member opens the standalone project flow and writes a short proposal: their skill area, what they plan to build or improve, a rough plan, how they will know it worked, and their current skill level.
2. If they already answered similar questions on the main application, those answers are already filled in for them to confirm or edit.
3. Submitting the proposal is its own membership requirement, so submitting alone earns credit for having proposed, separate from being approved.
4. A mentor reviews proposals from their own dedicated queue, and either approves the project or sends it back with a note asking for changes.
5. If it is sent back, the proposal becomes an editable draft again with the mentor's note attached, and the student keeps credit for having already submitted while they revise.
6. Once a mentor approves, that approval is recorded as its own separate requirement, so "submitted, awaiting approval" is a distinct, honest state a student can see.
7. Later, once the project is underway, the student submits a link to where their finished work lives, plus an optional note, which is the project's last requirement.
8. That final submission can also be sent back for changes the same way, without losing the credit for having already turned it in.
9. Once all three steps, the proposal, the approval, and the final submission, are complete, the returning member has fully satisfied the project requirement for the season.

## Rules and edge cases

- **Submission, approval, and final documentation are three separate requirements, on
  purpose.** Auto-completing "approved" the moment a proposal is submitted would let a
  student check off an approval requirement just by pressing a button; a mentor's actual sign
  off has to be a distinct, deliberate action.
- **Sending something back for changes never removes the underlying submission credit.**
  Whether it is the proposal or the final documentation, "sent back for changes" only means
  the content needs revising, and the student's to-do list should show a "changes
  requested" note rather than the item flipping back to fully incomplete.
- **A student cannot submit into the wrong version of this flow.** If a first-year student
  somehow lands on the returning-members-only proposal screen, submitting must be rejected
  server-side, not just hidden from the menu, so an accidental or forced submission can never
  create a real record.
- **Carrying answers over from an old submission is a one-time convenience, not an ongoing
  sync.** Once the standalone proposal exists for a student, it is its own independent
  record; it does not keep watching or re-copying from the original application answers.
- **Needs more work is the one mentor action that removes credit.** Sending back keeps the requirement complete, because feedback must never revoke credit. Needs more work holds it not done until a mentor accepts. A student who never submitted cannot be marked, and a resubmission alone does not complete it.
- **Lateness is judged on the first submission,** from the requirement's own due date, never from a resubmission.
- **The approval queue is intentionally separate from the general application review
  table.** Mentors approving projects need a small, fast, project-specific list; mixing it
  into the same big table as every essay answer would bury it.

## What it needs to remember

- **A proposal**: the same shape as any other form submission (see
  `applications-form-builder.md`), holding the skill category, project description, plan
  timeline, success criteria, and a before/after skill-level self-rating.
- **An approval**: a separate completion record from the proposal submission itself, set
  only by a mentor action, never automatically.
- **A documentation submission**: a final link and optional note, submitted the same way as
  the proposal, and completing its own separate requirement.

## What the screen looks like

```
+------------------------------------------------------------+
| Project approval queue                                     |
+------------------------------------------------------------+
| Name         Proposal        Approval        Docs           |
| A. Lovelace    Submitted       Approved         Not yet        |
| G. Hopper      Changes req.    -                -              |
+------------------------------------------------------------+
```

## How to check it works

- [ ] As a returning member who already submitted the main application, open the standalone
      project flow and confirm the proposal fields are pre-filled from those answers.
- [ ] Submit a proposal and confirm the "proposal submitted" requirement is checked off
      immediately, while the separate "approved" requirement is not.
- [ ] As a mentor, approve a proposal and confirm the "approved" requirement is now checked
      off for that student.
- [ ] Send a proposal back for changes and confirm the "proposal submitted" requirement stays
      checked off (submission credit is not revoked) while the student sees the mentor's note
      and can resubmit.
- [ ] Negative check: confirm a first-year student never sees this flow or these
      requirements at all, since the project only applies to returning members.

## Related

- `applications-form-builder.md`, `applications-submission.md`, `applications-review.md`:
  the shared form engine and reopen/diff pattern this reuses.
- `requirements-engine.md`: how "submitted" and "approved" show up as two separate to-do
  items.
