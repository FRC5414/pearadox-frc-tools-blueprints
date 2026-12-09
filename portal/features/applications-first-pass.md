# Mentor-only first pass for applications and mini projects

**Who uses it:** mentors with review access, admins
**Part of:** Team Portal
**Builds on:** applications-review.md, applications-mini-project.md

## Why it exists

Reading every essay in full, in arrival order, is slow, and the work that most needs a mentor's attention (thin or machine-written answers) is hidden in the middle of the pile. The same is true of a documentation link for a mini project, where deciding whether someone really did the work means opening a repository history or a design document's change log. A first pass is a quick read, done before the mentor's review, that orders the queue so the mentor starts where it matters. It is a filter in front of the review, never a score and never a verdict.

## What it does

- **Applications.** Each submitted application is read twice by an assistant working outside the portal: once strictly and once leniently. Every scored answer lands in one of three states: empty (says nothing the student did), thin (a habit, no example) or specific. A separate read ranks how machine-written the whole application feels.
- The results become a **bucket** (poor, mixed, decent, strong) and a **queue** (an "AI first" queue overrides the bucket when both readers flagged an application). The review grid gets a Screen column, a first-pass filter and a "rework first" preset that combines "needs my review" with the review order.
- An open application shows a **first-pass pane** beside it: the one-sentence summary, the evidence for any machine-written flag, which other applications share wording, and one row per answer with its state. Clicking a row scrolls to that answer.
- A **second pass** re-reads applications against the mentors' own completed reviews. It suggests accept or re-open for rework on one bar for first-years and veterans, reads the SMART goal, and drafts feedback in the mentor's own voice. "Use" puts a draft into the review box and asks before replacing typed text. Nothing reaches a student until the mentor edits and saves.
- After a student resubmits, a later read compares the changed answers against the feedback they were answering and carries the mentor's earlier scores on unchanged answers.
- **Mini projects.** An offline read of the work behind each documentation link (repository history and code, a design document's change history, document dates) produces a review order (look first, normal, quick confirm), a coverage note (all links read, part read, needs your read) and a list of links no reader could open, with a short note per read.
- The mini project queue shows these as chips, an amber dot when the student resubmitted since the read, filters and a "look first" sort. Rows kept for a sent-back write-up still show the read, together with a read-only copy of what the student last turned in (never the live draft).

## How it flows

1. A technical team member runs a small kit of scripts on their own computer. It exports submissions without names, has the readers write notes, and combines them.
2. They import the result. The import checks every row and refuses the whole file if any row is bad.
3. Reviewers open the grid or queue and see the new column, chips and pane.
4. After a resubmission the read is marked stale until the kit runs again for new items.

## Rules and edge cases

- **Students and parents never see it or learn of it.** No page, email, to-do text, help text or changelog line mentions it. The data lives in its own storage that no student or parent screen may name, and a test fails the build if one does.
- **The portal never calls a model.** Reading happens offline and a person imports the result.
- **An answer's first-pass label is a rubric word, never a number.** The reviewer's own scores, flags, decision and feedback remain the only record that counts.
- **Review access only.** A mentor who reaches the mini project queue by another route sees the queue exactly as before, and the page and the data request both check the ability, so a refresh cannot leak it.
- **A season that never runs the kit sees no change.** The new controls appear only once some row has a read.
- **Stale is visible.** A resubmission after the read shows an amber dot until it is read again.
- **Derived notes quote students,** so they are treated as personal data: masked in demo mode and rewritten in the practice copy of the database. Real reads are never imported into the practice copy.
- **A mentor's drafts never replace their words silently.**
- Moving between applications in the grid keeps the filtered order and asks before discarding unsaved edits.

## What it needs to remember

For each application read: its pass, bucket, queue, summary, machine-feel score and evidence, shared-wording matches, one state and note per answer, a suggested decision, a SMART goal state, two drafts, and the submission time that was read. For each mini project read: its review order, coverage, up to one read per kind of link, links not examined with the reason, and lines to chase.

## What the screen looks like

```
+------------------------------------------------------------+
| [First pass ...]  | Application: A. Lovelace          [<][>]  |
|  Queue: Poor      | Q1  answer text ...                      |
|  "Generic, no..." | Q2  answer text ...                      |
|  Q1 empty         |                                          |
|  Q2 thin          | Feedback to student: [..............]    |
|  Shares wording   |                         [Save review]    |
+------------------------------------------------------------+
```

## How to check it works

- [ ] Import a small invented set of reads and confirm the new column, filter and preset appear.
- [ ] Open an application and click an answer row in the pane; the page scrolls to that answer.
- [ ] Resubmit a read application as the student and confirm the amber stale dot appears.
- [ ] Negative check: view the student's own pages, emails and exports and confirm nothing about the first pass appears anywhere.

## Related

- applications-review.md, applications-mini-project.md, applications-decision-release.md
