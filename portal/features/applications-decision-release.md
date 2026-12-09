# Application decisions: release, letters and the student's result page

**Who uses it:** admins (release and send), students and parents (read), reviewers (indirectly)
**Part of:** Team Portal
**Builds on:** applications-review.md, applications-submission.md, staff-email-layer.md

## Why it exists

A mentor reviewing every application alone, then telling each family one at a time, makes results trickle out and leaves students guessing. The team wanted every family to hear at the same moment: approved, or needs changes and why. This feature separates reviewing from telling. Two deliberate admin presses do it: **Release** (results become visible and applications needing changes reopen) and **Send** (one email per family).

## What it does

- A single admin page lists every applicant with their result, the reasons, and any blockers, each row ticked by default.
- **Release** recomputes readiness on the server, saves a resubmit-by date, reopens each application that needs changes, and only then marks results as published. If any reopen fails, nothing is marked released and the failures are named so the admin can press again.
- **Send** mails one letter per family, to the student and every guardian on the linked profiles, with the team inbox copied.
- Letters are of two kinds: **approved** (with optional suggestions) and **changes needed** (with every reason that applies). A letter never says "rejected", and rejected applicants get no letter; they are listed for hand handling.
- The student's application page after release shows the result in plain sentences. Approved students may read mentor feedback, confirm they read it, and optionally edit and resubmit. Changes-needed students see their reopened draft with a banner listing the reasons.
- Wherever feedback shows, each reviewed answer shows a red, amber or green **current score** pill, and the SMART goal shows "looks good" or "needs rework". Reviewed answers are grouped first.
- Notices on the home and to-do pages tell a student when changes are needed or feedback is waiting.
- Test sends mail the letter only to the signed-in admin, before release if wanted.

## How it flows

1. Reviewers finish scoring and record decisions on the review grid.
2. The admin opens the letters page and fixes any blockers it lists (a missing score, a SMART mark not set, nothing to tell the family, or a review older than the latest resubmission).
3. The admin presses Release after reading a confirmation that states the counts. This cannot be undone.
4. The admin presses Send; letters go in small chunks, and a duplicate guard means each kind goes at most once per submission.
5. Students resubmit by the date (later is allowed but marked late). Another round uses the same page.

## Rules and edge cases

- **Reasons come from one function,** shared by the letter, the admin preview and the student page, built on the same rubric as the grid, so they cannot disagree.
- **Accepted by any reviewer means approved.** Rejected by any reviewer means no letter and nothing shown to the student.
- **Letters are built from the sender's own review,** never a blend of two reviewers' scores.
- **A letter never contains** the mentor's written feedback, private notes, anything from a mentor-only reading, the student's own average, scores per answer (only which answers scored zero) or the word "rejected". Subjects carry no names, and the letter prints no student first name at all.
- **One family, one letter.** It is never a bulk send, and a test forbids a bulk flag. Failed attempts can be retried safely.
- **A student on a missed-deadline hold starts unticked,** so no letter goes unless the admin ticks them.
- **Resubmission never rewrites the on-time judgment.** Lateness is judged against the original submission.
- **Admin only,** even for reviewers, because the page mails families. Demo mode blocks every write.
- **Tolerant of missing data:** before the extra fields exist, students see no release and the admin buttons refuse with a plain message.

## What it needs to remember

On the form: the resubmit-by date and the moment results were released. On each submission: when the student acknowledged the feedback. Each letter send is logged with a unique key per submission and kind.

## What the screen looks like

```
+------------------------------------------------------------+
| Letters   Resubmit by: [date]     [Release] [Send letters]   |
+------------------------------------------------------------+
| [x] A. Lovelace   Approved           ready      pending      |
| [x] G. Hopper     Changes needed     blocker: not scored     |
| [ ] N. Tesla      Hold, changes      ready                   |
| --  M. Curie      Rejected (by hand)                         |
+------------------------------------------------------------+
```

## How to check it works

- [ ] Send a test letter of each kind to yourself and read it for forbidden content.
- [ ] Release with one blocker present and confirm nothing changes.
- [ ] Press Send twice and confirm each family still gets one letter per kind.
- [ ] Negative check: a reviewer who is not an admin cannot open the page, and a student sees no result before release.

## Related

- applications-review.md, applications-first-pass.md, staff-email-layer.md
