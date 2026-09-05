# Admin: one student's full hours history

**Who uses it:** mentors and admins
**Part of:** Team Portal
**Builds on:** [hours-tigers-and-mentoring.md](hours-tigers-and-mentoring.md)

## Why it exists

The review queues (see
[hours-tigers-and-mentoring.md](hours-tigers-and-mentoring.md)) only ever show
submissions that are still waiting for a decision; once something is approved
or rejected, it disappears from the queue. That made it hard to answer a
simple question: "show me everything this specific student has ever
submitted, whatever happened to it." This feature adds exactly that, as a
section on the student's own detail page, so a mentor never has to dig through
old queue history or ask the student to explain themselves from memory.

## What it does

- On a student's detail page, a mentor can open a section showing every
  submission that student has ever made, at any status: pending, approved, or
  rejected.
- Each entry shows its full detail: the event, the date, hours claimed, the
  category, the explanation the student gave, who reviewed it and when, a
  rejection reason if applicable, and whether the student has acknowledged
  seeing that rejection.
- Proof photos are viewable directly from this list, but only for mentors who
  hold the specific permission that manages hours review; other staff who can
  otherwise see the student's page see a note that a proof photo is on file,
  without being able to open it.
- Submissions kept only "for the record" (from before the current counting
  period) are grouped separately, collapsed by default, so the important
  current-year numbers are not buried.
- A related team-wide progress view can expand any student's row inline to
  show this same list, without leaving that page.

## How it flows

1. A mentor opens a student's detail page, perhaps while triaging the review
   queue and wanting to check whether this looks like a duplicate submission.
2. They open the hours section and see every submission ever made by that
   student, regardless of status.
3. If they hold the right permission, they can view any attached proof photo
   directly; otherwise they simply see that one exists.
4. This view is read-only: approving or rejecting still only happens from the
   review queues, never from here.

## Rules and edge cases

- **This view never lets anyone approve, reject, or re-open a submission.**
  Those actions stay in the review queues on purpose, so there is exactly one
  place decisions are made.
- **Proof photos, which show a student's and an adult's signature together,
  are restricted to mentors with the specific hours-review permission** (plus
  the most trusted admin role); a mentor who can see the student's page for
  other reasons but lacks that permission sees only a note that a photo
  exists.
- **Old, record-only submissions are visually separated from current-year
  ones**, so a mentor scanning the page for "does this student meet this
  year's requirement" is not distracted by years of history.
- This view is what makes duplicate or repeated submissions visible before a
  mentor approves something twice by mistake: the review queue links directly
  here for that reason.

## What it needs to remember

Nothing new: it reads the same submission records described in
[hours-tigers-and-mentoring.md](hours-tigers-and-mentoring.md), filtered to one
student, at every status rather than just pending ones.

## What the screen looks like

```
+--------------------------------------------------+
| Student: Jane Doe                    ... #hours    |
+--------------------------------------------------+
| This year: 8 TIGERs verified, 12.5 mentoring hrs   |
+--------------------------------------------------+
| Event            Date     Hours  Status             |
| Parade setup     9/6      -      Verified            |
| Robotics camp    8/2      4.0    Rejected: [reason] |
+--------------------------------------------------+
| > Record-only (prior years): 6 entries              |
+--------------------------------------------------+
```

## How to check it works

- [ ] Open a student's hours section and confirm it lists submissions at
      every status, not only pending ones.
- [ ] As a mentor without the hours-review permission, confirm a proof photo
      shows only as "on file," not as a viewable image.
- [ ] As a mentor with the hours-review permission, confirm the same photo
      opens directly.
- [ ] Confirm no approve or reject action is available anywhere on this view.

## Related

- [hours-tigers-and-mentoring.md](hours-tigers-and-mentoring.md)
- [attendance-records-and-views.md](attendance-records-and-views.md)
